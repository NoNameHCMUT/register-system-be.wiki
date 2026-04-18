# Release Document Proposal
## Register System — Hệ Thống Đăng Ký Dự Án Cộng Đồng

| Trường | Giá trị |
|---|---|
| **Phiên bản tài liệu** | 1.1.0 |
| **Ngày cập nhật** | 2026-04-18 |
| **Nhóm phát triển** | Nhóm CNPMNC — Học kỳ 252, ĐH Bách Khoa TP.HCM |
| **Trạng thái** | DRAFT |

---

## Mục lục

1. [Thông tin phát hành](#1-thông-tin-phát-hành)
2. [Mục tiêu dự án](#2-mục-tiêu-dự-án)
3. [Phạm vi phát hành](#3-phạm-vi-phát-hành)
4. [Tính năng đã hoàn thành](#4-tính-năng-đã-hoàn-thành)
5. [Kiến trúc hệ thống](#5-kiến-trúc-hệ-thống)
6. [Công nghệ sử dụng](#6-công-nghệ-sử-dụng)
7. [Cơ sở dữ liệu](#7-cơ-sở-dữ-liệu)
8. [API và tích hợp](#8-api-và-tích-hợp)
9. [Luồng nghiệp vụ chính](#9-luồng-nghiệp-vụ-chính)
10. [Kiểm thử](#10-kiểm-thử)
11. [Hướng dẫn triển khai](#11-hướng-dẫn-triển-khai)
12. [Cấu hình môi trường](#12-cấu-hình-môi-trường)
13. [Rủi ro và hạn chế đã biết](#13-rủi-ro-và-hạn-chế-đã-biết)
14. [Kế hoạch phát hành tiếp theo](#14-kế-hoạch-phát-hành-tiếp-theo)
15. [Thành viên và phân công](#15-thành-viên-và-phân-công)
16. [Phê duyệt](#16-phê-duyệt)
17. [Lịch sử thay đổi](#17-lịch-sử-thay-đổi)

---

## 1. Thông tin phát hành

| Trường | Giá trị |
|---|---|
| **Tên sản phẩm** | Register System |
| **Phiên bản** | v1.0.0 (Release Candidate) |
| **Loại phát hành** | Major Release — Production Ready |
| **Ngày dự kiến** | 2026-05-01 |
| **Môi trường** | Production (Docker + PostgreSQL) |
| **Repo Backend** | `register-system-be` (Go 1.24 + Gin) |
| **Repo Frontend** | `register-system-fe` (React 18 + TypeScript + Vite) |
| **API Docs** | `http://localhost:8080/swagger/index.html` |

---

## 2. Mục tiêu dự án

Register System được xây dựng nhằm **số hóa quy trình đăng ký tham gia dự án cộng đồng** giữa 3 bên: Nhà trường, Tổ chức cộng đồng, và Sinh viên.

### Mục tiêu cụ thể

- **a)** Cung cấp nền tảng để các tổ chức cộng đồng đăng tải dự án tuyển sinh viên.
- **b)** Hỗ trợ nhà trường phê duyệt dự án và kiểm soát danh sách sinh viên tham gia.
- **c)** Cho phép sinh viên tìm kiếm và đăng ký dự án phù hợp với đơn vị của mình.
- **d)** Tự động hóa luồng phê duyệt đơn đăng ký 2 bước (School → Community).
- **e)** Quản trị viên kiểm soát toàn bộ người dùng và danh mục đơn vị liên kết.

---

## 3. Phạm vi phát hành

### Trong phạm vi (In-scope)

- [x] Hệ thống xác thực JWT (Đăng ký, Đăng nhập, Làm mới token)
- [x] Quản lý người dùng theo 4 vai trò: `admin`, `school`, `community`, `student`
- [x] CRUD Affiliation (đơn vị liên kết) bởi Admin
- [x] Tạo và quản lý dự án bởi Community
- [x] Nhà trường phê duyệt dự án
- [x] Sinh viên đăng ký dự án trong khoảng thời gian cho phép
- [x] Luồng phê duyệt đơn 2 bước: School → Community
- [x] Gửi email thông báo tự động (SMTP)
- [x] Upload ảnh đại diện và banner dự án
- [x] API documentation (Swagger)
- [x] Giao diện người dùng theo từng vai trò (React SPA)
- [x] Kiểm thử đơn vị và kiểm thử E2E
- [x] CI/CD pipeline (GitHub Actions)

### Ngoài phạm vi (Out-of-scope)

- [ ] Thanh toán / phí tham gia dự án
- [ ] Chat / nhắn tin nội bộ
- [ ] Dashboard thống kê nâng cao
- [ ] Tích hợp SSO (Single Sign-On)
- [ ] Ứng dụng di động (Mobile App)
- [ ] Đa ngôn ngữ (i18n)

---

## 4. Tính năng đã hoàn thành

### 4.1 Module Xác thực (Auth)

- Đăng ký tài khoản với đầy đủ thông tin (username, email, role, affiliation)
- Đăng nhập, trả về Access Token (15m) + Refresh Token (168h)
- Tự động làm mới Access Token qua Refresh Token (rotate)
- Xem thông tin tài khoản hiện tại (`GET /auth/me`)
- Cập nhật profile (họ tên, số điện thoại)
- Upload ảnh đại diện

### 4.2 Module Admin

- Xem danh sách tài khoản chờ kích hoạt (`is_active = false`)
- Xem danh sách tài khoản đã active
- Duyệt / từ chối tài khoản + gửi email thông báo kết quả
- Xem tất cả dự án trong hệ thống
- Xem tất cả đơn đăng ký trong hệ thống
- CRUD Affiliation (tạo mới, cập nhật, xóa)

### 4.3 Module School (Nhà trường)

- Xem danh sách dự án thuộc affiliation của mình
- Xem dự án chờ phê duyệt (chưa có `date_approved`)
- Phê duyệt dự án (ghi nhận `date_approved`)
- Xem danh sách sinh viên đăng ký từng dự án
- Duyệt / từ chối đơn đăng ký theo batch:
  - `SCHOOL_PENDING` → `COMMUNITY_PENDING` | `SCHOOL_REJECT`

### 4.4 Module Community (Tổ chức cộng đồng)

- Tạo dự án mới gắn với một affiliation cụ thể
- Cập nhật thông tin dự án
- Upload banner cho dự án
- Xem danh sách sinh viên đăng ký dự án của mình
- Duyệt / từ chối đơn đăng ký theo batch:
  - `COMMUNITY_PENDING` → `APPROVED` | `COMMUNITY_REJECT`

### 4.5 Module Student (Sinh viên)

- Xem danh sách dự án đã được nhà trường phê duyệt thuộc affiliation
- Đăng ký tham gia dự án (trong khoảng `form_start_day` ~ `form_end_day`)
- Xem lịch sử đơn đăng ký của bản thân

### 4.6 Module Affiliation

- API công khai: lấy danh sách tất cả affiliations (dùng cho dropdown đăng ký)

---

## 5. Kiến trúc hệ thống

```
┌─────────────────────┐
│  React SPA (FE)     │  Port: 5173 (dev) / 80 (prod)
│  Vite + TypeScript  │
└──────────┬──────────┘
           │ REST API / JSON
           │ Bearer JWT
           ▼
┌─────────────────────┐
│  Go + Gin (BE)      │  Port: 8080
│  Handler → Business │
│  → Repo → GORM      │
└──────────┬──────────┘
           │ SQL / GORM
           ▼
┌─────────────────────┐
│  PostgreSQL 16      │  Port: 5432 (Docker)
└─────────────────────┘
```

**Request flow:**
```
Client → Router → Middleware (CORS → JWT Auth → ActiveOnly → RequireRole)
       → Handler → Business Logic → Repository → Database
```

---

## 6. Công nghệ sử dụng

### Backend

| Thành phần | Công nghệ | Phiên bản |
|---|---|---|
| Ngôn ngữ | Go | 1.24.0 |
| Web framework | Gin | v1 |
| ORM | GORM | v2 |
| DB driver | pgx (PostgreSQL) | — |
| Authentication | golang-jwt/jwt | v5 |
| Password hash | bcrypt | — |
| Email | net/smtp (stdlib) | — |
| API docs | Swaggo / Swagger | — |
| Linter | golangci-lint | — |
| Hot reload | Air | — |
| Container | Docker + Docker Compose | — |
| CI/CD | GitHub Actions | — |

### Frontend

| Thành phần | Công nghệ | Phiên bản |
|---|---|---|
| Ngôn ngữ | TypeScript | — |
| UI framework | React | 18 |
| Build tool | Vite | — |
| Routing | React Router | v6 |
| Server state | TanStack React Query | v5 |
| UI components | shadcn/ui + Radix UI | — |
| Styling | Tailwind CSS | — |
| Toast | Sonner | — |
| Commit lint | Husky + commitlint | — |
| Package manager | npm | — |

---

## 7. Cơ sở dữ liệu

**DBMS:** PostgreSQL 16 (via Docker)

### Bảng chính

| Bảng | Mô tả |
|---|---|
| `affiliations` | Đơn vị liên kết (trường, tổ chức) |
| `users` | Người dùng (4 roles) |
| `projects` | Dự án cộng đồng |
| `student_projects` | Đơn đăng ký (bảng quan hệ N-N + trạng thái) |

### Quan hệ

| Foreign Key | Tham chiếu | Cardinality |
|---|---|---|
| `users.affiliation_id` | `affiliations.id` | N:1 |
| `projects.affiliation_id` | `affiliations.id` | N:1 |
| `projects.community_user_id` | `users.id` | N:1 |
| `student_projects.user_id` | `users.id` | N:1 |
| `student_projects.project_id` | `projects.id` | N:1 |
| UNIQUE `(user_id, project_id)` | — | 1 lần đăng ký / dự án |

> **Migration:** Tự động qua GORM `AutoMigrate` khi server khởi động.

---

## 8. API và tích hợp

| Nhóm | Base Path | Xác thực |
|---|---|---|
| Public | `/auth`, `/affiliations`, `/health` | Không cần |
| Auth | `/auth/me`, `/users/me` | JWT (bất kỳ role) |
| Admin | `/admins/**` | JWT + `role=admin` |
| School | `/schools/**` | JWT + `role=school` |
| Community | `/communities/**`, `/projects/**` | JWT + `role=community` |
| Student | `/students/**` | JWT + `role=student` |

### Tích hợp ngoài

| Tích hợp | Mục đích |
|---|---|
| SMTP Gmail | Gửi email thông báo duyệt tài khoản, duyệt đơn |
| Local filesystem | Lưu trữ ảnh upload (`uploads/`) |

---

## 9. Luồng nghiệp vụ chính

### 9.1 Luồng đăng ký và kích hoạt tài khoản

```
Người dùng → POST /auth/register
    → is_active = false (chờ admin)
Admin → POST /admins/users/{id}/accept
    → is_active = true + Email thông báo
Người dùng → POST /auth/login (đăng nhập được)
```

### 9.2 Luồng tạo và phê duyệt dự án

```
Community → POST /projects (tạo dự án)
    → date_approved = null (chờ trường)
School → POST /schools/projects/{id}/approve
    → date_approved = now() (dự án mở đơn)
```

### 9.3 Luồng đăng ký và phê duyệt đơn

```
Student → POST /students/projects/{id}/apply
    → status = SCHOOL_PENDING

School → POST /schools/applicants/action (action=approve)
    → status = COMMUNITY_PENDING
         hoặc (action=reject) → status = SCHOOL_REJECT

Community → POST /communities/applicants/action (action=approve)
    → status = APPROVED ✓
         hoặc (action=reject) → status = COMMUNITY_REJECT
```

---

## 10. Kiểm thử

### Chiến lược kiểm thử

| Loại | Mô tả | File |
|---|---|---|
| Unit Tests | Kiểm thử business logic (mock repo) | `business/*_test.go` |
| E2E Tests | Kiểm thử toàn luồng với DB thật | `tests/` |
| Linting | golangci-lint | `.golangci.yml` |

### Lệnh chạy

```bash
make test          # Toàn bộ tests
make test-unit     # Chỉ unit tests
make test-e2e      # Chỉ E2E (cần DB đang chạy)
make lint          # Chạy golangci-lint
make ci            # Full CI pipeline (build + vet + lint + test)
```

Hoặc dùng script:
```bash
./dev.sh test
./dev.sh test:unit
./dev.sh test:e2e
./dev.sh lint
./dev.sh ci
```

> **CI/CD:** GitHub Actions (`.github/workflows/`) — chạy tự động trên mỗi PR/push.

---

## 11. Hướng dẫn triển khai

### Development (Local)

```bash
# Bước 1: Chuẩn bị môi trường
cd register-system-be
cp .env.example .env
# Chỉnh sửa .env nếu cần

# Bước 2: Khởi động Database
docker compose up -d
# PostgreSQL chạy tại localhost:5432

# Bước 3: Seed dữ liệu mẫu (tuỳ chọn)
./dev.sh seed

# Bước 4: Chạy Backend
go run ./cmd/server
# Hoặc dev mode với hot reload:
./dev.sh dev
# Backend tại http://localhost:8080

# Bước 5: Chạy Frontend
cd ../register-system-fe
# Đặt VITE_API_URL=http://localhost:8080 trong .env
npm install
npm run dev
# Frontend tại http://localhost:5173
```

### Tài khoản mẫu (sau khi seed)

| Username | Password | Role |
|---|---|---|
| `admin_root` | `admin123` | admin |
| `cb_bachkhoa` | `school456` | school |
| `leader_binh_phuoc` | `local789` | community |
| `student_nhu` | `student_nhu` | student |

---

## 12. Cấu hình môi trường

### Backend (`.env`)

```env
# Database
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=postgres
DB_NAME=register_system

# JWT
JWT_SECRET=change-me-in-production    # min 32 ký tự
JWT_ACCESS_EXPIRY=15m
JWT_REFRESH_EXPIRY=168h

# Server
SERVER_PORT=8080

# Upload
UPLOAD_DIR=uploads
MAX_UPLOAD_SIZE=5242880               # 5MB

# SMTP
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASSWORD=<Gmail App Password>
SMTP_FROM=Register System <your-email@gmail.com>
```

### Frontend (`.env`)

```env
VITE_API_URL=http://localhost:8080
```

### Lưu ý bảo mật

> **KHÔNG** commit file `.env` lên Git  
> `JWT_SECRET` phải đủ phức tạp trong production  
> Dùng **Gmail App Password** (không dùng mật khẩu tài khoản thật)

---

## 13. Rủi ro và hạn chế đã biết

| # | Vấn đề | Mức độ | Hướng xử lý |
|---|---|---|---|
| 1 | File upload lưu cục bộ, không cloud | Trung bình | Kế hoạch v1.1: AWS S3 / R2 |
| 2 | Không có rate limiting trên API | Trung bình | Thêm middleware gin-limiter |
| 3 | Refresh token không có blacklist | Thấp | Cân nhắc Redis |
| 4 | SMTP thất bại không retry | Thấp | Goroutine log + retry |
| 5 | Thiếu phân trang trên một số endpoint | Thấp | Kế hoạch v1.1 |
| 6 | Frontend School/Student chưa hoàn thiện | Trung bình | WIP |

---

## 14. Kế hoạch phát hành tiếp theo

### v1.1 Roadmap

- [ ] Phân trang (pagination) cho tất cả API trả về danh sách
- [ ] Cloud file storage (AWS S3 / Cloudflare R2) thay local upload
- [ ] Rate limiting (gin-limiter)
- [ ] Refresh token blacklist (Redis)
- [ ] Dashboard thống kê cho Admin
- [ ] Giao diện hoàn chỉnh cho role School và Student
- [ ] Tìm kiếm và lọc dự án nâng cao
- [ ] Thông báo realtime (WebSocket / SSE)
- [ ] Containerize Frontend (Dockerfile production build)
- [ ] Tích hợp Kubernetes / production deployment

---

<!-- ## 15. Thành viên và phân công

| Thành viên | Phụ trách |
|---|---|
| (Đặng Nguyên Bảo) | Kiến trúc hệ thống, Backend core, JWT, Middleware, Business logic: Auth, Project, Application |
| (Lê Trọng Tín) | Backend: Admin module, Email, Affiliation CRUD, CI/CD: GitHub Actions, Docker |
| (Nguyễn Nhật Huy) | Backend: User module, Admin module |
| (Nguyễn Quỳnh Như) | Backend: 
| (Ôn Hà Ngọc Như) | Frontend: Login, Register, Admin pages, React Query integration, ProtectedRoute |
| (Trần Khánh An) | Frontend: Community, Swagger docs, Testing, UI/UX, shadcn/ui components |
| (Thân Thiên Kim) | Frontend: Community, Swagger docs, Testing, UI/UX, shadcn/ui components | -->

---

## 16. Phê duyệt

Tài liệu này cần được xem xét và phê duyệt trước khi phát hành chính thức.

| Vai trò | Họ tên | Chữ ký / Ngày |
|---|---|---|
| Tác giả tài liệu | | |
| Nhóm trưởng | | |
| Giảng viên hướng dẫn | | |

---

## 17. Lịch sử thay đổi

| Phiên bản | Ngày | Thay đổi | Tác giả |
|---|---|---|---|
| v1.0.0 | 2026-04-18 | Tạo mới tài liệu | Nhóm CNPMNC |
| v1.1.0 | 2026-04-18 | Chuyển sang Markdown, cập nhật API routes từ swagger.yaml, thêm frontend routes mới (School, Student, Admin users), cập nhật Go version 1.24 | Nhóm CNPMNC |
