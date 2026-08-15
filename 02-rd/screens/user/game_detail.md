# Màn Chi Tiết Game (Game Detail)

Đặc tả **yêu cầu** cho trang chi tiết một game — nơi người dùng quyết định có chơi hay không, và nơi chứa
vùng Bình luận & Đánh giá.

> Tạo 2026-08-13. Nguồn: `req.md` mục B, Screen Spec (layout 2 cột) và `req.md` mục D, Screen Spec (khung bình luận). Yêu cầu chung
> (trạng thái, i18n, thiết bị, hiệu năng) ở `02-rd/screens/README.md` §3 — không chép lại ở đây.

---

## 1. Mục đích & phạm vi

Màn này trả lời một câu: **game này là gì và tôi có muốn chơi không.** Nó không phải màn chơi game
(`game_playroom`) và không phải màn quản trị game (`admin/games.md`).

Khung Bình luận & Đánh giá là **một vùng của màn này**, không phải màn riêng — `req.md` mục D, Screen Spec nói rõ "nằm dưới
màn chi tiết game".

---

## 2. Bố cục hai cột

Theo `req.md` mục B, Screen Spec:

| Cột | Cần gì |
| :--- | :--- |
| **Trái** | Ảnh bìa game · nút **"Chơi ngay"** cỡ lớn · nút **Yêu thích** · badge hệ máy · điểm đánh giá trung bình và số lượt đánh giá · lượt chơi |
| **Phải** | Mô tả game · thông tin hệ máy (tên, engine) · thể loại · carousel ảnh chụp màn hình · vùng Bình luận & Đánh giá (§4) |

Nút "Chơi ngay" là hành động chính của màn — phải nổi bật hơn mọi thứ khác và **không** bị đẩy xuống dưới
màn hình đầu tiên trên desktop.

---

## 3. Nút "Chơi ngay" — các nhánh phải xử lý

Bấm "Chơi ngay" là chỗ nhiều điều kiện gặp nhau. Cần đặc tả đủ:

| Tình huống | Yêu cầu |
| :--- | :--- |
| Bình thường | Điều hướng sang `game_playroom` của game này |
| **Chưa đăng nhập** | **Vẫn chơi được**, ở chế độ chơi thử giới hạn 5 phút (`DEC-2026-0813-guest-trial-play`). Nút phải nói rõ đây là chơi thử và giới hạn bao lâu **trước khi** người dùng bấm — không để họ phát hiện lúc bị dừng giữa game |
| Game đã bị soft-delete | Nút vô hiệu hoá + badge "Game tạm ngưng phát hành", như `favorites_history.md` §4. Không xoá màn, không 404 |
| Hệ máy chạy engine `flash` | Nói rõ **không lưu được tiến trình** ngay tại màn này, trước khi người dùng bỏ 2 tiếng vào game (`req.md` mục B) |
| ROM chưa upload | Nút vô hiệu hoá kèm lý do. Admin tạo được bản ghi game trước khi có ROM (`admin/games.md` §2) — nhưng game đó chưa publish được nên nhánh này chỉ gặp ở game đang nháp (`admin/games.md` §5) |

Nút **Yêu thích** dùng Optimistic Update như `favorites_history.md` §2, và **cần đăng nhập** — khách bấm
thì mời đăng nhập tại chỗ, không đá ra khỏi màn.

---

## 4. Vùng Bình luận & Đánh giá

Theo `req.md` mục D và `req.md` mục D, Screen Spec.

### 4.1 Đánh giá (Rating)

- Người dùng chọn **1-5 sao**. Một người **một đánh giá cho một game** — bấm lại là sửa, không tạo thêm.
- Điểm trung bình của game (`avg_rating`) cập nhật sau khi đánh giá. Cơ chế cập nhật là việc của backend
  (`req.md` mục D); yêu cầu ở màn này là: **số hiển thị không được mâu thuẫn với hành động vừa làm** — nếu
  điểm trung bình tính bất đồng bộ thì phải nói rõ trạng thái "đang cập nhật", không hiện số cũ như thể
  đó là số mới.
- Cần đăng nhập.

### 4.2 Bình luận

- Khung nhập hỗ trợ **markdown mỏng nhẹ**. Chỉ các thẻ định dạng an toàn được giữ lại — nội dung đi qua
  sanitizer ở server (`req.md` mục D).
- Danh sách bình luận **phân trang từ server**, mới nhất lên trên.
- Mỗi bình luận hiển thị: avatar, tên người dùng, **badge danh hiệu** (ví dụ *Top Player*, *Admin*), thời
  điểm viết (định dạng theo locale), nội dung.
