## 6. Đặc tả REST API Endpoints Chính (API Contract Overview)

Dưới đây là danh sách các endpoint REST API cốt lõi của hệ thống, được nhóm theo module. Tất cả endpoint đều sử dụng tiền tố `/api/v1`.

### Quy ước chung về Đa ngôn ngữ (i18n Contract)

| Quy ước | Nội dung |
| :--- | :--- |
| **Header yêu cầu** | Client gửi `Accept-Language: vi` hoặc `en` trên mọi request. Thiếu header → Backend mặc định `vi` |
| **Thông báo lỗi** | Backend **chỉ** trả `error.code` (mã máy đọc). Trường `error.message` là chuỗi tiếng Anh **dành cho log/debug**, Frontend **không được** hiển thị trực tiếp cho người dùng — phải map `code` sang bản dịch trong `messages/{locale}.json` |
| **Dữ liệu danh mục** | Các endpoint `/categories`, `/systems` và các response nhúng chúng trả về `displayName` **đã dịch** theo `Accept-Language`, fallback về bản gốc (`vi`) nếu thiếu bản dịch |
| **Dữ liệu game** | `title` luôn là bản gốc (danh từ riêng). `description` chưa đa ngôn ngữ ở Phase 1–2 |
| **Email hệ thống** | Backend tự chọn template theo `iam.users.preferred_locale`, **không** theo header của request (email có thể gửi từ tiến trình nền không có request context) |

> **Vì sao Backend không dịch thông báo lỗi:** giữ Backend hoàn toàn không biết gì về ngôn ngữ. Thêm một ngôn ngữ mới chỉ cần thêm file JSON ở Frontend, không phải deploy lại Backend. Đổi lại, Frontend bắt buộc phải có bản dịch cho **mọi** `ErrorCode` — cần test tự động đối chiếu enum `ErrorCode` với file dịch để bảo đảm điều này.

### A. Module IAM & Auth

| Phương thức | Endpoint | Xác thực | Mô tả |
| :--- | :--- | :---: | :--- |
| `POST` | `/auth/register` | | Đăng ký tài khoản mới (email + mật khẩu) |
| `POST` | `/auth/login` | | Đăng nhập, trả về Access Token (body) + Refresh Token (cookie) |
| `GET` | `/auth/oauth/{provider}/authorize` | | Khởi tạo luồng OAuth2: sinh `state` + `code_challenge` (PKCE S256), lưu Redis TTL 10 phút, trả URL redirect tới provider |
| `POST` | `/auth/oauth/{provider}/callback` | | Hoàn tất OAuth2. Verify `state` → đổi code lấy token → xử lý 3 nhánh (xem BD §3b). Nhánh (b) trả **409 `EMAIL_ALREADY_REGISTERED`** |
| `POST` | `/auth/refresh` | Cookie | Gia hạn Access Token bằng Refresh Token cookie |
| `POST` | `/auth/logout` | JWT | Đăng xuất, thu hồi Refresh Token |
| `POST` | `/auth/forgot-password` | | Gửi mã OTP 6 chữ số qua email |
| `POST` | `/auth/reset-password` | | Xác thực OTP và đặt mật khẩu mới |
| `GET` | `/users/me` | JWT | Lấy thông tin hồ sơ cá nhân người dùng hiện tại |
| `PUT` | `/users/me` | JWT | Cập nhật display name, bio, keybinding, `preferredLocale` |
| `PUT` | `/users/me/avatar` | JWT | Upload ảnh đại diện lên S3 |
| `GET` | `/users/me/social-accounts` | JWT | Danh sách provider đã liên kết (kèm `linkedAt`, không trả `providerUserId`) |
| `GET` | `/users/me/social-accounts/{provider}/authorize` | JWT | Khởi tạo luồng liên kết tài khoản **từ trạng thái đã đăng nhập** |
| `POST` | `/users/me/social-accounts/{provider}/callback` | JWT | Hoàn tất liên kết vào user hiện tại. Đã liên kết với user khác → **409 `SOCIAL_ACCOUNT_ALREADY_LINKED`** |
| `DELETE` | `/users/me/social-accounts/{provider}` | JWT | Hủy liên kết. Nếu là phương thức đăng nhập cuối cùng → **409 `LAST_AUTH_METHOD`** |

