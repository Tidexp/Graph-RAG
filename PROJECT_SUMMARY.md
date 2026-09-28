# Graph-RAG — Tổng quan dự án

## 1. Tóm tắt

**Graph-RAG** là một nền tảng học lập trình kết hợp chatbot AI, nội dung bài học Markdown và cơ sở tri thức dạng đồ thị. Mục tiêu của dự án là giúp người học hỏi đáp theo ngữ cảnh bài học, liên kết các khái niệm kỹ thuật với nhau, hỗ trợ thực hành code và cung cấp các tính năng bổ trợ như playground, flashcards và analytics.

Ứng dụng được triển khai dưới dạng web app Next.js. Người dùng có thể đăng nhập bằng Google, email/password hoặc tài khoản guest; nội dung bài học được nạp từ Markdown; hệ thống RAG trích xuất entity và quan hệ từ văn bản, lưu chúng vào PostgreSQL/pgvector và dùng dữ liệu đó trong quá trình truy hồi thông tin cho AI.

## 2. Kiến trúc tổng thể

```text
Người dùng
   |
   v
Next.js App Router
   |
   +--> Authentication (Google / Credentials / Guest)
   |
   +--> Chat UI và API routes
   |       |
   |       +--> AI SDK / Gemini provider
   |       +--> RAG retrieval
   |       +--> Streaming response
   |
   +--> Lesson / Playground / Flashcards / Analytics
   |
   v
Application services
   |
   +--> Markdown content loader
   +--> Entity & relation extraction
   +--> Embedding generation
   +--> Graph scoring / source reliability / topic similarity
   |
   v
PostgreSQL + pgvector
   |
   +--> Users, chats, messages
   +--> Lessons và lesson content
   +--> Embeddings
   +--> Graph entities và relations
```

Luồng chính bắt đầu tại `app/(chat)/page.tsx`. Route này kiểm tra session, tạo chat mới và khởi tạo component `Chat`. Khi có câu hỏi, ứng dụng xử lý yêu cầu qua lớp chat/AI, thực hiện retrieval nếu cần, rồi gửi phản hồi dạng streaming về giao diện.

## 3. Cấu trúc thư mục

```text
app/
  (auth)/                 Auth pages, auth config và NextAuth callbacks
  (chat)/                 Khu vực chat chính, playground, topics, analytics
    api/                   API routes liên quan đến chat
    chat/                  Trang và component chat
    playground/            Khu vực chạy/thử code
    topics/                Giao diện chủ đề/bài học
    analytics/             Thống kê và phân tích
  api/                    Các API route cấp ứng dụng
  flashcards/             Tính năng flashcards
  tests/                  Các route/trang phục vụ kiểm thử
  layout.tsx              Root layout và metadata
  globals.css             Global styles

components/                React UI components dùng chung
content/                   Nội dung bài học Markdown
lib/
  ai/                      AI providers, model configuration và tools
  artifacts/               Artifact/code output handling
  chat/                    Logic dữ liệu và thao tác chat
  content/                 Đọc, parse và tìm kiếm lesson Markdown
  db/                      Drizzle schema, query và migration helpers
  editor/                  Editor/prosemirror utilities
  rag/                     Graph-RAG core
    db.ts                  Lưu entity, relation và truy vấn graph
    embeddings.ts          Sinh và xử lý embeddings
    graph.ts               Entity/relation extraction và graph ingestion
    source-reliability-auto.ts
    source-topic-similarity.ts
  constants.ts             Hằng số ứng dụng
  errors.ts                Error types/handling
  types.ts                 Shared TypeScript types
  utils.ts                 Utility functions

migrations/                Database migrations
scripts/                   Script migrate, inspect, debug và test RAG/database
public/                    Static assets
tests/                     Playwright tests, fixtures và helpers
```

## 4. Công nghệ sử dụng

### Frontend và runtime

- **Next.js 15 canary** với App Router và Server Components.
- **React 19 RC** cho giao diện tương tác.
- **TypeScript** là ngôn ngữ chính.
- **Tailwind CSS** và Radix UI cho styling và primitive components.
- **Framer Motion** cho animation.
- **CodeMirror/Monaco** cho code editor và playground.
- **React Data Grid**, ProseMirror và syntax highlighting cho trải nghiệm học code.

### AI và RAG

- **Vercel AI SDK (`ai`)** để gọi model, tạo text và stream response.
- **Google Gemini** được dùng qua provider nội bộ; `lib/rag/graph.ts` gọi model `gemini-2.0-flash-lite` để trích xuất quan hệ.
- **Hugging Face Inference** với model `dslim/bert-base-NER` để nhận diện entity.
- **pgvector** để lưu và tìm kiếm vector embedding.
- Các module RAG riêng cho graph scoring, source reliability và topic similarity.

### Backend và dữ liệu

