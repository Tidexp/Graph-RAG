# Chunk Processing Pipeline — Tóm tắt hiện tại

## Tổng quan
**Chunk processing hiện tại của bạn chạy tuần tự (Sequential), không song song (Parallel).**

Khi tài liệu được upload, hệ thống:
1. Chia tài liệu thành chunks (800 tokens)
2. Sinh embedding cho mỗi chunk (song song theo batch)
3. Lưu chunks với embedding vào DB
4. **TUẦN TỰ**: Với mỗi chunk, trích xuất entity + triplet + lưu graph

---

## Luồng chi tiết từ upload đến lưu database

```text
POST /api/rag/embed
  ↓
1. CHUNKING (Chia tài liệu)
  - Chia content thành 800 tokens per chunk
  - Overlap 100 tokens
  ↓
2. EMBEDDING (Song song theo batch)
  - Batch size = 30 chunks
  - Với mỗi batch:
    * Sinh embedding song song (Promise.all)
    * Lưu vào DB
  ↓
3. GRAPH RAG (TUẦN TỰ) ← ĐÂY LÀ BOTTLENECK
  - FOR mỗi chunk đã lưu:
    * extractTriplets(chunk) ← LLM API call ~3s
    * extractEntities(chunk) ← NER API call ~2s  
    * storeGraphEntitiesAndRelations() ← DB insert ~1s
    * AWAIT hết mới sang chunk tiếp
  ↓
Response
```

---

## Code hiện tại (app/api/rag/embed/route.ts)

### **Phần 1: Chunking + Embedding (SONG SONG - OK)**

```typescript
// Line 103-189: Embedding theo batch
for (let batchStart = 0; batchStart < chunks.length; batchStart += BATCH_SIZE) {
  const batchChunks = chunks.slice(batchStart, batchEnd);
  
  // ✅ Các chunk trong batch xử lý song song
  const batchPromises = batchChunks.map(async (chunkContent, idx) => {
    const embedding = await generateEmbedding(sanitizedChunk);
    return { content, embedding, tokenCount };
  });
  
  // ✅ Promise.all: chờ toàn bộ batch xong rồi mới tiếp
  const batchResults = await Promise.all(batchPromises);
  chunkRecords.push(...validResults);
}
```

**Hiệu suất**: 30 chunks xử lý song song ≈ 30 requests Hugging Face đồng thời

---

### **Phần 2: Graph RAG (TUẦN TỰ - BOTTLENECK)**

```typescript
// Line 285-301: Xử lý từng chunk lần lượt
const storedChunks = await getSourceChunks(sourceId);

for (const chunk of storedChunks) {  // ← VÒ LẶP TUẦN TỰ
  // Step A: Extract triplets
  const triplets = await extractTriplets((chunk as any).content);  // ← AWAIT
  
  // Step B: Extract & store graph
  const { entityCount, relationCount } = await extractAndStoreGraphData({
    sourceId,
    chunkId: (chunk as any).id,
    text: (chunk as any).content,
    triplets,
    // ...
  });  // ← AWAIT
  
  // Đợi chunk này xong rồi mới sang chunk tiếp
}
```

**Hiệu suất**: 
- 10 chunks × 6 giây/chunk = ~60 giây (tuần tự)
- Nếu song parallel 4 workers = ~15 giây

---

## Bên trong extractAndStoreGraphData (lib/rag/graph.ts)

```typescript
// Line 591-656
export async function extractAndStoreGraphData(options) {
  // Step 1: Extract entities
  const { entities: extractedEntities } = await extractEntities(text);  // ~2s
  
  // Step 2: Process triplet entities
  const tripletEntities = [...];  // Synchronous
  
  // Step 3: Store everything
  const { entityIds, relationCount } = await storeGraphEntitiesAndRelations({
    entities: mergedEntities,
    triplets,
  });  // ~1s
  
  return { entityCount: entityIds.length, relationCount };
}
```

**Tuần tự bên trong**: 
```text
extractEntities (2s) 
    ↓
extractTriplets (3s) [được gọi TRƯỚC extractAndStoreGraphData]
    ↓
storeGraphEntitiesAndRelations (1s)
    ↓
= tổng ~6s per chunk
```

---

## Lớn lỏng của bên trong extractAndStoreGraphData

### **A. extractEntities** (lib/rag/graph.ts line 395-492)

```typescript
const technicalTerms = extractTechnicalTerms(cleaned);  // Synchronous, regex ~100ms

const result = await hf.tokenClassification({  // NER call ~2s
  model: 'dslim/bert-base-NER',
  inputs: cleaned,
});

// Merge + validate + deduplicate
const nerEntities = mergeTokens(result);
const vietnameseNames = extractVietnameseNames(cleaned);
// ...
```

**Bottleneck**: Hugging Face NER API call ~2s

---

### **B. extractTriplets** (lib/rag/graph.ts line 498-584)

```typescript
const result = await generateText({  // LLM call ~3s
  model: myProvider.languageModel('gemini-2.0-flash-lite'),
  prompt: `Extract semantic relationships...`,
  temperature: 0.3,
});

// Parse JSON response
const triplets = JSON.parse(jsonStr);

// Validate & filter
return triplets.filter(...).map(...);
```

**Bottleneck**: Gemini API call ~3s

