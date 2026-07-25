# 📋 03-bd: Thiết Kế Cơ Bản Hệ Thống (Basic Design)

Thư mục này chứa các tài liệu đặc tả thiết kế cơ bản, sơ đồ cơ sở dữ liệu và cấu hình kiến trúc hạ tầng cho dự án **NestGame v2**.

---

## 📂 Danh mục và Vai trò của từng thư mục/tệp tin

### 1. `database/`
*   **[database.md](file:///d:/prj_nestgameV2/03-bd/database/database.md):**
    *   *Vai trò:* Định nghĩa chi tiết Schema cơ sở dữ liệu PostgreSQL (các bảng, trường thông tin, khóa ngoại, kiểu dữ liệu, index và cơ chế Range Partitioning cho lịch sử chơi game).
    *   *Mục đích:* Là blueprint để viết các file SQL Migrations (Flyway/Liquibase) khởi tạo database.

### 2. `architecture/`
*   **[architecture.md](file:///d:/prj_nestgameV2/03-bd/architecture/architecture.md):**
    *   *Vai trò:* Mô tả cấu trúc giao tiếp giữa các modules thông qua Spring Events (bất đồng bộ) kết hợp mẫu thiết kế Transactional Outbox Pattern để đồng bộ trạng thái ổn định sang hệ thống khác.
    *   *Mục đích:* Hướng dẫn cách xử lý logic nghiệp vụ phân rã lỏng (loose coupling) tránh gây nghẽn giao dịch.

### 3. `security/`
*   **[security.md](file:///d:/prj_nestgameV2/03-bd/security/security.md):**
    *   *Vai trò:* Thiết kế cơ chế bảo mật kết hợp Double Token (Access Token RAM / HTTP-Only Cookie Refresh Token) và cấu hình lớp lọc Spring Security Filter Chain bảo vệ các REST endpoints.
    *   *Mục đích:* Đảm bảo tính an toàn cho hệ thống IAM & Auth trước các cuộc tấn công đánh cắp phiên đăng nhập.

### 4. `storage/`
*   **[storage.md](file:///d:/prj_nestgameV2/03-bd/storage/storage.md):**
    *   *Vai trò:* Quy chuẩn lưu trữ file ROM game & Save State nhị phân trên MinIO/S3 (sử dụng Presigned URLs) kết hợp chiến lược lưu bộ nhớ đệm (caching strategy) trên Redis cho thông tin game và Leaderboards.
    *   *Mục đích:* Giúp tối ưu hóa băng thông tải file và tăng tốc truy vấn dữ liệu tĩnh.
