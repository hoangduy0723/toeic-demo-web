# Roadmap 6 tuần — Website luyện thi TOEIC

Stack: Next.js (App Router) + TypeScript + Tailwind · Express + TypeScript (REST, JWT) · PostgreSQL + Prisma · S3 (hoặc Cloudinary).

---

## 0. Quyết định công nghệ

| Lựa chọn | Quyết định | Lý do |
|---|---|---|
| Express hay NestJS | **Express + TypeScript**, tự chia lớp `route → controller → service → repository` | Mục tiêu là hiểu sâu Node.js. NestJS làm sẵn DI, guard, pipe nên không thấy chúng hoạt động thế nào. Tự viết Express một lần thì sau này học NestJS rất nhanh. |
| Cloudinary hay S3 | **S3** (hoặc Cloudinary nếu muốn nhanh) | S3 dạy **presigned URL** cho cả upload lẫn phát audio có thời hạn — dùng luôn cho phần chống gian lận. Kiểm tra lại điều kiện free tier hiện tại của AWS trước khi đăng ký. |
| Cấu trúc repo | Monorepo `pnpm workspaces`: `apps/web`, `apps/api`, `packages/shared` | `shared` chứa zod schema và type dùng chung cho FE và BE. |

⚠️ **Bản quyền:** đề TOEIC thật của ETS có bản quyền. Repo public hoặc deploy thì tự soạn đề mẫu hoặc dùng nội dung được phép dùng, không crawl đề thật.

---

## 1. Database Schema

### Cấu trúc một đề TOEIC

- **Listening** (45 phút, 100 câu): Part 1 (6), Part 2 (25), Part 3 (39 = 13 nhóm × 3), Part 4 (30 = 10 nhóm × 3)
- **Reading** (75 phút, 100 câu): Part 5 (30), Part 6 (16 = 4 đoạn × 4), Part 7 (54, bài đọc đơn và nhiều bài đọc)

### Quan hệ 1-N

```
User ──1:N──> UserAttempt <──N:1── Exam
                  │                  │
                 1:N                1:N
                  ▼                  ▼
             UserAnswer            Part
                  │                  │ 1:N
                 N:1                 ▼
                  └──────────> QuestionGroup ──1:N──> Question
                     (UserAnswer.questionId)
```

| Quan hệ | Ý nghĩa |
|---|---|
| **User 1-N UserAttempt** | Một người dùng làm một đề nhiều lần, mỗi lần là một attempt. |
| **Exam 1-N Part** | Một đề có 7 part. `@@unique([examId, partNumber])` để không có 2 Part 5 trong cùng đề. |
| **Part 1-N QuestionGroup** | Part 3, 4, 6, 7 có nhiều câu dùng chung một audio hoặc đoạn văn. |
| **QuestionGroup 1-N Question** | **Mọi câu hỏi đều thuộc một group**, kể cả Part 1, 2, 5 (mỗi group 1 câu). FE chỉ cần một cách render `group → questions[]` cho cả 7 part. |
| **Exam 1-N UserAttempt** | Một đề có nhiều lượt làm. |
| **UserAttempt 1-N UserAnswer** | Một lượt làm có tối đa 200 câu trả lời. |
| **Question 1-N UserAnswer** | `UserAnswer` là **bảng trung gian của quan hệ N-N** giữa Attempt và Question, có thêm dữ liệu riêng (`selectedOption`, `isCorrect`). |

### Prisma schema