### B. Module Game Catalog

| Phương thức | Endpoint | Xác thực | Mô tả |
| :--- | :--- | :---: | :--- |
| `GET` | `/games` | | Danh sách game phân trang (hỗ trợ filter theo system, category, search) |
| `GET` | `/games/featured` | | Danh sách game nổi bật (cached) |
| `GET` | `/games/{id}` | | Chi tiết một game (metadata + presigned ROM URL nếu đã xác thực) |
| `POST` | `/games` | Admin | Thêm game mới (upload ROM + metadata) |
| `PUT` | `/games/{id}` | Admin | Cập nhật metadata game |
| `DELETE` | `/games/{id}` | Admin | Xóa game và file ROM trên S3 |
| `PATCH` | `/games/{id}/featured` | Admin | Bật/tắt game nổi bật |
| `GET` | `/systems` | | Danh sách hệ máy |
| `GET` | `/categories` | | Danh sách thể loại |

### C. Module Save State

| Phương thức | Endpoint | Xác thực | Mô tả |
| :--- | :--- | :---: | :--- |
| `GET` | `/save-states/games/{gameId}` | JWT | Danh sách 5 slots Save State của user cho game này |
| `POST` | `/save-states` | JWT | Tạo/ghi đè Save State (gửi stateData + thumbnail + slotIndex) |
| `GET` | `/save-states/{id}/download` | JWT | Tải file Save State (trả về presigned URL từ S3) |
| `DELETE` | `/save-states/{id}` | JWT | Xóa một Save State |

### D. Module Interaction

| Phương thức | Endpoint | Xác thực | Mô tả |
| :--- | :--- | :---: | :--- |
| `GET` | `/games/{gameId}/comments` | | Danh sách bình luận của game (phân trang) |
| `POST` | `/games/{gameId}/comments` | JWT | Đăng bình luận mới (qua Jsoup sanitize) |
| `DELETE` | `/comments/{id}` | JWT | Xóa bình luận (tự xóa hoặc Admin kiểm duyệt) |
| `POST` | `/games/{gameId}/ratings` | JWT | Chấm điểm game (1-5 sao, mỗi user chỉ 1 lần/game) |
| `GET` | `/users/me/history` | JWT | Lịch sử chơi game của người dùng |
| `POST` | `/games/{gameId}/favorites` | JWT | Thêm game yêu thích |
| `DELETE` | `/games/{gameId}/favorites` | JWT | Bỏ game yêu thích |

### E. Module Tournament

| Phương thức | Endpoint | Xác thực | Mô tả |
| :--- | :--- | :---: | :--- |
| `GET` | `/tournaments` | | Danh sách giải đấu (phân trang, filter theo status) |
| `GET` | `/tournaments/{id}` | | Chi tiết giải đấu (bao gồm sơ đồ nhánh đấu) |
| `POST` | `/tournaments` | Admin | Tạo giải đấu mới |
| `POST` | `/tournaments/{id}/join` | JWT | Đăng ký tham gia giải đấu |
| `PUT` | `/tournaments/{id}` | Admin | Cập nhật thông tin giải đấu |

### F. Module Admin & Phân quyền

| Phương thức | Endpoint | Xác thực | Mô tả |
| :--- | :--- | :---: | :--- |
| `GET` | `/admin/dashboard` | Admin | Thống kê tổng quan (users, games, lượt chơi) |
| `GET` | `/admin/users` | Admin | Danh sách người dùng (phân trang, tìm kiếm) |
| `PUT` | `/admin/users/{id}/ban` | Admin | Cấm/mở cấm tài khoản |
| `PUT` | `/admin/users/{id}/role` | Admin | Thay đổi vai trò người dùng |
| `GET` | `/admin/audit-logs` | Admin | Xem nhật ký hoạt động admin (phân trang) |
| `GET` | `/admin/roles` | Admin | Danh sách tất cả vai trò trong hệ thống |
| `POST` | `/admin/roles` | Admin | Tạo vai trò mới (ví dụ: ROLE_MODERATOR) |
| `PUT` | `/admin/roles/{id}` | Admin | Cập nhật tên vai trò |
| `DELETE` | `/admin/roles/{id}` | Admin | Xóa vai trò (chỉ khi không có user nào đang giữ) |
| `GET` | `/admin/roles/{id}/permissions` | Admin | Lấy ma trận quyền Function-Action của 1 vai trò |
| `PUT` | `/admin/roles/{id}/permissions` | Admin | Cập nhật toàn bộ quyền Function-Action cho 1 vai trò |
| `GET` | `/admin/functions` | Admin | Danh sách các Function (tài nguyên hệ thống) |
| `POST` | `/admin/functions` | Admin | Tạo Function mới khi bổ sung module nghiệp vụ |

