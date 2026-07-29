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

### 5. `screens/`
*   **[screens/README.md](screens/README.md):** hợp đồng nội dung + luật phân chia hai trục.
*   `screens/<màn>.md` — thiết kế cơ bản **theo màn hình**: vùng layout, danh mục thành phần,
    trạng thái màn, API tiêu thụ (chỉ liệt kê + link), điều hướng, quyền truy cập.
    *Chưa có file nào — viết khi màn đó sắp được dựng.*

---

## 🧭 Hai trục tài liệu

| Trục | Thư mục | Đơn vị | Ai đọc |
| :--- | :--- | :--- | :--- |
| **Bounded Context** (backend) | `architecture/` · `database/` · `security/` · `storage/` | 1 module: `iam`, `catalog`, `savestate`, `interaction`, `tournament` | Người viết backend |
| **Màn hình** (frontend) | `screens/` | 1 màn: `home_discovery`, `auth_modal`, … | Người dựng frontend |

Vì sao hai trục: backend cắt theo ranh giới nghiệp vụ, nhưng **một màn hình thường chạm nhiều
Bounded Context** (`game_playroom` cần `catalog` + `savestate` + `interaction`) nên không cắt màn
theo BC được.

**Luật cứng để không sinh drift:**
1. Hợp đồng API định nghĩa đúng **một chỗ**: `04-dd/api/<module>.md`. `screens/` chỉ liệt kê + link.
2. **Không có** schema DB / logic backend / cơ chế bảo mật trong `screens/` — chúng thuộc 4 thư mục kia.
3. **Cùng slug xuyên tầng**: `home_discovery.md` xuất hiện ở `02-rd/screens/`, `03-bd/screens/`,
   `04-dd/screens/`. `grep home_discovery` phải ra cả chuỗi.

Chi tiết: [screens/README.md](screens/README.md).