```prisma
enum Role          { USER ADMIN }
enum Skill         { LISTENING READING }
enum AttemptStatus { IN_PROGRESS SUBMITTED EXPIRED }
enum AttemptMode   { FULL_TEST PRACTICE }

model User {
  id            String         @id @default(cuid())
  email         String         @unique
  passwordHash  String
  name          String
  role          Role           @default(USER)
  createdAt     DateTime       @default(now())
  attempts      UserAttempt[]
  refreshTokens RefreshToken[]
}

model Exam {
  id              String        @id @default(cuid())
  title           String
  slug            String        @unique
  durationSeconds Int           @default(7200)
  isPublished     Boolean       @default(false)
  createdAt       DateTime      @default(now())
  parts           Part[]
  attempts        UserAttempt[]
}

model Part {
  id           String          @id @default(cuid())
  examId       String
  partNumber   Int             // 1..7
  skill        Skill
  instructions String?
  exam         Exam            @relation(fields: [examId], references: [id], onDelete: Cascade)
  groups       QuestionGroup[]
  @@unique([examId, partNumber])
}

model QuestionGroup {
  id         String     @id @default(cuid())
  partId     String
  orderIndex Int
  audioKey   String?    // lưu KEY của S3, không lưu URL public
  imageKey   String?
  passage    String?    // Part 6, 7
  transcript String?    // chỉ trả về SAU KHI nộp bài
  part       Part       @relation(fields: [partId], references: [id], onDelete: Cascade)
  questions  Question[]
  @@unique([partId, orderIndex])
}

model Question {
  id            String        @id @default(cuid())
  groupId       String
  number        Int           // 1..200
  content       String?       // Part 1, 2 không có text
  options       Json          // [{ "key": "A", "text": "..." }], Part 2 chỉ có A-C
  correctOption String        // KHÔNG BAO GIỜ gửi xuống client khi đang thi
  explanation   String?
  group         QuestionGroup @relation(fields: [groupId], references: [id], onDelete: Cascade)
  answers       UserAnswer[]
  @@index([groupId])
}

model UserAttempt {
  id             String        @id @default(cuid())
  userId         String
  examId         String
  mode           AttemptMode   @default(FULL_TEST)
  partNumbers    Int[]         // mode PRACTICE: ví dụ [5, 6]
  status         AttemptStatus @default(IN_PROGRESS)
  startedAt      DateTime      @default(now())
  expiresAt      DateTime      // server giữ thời gian chuẩn, không tin client
  submittedAt    DateTime?
  listeningRaw   Int?
  readingRaw     Int?
  listeningScore Int?
  readingScore   Int?
  totalScore     Int?
  user           User          @relation(fields: [userId], references: [id], onDelete: Cascade)
  exam           Exam          @relation(fields: [examId], references: [id], onDelete: Restrict)
  answers        UserAnswer[]
  @@index([userId, startedAt(sort: Desc)])  // trang lịch sử
  @@index([status, expiresAt])              // job dọn các attempt hết giờ
}

model UserAnswer {
  id             String      @id @default(cuid())
  attemptId      String
  questionId     String
  selectedOption String?     // null = bỏ trống
  isCorrect      Boolean?    // null cho tới khi chấm
  updatedAt      DateTime    @updatedAt
  attempt        UserAttempt @relation(fields: [attemptId], references: [id], onDelete: Cascade)
  question       Question    @relation(fields: [questionId], references: [id], onDelete: Restrict)
  @@unique([attemptId, questionId])  // điều kiện để UPSERT khi autosave
  @@index([questionId])
}

// Bảng bổ trợ
model ScoreConversion {           // TOEIC KHÔNG quy đổi tuyến tính: raw 0-100 → 5-495
  skill    Skill
  rawScore Int
  scaled   Int
  @@id([skill, rawScore])
}

model RefreshToken {
  id        String    @id @default(cuid())
  userId    String
  tokenHash String    @unique   // chỉ lưu hash, không lưu token gốc
  expiresAt DateTime
  revokedAt DateTime?
  user      User      @relation(fields: [userId], references: [id], onDelete: Cascade)
}
```

### Điểm thiết kế cần giải thích được

- **`onDelete: Restrict` ở `Question → UserAnswer`**: xóa hoặc sửa câu hỏi đã có người làm sẽ làm sai lịch sử. Đề đã publish thì chỉ archive, không xóa (nâng cao: versioning cho đề).
- **Chỉ lưu `audioKey`, không lưu URL**: URL được tạo lúc cần (presigned, có hạn dùng), đổi bucket hay CDN không phải migrate dữ liệu.
- **Có nên denormalize?** Chấm bài cần join `Question → Group → Part` để biết Listening hay Reading. Có thể thêm `examId`, `partNumber` vào `Question` để query nhanh hơn và có ràng buộc `@@unique([examId, number])`, đổi lại dữ liệu bị lặp. Thử cả hai và đo bằng `EXPLAIN ANALYZE`.

