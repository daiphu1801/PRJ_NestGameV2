# 📖 TỔNG QUAN DỰ ÁN NESTGAME v2 (ARCADE HUB)

Tài liệu này cung cấp cái nhìn toàn cảnh, tóm tắt các trụ cột công nghệ, kiến trúc và quyết định kỹ thuật cốt lõi của dự án **NestGame v2**. Đây là điểm bắt đầu (entry point) lý tưởng cho lập trình viên và kiến trúc sư để hiểu nhanh về hệ thống trước khi đi sâu vào chi tiết ở tài liệu yêu cầu (RD) và thiết kế cơ bản (BD).

---

> [!NOTE]
> **NestGame v2** là phiên bản cải tiến toàn diện hướng tới chuẩn doanh nghiệp. Dự án áp dụng mô hình **Monorepo** để quản lý đồng thời mã nguồn Backend, Frontend và cấu hình hạ tầng trong cùng một repository.

---

## 🎯 1. Tầm nhìn & Mục tiêu Dự án

NestGame v2 là nền tảng **Retro Gaming Hub** chạy trên Web, cho phép người dùng trải nghiệm lại các tựa game huyền thoại (NES, SNES, GBA, J2ME...) trực tiếp trên trình duyệt mà không cần cài đặt.

Hệ thống được thiết kế để giải quyết triệt để các thách thức kỹ thuật lớn:
1. **Trải nghiệm chơi game mượt mà:** Sử dụng WebAssembly (WASM) tải trực tiếp trên trình duyệt, giảm thiểu độ trễ đầu vào.
2. **Khả năng mở rộng (Scalability):** Thiết kế theo mô hình **Modular Monolith** có khả năng phân rã thành **Microservices** khi tải trọng tăng cao.
3. **Độ ổn định cao (Resilience):** Cô lập lỗi ở cả phía Backend (Virtual Threads, Circuit Breakers) và Frontend (Widget-level Error Boundaries).
4. **Bảo mật tối đa (High Security):** Phòng chống tấn công XSS, CSRF, SQL Injection, sử dụng cơ chế token kép (Double Token) bảo mật cao.

---

## 🏗️ 2. Bản đồ Công nghệ & Hạ tầng (Tech Stack)

Hệ thống được xây dựng trên sự kết hợp giữa các công nghệ hiện đại và tối ưu nhất hiện nay:

### A. Sơ đồ Công nghệ Tổng quan

| Phân vùng | Công nghệ & Thư viện | Vai trò / Nhiệm vụ |
| :--- | :--- | :--- |
| **Frontend** | Next.js 16 (App Router), TypeScript, TailwindCSS | Xây dựng giao diện, tối ưu hóa SEO và render phía Server (SSR) |
| | React Query, Zustand | Quản lý trạng thái server-state và client-state toàn cục |
| | Web Workers | Xử lý tác vụ nén/giải nén file Save State nhị phân dưới nền |
| | Sentry, DOMPurify | Giám sát lỗi Client-side và lọc mã độc XSS phía Client |
| **Backend** | Spring Boot 3.x, Java 21 (Virtual Threads) | Bộ khung ứng dụng chính, xử lý logic nghiệp vụ hiệu năng cao |
| | Spring Security, JJWT | Hệ thống xác thực và phân quyền Role-Function-Action |
| | Redisson (Redis Client) | Khóa phân tán (Distributed Locks) chống ghi đè Save State |
| | Jsoup HTML Sanitizer | Bộ lọc làm sạch dữ liệu đầu vào chống XSS ở Backend |
| **Hạ tầng** | PostgreSQL 16 | Cơ sở dữ liệu quan hệ chính (Lưu metadata game, user, logs) |
| | Redis 7 | Lưu trữ dữ liệu xếp hạng (Sorted Set), Cache-aside và Session |
| | MinIO / AWS S3 | Lưu trữ tệp tin tĩnh dung lượng lớn (ROM Game, Save State) |
| | Docker & Docker Compose | Đóng gói và giả lập môi trường chạy thử local nhất quán |

---

## 📂 3. Cấu trúc Monorepo Workspace

