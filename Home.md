# Release Document Proposal
## Register System — Community Project Registration System

| Field | Value |
|---|---|
| **Document Version** | 1.1.0 |
| **Last Updated** | 2026-04-18 |
| **Development Team** | CNPMNC Group — Semester 252, HCMUT |
| **Status** | RELEASED |

---

## Table of Contents

1. [Release Information](#1-release-information)
2. [Project Objectives](#2-project-objectives)
3. [Release Scope](#3-release-scope)
4. [Completed Features](#4-completed-features)
5. [System Architecture](#5-system-architecture)
6. [Technology Stack](#6-technology-stack)
7. [Database](#7-database)
8. [API & Integrations](#8-api--integrations)
9. [Main Business Flows](#9-main-business-flows)
10. [Testing](#10-testing)
11. [Deployment Guide](#11-deployment-guide)
12. [Environment Configuration](#12-environment-configuration)
13. [Known Risks & Limitations](#13-known-risks--limitations)
14. [Next Release Roadmap](#14-next-release-roadmap)
15. [Team & Responsibilities](#15-team--responsibilities)
16. [Approval](#16-approval)
17. [Change History](#17-change-history)

---

## 1. Release Information

| Field | Value |
|---|---|
| **Product Name** | Register System |
| **Version** | v1.0.0 (Release Candidate) |
| **Release Type** | Major Release — Production Ready |
| **Target Date** | 2026-05-01 |
| **Environment** | Production (Docker + PostgreSQL) |
| **Backend Repo** | `register-system-be` (Go 1.24 + Gin) |
| **Frontend Repo** | `register-system-fe` (React 18 + TypeScript + Vite) |
| **API Docs** | `http://localhost:8080/swagger/index.html` |

---

## 2. Project Objectives

Register System is built to **digitize the community project registration process** between three parties: Schools, Community Organizations, and Students.

### Specific Goals

- **a)** Provide a platform for community organizations to post projects and recruit students.
- **b)** Allow schools to approve projects and manage the list of participating students.
- **c)** Enable students to browse and apply for projects within their affiliated institution.
- **d)** Automate the 2-step application approval flow (School → Community).
- **e)** Allow administrators to manage all users and the affiliation directory.

---

## 3. Release Scope

### In-Scope

- [x] JWT authentication system (Register, Login, Token Refresh)
- [x] User management with 4 roles: `admin`, `school`, `community`, `student`
- [x] Affiliation CRUD by Admin
- [x] Project creation and management by Community
- [x] School project approval
- [x] Student project registration within the allowed time window
- [x] 2-step application approval flow: School → Community
- [x] Automated email notifications (SMTP)
- [x] Avatar and project banner upload
- [x] API documentation (Swagger)
- [x] Role-based user interfaces (React SPA)
- [x] Unit and E2E testing
- [x] CI/CD pipeline (GitHub Actions)

### Out-of-Scope

- [ ] Payment / project participation fees
- [ ] Internal chat / messaging
- [ ] Advanced analytics dashboard
- [ ] SSO (Single Sign-On) integration
- [ ] Mobile application
- [ ] Internationalization (i18n)

---

## 4. Completed Features

### 4.1 Auth Module

- Account registration with full info (username, email, role, affiliation)
- Login, returns Access Token (15m) + Refresh Token (168h)
- Automatic Access Token refresh via Refresh Token (rotate)
- View current account info (`GET /auth/me`)
- Update profile (full name, phone number)
- Upload avatar

### 4.2 Admin Module

- View list of accounts pending activation (`is_active = false`)
- View list of active accounts
- Accept / reject accounts + send notification email
- View all projects in the system
- View all applications in the system
- Affiliation CRUD (create, update, delete)

### 4.3 School Module

- View all projects belonging to the school's affiliation
- View projects pending approval (no `date_approved`)
- Approve a project (set `date_approved`)
- View list of students who applied for each project
- Batch approve / reject applications:
  - `SCHOOL_PENDING` → `COMMUNITY_PENDING` | `SCHOOL_REJECT`

### 4.4 Community Module

- Create a new project linked to a specific affiliation
- Update project information
- Upload project banner
- View students who applied to own projects
- Batch approve / reject applications:
  - `COMMUNITY_PENDING` → `APPROVED` | `COMMUNITY_REJECT`

### 4.5 Student Module

- View school-approved projects within the student's affiliation
- Apply for a project (within `form_start_day` ~ `form_end_day`)
- View own application history

### 4.6 Affiliation Module

- Public API: retrieve all affiliations (used for dropdown on registration page)

---

## 5. System Architecture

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

## 6. Technology Stack

### Backend

| Component | Technology | Version |
|---|---|---|
| Language | Go | 1.24.0 |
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

| Component | Technology | Version |
|---|---|---|
| Language | TypeScript | — |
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

## 7. Database

**DBMS:** PostgreSQL 16 (via Docker)

### Main Tables

| Table | Description |
|---|---|
| `affiliations` | Affiliated institutions (schools, organizations) |
| `users` | Users (4 roles) |
| `projects` | Community projects |
| `student_projects` | Applications (N-N join table with status) |

### Relationships

| Foreign Key | References | Cardinality |
|---|---|---|
| `users.affiliation_id` | `affiliations.id` | N:1 |
| `projects.affiliation_id` | `affiliations.id` | N:1 |
| `projects.community_user_id` | `users.id` | N:1 |
| `student_projects.user_id` | `users.id` | N:1 |
| `student_projects.project_id` | `projects.id` | N:1 |
| UNIQUE `(user_id, project_id)` | — | 1 application per project |

> **Migration:** Automatically handled by GORM `AutoMigrate` on server startup.

---

## 8. API & Integrations

| Group | Base Path | Authentication |
|---|---|---|
| Public | `/auth`, `/affiliations`, `/health` | None required |
| Auth | `/auth/me`, `/users/me` | JWT (any role) |
| Admin | `/admins/**` | JWT + `role=admin` |
| School | `/schools/**` | JWT + `role=school` |
| Community | `/communities/**`, `/projects/**` | JWT + `role=community` |
| Student | `/students/**` | JWT + `role=student` |

### External Integrations

| Integration | Purpose |
|---|---|
| SMTP Gmail | Send email notifications for account/application approval |
| Local filesystem | Store uploaded files (`uploads/`) |

---

## 9. Main Business Flows

### 9.1 Account Registration & Activation Flow

```
User → POST /auth/register
    → is_active = false (pending admin approval)
Admin → POST /admins/users/{id}/accept
    → is_active = true + notification email sent
User → POST /auth/login (can now log in)
```

### 9.2 Project Creation & Approval Flow

```
Community → POST /projects (create project)
    → date_approved = null (pending school approval)
School → POST /schools/projects/{id}/approve
    → date_approved = now() (project opens for registration)
```

### 9.3 Application Submission & Approval Flow

```
Student → POST /students/projects/{id}/apply
    → status = SCHOOL_PENDING

School → POST /schools/applicants/action (action=approve)
    → status = COMMUNITY_PENDING
         or (action=reject) → status = SCHOOL_REJECT

Community → POST /communities/applicants/action (action=approve)
    → status = APPROVED ✓
         or (action=reject) → status = COMMUNITY_REJECT
```

---

## 10. Testing

### Testing Strategy

| Type | Description | File |
|---|---|---|
| Unit Tests | Test business logic with mocked repo | `business/*_test.go` |
| E2E Tests | Full flow testing with real DB | `tests/` |
| Linting | golangci-lint static analysis | `.golangci.yml` |

### Commands

```bash
make test          # Run all tests
make test-unit     # Unit tests only
make test-e2e      # E2E tests only (requires running DB)
make lint          # Run golangci-lint
make ci            # Full CI pipeline (build + vet + lint + test)
```

Or using the dev script:
```bash
./dev.sh test
./dev.sh test:unit
./dev.sh test:e2e
./dev.sh lint
./dev.sh ci
```

> **CI/CD:** GitHub Actions (`.github/workflows/`) — runs automatically on every PR/push.

---

## 11. Deployment Guide

### Development (Local)

```bash
# Step 1: Set up environment
cd register-system-be
cp .env.example .env
# Edit .env as needed

# Step 2: Start the database
docker compose up -d
# PostgreSQL running at localhost:5432

# Step 3: Seed sample data (optional)
./dev.sh seed

# Step 4: Run the backend
go run ./cmd/server
# Or dev mode with hot reload:
./dev.sh dev
# Backend available at http://localhost:8080

# Step 5: Run the frontend
cd ../register-system-fe
# Set VITE_API_URL=http://localhost:8080 in .env
npm install
npm run dev
# Frontend available at http://localhost:5173
```

### Sample Accounts (after seeding)

| Username | Password | Role |
|---|---|---|
| `admin_root` | `admin123` | admin |
| `cb_bachkhoa` | `school456` | school |
| `leader_binh_phuoc` | `local789` | community |
| `student_nhu` | `student_nhu` | student |

---

## 12. Environment Configuration

### Backend (`.env`)

```env
# Database
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=postgres
DB_NAME=register_system

# JWT
JWT_SECRET=change-me-in-production    # min 32 characters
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

### Security Notes

> **DO NOT** commit the `.env` file to Git
> `JWT_SECRET` must be sufficiently complex in production
> Use a **Gmail App Password** (do not use your actual account password)

---

## 13. Known Risks & Limitations

| # | Issue | Severity | Mitigation |
|---|---|---|---|
| 1 | File uploads stored locally, not in cloud | Medium | Planned for v1.1: AWS S3 / R2 |
| 2 | No rate limiting on API endpoints | Medium | Add gin-limiter middleware |
| 3 | Refresh token has no blacklist | Low | Consider Redis |
| 4 | SMTP failures have no retry mechanism | Low | Goroutine logging + retry |
| 5 | Missing pagination on some list endpoints | Low | Planned for v1.1 |
| 6 | School/Student frontend not fully complete | Medium | WIP |

---

## 14. Next Release Roadmap

### v1.1 Roadmap

- [ ] Pagination for all list API endpoints
- [ ] Cloud file storage (AWS S3 / Cloudflare R2) to replace local upload
- [ ] Rate limiting (gin-limiter)
- [ ] Refresh token blacklist (Redis)
- [ ] Admin analytics dashboard
- [ ] Complete UI for School and Student roles
- [ ] Advanced project search and filtering
- [ ] Real-time notifications (WebSocket / SSE)
- [ ] Containerize Frontend (Dockerfile production build)
- [ ] Kubernetes / production deployment integration

---

## 15. Approval

This document must be reviewed and approved before the official release.

| Role | Full Name | Signature / Date |
|---|---|---|
| Document Author | | |
| Team Lead | | |
| Supervising Lecturer | | |

---

## 16. Change History

| Version | Date | Changes | Author |
|---|---|---|---|
| v1.0.0 | 2026-04-18 | Initial document created | CNPMNC Group |
| v1.1.0 | 2026-04-18 | Converted to Markdown, updated API routes from swagger.yaml, added new frontend routes (School, Student, Admin users), updated Go version to 1.24 | CNPMNC Group |
| v1.2.0 | 2026-04-18 | Translated full document to English | CNPMNC Group |
