# Yêu Cầu Thiết Lập Môi Trường & Công Cụ (Environment & Tooling)

Tài liệu này đặc tả các yêu cầu cài đặt phần mềm hạ tầng cần thiết cho việc phát triển cục bộ và các quy chuẩn chất lượng code tự động (QA Tooling).

---

## 1. Môi trường Phát triển (Development Stack)

*  **Bộ cài đặt Java:** SDK **Java 21 (LTS)** (Eclipse Temurin hoặc GraalVM) - Hỗ trợ tốt nhất cho Virtual Threads. Spring Boot 4 chỉ yêu cầu tối thiểu JDK 17, dự án chốt **21 LTS** để dùng Virtual Threads mà không cần preview flag. Compile target `<release>21</release>`.
*  **Framework Backend:** **Spring Boot 4.0.x** (nền Spring Framework 7, Jakarta EE 11, Spring Security 7). Không dùng nhánh 3.x.
*  **Node.js:** **≥ 20.9** (LTS). **Package manager: `pnpm` 11.17** — khai trong `packageManager` của `05-coding/package.json`, không dùng `npm` hay `yarn` (lockfile là `pnpm-lock.yaml`, chạy npm sẽ sinh lockfile thứ hai và cây `node_modules` khác).
*  **Docker & Docker Desktop:** khởi chạy hạ tầng qua `05-coding/docker-compose.yml` — **trong submodule, không ở workspace root** (`DEC-2026-0810-infra-in-coding-submodule`):
    *   **PostgreSQL 16:** cơ sở dữ liệu chính, 5 schema (cổng `5432`). Schema tạo sẵn bằng `05-coding/database/init/00-schemas.sql` mount vào `/docker-entrypoint-initdb.d/`.
    *   **Redis 7:** cache, leaderboard ZSet, khoá phân tán Redisson, blacklist JWT, OTP (cổng `6379`).
    *   **MinIO:** giả lập S3 cho ROM, save state, avatar (API `9000`, Console `9001`). Có service `minio-init` tạo sẵn bucket.
    *   **Trạng thái 2026-08-13:** ba file hạ tầng này **chưa tồn tại** — xem `codebase_structure.md` §5.
*  **Build Tool:** **Maven** (dùng `mvnw` sẵn trong `05-coding/backend/`). Bản cũ ghi "Maven 3.9+ hoặc Gradle 8+" — dự án đã chốt Maven multi-module, **Gradle không còn là phương án**; để ngỏ hai build tool trong tài liệu là mời người sau chọn sai.

---

## 2. Cấu hình Công cụ Kiểm soát Chất lượng Code (QA Tooling)

### A. Backend (Java/Spring Boot)
*  **Spotless Plugin:**
    *   *Nhiệm vụ:* Tự động định dạng mã nguồn theo Google Java Style.
    *   *Quy tắc:* Quá trình build dự án sẽ bị dừng lại ngay lập tức (fail-fast) nếu phát hiện file viết sai quy chuẩn định dạng.
*  **Checkstyle:**
    *   *Nhiệm vụ:* Kiểm tra cấu trúc viết code thông qua cấu hình `checkstyle.xml`.
    *   *Quy tắc:* Giới hạn độ dài phương thức ≤ 50 dòng, số lượng tham số truyền vào hàm ≤ 5, ngăn chặn việc sử dụng các import thừa (* wildcard import).
*  **SpotBugs & FindSecBugs:**
    *   *Nhiệm vụ:* Phân tích tĩnh mã nguồn sau khi build để tìm lỗ hổng.
    *   *Quy tắc:* Phát hiện các lỗi tiềm ẩn như Null Pointer, Resource Leak, mã hóa cứng mật khẩu và SQL Injection.
*  **JaCoCo Plugin:**
    *   *Nhiệm vụ:* Đo lường độ bao phủ (code coverage) của Unit Test.
    *   *Quy tắc:* Ngưỡng chặn an toàn được thiết lập tối thiểu là **80%** đối với các lớp xử lý nghiệp vụ chính (`Application` và `Domain` layers).
*  **Spring Modulith `verify()`** — bổ sung 2026-08-13 theo `DEC-2026-0810-modulith-verify-only`:
    *   *Nhiệm vụ:* Kiểm ranh giới giữa các Bounded Context bằng một test trong `nestgame-bootstrap`.
    *   *Quy tắc:* Import chéo trái phép giữa hai module (ví dụ `catalog` gọi thẳng vào `infrastructure` của `iam`) làm **fail build**. Đây là cách duy nhất ranh giới module được bảo vệ tự động — không có nó thì Modular Monolith trôi thành monolith phẳng sau vài sprint, đúng chỗ legacy đã đi.
    *   Modulith **chỉ** dùng cho việc này. Event Publication Registry so với outbox tự viết là quyết định để Phase 2.

### B. Frontend (TypeScript/Next.js)
*  **ESLint:**
    *   *Nhiệm vụ:* Kiểm tra lỗi cú pháp, phát hiện biến không sử dụng, cảnh báo import chéo tầng kiến trúc FSD vi phạm quy tắc (`eslint-plugin-boundaries`).
*  **Prettier:**
    *   *Nhiệm vụ:* Ép buộc định dạng code thống nhất (dấu nháy đơn, dấu chấm phẩy cuối dòng, độ rộng thụt lề 2 spaces).
*  **Husky & lint-staged:**
    *   *Nhiệm vụ:* Hook git tự động. **Husky là cơ chế hook DUY NHẤT** của `05-coding` (`DEC-2026-0806-githooks-husky-single`) — `core.hooksPath` trỏ `.husky/_`; `.githooks/` chỉ còn giữ định nghĩa convention.
    *   *Quy tắc:* `pre-commit` chạy ESLint + Prettier trên staged file. Hai shim `commit-msg` và `pre-push` gọi `validate-commit.sh` / `validate-branch.sh` — **đang được thực thi thật**, tên branch hoặc commit message sai định dạng là bị chặn.
    *   Branch và commit **không dùng mã ticket** (`DEC-2026-0727-drop-issue-code`).
*  **Vitest:** Unit test cho hàm logic độc lập (utils, custom hooks).
*  **Playwright:** kiểm thử End-to-End mô phỏng hành vi người chơi trên trình duyệt.

### C. Cổng chất lượng phải chạy trước khi báo xong (G-CHECK)

| Phạm vi thay đổi | Lệnh bắt buộc |
| :--- | :--- |
| `05-coding/frontend/` | `pnpm check` — gộp typecheck + lint + vitest |
| `05-coding/backend/` | `./mvnw verify` — gồm Spotless, Checkstyle, SpotBugs, JaCoCo ≥ 80%, Modulith `verify()` |
| Có thay đổi luồng người dùng | `pnpm e2e` (Playwright) |

**Báo PASS không kèm output lệnh thì không tính.** Đây là ràng buộc quy trình, không phải khuyến nghị —
`CLAUDE.md` mục Rules.