Mã nguồn dự án được tổ chức tập trung để dễ dàng chia sẻ tài liệu, cấu hình và triển khai CI/CD:

```text
NestGameNextLibrary/
│
├── .agent/                             # Cấu hình AI Assistant và Skills
├── docs-rebuild/                       # Tài liệu đặc tả kỹ thuật dự án
│   ├── OVERVIEW.md                     # ⬅️ Bạn đang ở đây (Tổng quan dự án)
│   ├── RD.md                           # Tài liệu Yêu cầu Kỹ thuật (Requirements Document)
│   ├── BD.md                           # Thiết kế Cơ bản & Cơ sở dữ liệu (Basic Design)
│   └── rebuild_plan.md                 # Kế hoạch & Lộ trình tái cấu trúc chi tiết
│
├── backend/                            # Mã nguồn Spring Boot (Modular Monolith)
│   ├── common-core/                    # Thư viện dùng chung (Security, Exceptions, Utils)
│   ├── module-iam/                     # Quản lý người dùng, phân quyền Role-Function-Action
│   ├── module-catalog/                 # Danh mục game, quản lý ROM, hệ máy, thể loại
│   ├── module-savestate/               # Quản lý lưu/tải tiến trình chơi game
│   ├── module-interaction/             # Bình luận, đánh giá, lịch sử chơi, bảng xếp hạng
│   └── module-tournament/              # Quản lý giải đấu và nhánh đấu
│
├── frontend/                           # Mã nguồn Next.js 16 áp dụng Feature-Sliced Design (FSD)
│   └── src/
│       ├── app/                        # Cấu hình toàn cục, routes (Chỉ đóng vai trò entrypoint)
│       ├── pages/                      # Bố cục UI hoàn chỉnh của các trang (Page Compositions)
│       ├── widgets/                    # Kết hợp các feature thành khối UI lớn (Header, Console)
│       ├── features/                   # Logic nghiệp vụ thao tác người dùng (Auth, SaveState)
│       ├── entities/                   # Thực thể nghiệp vụ cơ bản (Game, User, System)
│       └── shared/                     # UI kit dùng chung, cấu hình axios instance, helpers
│
└── database/                           # Script khởi tạo cơ sở dữ liệu PostgreSQL & Redis
    ├── init-db.sql                     # Tạo các Schema độc lập cho 5 Module
    └── docker-compose.yml              # Chạy PostgreSQL, Redis, MinIO trên local
```

---

## 💡 4. Các Quyết định Thiết kế Kỹ thuật Trọng tâm

### 🛡️ A. Cơ chế Xác thực & Phân quyền Ma trận (RBAC - Role-Function-Action)
Hệ thống không sử dụng quyền hạn dạng chuỗi đơn giản. Thay vào đó, áp dụng mô hình phân quyền ma trận 3 lớp:
* **Role (Vai trò):** Gán cho người dùng (ví dụ: `ROLE_ADMIN`, `ROLE_MEMBER`).
* **Function (Chức năng):** Tài nguyên hoặc module nghiệp vụ cần truy cập (ví dụ: `GAME_CATALOG`, `USER_MANAGEMENT`).
* **Action (Hành động):** Hành vi thao tác trên tài nguyên đó (ví dụ: `CREATE`, `READ`, `UPDATE`, `DELETE`).
* **Double Token Security:** Access Token lưu ở bộ nhớ RAM Client (tránh XSS), Refresh Token lưu ở Cookie Http-Only SameSite=Strict (chống CSRF).

### ⚡ B. Loose Coupling trong Modular Monolith
* **Database độc lập:** Mỗi module backend sở hữu một schema PostgreSQL riêng biệt. Không sử dụng Foreign Key liên kết vật lý xuyên schema. Toàn bộ mối liên kết được tham chiếu logic thông qua trường mã định danh `UUID`.
* **Giao tiếp qua Application Events:** Thay vì gọi trực tiếp method của class khác module, hệ thống sử dụng cơ chế `ApplicationEventPublisher` của Spring. Ví dụ: khi người dùng chơi game, module Interaction phát ra `GamePlayedEvent`, module Catalog sẽ lắng nghe bất đồng bộ để tăng lượt chơi của game mà không gây khóa giao dịch (transaction lock).

