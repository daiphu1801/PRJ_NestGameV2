# Trang Cấu Hình Phân Quyền (Admin Permissions / RBAC Matrix)

> Tách 2026-08-13 từ `admin_dashboard.md` cũ §3.5 — file gộp 6 tab, đã xoá sau khi tách. Yêu cầu chung của khu vực admin ở
> `admin_shell.md`; yêu cầu chung mọi màn ở `02-rd/screens/README.md` §3.

---

## 1. Ma trận Chức năng × Hành động

Chuyển được giữa các vai trò (`ROLE_USER`, `ROLE_ADMIN`).

- Dòng — 8 chức năng: `USER_PROFILE`, `USER_MANAGEMENT`, `GAME_CATALOG`, `SAVE_STATE`, `COMMENT`,
  `TOURNAMENT`, `ADMIN_DASHBOARD`, `AUDIT_LOG`.
- Cột — 4 hành động: `CREATE`, `READ`, `UPDATE`, `DELETE`.
- Mỗi ô là một công tắc bật/tắt quyền.

Đổi quyền **ghi xuống database ngay** và **sinh Audit Log**.

## 2. Chống tự khoá chính mình

Cần chặn admin tự thu hồi quyền của chính mình tới mức không còn vào lại được khu vực admin.

Đây là ràng buộc bắt buộc, không phải tiện dụng: mất quyền `ADMIN_DASHBOARD:READ` của vai trò mình đang giữ
là mất đường vào để sửa lại — phải can thiệp trực tiếp vào database mới cứu được.

Cùng họ với ràng buộc ở `users.md` §3 (không tự hạ vai trò của mình).

## 3. Độ trễ của Audit Log

Bản ghi audit của thao tác đổi quyền **ghi bất đồng bộ** (`DEC-2026-0803-audit-outbox-async`), nên nó có thể
chưa xuất hiện ngay ở trang Nhật ký. Quyền thì đã đổi thật rồi. Xem `audit_logs.md` §3.

Đừng để hai thứ này trông giống nhau: **quyền đổi ngay, bản ghi audit thì có thể chậm.**

## 4. Tĩnh hay động — chốt 2026-08-13

`DEC-2026-0813-rbac-dynamic-roles`. Mâu thuẫn giữa §1 (2 vai trò, 8 chức năng cố định) và `req.md` mục A2
(quản lý động Roles / Functions / Actions) giải quyết bằng cách **cắt theo đúng chỗ nó có nghĩa**:

| Đối tượng | Trên giao diện | Vì sao |
| :--- | :--- | :--- |
| **Role** | **Thêm · sửa tên · xoá · gán quyền** | Vai trò là khái niệm nghiệp vụ thuần, thêm một vai trò mới không cần đụng code |
| **Function**, **Action** | **Chỉ đọc**, sinh từ seed | Mỗi `FUNCTION:ACTION` phải có `@PreAuthorize` tương ứng trong code mới có tác dụng. Cho admin tự thêm là tạo ra một quyền không cửa nào kiểm — một ô tick không làm gì cả, tệ hơn là không có nó vì nó trông như đã cấp quyền |

Ma trận vì thế **động theo chiều vai trò** (thêm vai trò là thêm một tab / một cột chọn), **cố định theo
chiều chức năng** (8 chức năng × 4 hành động, khớp code).

Hai ràng buộc khi xoá:

- **Không xoá được Role đang có người dùng.** Chặn kèm số người đang giữ vai trò đó, và yêu cầu chuyển họ
  sang vai trò khác trước.
- **Không xoá được `ROLE_USER` và `ROLE_ADMIN`** — hai vai trò hệ thống, mất là hỏng cả luồng đăng ký lẫn
  đường vào khu vực admin. Cùng họ với ràng buộc chống tự khoá ở §2.
