# Trang Quản Lý Người Dùng (Admin Users)

> Tách 2026-08-13 từ `admin_dashboard.md` cũ §3.2 — file gộp 6 tab, đã xoá sau khi tách. Yêu cầu chung của khu vực admin ở
> `admin_shell.md`; yêu cầu chung mọi màn ở `02-rd/screens/README.md` §3.

---

## 1. Cần hiển thị

- Danh sách người dùng **phân trang từ server**.
- Tìm kiếm theo **tên hoặc email**.
- Lọc theo **vai trò** và theo **trạng thái bị khoá**.

Mỗi người dùng xem được: định danh, email, vai trò, thời lượng chơi, trạng thái.

## 2. Hành động

| Hành động | Ràng buộc |
| :--- | :--- |
| **Đổi vai trò** | Hành động phá huỷ — xác nhận trước, sinh Audit Log |
| **Khoá / bỏ khoá tài khoản** | Hành động phá huỷ — xác nhận trước, sinh Audit Log |

Cả hai đều phá huỷ theo nghĩa: người bị tác động mất quyền truy cập ngay, và không có cách nào tự khôi phục.

## 3. Ràng buộc cần chốt khi thiết kế

- **Admin không được tự khoá chính mình**, và không được tự hạ vai trò của mình xuống mức không còn vào lại
  được khu vực admin. Cùng họ với ràng buộc chống tự thu hồi quyền ở `permissions.md`.
- **Thời lượng chơi hiển thị ở đây tính từ `play_history`** nên không bao gồm lượt chơi thử của khách —
  người dùng này lúc chưa đăng nhập chơi bao nhiêu cũng không vào cột đó
  (`DEC-2026-0813-guest-trial-play`).

## 4. Chính sách khoá tài khoản — chốt 2026-08-13

`DEC-2026-0813-user-ban-policy`. Ba mục treo trước đây đã quyết:

| Mục | Chốt |
| :--- | :--- |
| Lý do khoá | **Bắt buộc nhập**, ghi vào Audit Log **và** hiện cho chính người bị khoá khi họ đăng nhập (`user/auth_modal.md` §6 — câu này phải khác câu sai mật khẩu) |
| Thời hạn | **Vô thời hạn cho tới khi admin mở khoá.** Phase 1 không có khoá tạm theo hạn — thêm hạn là thêm một job hết hạn và một trạng thái nữa để test, đổi lấy thứ admin làm tay được |
| Xoá tài khoản | **Không có.** Admin chỉ khoá. Xoá kéo theo chính sách cho save state, bình luận và số liệu thống kê đã tính — chưa quyết thì không mở một thao tác không hoàn tác được |

Người bị khoá: **không đăng nhập được**, nội dung đã viết **giữ nguyên** (xoá là việc riêng ở
`moderation.md`). Khoá và mở khoá đều là hành động phá huỷ nhẹ → xác nhận trước, sinh Audit Log.
