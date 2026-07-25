## 📡 6. Đặc tả REST API Endpoints Chính (API Contract Overview)

Dưới đây là danh sách các endpoint REST API cốt lõi của hệ thống, được nhóm theo module. Tất cả endpoint đều sử dụng tiền tố `/api/v1`.

### A. Module IAM & Auth

| Phương thức | Endpoint | Xác thực | Mô tả |
| :--- | :--- | :---: | :--- |
| `POST` | `/auth/register` | ❌ | Đăng ký tài khoản mới (email + mật khẩu) |
| `POST` | `/auth/login` | ❌ | Đăng nhập, trả về Access Token (body) + Refresh Token (cookie) |
| `POST` | `/auth/oauth/{provider}` | ❌ | Đăng nhập OAuth2 (Google, Facebook, Github...) |
| `POST` | `/auth/refresh` | 🍪 Cookie | Gia hạn Access Token bằng Refresh Token cookie |
| `POST` | `/auth/logout` | ✅ JWT | Đăng xuất, thu hồi Refresh Token |
| `POST` | `/auth/forgot-password` | ❌ | Gửi mã OTP 6 chữ số qua email |
| `POST` | `/auth/reset-password` | ❌ | Xác thực OTP và đặt mật khẩu mới |
| `GET` | `/users/me` | ✅ JWT | Lấy thông tin hồ sơ cá nhân người dùng hiện tại |
| `PUT` | `/users/me` | ✅ JWT | Cập nhật display name, bio, keybinding |
| `PUT` | `/users/me/avatar` | ✅ JWT | Upload ảnh đại diện lên S3 |

### B. Module Game Catalog

| Phương thức | Endpoint | Xác thực | Mô tả |
| :--- | :--- | :---: | :--- |
| `GET` | `/games` | ❌ | Danh sách game phân trang (hỗ trợ filter theo system, category, search) |
| `GET` | `/games/featured` | ❌ | Danh sách game nổi bật (cached) |
| `GET` | `/games/{id}` | ❌ | Chi tiết một game (metadata + presigned ROM URL nếu đã xác thực) |
| `POST` | `/games` | ✅ Admin | Thêm game mới (upload ROM + metadata) |
| `PUT` | `/games/{id}` | ✅ Admin | Cập nhật metadata game |
| `DELETE` | `/games/{id}` | ✅ Admin | Xóa game và file ROM trên S3 |
| `PATCH` | `/games/{id}/featured` | ✅ Admin | Bật/tắt game nổi bật |
| `GET` | `/systems` | ❌ | Danh sách hệ máy |
| `GET` | `/categories` | ❌ | Danh sách thể loại |

### C. Module Save State

| Phương thức | Endpoint | Xác thực | Mô tả |
| :--- | :--- | :---: | :--- |
| `GET` | `/save-states/games/{gameId}` | ✅ JWT | Danh sách 5 slots Save State của user cho game này |
| `POST` | `/save-states` | ✅ JWT | Tạo/ghi đè Save State (gửi stateData + thumbnail + slotIndex) |
| `GET` | `/save-states/{id}/download` | ✅ JWT | Tải file Save State (trả về presigned URL từ S3) |
| `DELETE` | `/save-states/{id}` | ✅ JWT | Xóa một Save State |

### D. Module Interaction

| Phương thức | Endpoint | Xác thực | Mô tả |
| :--- | :--- | :---: | :--- |
| `GET` | `/games/{gameId}/comments` | ❌ | Danh sách bình luận của game (phân trang) |
| `POST` | `/games/{gameId}/comments` | ✅ JWT | Đăng bình luận mới (qua Jsoup sanitize) |
| `DELETE` | `/comments/{id}` | ✅ JWT | Xóa bình luận (tự xóa hoặc Admin kiểm duyệt) |
| `POST` | `/games/{gameId}/ratings` | ✅ JWT | Chấm điểm game (1-5 sao, mỗi user chỉ 1 lần/game) |
| `GET` | `/users/me/history` | ✅ JWT | Lịch sử chơi game của người dùng |
| `POST` | `/games/{gameId}/favorites` | ✅ JWT | Thêm game yêu thích |
| `DELETE` | `/games/{gameId}/favorites` | ✅ JWT | Bỏ game yêu thích |

### E. Module Tournament

| Phương thức | Endpoint | Xác thực | Mô tả |
| :--- | :--- | :---: | :--- |
| `GET` | `/tournaments` | ❌ | Danh sách giải đấu (phân trang, filter theo status) |
| `GET` | `/tournaments/{id}` | ❌ | Chi tiết giải đấu (bao gồm sơ đồ nhánh đấu) |
| `POST` | `/tournaments` | ✅ Admin | Tạo giải đấu mới |
| `POST` | `/tournaments/{id}/join` | ✅ JWT | Đăng ký tham gia giải đấu |
| `PUT` | `/tournaments/{id}` | ✅ Admin | Cập nhật thông tin giải đấu |

### F. Module Admin & Phân quyền

| Phương thức | Endpoint | Xác thực | Mô tả |
| :--- | :--- | :---: | :--- |
| `GET` | `/admin/dashboard` | ✅ Admin | Thống kê tổng quan (users, games, lượt chơi) |
| `GET` | `/admin/users` | ✅ Admin | Danh sách người dùng (phân trang, tìm kiếm) |
| `PUT` | `/admin/users/{id}/ban` | ✅ Admin | Cấm/mở cấm tài khoản |
| `PUT` | `/admin/users/{id}/role` | ✅ Admin | Thay đổi vai trò người dùng |
| `GET` | `/admin/audit-logs` | ✅ Admin | Xem nhật ký hoạt động admin (phân trang) |
| `GET` | `/admin/roles` | ✅ Admin | Danh sách tất cả vai trò trong hệ thống |
| `POST` | `/admin/roles` | ✅ Admin | Tạo vai trò mới (ví dụ: ROLE_MODERATOR) |
| `PUT` | `/admin/roles/{id}` | ✅ Admin | Cập nhật tên vai trò |
| `DELETE` | `/admin/roles/{id}` | ✅ Admin | Xóa vai trò (chỉ khi không có user nào đang giữ) |
| `GET` | `/admin/roles/{id}/permissions` | ✅ Admin | Lấy ma trận quyền Function-Action của 1 vai trò |
| `PUT` | `/admin/roles/{id}/permissions` | ✅ Admin | Cập nhật toàn bộ quyền Function-Action cho 1 vai trò |
| `GET` | `/admin/functions` | ✅ Admin | Danh sách các Function (tài nguyên hệ thống) |
| `POST` | `/admin/functions` | ✅ Admin | Tạo Function mới khi bổ sung module nghiệp vụ |

---