- Nút **Xoá** hiện cho **chủ bình luận** (xoá bình luận của mình) hoặc **`ROLE_ADMIN`** (xoá bất kỳ, kèm
  cảnh báo người viết) — `DEC-2026-0813-admin-only-moderation`. Admin xoá được ngay tại màn này, không phải
  quay về trang quản trị. Ẩn nút ở client chỉ là tiện dụng — chặn thật nằm ở server (`README.md` §3.1).
- **Không có nút "báo cáo bình luận"** — hệ thống không có luồng báo cáo của người dùng.
- Xoá là hành động phá huỷ → xác nhận trước.

### 4.3 Hai điều bắt buộc về hiển thị nội dung người dùng

- **Không render HTML thô từ API.** Sanitizer ở server là lớp một; màn hình vẫn không được tin dữ liệu
  vào. Hai lớp là có chủ đích: một lớp hỏng thì lớp còn lại vẫn chặn.
- **Không dịch nội dung người dùng viết** (`req.md` mục G, phạm vi không dịch).

### 4.4 Trạng thái riêng của vùng này

| Trạng thái | Hiển thị gì |
| :--- | :--- |
| Chưa có bình luận | Lời mời viết bình luận đầu tiên (dùng pluralization ICU, `README.md` §3.2) |
| Chưa đăng nhập | Vẫn **đọc được** toàn bộ bình luận; khung nhập thay bằng lời mời đăng nhập |
| Đang gửi | Nút khoá lại tránh gửi trùng; bình luận chỉ xuất hiện sau khi server xác nhận |
| Bị chặn vì gửi quá nhanh | Nếu có giới hạn tần suất, phải nói rõ còn bao lâu — xem §7 |

---

## 5. Ảnh chụp màn hình (Screenshot Carousel)

- Carousel ảnh chụp màn hình của game, mở lớn được.
- Game **không có ảnh nào** thì ẩn hẳn vùng này, không hiện carousel rỗng.
- Ảnh là nội dung tĩnh, phải lazy-load — nó nằm dưới màn hình đầu tiên và không được ăn vào LCP
  (`req.md` NFR §A: LCP ≤ 2.5s).

---

## 6. Điều hướng & quyền truy cập

| Từ đâu | Đi đâu | Điều kiện |
| :--- | :--- | :--- |
| Thẻ game ở `home_discovery` / `systems_browse` / `favorites_history` | Màn này | Luôn có |
| Nút "Chơi ngay" | `game_playroom` | Xem §3 |
| Badge hệ máy | `/systems/{slug}` | Luôn có |
| Tên người viết bình luận | **Không đi đâu cả** — Phase 1 không có hồ sơ công khai (§7.1) | — |

**Quyền truy cập:** công khai. Đọc mô tả, đánh giá, bình luận **không cần đăng nhập**; **chơi thử cũng
không** (giới hạn 5 phút, §3). Cần đăng nhập cho: viết bình luận, đánh giá, yêu thích, và chơi không giới
hạn thời gian.

Đây là màn có giá trị SEO cao nhất sau `systems_browse`: URL phải chứa locale và sinh `hreflang` +
`canonical` (`req.md` mục G, phần SEO).

---

## 7. Ba mục treo — chốt 2026-08-13

| Mục | Chốt |
| :--- | :--- |
| Hồ sơ công khai của người dùng | **Phase 1 không có** (`DEC-2026-0813-no-public-profile`). Không có route `/users/{username}`; tên người viết bình luận và tên ở bảng xếp hạng **không phải liên kết**. Xem §7.1 |
| Giới hạn tần suất bình luận | **1 bài / 15 giây và 20 bài / giờ**; đánh giá 30 lần / giờ (`req.md` mục D, `DEC-2026-0813-content-rate-limit`). Bị chặn thì hiện **thời gian chờ còn lại** (§4.4) |
| Badge danh hiệu | Phase 1 đúng **hai** badge: **Admin** (`ROLE_ADMIN`) và **Top Player** (nằm trong top 10 của `leaderboard:top_players:week`, hết hạn theo tuần) — `req.md` mục D |

### 7.1 Vì sao chưa có hồ sơ công khai

Bỏ khái niệm bạn bè (`DEC-2026-0813-drop-friends-concept`) thì trang hồ sơ của người khác gần như không còn
gì để hiện ngoài avatar, tên và vài con số — trong khi nó mở thêm một bề mặt kiểm duyệt (Bio, avatar) mà
`admin/moderation` hiện chỉ soi bình luận và đánh giá.

Đây là quyết định **bỏ đi được**: thêm route hồ sơ về sau không phải sửa gì ở màn này, chỉ là bọc tên người
dùng thành liên kết. Điều bắt buộc bây giờ là **không** vẽ tên người dùng trông như liên kết bấm được.

Bình luận vẫn hiện đủ avatar, tên và badge — vừa đủ để biết ai viết.