### 🚀 C. Tối ưu Hiệu năng & UI/UX trên Frontend
* **Feature-Sliced Design (FSD) & Anti-Corruption Layer (ACL):** Cấu trúc frontend được phân chia rạch ròi. Dữ liệu từ API Backend luôn đi qua lớp **Data Mapper** để bảo vệ domain model trước thay đổi của API.
* **Web Worker xử lý Save State:** Tránh nghẽn UI thread bằng cách đưa tiến trình nén/giải nén file Save State nhị phân nặng hàng MB vào luồng Web Worker chạy nền.
* **Widget-level Isolation:** Bọc các thành phần bằng `ErrorBoundary` và `Suspense`. Nếu phần bình luận hoặc chat room lỗi, người chơi vẫn có thể chơi game bình thường mà không bị sập trang.

---

## 🗺️ 5. Lộ trình Triển khai (Rebuild Roadmap)

Lộ trình phát triển được chia làm 5 giai đoạn chính nhằm giảm thiểu rủi ro tích hợp:

```mermaid
graph TD
    classDef done fill:#14532d,stroke:#22c55e,stroke-width:2px,color:#f0fdf4;
    classDef active fill:#1e3a8a,stroke:#3b82f6,stroke-width:2px,color:#eff6ff;
    classDef phase fill:#11111b,stroke:#313244,stroke-width:1px,color:#cdd6f4;
    
    P0("<b>Giai đoạn 0: Thiết kế & Tài liệu (Hoàn thành)</b><br>Xây dựng tài liệu thiết kế RD, BD, System Design,<br>Kế hoạch Tái cấu trúc & Cấu hình AI Assistant"):::done
    P1("<b>Giai đoạn 1: Khởi tạo & Hạ tầng (5 ngày)</b><br>Cài đặt cấu trúc Monorepo & chạy Docker<br>(PostgreSQL, Redis, MinIO)"):::active
    P2("<b>Giai đoạn 2: Nghiệp vụ Lõi (10 ngày)</b><br>Xây dựng Module IAM (Double Token, RBAC)<br>& Module Catalog (Quản lý ROM Game)"):::phase
    P3("<b>Giai đoạn 3: Giả lập & Cloud Save (10 ngày)</b><br>Tích hợp WASM Emulator & Web Worker<br>xử lý nén/giải nén Save State"):::phase
    P4("<b>Giai đoạn 4: Tính năng Cộng đồng (10 ngày)</b><br>Bình luận, lịch sử chơi, WebSocket Chat Room<br>& Quản lý giải đấu (Tournament)"):::phase
    P5("<b>Giai đoạn 5: Đóng gói & Phát hành (5 ngày)</b><br>Cài đặt QA Tooling (Spotless, ESLint),<br>tối ưu hóa hiệu năng & Deploy Staging"):::phase

    P0 --> P1 --> P2 --> P3 --> P4 --> P5
```

---

## 📚 6. Chỉ mục Tài liệu liên quan

Để tìm hiểu chi tiết hơn về từng phần kỹ thuật, hãy tham khảo các tài liệu chuyên biệt sau:

1. **[Tài liệu Yêu cầu Kỹ thuật (RD.md)](./RD.md):** Mô tả chi tiết chức năng của từng module, danh sách API Contract, các yêu cầu phi chức năng (NFR) và cấu hình công cụ kiểm soát chất lượng QA.
2. **[Thiết kế Cơ bản & Database (BD.md)](./BD.md):** Định nghĩa chi tiết Schema cơ sở dữ liệu PostgreSQL, ERD Diagram, cấu trúc Object Key trên MinIO/S3, thiết kế caching Redis và luồng bảo mật JWT.
3. **[Kế hoạch Tái thiết kế (rebuild_plan.md)](./rebuild_plan.md):** Phân tích so sánh kiến trúc Modular Monolith vs Microservices, các bài tập rèn luyện kỹ năng nâng cao (Virtual Threads, Redisson Locks, WASM) và kế hoạch triển khai chi tiết từng bước.
