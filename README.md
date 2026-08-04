# NestGame v2 — Cloud Emulator Platform & Online Arcade Hub

[Tiếng Việt](#tiếng-việt) | [English](#english)

---

<a name="tiếng-việt"></a>
## Tiếng Việt

NestGame v2 là nền tảng chơi game giả lập trên mây (Cloud Emulator) và Trung tâm Game Arcade trực tuyến. Dự án được rebuild & nâng cấp toàn diện từ phiên bản legacy (`NestGameNextLibrary`), hướng tới kiến trúc hiện đại, khả năng mở rộng cao và trải nghiệm người dùng tối ưu.

### 1. Công nghệ & Kiến trúc (Tech Stack)

#### Frontend
- **Core Framework:** Next.js 16.2 (App Router) · React 19.2
- **Styling:** Tailwind CSS 4.3
- **State & Data Fetching:** TanStack Query v5 · Zustand v5
- **Validation & i18n:** Zod 4 · next-intl 4
- **Kiến trúc FE:** Feature-Sliced Design (FSD) (`app / views / widgets / features / entities / shared`) được kiểm soát bằng ESLint `eslint-plugin-boundaries`.

#### Backend
- **Core Framework:** Spring Boot 4.0 (Modular Monolith) · Spring Framework 7 · JDK 21 LTS (Virtual Threads)
- **Architecture:** Clean Architecture 4 tầng (`Domain / Application / Infrastructure / Presentation`)
- **Build System:** Maven Multi-Module
- **Bounded Contexts (5 modules lõi):**
  - `iam`: Quản lý tài khoản, xác thực & phân quyền RBAC.
  - `catalog`: Quản lý danh mục game, ROM, thông tin game giả lập.
  - `savestate`: Quản lý dữ liệu lưu game (Cloud Save & Sync).
  - `interaction`: Tương tác xã hội (bình luận, đánh giá, yêu thích, bạn bè).
  - `tournament`: Hệ thống giải đấu, bảng xếp hạng (Leaderboard) & thi đấu.

#### Hạ tầng & Runtime
- **Database:** PostgreSQL 16 (chia làm 5 schema theo Bounded Context)
- **Cache & Message:** Redis 7 (sử dụng Redisson client)
- **Storage:** MinIO / AWS S3 (lưu trữ ROM game, avatar, save state)
- **Database Migration:** Liquibase
- **Containerization:** Docker Compose
- **Runtime & Package Manager:** Node.js >= 20.9 · pnpm 11.17

---

### 2. Cấu trúc thư mục Dự án

Hệ thống được tổ chức theo quy trình phát triển khép kín **RD -> BD -> Prototype -> DD -> Coding**:

```text
PRJ_NestGameV2/
├── 01-legacy/                # Mã nguồn v1 (Spring Boot layered + Next.js cũ + j2me-emulator) — Đối chiếu
├── 02-rd/                    # Research & Requirements (DDD, Bounded Context, PRD, RBAC, Specs màn hình)
├── 03-bd/                    # Basic Design (Kiến trúc, DB 5 schema, Security, Storage, UI Spec)
├── 04-dd/                    # Detailed Design (Hợp đồng API, Business Logic, Validation Rules, Async Jobs)
├── 05-coding/ [SUBMODULE]    # Git Submodule riêng (`PRJ_NestGameV2-coding.git`) chứa mã nguồn thực thi
│   ├── frontend/             # Next.js (FSD Architecture)
│   ├── backend/              # Spring Boot (Modular Monolith)
│   └── coding-rules/         # Quy chuẩn viết code & linter
├── 06-plan/                  # Kế hoạch phát triển (DOC_FIX_PLAN, PROTOTYPE_DEBT, NEXA_SKILL_FIT_PLAN)
├── 07-review/                # Đánh giá & rà soát tài liệu đối chiếu code legacy (DOC_REVIEW)
└── 08-tdd/                   # Tiêu chí nghiệm thu chi tiết (Acceptance Criteria AC-nn)
```

> [!IMPORTANT]
> **Lưu ý về Git Submodule:**
> - Thư mục `05-coding/` là một Git Submodule độc lập.
> - Khi chỉnh sửa **Tài liệu / Architecture Specs**: Commit ở Repo cha (`PRJ_NestGameV2`).
> - Khi chỉnh sửa **Mã nguồn Frontend / Backend**: Commit bên trong Submodule (`05-coding/`).

---

### 3. Hướng dẫn Khởi chạy (Getting Started)

#### Yêu cầu Môi trường
- **Node.js**: `>= 20.9.0`
- **Package Manager**: `pnpm >= 11.17.0`
- **Java SDK**: `JDK 21` (LTS — Spring Boot 4 yêu cầu tối thiểu JDK 17; dự án chốt 21 để dùng Virtual Threads)
- **Docker & Docker Compose** (để chạy PostgreSQL, Redis, MinIO)

#### Clone Repository
Mã nguồn ứng dụng nằm trong Submodule `05-coding/`, cần clone kèm submodule:

```bash
git clone --recursive https://github.com/daiphu1801/PRJ_NestGameV2.git
cd PRJ_NestGameV2
```

Nếu đã clone repo cha trước đó mà chưa có submodule:
```bash
git submodule update --init --recursive
```

#### Khởi chạy Services Hạ tầng
```bash
docker-compose up -d
```

#### Khởi chạy Frontend (Next.js)
```bash
cd 05-coding/frontend
pnpm install
pnpm dev
```

#### Khởi chạy Backend (Spring Boot)
```bash
cd 05-coding/backend
./mvnw spring-boot:run
```

---

### 4. Quy trình & Tiêu chuẩn Chất lượng (Quality Check)

Dự án áp dụng tiêu chuẩn kiểm thử tự động nghiêm ngặt (**G-CHECK**):
- **Frontend:** Tất cả thay đổi code phải vượt qua `pnpm check` (`typecheck` + `lint` + `vitest`).
- **Backend:** Tuân thủ quy chuẩn mã nguồn (`Spotless` + `Checkstyle` + `SpotBugs`), yêu cầu độ phủ kiểm thử **JaCoCo >= 80%** cho các tầng Domain và Application.

---

### 5. Thông tin Nội bộ
Dự án được phát triển nội bộ cho **NestGame v2 Platform**. Mọi quyền được bảo lưu.

---

<a name="english"></a>
## English

NestGame v2 is a Cloud Emulator Platform and Online Arcade Hub. The project has been completely rebuilt and upgraded from the legacy version (`NestGameNextLibrary`), aiming for modern architecture, high scalability, and an optimized user experience.

### 1. Tech Stack & Architecture

#### Frontend
- **Core Framework:** Next.js 16.2 (App Router) · React 19.2
- **Styling:** Tailwind CSS 4.3
- **State & Data Fetching:** TanStack Query v5 · Zustand v5
- **Validation & i18n:** Zod 4 · next-intl 4
- **FE Architecture:** Feature-Sliced Design (FSD) (`app / views / widgets / features / entities / shared`) strictly controlled via ESLint `eslint-plugin-boundaries`.

#### Backend
- **Core Framework:** Spring Boot 4.0 (Modular Monolith) · Spring Framework 7 · JDK 21 LTS (Virtual Threads)
- **Architecture:** 4-Layer Clean Architecture (`Domain / Application / Infrastructure / Presentation`)
- **Build System:** Maven Multi-Module
- **Bounded Contexts (5 Core Modules):**
  - `iam`: Identity & Access Management, Authentication & RBAC Authorization.
  - `catalog`: Game catalog management, ROMs, and emulator game info.
  - `savestate`: Game save state management (Cloud Save & Sync).
  - `interaction`: Social interactions (comments, ratings, favorites, friends).
  - `tournament`: Tournaments, Leaderboards & competitive play.

#### Infrastructure & Runtime
- **Database:** PostgreSQL 16 (split into 5 schemas by Bounded Context)
- **Cache & Message:** Redis 7 (using Redisson client)
- **Storage:** MinIO / AWS S3 (storing ROMs, avatars, save states)
- **Database Migration:** Liquibase
- **Containerization:** Docker Compose
- **Runtime & Package Manager:** Node.js >= 20.9 · pnpm 11.17

---

### 2. Project Directory Structure

The system is structured following the development workflow **RD -> BD -> Prototype -> DD -> Coding**:

```text
PRJ_NestGameV2/
├── 01-legacy/                # Source code v1 (Spring Boot layered + old Next.js + j2me-emulator) — Reference
├── 02-rd/                    # Research & Requirements (DDD, Bounded Context, PRD, RBAC, Screen Specs)
├── 03-bd/                    # Basic Design (Architecture, 5 DB schemas, Security, Storage, UI Spec)
├── 04-dd/                    # Detailed Design (API contracts, Business Logic, Validation Rules, Async Jobs)
├── 05-coding/ [SUBMODULE]    # Separate Git Submodule (`PRJ_NestGameV2-coding.git`) containing executable code
│   ├── frontend/             # Next.js (FSD Architecture)
│   ├── backend/              # Spring Boot (Modular Monolith)
│   └── coding-rules/         # Coding standards & linter rules
├── 06-plan/                  # Development plan (DOC_FIX_PLAN, PROTOTYPE_DEBT, NEXA_SKILL_FIT_PLAN)
├── 07-review/                # Documentation review against legacy code (DOC_REVIEW)
└── 08-tdd/                   # Acceptance Criteria (AC-nn specifications)
```

> [!IMPORTANT]
> **Git Submodule Note:**
> - The `05-coding/` directory is an independent Git Submodule.
> - When editing **Documentation / Architecture Specs**: Commit to the root repository (`PRJ_NestGameV2`).
> - When editing **Frontend / Backend Source Code**: Commit inside the submodule (`05-coding/`).

---

### 3. Getting Started

#### Prerequisites
- **Node.js**: `>= 20.9.0`
- **Package Manager**: `pnpm >= 11.17.0`
- **Java SDK**: `JDK 21` (LTS — Spring Boot 4 baseline is JDK 17; this project pins 21 for Virtual Threads)
- **Docker & Docker Compose** (for PostgreSQL, Redis, MinIO)

#### Clone Repository
Since the application source code resides in the `05-coding/` submodule, clone recursively:

```bash
git clone --recursive https://github.com/daiphu1801/PRJ_NestGameV2.git
cd PRJ_NestGameV2
```

If already cloned without submodules:
```bash
git submodule update --init --recursive
```

#### Run Infrastructure Services
```bash
docker-compose up -d
```

#### Run Frontend (Next.js)
```bash
cd 05-coding/frontend
pnpm install
pnpm dev
```

#### Run Backend (Spring Boot)
```bash
cd 05-coding/backend
./mvnw spring-boot:run
```

---

### 4. Workflow & Quality Standards (Quality Check)

The project enforces strict automated quality checks (**G-CHECK**):
- **Frontend:** All code changes must pass `pnpm check` (`typecheck` + `lint` + `vitest`).
- **Backend:** Enforce code standards (`Spotless` + `Checkstyle` + `SpotBugs`), with required test coverage **JaCoCo >= 80%** for Domain and Application layers.

---

### 5. Internal Information
Developed internally for the **NestGame v2 Platform**. All rights reserved.
