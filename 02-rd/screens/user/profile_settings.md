# Màn Hình Cá Nhân & Cấu Hình (Profile & Settings)

Đặc tả **yêu cầu** cho trang cài đặt tài khoản của người dùng: hồ sơ, bảo mật, tài khoản liên kết, ngôn ngữ
và sơ đồ gán phím chơi game.

> **Cập nhật 2026-08-13 (đợt 4).** Bổ sung bốn khối `req.md` mục A đòi mà bản cũ không có: **form đổi mật
> khẩu**, **bảng tài khoản liên kết**, **Bio**, **ngôn ngữ ưa thích** — cộng giới hạn file avatar và cách
> xử lý phím trùng. Yêu cầu chung (trạng thái, i18n, thiết bị, hiệu năng) ở `02-rd/screens/README.md` §3.

---

## 1. Bốn khối của trang

Một trang, chia khối rõ ràng (tab hay cuộn dọc là việc của BD). Trang **cần đăng nhập** — khách vào thẳng
`/settings` thì gặp 401 (`shared/error_pages.md` §2), không phải trang trắng.

| Khối | Nội dung | Nguồn |
| :--- | :--- | :--- |
| §2 Hồ sơ | Avatar · tên người dùng · Bio · ngôn ngữ ưa thích | `req.md` mục A, mục G |
| §3 Bảo mật | Đổi / đặt mật khẩu · các thiết bị đang đăng nhập | `req.md` mục A |
| §4 Tài khoản liên kết | Bảng provider + Link/Unlink | `req.md` mục A |
| §5 Cấu hình phím | Ma trận gán phím tay cầm | `req.md` mục A |

---

## 2. Hồ sơ

### 2.1 Avatar

- Khung tròn lớn; di chuột vào hiện lớp phủ kèm biểu tượng máy ảnh. Bấm vào mở modal kéo thả ảnh, **crop
  hình tròn** trước khi upload lên bucket `nestgame-avatars` (`req.md` mục A).
- **Giới hạn phải nói trước khi người dùng chọn file**, không phải sau khi upload thất bại:

  | Ràng buộc | Giá trị |
  | :--- | :--- |
  | Dung lượng | Tối đa **2 MB** |
  | Định dạng nhận | `jpg` · `png` · `webp` |
  | Định dạng **từ chối** | `svg` (chứa script được — đây là bề mặt XSS, không phải kén chọn), `gif` động |
  | Kích thước tối thiểu | Cạnh ngắn ≥ 128px, nếu không ảnh crop ra sẽ vỡ |

- Ảnh cũ bị thay thì dọn khỏi bucket — không tích luỹ file mồ côi.
- Trong lúc upload: hiện tiến độ; hỏng giữa chừng thì **giữ nguyên avatar cũ**, không để trống.

### 2.2 Tên người dùng và Bio

| Trường | Ràng buộc |
| :--- | :--- |
| Tên người dùng | 3-20 ký tự, chữ thường / số / `_`, duy nhất không phân biệt hoa thường (cùng luật với `user/auth_modal.md` §2). Đổi được, **tối đa 1 lần / 30 ngày** |
| Bio | Tối đa **300 ký tự**, văn bản thuần. Hiện số ký tự còn lại |

Hai ràng buộc về Bio, cùng lý do:

- **Không render HTML và không tự động biến URL thành liên kết.** Bio hiển thị công khai kèm bình luận
  (`user/game_detail.md` §4.2), nên nó là bề mặt spam và XSS y hệt nội dung bình luận. Nội dung đi qua
  sanitizer ở server (`req.md` mục D).
- **Đổi tên người dùng giới hạn tần suất** vì tên hiển thị cạnh mọi bình luận cũ; đổi liên tục là cách né
  trách nhiệm cho nội dung đã viết.

### 2.3 Ngôn ngữ ưa thích

Đây là **một trong hai** chỗ đổi ngôn ngữ của hệ thống (`README.md` §3.2):

- Ghi xuống `preferred_locale` của tài khoản (`req.md` mục G). Backend dùng giá trị này để chọn template
  **email** — khác với nút ở header chỉ ghi cookie `NEXT_LOCALE` cho phiên hiện tại.
- Đổi ở đây phải đổi luôn ngôn ngữ đang hiển thị, không đợi lần đăng nhập sau.
- Phải nói rõ tác dụng: "ngôn ngữ của giao diện và **email** hệ thống gửi cho bạn". Không nói thì không ai
  hiểu vì sao có hai chỗ đổi ngôn ngữ.

---

## 3. Bảo mật

### 3.1 Đổi mật khẩu

Ba ô: **mật khẩu hiện tại** · **mật khẩu mới** · **nhập lại mật khẩu mới**. Ràng buộc mật khẩu mới giống
đăng ký (`user/auth_modal.md` §2: ≥ 8 ký tự, có chữ và số, ≤ 72 byte).

| Yêu cầu | Chi tiết |
| :--- | :--- |
| Bắt buộc nhập mật khẩu hiện tại | Chặn người ngồi vào máy đang mở sẵn phiên đổi mật khẩu chiếm tài khoản |
| Mật khẩu mới trùng mật khẩu cũ | Từ chối, nói rõ lý do |
| Đổi thành công | **Thu hồi refresh token của mọi thiết bị khác** (`jwt:blacklist:{jti}`, `req.md` mục A) và **giữ nguyên phiên hiện tại**. Màn hình nói rõ "các thiết bị khác đã bị đăng xuất" |
| Sai mật khẩu hiện tại | Đếm vào cùng ngưỡng rate limit đăng nhập (`auth_modal.md` §7) |