---

## 2. API Endpoints

### Auth

| Method | Endpoint | Ghi chú |
|---|---|---|
| POST | `/api/auth/register` | Validate bằng zod, hash bằng argon2/bcrypt |
| POST | `/api/auth/login` | Access token (15 phút) trong body, refresh token (7 ngày) trong cookie `httpOnly` |
| POST | `/api/auth/refresh` | **Rotation**: mỗi lần refresh thu hồi token cũ. Token cũ bị dùng lại → thu hồi toàn bộ token của user. |
| POST | `/api/auth/logout` | Revoke refresh token |
| GET | `/api/me` | Thông tin user hiện tại |

### Đề thi và làm bài

| Method | Endpoint | Ghi chú |
|---|---|---|
| GET | `/api/exams?page=&limit=` | Danh sách đề đã publish |
| GET | `/api/exams/:id` | Metadata và số câu mỗi part, **không** kèm câu hỏi |
| POST | `/api/exams/:id/attempts` | Bắt đầu làm bài, `expiresAt = now + duration`. Đã có attempt `IN_PROGRESS` thì trả lại để resume. |
| GET | `/api/attempts/:id` | Nội dung đề (**loại bỏ `correctOption`, `transcript`, `explanation`**), đáp án đã lưu, `serverNow`, `expiresAt` |
| PUT | `/api/attempts/:id/answers` | Autosave theo lô `[{questionId, selectedOption}]` → upsert. 409 nếu đã hết giờ quá thời gian ân hạn. |
| GET | `/api/attempts/:id/media/:groupId` | Presigned URL audio/ảnh, hạn ~5 phút, chỉ cho chủ attempt khi `IN_PROGRESS` |
| POST | `/api/attempts/:id/submit` | Nộp bài và chấm. **Idempotent**. |
| GET | `/api/attempts/:id/result` | Điểm, đúng/sai theo part, đáp án, giải thích, transcript (chỉ khi `SUBMITTED`) |

### Thống kê

| Method | Endpoint | Ghi chú |
|---|---|---|
| GET | `/api/me/attempts?cursor=&examId=` | Lịch sử làm bài, phân trang bằng cursor |
| GET | `/api/me/stats/overview` | Điểm trung bình, cao nhất, xu hướng N lần gần nhất |
| GET | `/api/me/stats/parts` | Tỉ lệ đúng theo từng Part |

### Admin

- `POST /api/admin/exams/import` — nhập cả đề từ JSON trong một transaction
- `POST /api/admin/uploads/presign` — upload thẳng lên S3
- `PATCH /api/admin/exams/:id/publish`

### Chấm điểm ở Backend

```ts
export async function submitAttempt(attemptId: string, userId: string) {
  return prisma.$transaction(async (tx) => {
    // 1. Đổi trạng thái có điều kiện: chỉ 1 request thắng → không chấm 2 lần
    const { count } = await tx.userAttempt.updateMany({
      where: { id: attemptId, userId, status: 'IN_PROGRESS' },
      data:  { status: 'SUBMITTED', submittedAt: new Date() },
    });
    if (count === 0) return getResult(tx, attemptId); // đã nộp → trả kết quả cũ

    // 2. Chấm cả bài bằng 1 câu SQL
    await tx.$executeRaw`
      UPDATE "UserAnswer" ua
      SET "isCorrect" = (ua."selectedOption" = q."correctOption")
      FROM "Question" q
      WHERE ua."questionId" = q.id AND ua."attemptId" = ${attemptId}`;

    // 3. Đếm số câu đúng theo kỹ năng
    const rows = await tx.$queryRaw<{ skill: string; correct: bigint }[]>`
      SELECT p.skill, COUNT(*) FILTER (WHERE ua."isCorrect") AS correct
      FROM "UserAnswer" ua
      JOIN "Question" q      ON q.id = ua."questionId"
      JOIN "QuestionGroup" g ON g.id = q."groupId"
      JOIN "Part" p          ON p.id = g."partId"
      WHERE ua."attemptId" = ${attemptId}
      GROUP BY p.skill`;

    // 4. Quy đổi raw → scaled bằng ScoreConversion rồi lưu vào attempt
    // ...
  });
}
```

