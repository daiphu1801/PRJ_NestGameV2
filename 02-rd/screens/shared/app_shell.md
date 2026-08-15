# Khung Ứng Dụng Phía Người Chơi (App Shell)

Yêu cầu cho **thanh điều hướng và khung chung của mọi màn phía người chơi**. Các màn trong `user/` không
chép lại mục nào ở đây.

> Tách 2026-08-13 từ `02-rd/screens/user/home_discovery.md` §1.1 khi chia thư mục screens theo actor. Header
> xuất hiện ở mọi màn người chơi, nên đặc tả nó trong một màn cụ thể là bảo đảm sẽ lệch giữa các màn.
>
> Khu vực admin có khung riêng: `02-rd/screens/admin/admin_shell.md`. Yêu cầu chung cho mọi màn của cả hệ
> thống: `02-rd/screens/README.md` §3.

---

## 1. Floating Header

Thanh nổi bo tròn dạng kính cấp 1 — giá trị token ở `02-rd/screens/ui_ux_guidelines.md` §1. **Không viết
class hay hex thô trong tài liệu này.**

| Vị trí | Nội dung |
| :--- | :--- |
| Trái | Logo, phông chữ pixel (`Press Start 2P`) — chỉ chuỗi rất ngắn, theo `ui_ux_guidelines.md` §5 |
| Giữa | Điều hướng chính: **Kho game** · **Hệ máy** (sang `/systems`) · **Yêu thích** |
| Phải | Nút đổi ngôn ngữ · trạng thái đăng nhập |

**Không đặt tabs theo từng hệ máy.** Có 18 hệ máy (`req.md` mục B) nên tabs không chứa nổi và sẽ phải sửa
mỗi lần admin thêm hệ máy mới. Duyệt theo hệ máy đi qua `/systems`
(`user/systems_browse.md`).

## 2. Trạng thái đăng nhập

| Trạng thái | Hiển thị |
| :--- | :--- |
| Đã đăng nhập | Avatar tròn + tên người dùng, mở menu (Hồ sơ · Yêu thích · Đăng xuất) |
| Chưa đăng nhập | Nút đăng nhập, mở `user/auth_modal.md` dạng modal — **không** rời màn đang xem |
| Đang chơi thử | Vẫn là nút đăng nhập; xem `user/game_playroom.md` §2.2 |

## 3. Đổi ngôn ngữ

Theo `02-rd/screens/README.md` §3.2 — đây là **một trong hai** chỗ đổi ngôn ngữ của hệ thống:

- **Ở đây:** đổi nhanh cho khách chưa đăng nhập, ghi cookie `NEXT_LOCALE`.
- **Ở `user/profile_settings.md`:** ghi `preferred_locale` của tài khoản, backend dùng để chọn template email.

Đổi ngôn ngữ phải **giữ nguyên trang đang xem**, chỉ đổi locale segment của URL — không đá người dùng về
trang chủ.

## 4. Tìm kiếm toàn cục và footer — chốt 2026-08-13

### 4.1 Ô tìm kiếm ở header

**Có**, ở mọi màn người chơi **trừ trang chủ** (trang chủ đã có thanh tìm kiếm lớn ngay trên lưới game,
`user/home_discovery.md` §2) và **trừ `user/game_playroom`** (màn chơi chiếm trọn chiều cao, header thu gọn
tối đa).

- Gõ và Enter thì **điều hướng về trang chủ với `?q=`** — không dựng thêm route kết quả tìm kiếm riêng.
  Trang chủ **là** kho game; hai trang kết quả cho một truy vấn là hai chỗ phải sửa mỗi lần đổi thẻ game.
- Dưới mốc khung nhìn hẹp: thu gọn thành **một nút mở ô tìm kiếm**, không cắt bỏ chức năng
  (`02-rd/screens/README.md` §3.3).
- Debounce và gợi ý dùng chung cơ chế với ô ở trang chủ — một hành vi, không hai.

### 4.2 Footer

**Có**, tối giản một dải: logo, dòng bản quyền, liên kết tĩnh (Giới thiệu · Điều khoản · Liên hệ) và nút đổi
ngôn ngữ thứ hai.

- **Không hiện ở `user/game_playroom`** — màn đó dùng trọn chiều cao khung nhìn.
- Các trang tĩnh chưa có nội dung thì **chưa đặt liên kết**, không để liên kết dẫn tới trang trống.