### 3.2 Tài khoản chưa có mật khẩu

Người đăng ký bằng Google có `password_hash = NULL` (`req.md` mục A, nhánh c). Với họ, khối này đổi thành
**"Đặt mật khẩu"**: không hỏi mật khẩu hiện tại, chỉ mật khẩu mới + nhập lại.

Không ẩn khối đi. Ẩn thì người dùng chỉ có Google mãi mãi không có đường tự đặt mật khẩu, và §4 sẽ khoá luôn
việc gỡ liên kết.

### 3.3 Thiết bị đang đăng nhập

Danh sách phiên còn hiệu lực (thiết bị / trình duyệt, lần hoạt động gần nhất, phiên hiện tại được đánh dấu),
kèm nút **đăng xuất khỏi thiết bị đó** và **đăng xuất tất cả**. Đây là đường duy nhất người dùng tự cắt một
phiên bị chiếm mà không phải đổi mật khẩu.

---

## 4. Tài khoản liên kết

Bảng theo `req.md` mục A. Phase 1 chỉ một dòng — Google (`DEC-2026-0813-oauth-google-only`) — nhưng phải
trình bày dạng **bảng nhiều dòng**, vì thêm provider về sau là việc cấu hình.

| Cột | Nội dung |
| :--- | :--- |
| Provider | Tên + logo |
| Trạng thái | Đã liên kết (kèm email của provider và ngày liên kết) / Chưa liên kết |
| Hành động | **Liên kết** hoặc **Gỡ liên kết** |

Bốn ràng buộc:

- **Luôn còn ít nhất một cách đăng nhập** (`req.md` mục A). Tài khoản chỉ có Google và chưa đặt mật khẩu thì
  nút Gỡ liên kết **vô hiệu hoá kèm lý do** và kèm lối sang §3.2 — không cho bấm rồi mới báo lỗi.
- **Gỡ liên kết là hành động phá huỷ** → xác nhận trước, nói rõ hệ quả (lần sau không đăng nhập bằng Google
  được nữa).
- **Liên kết mà email của provider đã thuộc tài khoản khác** → từ chối, đúng luật xung đột email
  (`DEC-2026-0726-oauth-email-conflict`). Không âm thầm gộp hai tài khoản.
- Liên kết và gỡ liên kết đều **gửi email thông báo** cho chủ tài khoản. Đây là thay đổi cách đăng nhập; im
  lặng thì người bị chiếm tài khoản không có tín hiệu nào.

Đây là đích đến của luồng 409 ở `user/auth_modal.md` §5 — người dùng bị từ chối tự liên kết lúc đăng nhập
Google sẽ được chỉ tới đúng khối này.

---

## 5. Ma trận gán phím (Keybinding)

Mô phỏng tay cầm retro lồng kính hoặc sơ đồ phím ảo.

- **Danh sách phím:** điều hướng (Up, Down, Left, Right) và hành động (A, B, Select, Start).
- **Luồng gán:** bấm vào ô một nút ảo → ô chuyển trạng thái chờ kèm chữ "Nhấn phím..." → người dùng nhấn
  phím thật → hệ thống ghi mã phím, hiện nhãn phím mới, kết thúc trạng thái chờ.
- **Lưu tự động** xuống database dạng JSON gắn với tài khoản, để đồng bộ sang thiết bị khác (`req.md` mục A).
- **Khôi phục mặc định** bằng một nút.

Ba nhánh bản cũ không có:

| Tình huống | Yêu cầu |
| :--- | :--- |
| **Phím đã gán cho nút khác** | Nói rõ đang trùng với nút nào và hỏi có **hoán đổi** hai nút không. Không âm thầm ghi đè để lại một nút không có phím |
| **Phím hệ thống** (`F5`, `Escape`, `Tab`, tổ hợp có `Ctrl`/`Alt`/`Cmd`) | Từ chối gán, nói rõ lý do. `Escape` đã dành cho thoát fullscreen và xác nhận thoát ở `user/game_playroom.md`; nuốt `F5` thì người dùng không tải lại trang được |
| **Chưa gán đủ phím** | Nút bỏ trống hiển thị rõ là trống; màn chơi game dùng mặc định cho nút đó thay vì không nhận phím |

Trạng thái chờ phím phải **thoát được bằng chuột** — người dùng đang kẹt ở đó mà mọi phím đều bị bắt.

---

## 6. Trạng thái và phản hồi

| Tình huống | Yêu cầu |
| :--- | :--- |
| Lưu thành công | Phản hồi rõ ở **đúng khối vừa sửa**, không phải một toast chung chung ở góc màn |
| Lưu thất bại | Giữ nguyên giá trị người dùng vừa nhập, cho thử lại. Không hoàn về giá trị cũ mà không báo |
| Rời trang khi còn thay đổi chưa lưu | Cảnh báo trước khi rời — trừ khối gán phím, khối đó lưu tự động |
| Tên người dùng đã có người dùng | Báo ngay tại ô, kèm gợi ý còn bao lâu mới đổi tên được lần nữa nếu đang bị giới hạn |

---

## 7. Điều hướng

| Từ đâu | Điều kiện |
| :--- | :--- |
| Menu avatar ở header (`shared/app_shell.md` §2) | Đã đăng nhập |
| Khối giải thích lỗi 409 sau khi đăng nhập Google (`auth_modal.md` §5) | Đã đăng nhập bằng mật khẩu |
| Nút Save/Load bị vô hiệu hoá lúc chơi thử | Sau khi đăng nhập |
