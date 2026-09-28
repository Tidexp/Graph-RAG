# Async Ingestion & Queue Architecture — Chi tiết và Tác động

## 1. Tình trạng hiện tại (Synchronous)

### Luồng xử lý hiện tại:

```
User upload document
        ↓
API route receives file
        ↓
extractEntities(text)   ⏳ chờ ~2s (NER API call)
        ↓
extractTriplets(text)   ⏳ chờ ~3s (LLM API call)
        ↓
storeGraphEntitiesAndRelations() ⏳ chờ ~1s (DB insert)
        ↓
Return response to user
        ↓
User thấy kết quả (tổng cộng ~6 giây block)
```

### Vấn đề:
- **Blocking**: User phải chờ tất cả xử lý xong mới lấy response
- **Timeout risk**: Nếu xử lý quá lâu, request timeout (Next.js ~30s limit)
- **Resource hog**: Server thread bị block, không thể xử lý request khác
- **Bad UX**: Chat/UI bị "đơ", không responsive
- **Không scalable**: Khi có nhiều document cùng lúc, server sẽ chết

---

## 2. Với Async Queue (Bull + Redis)

### Luồng xử lý mới:

```
User upload document
        ↓
API route receives file
        ↓
✅ Enqueue job to Redis
        ↓
Return "queued" response immediately (< 100ms)
        ↓
User sees: "Processing in background..."
        ↓
        ============ Background Worker (separate thread) ============
        ↓
Dequeue job from Redis
        ↓
extractEntities(text)   ⏳ 2s (worker không block API)
        ↓
extractTriplets(text)   ⏳ 3s (worker không block API)
        ↓
storeGraphEntitiesAndRelations() ⏳ 1s
        ↓
Save result to Redis/DB
        ↓
Notify user (webhook, WebSocket, polling)
```

---

## 3. Sự thay đổi cụ thể

### **Trước (Synchronous)**

```typescript
// app/api/sources/upload/route.ts
export async function POST(request: NextRequest) {
  const { sourceId, text, chunkId } = await request.json();

  // ⏳ BLOCKING: API thread bị chiếm từ 6-10 giây
  const result = await extractAndStoreGraphData({
    sourceId,
    text,
    chunkId,
  });

  // ✅ Chỉ đến đây mới return
  return NextResponse.json({ 
    success: true, 
    entityCount: result.entityCount,
    relationCount: result.relationCount,
  });
}
```

**Metrics hiện tại:**
- Response time: **6-10 seconds** (tùy text size)
- Server throughput: **10 concurrent requests / máy**
- User experience: 🔴 Unresponsive, UI freezes

---

### **Sau (Async với Queue)**

```typescript
// app/api/sources/upload/route.ts
import { enqueueGraphIngestion } from '@/lib/queue/graph-ingestion';

export async function POST(request: NextRequest) {
  const { sourceId, text, chunkId } = await request.json();

  // ✅ ASYNC: Chỉ enqueue, không xử lý
  const jobId = await enqueueGraphIngestion({
    sourceId,
    text,
    chunkId,
  });

  // ✅ Return ngay (< 50ms)
  return NextResponse.json({ 
    success: true,
    jobId,
    status: 'queued',
    message: 'Processing in background...',
  });
}
```

**Metrics sau:**
- Response time: **< 100ms** (10x nhanh)
- Server throughput: **1000+ concurrent requests**
- User experience: 🟢 Responsive, instant feedback

---

## 4. Cách hoạt động của Queue (Bull)

### **4.1 Job Structure**

```typescript
interface GraphIngestionJob {
  sourceId: string;
  chunkId?: string;
  text: string;
  sourceMetadata?: Record<string, any>;
  version?: number;
  isLatestVersion?: boolean;
}

// Job được lưu vào Redis như sau:
// Key: bull:graph-ingestion:jobs:123456
// Value: {
//   id: '123456',
//   data: { sourceId, text, ... },
//   state: 'waiting' | 'active' | 'completed' | 'failed',
//   progress: 0-100,
//   attempts: 3,
//   stacktrace: [...],
//   ...
// }
```

### **4.2 Job Lifecycle**