---

## 3. Lộ trình 6 tuần

### Tuần 1 — Nền móng và thiết kế database

**Làm**
- Monorepo, ESLint/Prettier, `docker-compose.yml` chạy PostgreSQL
- Prisma schema, migration đầu tiên, seed **1 đề mini** (~20 câu, đủ 7 part)
- Khung Express: env validate bằng zod, middleware lỗi tập trung, logger `pino`, `GET /health`
- Khởi tạo Next.js App Router + Tailwind

**Học**
- Node: event loop, ESM vs CommonJS, cấu trúc theo lớp, vì sao lỗi async trong Express 4 không tự vào error middleware
- PostgreSQL: kiểu dữ liệu, PK/FK, `UNIQUE`/`CHECK`, chuẩn hóa 1NF–3NF, migration

**Xong khi:** `prisma studio` hiển thị đề đã seed, `/health` trả 200.

### Tuần 2 — Auth và API đọc đề

**Làm**
- Register, login, refresh có rotation, logout
- Middleware `requireAuth`, `requireRole('ADMIN')`, validate request bằng zod
- `GET /exams`, `GET /exams/:id`
- FE: login/register, tự refresh token khi 401
- Test: Vitest + Supertest trên database test riêng

**Học**
- Node: chuỗi middleware, `crypto`, cookie (`httpOnly`, `SameSite`, `Secure`), CORS kèm credentials
- PostgreSQL: transaction (rotation token phải nguyên tử), `select` trong Prisma để làm DTO
- Tự trả lời: "Lưu access token ở đâu, memory hay localStorage? Vì sao?"

### Tuần 3 — Luồng làm bài (lõi)

**Làm**
- Bắt đầu, resume attempt, autosave theo lô
- FE màn hình thi: render group/câu hỏi, bảng số câu (đã làm, chưa làm, đánh dấu), đồng hồ, lưu nháp LocalStorage

**Học**
- PostgreSQL: `upsert` dựa trên `@@unique`, N+1 với `include` lồng nhau, `log: ['query']`, `EXPLAIN ANALYZE`
- Next.js: Server vs Client Component, state bài thi với `useReducer` hoặc Zustand

**Xong khi:** đang làm bài, F5 hoặc tắt tab rồi mở lại vẫn còn đáp án và đồng hồ chạy đúng.

### Tuần 4 — Nộp bài, chấm điểm và media

**Làm**
- Service chấm điểm, bảng quy đổi điểm, trang kết quả kèm xem lại đáp án/giải thích/transcript
- S3: presigned URL để upload (admin) và phát audio
- API import đề từ JSON

**Học**
- Node: race condition, idempotency, upload qua server (multer) vs presigned URL
- PostgreSQL: `UPDATE ... FROM`, `GROUP BY`, `COUNT(*) FILTER`, isolation level, `SELECT ... FOR UPDATE` vs conditional update
- Unit test chấm điểm: bỏ trống, nộp 2 lần, nộp sau khi hết giờ

### Tuần 5 — Thống kê, hiệu năng và bảo mật

**Làm**
- Trang lịch sử (cursor pagination), dashboard: điểm theo thời gian, độ chính xác theo part (Recharts)
- Rate limit cho login, `helmet`, giới hạn kích thước body
- Cache nội dung đề: LRU trong bộ nhớ hoặc Redis

**Học**
- PostgreSQL: CTE, window function (`AVG() OVER (ORDER BY ...)`), composite index, offset vs cursor, `$queryRaw` tagged template (vì sao không bị SQL injection)
- Tính thống kê mỗi lần gọi vs lưu sẵn vào cột khi nộp bài

### Tuần 6 — Deploy và hoàn thiện

