# Cấu Trúc Codebase & Thiết Kế Module (Codebase Structure)

Tài liệu này đặc tả cấu trúc Monorepo và sơ đồ phân tầng Clean Architecture chi tiết của các module Backend.

---

## 1. Sơ đồ Cấu trúc Monorepo Workspace

Dự án được tổ chức dưới dạng thư mục Monorepo Workspace hợp nhất để dễ quản lý giữa các submodule và tài liệu thiết kế:

```text
NestGameNextLibrary/                     # Thư mục gốc toàn bộ dự án (Workspace Root)
│
├── .agent/                             # Thư mục AI Agent (chứa Skills, hướng dẫn và Prompt templates)
│   └── skills/                         # Thư viện kỹ năng mở rộng cho AI
│       └── ui-ux-pro-max/              # Skill hỗ trợ thiết kế giao diện Retro UI/UX
│
├── .vscode/                            # Cấu hình IDE VS Code dùng chung cho team
│
├── 01-legacy/                          # [SUBMODULE] Mã nguồn cũ v1 (SOT) đã được dọn dẹp tối giản
│
├── 02-rd/                              # Tài liệu đặc tả yêu cầu (Requirements Document)
│
├── 03-bd/                              # Thiết kế cơ bản & cơ sở dữ liệu (Basic Design)
│
├── 04-dd/                              # Thiết kế chi tiết API & Thuật toán (Detailed Design)
│
├── 05-coding/                          # [SUBMODULE] Thư mục chứa mã nguồn v2 đang phát triển
│   ├── backend/                        # Mã nguồn Spring Boot 4 Modular Monolith (JDK 21)
│   └── frontend/                       # Mã nguồn Next.js 16
│
├── database/                           # Quản trị scripts cơ sở dữ liệu (Liquibase migrations, schema.sql)
│
├── docker-compose.yml                  # Cấu hình Postgres 16, Redis 7, MinIO chạy local
└── README.md                           # Hướng dẫn thiết lập và chạy nhanh dự án v2
```

---

## 2. Cấu trúc Mô-đun chi tiết của Backend (Spring Boot 4 Modular Monolith)

Backend được chia thành các Maven multi-modules để tách biệt ranh giới giữa các Bounded Contexts. Mỗi module (ví dụ: `nestgame-savestate`) tuân thủ cấu trúc phân tầng **Clean Architecture**:

```text
nestgame-savestate/
├── src/main/java/com/nestgame/savestate/
│   ├── domain/                         # --- TẦNG DOMAIN (LÕI NGHIỆP VỤ) ---
│   │   ├── model/                      # Các đối tượng nghiệp vụ (SaveState, SaveSlot, StateData)
│   │   ├── repository/                 # Định nghĩa Interface giao tiếp database (SaveStateRepository)
│   │   ├── ports/                      # Interface giao tiếp với hệ thống ngoài (StoragePort)
│   │   └── exception/                  # Các ngoại lệ nghiệp vụ (SlotLockedException...)
│   │
│   ├── application/                    # --- TẦNG APPLICATION (USE CASES) ---
│   │   ├── usecase/                    # Lớp thực thi ca sử dụng (SaveGameUseCase, LoadGameUseCase)
│   │   └── dto/                        # Request/Response DTOs (SaveStateRequest)
│   │
│   ├── infrastructure/                 # --- TẦNG INFRASTRUCTURE (CẤU HÌNH & ADAPTERS) ---
│   │   ├── persistence/                # JPA entities (@Entity) và Adapters kết nối database
│   │   ├── storage/                    # Adapter kết nối S3/MinIO (MinioStorageAdapter)
│   │   └── config/                     # Khởi tạo Spring Beans, Redis Lock, AmazonS3 Client
│   │
│   └── presentation/                   # --- TẦNG PRESENTATION (API ENDPOINTS) ---
│       ├── controller/                 # REST Controllers tiếp nhận HTTP requests
│       └── mapper/                     # Chuyển đổi DTO <-> Domain Model
```

---

## 3. Luồng xử lý dữ liệu chuẩn (Data Flow)

```text
[HTTP POST Request]
      │
      ↓
Presentation Layer (SaveStateController) -> Thực hiện Validate DTO đầu vào
      │
      ↓ (Map DTO sang Domain Model)
Application Layer (SaveGameUseCase) -> Gọi xử lý nghiệp vụ bất đồng bộ, nén dữ liệu
      │
      ├─→ Infrastructure Layer (MinioStorageAdapter) -> Đẩy file nhị phân nén lên S3/MinIO
      │
      ↓ (Map Domain Model sang DB Entity)
Infrastructure Layer (SaveStateRepositoryImpl) -> Ghi Metadata xuống PostgreSQL
```