---

### **C. storeGraphEntitiesAndRelations** (lib/rag/db.ts line 283-585)

```typescript
// Step 1: Deduplicate entities
const dedupedEntities = Array.from(new Map(...));

// Step 2: Insert entities
await db.insert(graphEntity).values(entityRows).onConflictDoNothing();  // ~100ms

// Step 3: Fetch lại entities để lấy ID
const entitiesInDb = await db.select().from(graphEntity)...;  // ~50ms

// Step 4: Build entity map
const entityMap = new Map(...);

// Step 5: Process triplets + create co-occurrence relations
for (const triplet of triplets) {
  // Build relation rows
}

// Step 6: Batch insert relations
for (let i = 0; i < relationRows.length; i += BATCH_SIZE) {
  const batch = relationRows.slice(i, i + BATCH_SIZE);
  await db.insert(graphRelation).values(batch)...;  // ~50ms per batch
}
```

**Tuần tự**: Mỗi bước phải chờ bước trước

---

## Metrics hiện tại

| Metric | Giá trị |
|--------|--------|
| **Embedding/chunk** | ~100-200ms (10-30 song song) |
| **Entity extraction/chunk** | ~2s (NER API) |
| **Triplet extraction/chunk** | ~3s (LLM API) |
| **Graph storage/chunk** | ~1s (DB) |
| **Tổng/chunk** | ~6s |
| **Với 10 chunks** | ~60s (tuần tự) |
| **Với 10 chunks, 4 workers parallel** | ~15s (nếu có queue) |
| **API response time** | ~60s (người dùng chờ) |

---

## Các tối ưu có thể làm

### **Ngay lập tức (Quick Wins)**

**1. Song parallel extractEntities + extractTriplets**
```typescript
const [{ entities }, triplets] = await Promise.all([
  extractEntities(text),
  extractTriplets(text),
]);
// Tiết kiệm: 3s → (max 2s, 3s) = 3s (chỉ tiết kiệm max 2s)
```

**2. Batch graph processing per source (sau khi embed xong)**
```typescript
const chunksToProcess = await getSourceChunks(sourceId);

// Parallel process (4-8 workers)
const WORKER_COUNT = 4;
const jobs = chunksToProcess.map(chunk => 
  extractAndStoreGraphData({ sourceId, chunkId: chunk.id, ... })
);

// Process in groups
for (let i = 0; i < jobs.length; i += WORKER_COUNT) {
  await Promise.all(jobs.slice(i, i + WORKER_COUNT));
}
// Tiết kiệm: 60s → 15s (4x nhanh)
```

### **Trung hạn (Medium)**

**3. Thêm Queue (Bull + Redis)**
- API response ngay → không block
- Graph xử lý background
- Scalable (nhiều worker)

**4. Cache entity/triplet extraction**
```typescript
// Nếu chunk text giống nhau, dùng result từ cache
const cacheKey = hashText(chunkText);
if (cache.has(cacheKey)) {
  return cache.get(cacheKey);
}
```

### **Dài hạn (Advanced)**

**5. Batch embedding + NER + LLM calls**
- Gửi 10 chunks cùng lúc tới NER
- Gửi 10 texts cùng lúc tới LLM (batch)

**6. Redesign storeGraphEntitiesAndRelations**
- Giảm số lần query DB
- Dùng transaction thay vì sequential insert

---

## Timeline breakdown (10 chunks, hiện tại)

```
0s:    Receive upload
↓
2s:    Chunk text + sanitize
↓
5s:    Generate 10 embeddings (batch song parallel)
↓
7s:    Store chunks to DB
↓
9s:    Start Graph RAG loop
    Chunk 1: extract entities (2s) + triplets (3s) + store (1s) = 6s
    Chunk 2: 6s
    ...
    Chunk 10: 6s
↓
69s:   Complete (60s graph + 9s trước đó)
↓
69s:   Return response to user ← USER WAITS 69s
```

**Nếu parallel 4 workers cho graph**:
```
0-7s:   Chunking + embedding (same as above)
7-22s:  Graph RAG (10 chunks / 4 workers = 2.5 rounds × 6s ≈ 15s)
22s:    Return response ← USER WAITS 22s (3x nhanh)
```

**Nếu thêm queue**:
```
0s:    Receive upload
↓
5-7s:  Chunking + embedding
↓
7s:    Enqueue graph jobs → Return jobId immediately
↓
7s:    Response to user ← USER INSTANT (~100ms)
       "Your document is being processed..."
↓
7-70s: Background worker xử lý graph (không block API)
```

---

## Kết luận

**Tình trạng hiện tại:**
- ✅ Embedding: Song parallel per batch (tốt)
- 🔴 Graph RAG: Tuần tự per chunk (bottleneck)
- 🔴 API response: Chặn tới hết graph xong

**Cấu trúc khuyến nghị:**
1. Giữ nguyên chunking + embedding
2. Thêm `Promise.all` cho entity + triplet extraction
3. Song parallel graph processing (4-8 workers)
4. **Hoặc** thêm queue để không block API response

**Độ ưu tiên tối ưu:**
1. Queue (impact lớn nhất, UX tốt)
2. Parallel graph processing (tiết kiệm 4x time)
3. Entity + triplet parallel (tiết kiệm 2s)