```
1. WAITING
   └─> Job được thêm vào queue, chờ worker xử lý
   └─> Lưu trữ: Redis list "bull:graph-ingestion:waiting"

2. ACTIVE
   └─> Worker pick up job, bắt đầu xử lý
   └─> Lưu trữ: Redis key "bull:graph-ingestion:job:123456"
   └─> Timeout tracking: Redis expire key

3. COMPLETED
   └─> Job xử lý thành công
   └─> Result lưu vào Redis
   └─> TTL: 1 hour (configurable)
   └─> Auto-delete sau TTL

4. FAILED (with retry)
   └─> Nếu error, retry theo strategy:
       - Attempt 1: wait 2s
       - Attempt 2: wait 4s (exponential backoff)
       - Attempt 3: wait 8s
   └─> Nếu attempt hết → FAILED state
   └─> Move to Dead Letter Queue (DLQ)

5. STUCK/STALLED
   └─> Nếu worker crash khi đang xử lý
   └─> Bull auto-move job lại vào WAITING
   └─> Retry trên worker khác
```

---

## 5. Chi tiết Implementation

### **5.1 Install & Setup**

```bash
pnpm add bull ioredis
pnpm add -D @types/bull
```

```typescript
// lib/queue/graph-ingestion.ts
import Queue from 'bull';
import type { GraphIngestionJob } from '@/lib/rag/graph';

const graphQueue = new Queue<GraphIngestionJob>('graph-ingestion', {
  redis: {
    host: process.env.REDIS_HOST || 'localhost',
    port: parseInt(process.env.REDIS_PORT || '6379'),
    maxRetriesPerRequest: null, // Critical for Bull!
    enableReadyCheck: false,
  },
  defaultJobOptions: {
    attempts: 3,
    backoff: {
      type: 'exponential',
      delay: 2000, // 2s, 4s, 8s
    },
    removeOnComplete: true,
    removeOnFail: false, // Keep failed jobs for debugging
  },
});

export default graphQueue;
```

### **5.2 Enqueue Function (Producer)**

```typescript
// lib/queue/graph-ingestion.ts
export async function enqueueGraphIngestion(
  job: GraphIngestionJob,
  options?: {
    priority?: number; // Higher = process faster
    delay?: number;    // Delay before processing (ms)
  }
) {
  const jobRef = await graphQueue.add(job, {
    priority: options?.priority || 0,
    delay: options?.delay || 0,
    jobId: `${job.sourceId}:${job.chunkId || 'all'}:${Date.now()}`,
  });

  console.log(`[Queue] Job enqueued: ${jobRef.id}`);
  return jobRef.id;
}

// Usage: API route
import { enqueueGraphIngestion } from '@/lib/queue/graph-ingestion';

export async function POST(request: NextRequest) {
  const data = await request.json();
  
  // Enqueue with priority
  const jobId = await enqueueGraphIngestion(data, {
    priority: data.isPriority ? 10 : 0,
  });

  return NextResponse.json({ jobId, status: 'queued' });
}
```

### **5.3 Worker (Consumer)**

```typescript
// lib/queue/worker.ts
import graphQueue from './graph-ingestion';
import { extractAndStoreGraphData } from '@/lib/rag/graph';

// Xử lý job
graphQueue.process(4, async (job) => {
  try {
    console.log(`[Worker] Processing job ${job.id}...`);
    
    // Report progress
    job.progress(25);
    
    const { sourceId, chunkId, text, sourceMetadata, version, isLatestVersion } = job.data;
    
    job.progress(50);
    
    // Main logic
    const result = await extractAndStoreGraphData({
      sourceId,
      chunkId,
      text,
      sourceMetadata,
      version,
      isLatestVersion,
    });
    
    job.progress(100);
    
    console.log(`[Worker] Job ${job.id} completed:`, result);
    return result;
  } catch (error) {
    console.error(`[Worker] Job ${job.id} error:`, error);
    throw error; // Bull sẽ handle retry
  }
});

// Event listeners
graphQueue.on('completed', (job, result) => {
  console.log(`✅ Job ${job.id} completed with result:`, result);
  // TODO: Notify user via WebSocket
});

graphQueue.on('failed', (job, err) => {
  console.error(`❌ Job ${job.id} failed after ${job.attemptsMade} attempts:`, err.message);
  // TODO: Send error notification
});

graphQueue.on('stalled', (job) => {
  console.warn(`⚠️ Job ${job.id} stalled, will be retried...`);
});

// Start worker
export async function startGraphWorker() {
  console.log('[Worker] Graph ingestion worker started');
  // Worker runs indefinitely in background process
}
```

