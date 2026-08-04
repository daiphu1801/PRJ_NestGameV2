# Yêu Cầu Thiết Lập Môi Trường & Công Cụ (Environment & Tooling)

Tài liệu này đặc tả các yêu cầu cài đặt phần mềm hạ tầng cần thiết cho việc phát triển cục bộ và các quy chuẩn chất lượng code tự động (QA Tooling).

---

## 1. Môi trường Phát triển (Development Stack)

*  **Bộ cài đặt Java:** SDK **Java 21 (LTS)** (Eclipse Temurin hoặc GraalVM) - Hỗ trợ tốt nhất cho Virtual Threads. Spring Boot 4 chỉ yêu cầu tối thiểu JDK 17, dự án chốt **21 LTS** để dùng Virtual Threads mà không cần preview flag. Compile target `<release>21</release>`.
*  **Framework Backend:** **Spring Boot 4.0.x** (nền Spring Framework 7, Jakarta EE 11, Spring Security 7). Không dùng nhánh 3.x.
*  **Node.js:** Phiên bản LTS mới nhất (v20 hoặc v22) để chạy runtime Next.js.
*  **Docker & Docker Desktop:** Sử dụng để khởi chạy nhanh các dịch vụ hạ tầng thông qua file `docker-compose.yml` ở thư mục gốc:
    *   **PostgreSQL 16:** Hệ quản trị cơ sở dữ liệu quan hệ chính (Cổng mặc định: `5432`).
    *   **Redis 7:** Bộ nhớ đệm, lưu trữ Leaderboards và quản lý khóa phân tán Redisson (Cổng mặc định: `6379`).
    *   **MinIO:** Dịch vụ giả lập AWS S3 phục vụ lưu trữ file ROM game và các file Save State cục bộ (Cổng điều khiển API: `9000`, Cổng Web Console: `9001`).
*  **Build Tool:** Maven 3.9+ hoặc Gradle 8+.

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

### B. Frontend (TypeScript/Next.js)
*  **ESLint:**
    *   *Nhiệm vụ:* Kiểm tra lỗi cú pháp, phát hiện biến không sử dụng, cảnh báo import chéo tầng kiến trúc FSD vi phạm quy tắc (`eslint-plugin-boundaries`).
*  **Prettier:**
    *   *Nhiệm vụ:* Ép buộc định dạng code thống nhất (dấu nháy đơn, dấu chấm phẩy cuối dòng, độ rộng thụt lề 2 spaces).
*  **Husky & lint-staged:**
    *   *Nhiệm vụ:* Kích hoạt các hooks tự động trước khi commit (`Pre-commit hook`).
    *   *Quy tắc:* Tự động chạy ESLint và Prettier kiểm tra chỉ trên các file có thay đổi (staged files) trước khi cho phép lưu lịch sử `git commit`.
*  **Vitest:** Framework chạy Unit Test nhanh cho các hàm logic độc lập (Utils, Custom Hooks).
*  **Playwright:** Viết kịch bản kiểm thử End-to-End (E2E) tự động mô phỏng hành vi của người chơi trên trình duyệt.