**Quản lý Game & ROM** (bổ sung 2026-08-03 — tab Game & ROM của `03-bd/screens/admin_dashboard.md` trước
đó không có endpoint nào đỡ):

| Phương thức | Endpoint | Xác thực | Mô tả |
| :--- | :--- | :---: | :--- |
| `GET` | `/admin/games` | Admin | Danh sách game góc nhìn admin (phân trang, tìm kiếm, lọc hệ máy / trạng thái ROM). Khác `GET /games` công khai: trả cả game chưa publish và trạng thái ROM |
| `PUT` | `/admin/games/{id}` | Admin | Sửa thông tin game (tên, mô tả, hệ máy, ảnh bìa) |
| `DELETE` | `/admin/games/{id}` | Admin | **Soft-delete** game (`DEC-2026-0805-game-soft-delete-retention`). Phát `GameSoftDeletedEvent` qua Outbox: worker dọn ROM + thumbnail trên S3 ngay, **save state giữ 30 ngày**. Không xoá cứng |
| `POST` | `/admin/games/{id}/restore` | Admin | Khôi phục game đã soft-delete, **chỉ trong 30 ngày**. Game và save state hoạt động lại bình thường; ROM phải upload lại vì đã bị dọn. Quá 30 ngày phải trả lỗi, không phục hồi một game không còn save state một cách im lặng |
| `POST` | `/admin/games/{id}/rom` | Admin | Tải lên ROM cho game (multipart). Lưu vào bucket `nestgame-roms`, private |
| `PUT` | `/admin/games/{id}/featured` | Admin | Bật/tắt cờ "nổi bật". Đảo được nên không cần xác nhận ở UI |

**Kiểm duyệt bình luận** (bổ sung 2026-08-03 — cùng lý do trên):

| Phương thức | Endpoint | Xác thực | Mô tả |
| :--- | :--- | :---: | :--- |
| `GET` | `/admin/comments/reported` | Admin | Bình luận bị báo cáo (phân trang). Trả kèm lý do báo cáo và số lần bị báo cáo |
| `PUT` | `/admin/comments/{id}/approve` | Admin | Duyệt: giữ bình luận, đóng các báo cáo liên quan |
| `DELETE` | `/admin/comments/{id}` | Admin | Xoá bình luận kèm cảnh báo người viết |

> **Quyền chi tiết từng endpoint** (`USER_MANAGEMENT:UPDATE`, `GAME_CATALOG:DELETE`, `COMMENT:UPDATE`…)
> xem `03-bd/screens/admin_dashboard.md` §7. Cột "Xác thực" ở trên chỉ nói cần vai trò admin; quyền thật
> resolve theo `FUNCTION:ACTION` từ database.
>
> **Mọi endpoint mutation trong mục F sinh Audit Log** qua Transactional Outbox
> (`DEC-2026-0803-audit-outbox-async`, cơ chế ở `03-bd/architecture/architecture.md` §3.B). Bản ghi audit
> **eventually consistent** — response của mutation **không** chứa bản ghi audit đã hoàn tất.
>
> Hợp đồng chi tiết (request, response, mã lỗi) của mục F **chưa viết**: Admin thuộc Phase 2, Phase 1
> chưa xây (`06-plan/DOC_FIX_PLAN.md` B2.2). Bảng trên là catalog để BD đối chiếu, không phải hợp đồng
> đầy đủ.

---