- **PostgreSQL** thông qua `postgres`, `@vercel/postgres` và Drizzle ORM.
- **Drizzle Kit** cho generate, migrate, push và inspect database schema.
- **Redis** có trong dependencies để hỗ trợ các nhu cầu caching/streaming tùy luồng triển khai.
- **Vercel Blob** cho lưu trữ file/artifact.
- **NextAuth v5 beta** cho authentication.
- **bcrypt-ts** cho kiểm tra mật khẩu.

### Kiểm thử và chất lượng mã

- **Playwright** cho end-to-end tests.
- **ESLint**, `eslint-config-next` và **Biome** cho lint/format.
- **pnpm 9.12.3** là package manager được khai báo trong `package.json`.

## 5. Thuật toán Graph-RAG

### 5.1. Trích xuất entity

Module chính: `lib/rag/graph.ts`, hàm `extractEntities`.

Quy trình:

1. Chuẩn hóa văn bản bằng cách gom whitespace và loại bỏ nội dung rỗng.
2. Trích xuất trước các technical terms bằng regex, gồm:
   - Ngôn ngữ: Python, JavaScript, TypeScript, Java, Rust...
   - Framework: React, Next.js, Django, FastAPI...
   - Library: pandas, NumPy, TensorFlow...
   - Tool: npm, pnpm, Git, Docker...
   - Database: PostgreSQL, MongoDB, Redis, Neo4j...
3. Gọi Hugging Face NER model `dslim/bert-base-NER`.
4. Gộp các token NER liên tiếp thành entity hoàn chỉnh.
5. Chuẩn hóa loại entity về `person`, `organization`, `location`, `misc` hoặc `entity`.
6. Lọc entity nhiễu bằng `isValidEntity`, gồm stopword, chuỗi quá dài, ký tự lặp, fragment HTML/CSS, entity quá chung và mẫu văn bản bị lỗi.
7. Bổ sung heuristic cho tên tiếng Việt dạng nhiều từ viết hoa.
8. Nếu NER lỗi hoặc trả về rỗng, hệ thống fallback về technical-term extraction và capitalized-word heuristic.
9. Khử trùng lặp dựa trên `canonicalLabel`.

Kết quả là danh sách entity có dạng khái quát:

```text
{
  label: "Next.js",
  type: "entity",
  canonicalLabel: "next.js"
}
```

### 5.2. Trích xuất quan hệ

Hàm `extractTriplets` dùng LLM để chuyển văn bản thành directed triplets:

```text
{
  subject: "Next.js",
  predicate: "built_on",
  object: "React"
}
```

Các predicate chính được prompt quy định gồm:

- Programming: `built_on`, `created_by`, `defines`, `implements`, `extends`, `imports`, `uses`, `contains`, `references`.
- Educational: `prerequisite_of`, `explains`, `follows`.
- General: `relates_to`, `co_occurs`.

LLM được yêu cầu trả về JSON array. Sau đó code:

1. Tách JSON khỏi markdown code fence nếu cần.
2. Parse JSON.
3. Chỉ giữ triplet có đủ subject, predicate và object dạng string.
4. Chuẩn hóa predicate về lowercase và thay whitespace bằng underscore.

### 5.3. Đưa dữ liệu vào knowledge graph

Hàm `extractAndStoreGraphData` kết hợp entity từ NER/heuristic với entity xuất hiện trong triplets. Việc bổ sung entity từ triplet giúp tránh mất các khái niệm mà NER không nhận diện được, đặc biệt với nội dung không phải tiếng Anh.

Sau đó dữ liệu được chuyển đến `storeGraphEntitiesAndRelations` trong `lib/rag/db.ts`, cùng với:

- `sourceId`
- `chunkId`
- metadata của nguồn
- version
- trạng thái latest version

Graph được xây dựng từ các node entity và các cạnh có hướng relation. Thiết kế này cho phép biểu diễn các quan hệ giáo dục như “lesson A là prerequisite của lesson B” và quan hệ kỹ thuật như “Next.js built_on React”.

### 5.4. Embedding và retrieval

`lib/rag/embeddings.ts` phụ trách embedding/vector representation. PostgreSQL kết hợp pgvector được dùng để lưu và truy vấn embedding. Graph retrieval có thể kết hợp:

- Semantic similarity từ vector embedding.
- Quan hệ giữa entity trong graph.
- Topic similarity.
- Độ tin cậy của source.
- Các yếu tố scoring khác như temporal decay và density normalization, thể hiện qua các script kiểm thử trong `scripts/`.

Cách tiếp cận này nhằm cải thiện RAG thuần vector: kết quả không chỉ dựa trên độ gần của câu chữ mà còn dựa trên mối quan hệ và cấu trúc tri thức.

## 6. Quản lý nội dung bài học

Nội dung được lưu dưới dạng Markdown trong `content/`. Mỗi lesson có YAML frontmatter, ví dụ:

```yaml
---
id: les_html_01
title: HTML Introduction
type: theory
estimatedMinutes: 45
order: 1
language: html
---
```

`lib/content/loader.ts` thực hiện:

1. Tìm file Markdown trong cả cấu trúc nested topics và cấu trúc legacy `content/lessons`.
2. Parse frontmatter bằng `gray-matter`.
3. Chuyển Markdown thành HTML bằng `marked`.
4. Hỗ trợ tìm lesson theo slug, ID hoặc title.
5. Chuẩn hóa title để so sánh không phụ thuộc vào dấu câu, chữ hoa/thường và ký hiệu `&`.
6. Trả về metadata, HTML content và raw Markdown.

Script `scripts/sync-lessons-from-markdown.ts` dùng để đồng bộ lesson Markdown với dữ liệu trong database.

## 7. Authentication và quyền truy cập

Authentication được cấu hình trong `app/(auth)/auth.ts` bằng NextAuth:

- Google OAuth với quyền Google Drive file.
- Credentials login bằng email/password.
- Guest login tự động tạo guest user.
- Mật khẩu được kiểm tra bằng `bcrypt-ts`.
- Google access token có cơ chế refresh.
- Session mang theo user ID, user type (`guest` hoặc `regular`) và access token nếu có.

Trang chat kiểm tra session trước khi khởi tạo giao diện. Nếu chưa đăng nhập, người dùng được chuyển tới guest authentication flow.

## 8. Database và migration

Database được cấu hình bằng `drizzle.config.ts`. Các script chính:

```bash
pnpm db:generate
pnpm db:migrate
pnpm db:push
pnpm db:pull
pnpm db:check
pnpm db:studio
pnpm db:test
```

`pnpm build` cũng chạy migration trước khi thực hiện `next build`:

```bash
tsx lib/db/migrate && next build
```

Các nhóm dữ liệu chính gồm user, chat/message, lesson, source/chunk, embedding, graph entity và graph relation.

## 9. Chạy dự án

Yêu cầu cơ bản:

- Node.js tương thích với Next.js/TypeScript trong repo.
- pnpm 9.12.3.
- PostgreSQL có pgvector hoặc dịch vụ tương thích.
- API credentials cho auth và AI/RAG tùy tính năng sử dụng.

Thiết lập:

```bash
cp .env.example .env
pnpm install
pnpm db:migrate
pnpm dev
```

Các biến môi trường quan trọng được liệt kê trong `.env.example`:

- `AUTH_SECRET`
- `POSTGRES_URL`
- `GEMINI_API_KEY`
- `HUGGINGFACE_API_KEY`
- `NEXT_PUBLIC_GOOGLE_CLIENT_ID`
- `GOOGLE_CLIENT_SECRET`
- `NEXT_PUBLIC_GOOGLE_API_KEY`
- `NEXT_PUBLIC_GOOGLE_APP_ID`
- `BLOB_READ_WRITE_TOKEN`
- `GOOGLE_CLOUD_VISION_CREDENTIALS`

Build production:

```bash
pnpm build
pnpm start
```

Kiểm thử:

```bash
pnpm test
pnpm graph:inspect
pnpm test:semantic-weights
pnpm db:test-chat
```

## 10. Điểm mạnh và giới hạn kỹ thuật

### Điểm mạnh

- Kết hợp vector retrieval với quan hệ có hướng trong knowledge graph.
- Có fallback nhiều tầng khi NER không hoạt động.
- Hỗ trợ cả domain lập trình và domain giáo dục.
- Nội dung bài học dễ mở rộng nhờ Markdown + frontmatter.
- Có version/source metadata để phục vụ quản lý nguồn và cập nhật dữ liệu.
- Có authentication, guest mode, playground và test/diagnostic scripts tương đối đầy đủ.

### Giới hạn/rủi ro cần lưu ý

- Entity extraction đang phụ thuộc vào regex, heuristic và model NER tổng quát; có thể tạo false positive hoặc bỏ sót thuật ngữ.
- Triplet extraction phụ thuộc vào output JSON của LLM, nên cần tiếp tục validation và monitoring chất lượng.
- `next`, React và một số package đang dùng bản canary/RC/beta, có thể làm tăng rủi ro tương thích khi deploy.
- `.env.example` chứa nhiều tích hợp ngoài; việc chạy toàn bộ tính năng cần cấu hình nhiều dịch vụ.
- `package.json` có cả `package-lock.json` và `pnpm-lock.yaml`; nên thống nhất một package manager trong quy trình phát triển.
- Cần kiểm tra kỹ migration/build flow vì build tự động chạy database migration.

## 11. Kết luận

Graph-RAG là một ứng dụng full-stack hướng tới học lập trình có AI, trong đó graph RAG là lớp khác biệt chính. Kiến trúc hiện tại chia tương đối rõ giữa UI/routes, AI, content, database và RAG. Thuật toán cốt lõi gồm entity extraction bằng NER + heuristic, relation extraction bằng LLM, lưu graph/embedding trong PostgreSQL và retrieval có kết hợp ngữ nghĩa với cấu trúc quan hệ.