### **5.4 Start Worker (Background Process)**

```typescript
// lib/queue/worker-server.ts
import { startGraphWorker } from './worker';

// Run in separate process (NOT in Next.js server)
if (require.main === module) {
  startGraphWorker().catch(console.error);
}
```

```json
// package.json
{
  "scripts": {
    "dev": "next dev --turbo",
    "dev:with-worker": "concurrently \"next dev\" \"tsx lib/queue/worker-server.ts\"",
    "worker": "tsx lib/queue/worker-server.ts",
    "start": "next start",
    "start:with-worker": "concurrently \"next start\" \"node lib/queue/worker-server.js\""
  }
}
```

---

## 6. Tác động chi tiết

### **6.1 Tác động tích cực**

#### **Performance**
```
Before:
- API Response: 6-10s
- User wait time: 6-10s
- Max concurrent: 10

After:
- API Response: < 100ms ✅ (100x faster)
- User wait time: instant feedback
- Max concurrent: 1000+ ✅ (100x more)
```

#### **Scalability**
```
Before: 1 máy xử lý max 10 concurrent
After:  
  - API servers: 100 instances (xử lý enqueue)
  - Worker servers: 10 instances (xử lý background)
  - Auto-scale workers base on queue depth
```

#### **Resilience**
```
Before: Nếu extraction fail → User error
After:
  - Job auto-retry 3 lần
  - Dead Letter Queue cho failed jobs
  - Can resume từ checkpoint
  - Exponential backoff prevent hammering API
```

#### **User Experience**
```
Before:
User: "Upload document"
  ↓ (wait 6s... page unresponsive)
  ↓ (loading spinner freezes)
  → "Done" or error

After:
User: "Upload document"
  ↓ (instant: "Job queued")
  ↓ (realtime progress via WebSocket)
    - 0% → extracting entities
    - 50% → extracting triplets
    - 100% → storing results
  → "Complete! Graph ready"
```

### **6.2 Tác động phức tạp**

#### **Consistency Issues**

**Problem**: Job được enqueue nhưng user reload page
```
Timeline:
T0: User upload → Job enqueued → API return jobId
T1: User doesn't know jobId was queued
T2: Worker processes job (6s later)
T3: User refreshes, jobId lost locally
T4: Job completes but user doesn't see result
```

**Solution**:
```typescript
// Store jobId in database
await db.insert(graphIngestionJob).values({
  id: jobId,
  sourceId,
  userId,
  status: 'queued',
  createdAt: new Date(),
});

// User can query status
export async function getJobStatus(jobId: string) {
  const job = await graphQueue.getJob(jobId);
  return {
    status: job?.getState() || 'unknown',
    progress: job?.progress() || 0,
    data: job?.data || null,
  };
}
```

#### **Ordering Issues**

**Problem**: Multiple chunks từ same source được enqueue không đảm bảo order

```
Enqueue order:
1. Chunk A (sourceId=123, order=1)
2. Chunk B (sourceId=123, order=2)
3. Chunk C (sourceId=123, order=3)

Actual processing order (could be):
→ C (worker 2)
→ A (worker 1)
→ B (worker 3)

Result: Relations có thể được tạo sai thứ tự
```

**Solution**: Dùng queue priority hoặc lock mechanism

```typescript
// Option 1: Chain jobs
const jobA = await enqueueGraphIngestion(chunkA);
const jobB = await enqueueGraphIngestion(chunkB, {
  dependsOn: jobA, // Bull supports this
});

// Option 2: Use lock (Redis)
export async function enqueueWithLock(job: GraphIngestionJob) {
  const lockKey = `lock:source:${job.sourceId}`;
  
  // Wait for lock
  while (await redis.exists(lockKey)) {
    await new Promise(r => setTimeout(r, 100));
  }
  
  // Acquire lock
  await redis.setEx(lockKey, 30, 'processing');
  
  const jobId = await enqueueGraphIngestion(job);
  
  // Release lock after job completes
  return jobId;
}
```

#### **Storage Overhead**

**Redis Memory Usage**:
```
Per Job: ~2-5 KB (job data + metadata)
With 10,000 jobs in queue: ~20-50 MB

Completed jobs (kept for 1 hour): ~100-500 MB
Failed jobs (kept indefinitely): ~10-50 MB

Total estimate: ~500 MB - 1 GB for production load

Solution: Tune removeOnComplete TTL, archive to cold storage
```