**Làm**
- Dockerfile multi-stage cho API. FE lên **Vercel**, BE lên **Render / Railway / Fly.io**, DB lên **Neon / Supabase**
- GitHub Actions: lint, typecheck, test, build; `prisma migrate deploy` khi deploy
- Sentry, graceful shutdown, README kèm sơ đồ kiến trúc

**Học**
- Node: `SIGTERM` và graceful shutdown, biến môi trường và secret
- PostgreSQL: connection pooling (pooled URL hoặc PgBouncer), backup
- **Lỗi hay gặp:** FE ở `vercel.app`, BE ở `onrender.com` là khác site → cookie refresh token bị chặn. Sửa bằng `rewrites` của Next.js để proxy `/api/*`.

> **Nếu chậm tiến độ:** bỏ giao diện admin (dùng JSON + seed) và bỏ Redis. **Không bỏ** test chấm điểm và phần deploy.

---

## 4. Bài toán kỹ thuật nên luyện

### 1. Đồng hồ đếm ngược
- Không dùng `setInterval` trừ dần mỗi giây — bị lệch, và trình duyệt làm chậm timer khi tab chạy nền.
- Mỗi tick tính lại `remaining = expiresAt - (Date.now() + clockOffset)`, với `clockOffset = serverNow - Date.now()` lấy lúc tải bài.
- Về 0 thì tự nộp. Server cho ~30 giây ân hạn; quá mức thì từ chối đáp án mới.
- Attempt bỏ dở: lazy expire khi đọc, hoặc cron job quét theo index `(status, expiresAt)`. Thử cả hai.

### 2. Lưu nháp LocalStorage để F5 không mất bài
- Key có version `toeic:attempt:{id}:v1` chứa `{ answers, flagged, currentIndex, updatedAt }`, ghi có debounce ~300 ms.
- Chỉ đọc trong `useEffect` hoặc `useSyncExternalStore` (tránh hydration mismatch).
- Resume: gộp đáp án local và server theo `updatedAt` từng câu.
- Đồng bộ lên server theo lô mỗi 10 giây, thêm một lần khi `visibilitychange`/`pagehide` bằng `navigator.sendBeacon` (không gắn được header `Authorization`).
- Mở 2 tab cùng bài: phát hiện bằng `BroadcastChannel` hoặc sự kiện `storage`.
- Xóa nháp sau khi nộp.

### 3. Chống gian lận cơ bản khi phát audio
- Bảo mật thật nằm ở server: không bao giờ gửi `correctOption` xuống client. Viết test khẳng định response JSON không có key này.
- Presigned URL hạn ngắn, chỉ cấp cho chủ attempt khi đang làm bài.
- Player tự viết, không `controls`; lưu `maxPlayedTime`, tua tới thì đưa `currentTime` về lại; chỉ nghe một lần, có thể ghi số lần phát lên server.
- Ghi số lần chuyển tab (`visibilitychange`) vào attempt như tín hiệu nghi vấn.
- README nói rõ: biện pháp client đều vượt qua được bằng DevTools, chỉ là cản trở.

### 4. Nộp bài 2 lần (race condition)
- Bấm nộp liên tục, hoặc tự nộp trùng lúc bấm tay.
- Giải bằng conditional update; test bắn 2 request song song bằng `Promise.all`.

### 5. Payload đề thi lớn
- Kiểm tra số query (tránh N+1), gzip, ETag hoặc cache.
- Media tải riêng, preload audio của group kế tiếp.

### 6. Import đề có validate
- Validate bằng zod (đủ 7 part, đáp án nằm trong options, số câu liên tục), ghi trong **một transaction**.

### 7. Luyện tập thông minh (nâng cao)
- "30 câu Part 5 tôi hay sai nhất": tổng hợp `UserAnswer` theo `questionId`, sắp theo tỉ lệ sai → mở rộng sang spaced repetition.

### 8. Phát hiện refresh token bị dùng lại
- Token đã rotate mà vẫn được gửi lên → gần như chắc chắn bị đánh cắp → thu hồi toàn bộ token của user.