---

## 7. Monitoring & Debugging

### **7.1 Queue Dashboard**

```typescript
// npm install bull-board
import { createBullBoard } from '@bull-board/api';
import { BullAdapter } from '@bull-board/api/bullAdapter';
import { ExpressAdapter } from '@bull-board/express';

const serverAdapter = new ExpressAdapter();
const mixins = [new BullAdapter(graphQueue)];

createBullBoard({
  queues: mixins,
  serverAdapter: serverAdapter,
});

// Mount at /admin/queues
app.use('/admin/queues', serverAdapter.getRouter());
```

Navigate: `http://localhost:3000/admin/queues`
- See real-time job count
- View job details, progress, errors
- Retry failed jobs
- Clear queue

### **7.2 Monitoring Metrics**

```typescript
export async function getQueueStats() {
  const counts = await graphQueue.getJobCounts();
  const queueSize = await graphQueue.count();
  const activeCount = await graphQueue.getActiveCount();
  const failedCount = await graphQueue.getFailedCount();

  return {
    total: queueSize,
    active: activeCount,
    waiting: counts.waiting,
    completed: counts.completed,
    failed: failedCount,
    delayed: counts.delayed,
    healthyRatio: (counts.completed / (counts.completed + failedCount)) * 100,
  };
}

// Health check endpoint
export async function GET() {
  const stats = await getQueueStats();
  
  if (stats.healthyRatio < 90) {
    return NextResponse.json({ status: 'degraded', stats }, { status: 503 });
  }
  
  return NextResponse.json({ status: 'healthy', stats });
}
```

---

## 8. Comparison: Queue vs Không Queue

| Aspect | Synchronous | Async (Bull Queue) |
|--------|-----------|-------------------|
| **Response Time** | 6-10s | <100ms |
| **User Feedback** | Blocking | Instant |
| **Max Concurrent** | 10 | 1000+ |
| **Scalability** | ⚠️ Hard to scale | ✅ Auto-scale workers |
| **Error Handling** | Manual retry | Auto-retry + DLQ |
| **Monitoring** | Console logs | Bull Dashboard |
| **Resource Usage** | High (blocking) | Low (async) |
| **Complexity** | Simple | Moderate |
| **Operational Overhead** | Low | Medium (Redis) |

---

## 9. Recommended Architecture

### **Development Setup**
```bash
# Terminal 1: Next.js API server
pnpm dev

# Terminal 2: Worker process
pnpm run worker

# Terminal 3: Monitor
pnpm run admin:queues
```

### **Production Setup (Vercel)**

Không thể chạy background worker trên Vercel (serverless).
**Solutions**:

1. **Separate Worker Machine**
   ```
   Vercel (API server) → Redis → Worker VM (Bull + NodeJS)
   ```

2. **AWS Lambda + SQS**
   ```
   Vercel (API server) → SQS → Lambda (Worker)
   ```

3. **Temporal / Durable Functions**
   ```
   Vercel (API server) → Temporal → Workflow Engine
   ```

---

## 10. Migration Steps

### **Phase 1: Setup Queue Infrastructure**
1. Install Bull + Redis client
2. Create queue config
3. Create worker server
4. Add event listeners

### **Phase 2: Update API Routes**
1. Change `await extractAndStoreGraphData()` → `await enqueueGraphIngestion()`
2. Return jobId instead of result
3. Add `/api/jobs/:id/status` endpoint

### **Phase 3: Frontend Integration**
1. Show "Processing..." message after submit
2. Poll `/api/jobs/:id/status` for progress
3. Update UI when complete

### **Phase 4: Deployment**
1. Deploy worker process
2. Ensure Redis is accessible
3. Monitor queue depth
4. Set up alerts for failed jobs

---

## Tóm lại

**Khi thêm Async Queue:**

✅ **Có được**:
- 100x nhanh hơn response time
- Unlimited scalability
- Auto-retry, error recovery
- User experience tốt hơn

⚠️ **Cần xử lý**:
- Ordering guarantees
- Job tracking / status polling
- Redis infrastructure
- Error notifications
- Monitoring overhead

**Dùng khi nào?**
- Dùng ngay nếu xử lý > 3 giây
- Dùng ngay nếu cần scale
- Dùng ngay nếu user experience quan trọng

**Không cần nếu:**
- Xử lý < 500ms
- Lượng traffic < 1 req/s
- Chỉ internal tool
