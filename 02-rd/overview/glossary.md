# Bảng Thuật Ngữ (Ubiquitous Language)

Ngôn ngữ chung của dự án. DDD đòi **một khái niệm một tên** ở mọi nơi: tài liệu, giao diện, tên bảng, tên
class, message key. Bảng này là chỗ tra khi phân vân, và là chỗ sửa khi một khái niệm đổi tên.

> Tạo 2026-08-13 (đợt rà RD lần 4). `overview.md` §1.A đặt Ubiquitous Language làm nguyên lý cốt lõi nhưng
> không có bảng nào để "trùng khớp 100%" với — đây là bảng đó.
>
> Luật dùng: **tiếng Việt trong tài liệu và giao diện, tiếng Anh trong code.** Cột "Trong code" là tên duy
> nhất được dùng khi đặt tên bảng, trường, class, endpoint và message key.

---

## 1. Miền chơi game (`catalog`, `savestate`)

| Tiếng Việt | Trong code | Nghĩa | Không gọi là |
| :--- | :--- | :--- | :--- |
| **Game** | `game` | Một tựa game trong kho, có ROM, ảnh bìa, thể loại, một hệ máy | "sản phẩm", "title" |
| **Hệ máy** | `system` | Máy chơi game được giả lập (NES, GBA, Flash, J2ME...). Là **bản ghi trong `catalog.systems`**, không phải enum | "nền tảng", "platform", "console" |
| **Engine** | `engine` | Cách phát game trong trình duyệt: `libretro` · `flash` · `j2me`. Là **thuộc tính của hệ máy** | "emulator" (emulator là cái đang chạy, engine là loại) |
| **Thể loại** | `category` | Nhãn phân loại nội dung (nhập vai, hành động...). Một game có **nhiều** thể loại | "genre" trong tài liệu tiếng Việt, "tag" |
| **ROM** | `rom` | File dữ liệu game trên MinIO/S3. Với `j2me` là `.jar`, với `flash` là `.swf` | "file game" |
| **Nháp** | `DRAFT` | Game đã tạo bản ghi nhưng chưa lộ ra phía người chơi | "chưa hoàn thành" |
| **Đã publish** | `PUBLISHED` | Game hiện công khai | "đã duyệt" (không có luồng duyệt) |
| **Tạm ngưng phát hành** | soft-delete (`deleted_at`) | Admin đã xoá mềm; còn 30 ngày retention cho save state | "đã xoá" (dữ liệu chưa mất), "ẩn" |
| **Ngưng sử dụng** | `is_active = false` | Trạng thái của **danh mục** (thể loại / hệ máy) không dùng nữa. Khác hẳn "tạm ngưng phát hành" của game | "xoá danh mục" |
| **Save state** | `save_state` | Ảnh chụp toàn bộ trạng thái RAM của trình giả lập tại một thời điểm | "save game", "bản lưu" |
| **Slot** | `slot_index` | Một trong **5** ô lưu của một người cho một game | "file lưu" |
| **Chơi thử** | `trial` | Lượt chơi của khách chưa đăng nhập, giới hạn 5 phút | "demo", "guest mode" |

---

## 2. Miền tương tác (`interaction`)

| Tiếng Việt | Trong code | Nghĩa | Không gọi là |
| :--- | :--- | :--- | :--- |
| **Bình luận** | `comment` | Nội dung chữ người dùng viết dưới một game | "nhận xét", "review" |
| **Đánh giá** | `rating` | Điểm **1-5 sao**. Một người **một đánh giá** cho một game | "review", "vote" |
| **Điểm trung bình** | `avg_rating` | Trung bình các đánh giá của một game | "điểm game", "score" |
| **Yêu thích** | `favorite` | Đánh dấu một game vào danh sách cá nhân | "like", "bookmark" |
| **Lịch sử chơi** | `play_history` | Bảng ghi từng phiên chơi của **người đã đăng nhập** | "nhật ký" (nhật ký là audit log) |
| **Lượt chơi** | `play_count` | Bộ đếm trên bản ghi game, **tính cả khách chơi thử** | — xem §5 |
| **Thời lượng chơi** | `duration_seconds` | Thời gian trình giả lập thực sự chạy trong một phiên | "thời gian online" |
| **Lobby** | `lobby` | Phòng chat theo game, người đang xem/chơi game đó vào chung | "phòng chờ" (không có ghép trận) |
| **Trạng thái hiện diện** | `presence` | Ai đang có mặt trong lobby. TTL 45 giây | "trạng thái bạn bè" (không có bạn bè) |
| **Bảng xếp hạng game** | `leaderboard:trending_games` | Game theo lượt chơi | "top game" chung chung — có hai bảng, xem §5 |
| **Bảng xếp hạng người chơi** | `leaderboard:top_players:week` | Người chơi theo **tổng thời lượng 7 ngày** | — |
| **Badge danh hiệu** | `badge` | Nhãn cạnh tên người dùng. Phase 1 có **Admin** và **Top Player** | "huy hiệu", "rank" |
| **Kiểm duyệt** | `moderation` | Admin chủ động đọc và xoá nội dung vi phạm. **Không có luồng báo cáo** | "duyệt nội dung" (không có bước duyệt) |

---

## 3. Miền tài khoản và quản trị (`iam`)

| Tiếng Việt | Trong code | Nghĩa | Không gọi là |
| :--- | :--- | :--- | :--- |
| **Người dùng** | `user` | Tài khoản đã đăng ký | "member", "player" (người chơi là vai, không phải thực thể) |
| **Khách** | guest | Người chưa đăng nhập. Không có bản ghi nào | "anonymous user" |
| **Vai trò** | `role` | `ROLE_USER`, `ROLE_ADMIN`, và vai trò admin tự tạo thêm | "nhóm quyền" |
| **Chức năng** | `function` | Vùng chức năng được gác quyền (`USER_MANAGEMENT`, `GAME_CATALOG`...). **Dữ liệu seed, không tạo mới trên giao diện** | "module", "màn hình" |
| **Hành động** | `action` | `CREATE` · `READ` · `UPDATE` · `DELETE` | "quyền" |
| **Quyền** | permission | Cặp `FUNCTION:ACTION` gán cho một vai trò | dùng lẫn với "vai trò" |
| **Khoá tài khoản** | `ban` | Chặn đăng nhập, **bắt buộc có lý do**, vô thời hạn tới khi mở | "xoá tài khoản" (không có) |
| **Nhật ký hệ thống** | `audit_log` | Vết mọi thao tác thay đổi dữ liệu của admin | "log" (log ứng dụng là thứ khác) |
| **Outbox** | `outbox` | Hàng đợi ghi audit bất đồng bộ trong cùng transaction nghiệp vụ | "queue" |
| **OTP** | `otp` | Mã 6 chữ số qua email, TTL 5 phút, sai tối đa 3 lần. Dùng cho **xác thực đăng ký** và **quên mật khẩu** | "mã xác nhận", "PIN" |
| **Access token** | `access_token` | JWT 15 phút, giữ trong bộ nhớ, gửi ở header | "token" trống nghĩa |
| **Refresh token** | `refresh_token` | 7 ngày, cookie HTTP-Only, thu hồi được qua blacklist | — |
| **Tài khoản liên kết** | `user_social_account` | Cặp `(provider, provider_user_id)` gắn với một người dùng | "social login" |
| **Ngôn ngữ ưa thích** | `preferred_locale` | Locale của tài khoản, dùng để chọn template email | "ngôn ngữ" chung chung — khác cookie `NEXT_LOCALE` |

---

## 4. Từ vựng của tài liệu và quy trình

| Thuật ngữ | Nghĩa trong dự án này |
| :--- | :--- |
| **Màn (screen)** | Một mục trong `02-rd/screens/`, có slug xuyên suốt RD → BD → DD → code |
| **Slug** | Định danh chuỗi dùng trong URL và tên file. Của màn: `user/game_detail`. Của hệ máy: `nes` |
| **Bounded Context** | `iam` · `catalog` · `savestate` · `interaction` · `tournament` |
| **Trục Bounded Context / trục màn hình** | Hai cách chia BD và DD, xem `CLAUDE.md` |
| **Mục treo (Chưa chốt)** | Câu hỏi chưa quyết, ghi cuối file màn, kèm người quyết |
| **Chốt tạm** | Đã quyết để đi tiếp, đổi được bằng một dòng, không ảnh hưởng kiến trúc |
| **Kính cấp 1 / cấp 2** | Hai cấp bề mặt Liquidglass: `backdrop-filter` thật so với gradient đặc (`02-rd/input/glass_cards.md`) |

---

## 5. Năm cặp dễ nhầm — đọc kỹ chỗ này

Đây là chỗ mọi tranh cãi số liệu và mọi lỗi hiểu lệch đã xảy ra tới nay.

| Cặp | Khác nhau ở đâu |
| :--- | :--- |
| **`play_count` so với `play_history`** | `play_count` là bộ đếm trên game, **tính cả khách chơi thử**. `play_history` chỉ có người đã đăng nhập. Mọi số liệu phải nói rõ đang đếm cái nào (`DEC-2026-0813-guest-trial-play`) |
| **Hệ máy so với engine** | Hệ máy là thứ người dùng chọn (NES, GBA). Engine là cách phát (`libretro`). Nhiều hệ máy dùng chung một engine |
| **Tạm ngưng phát hành (game) so với ngưng sử dụng (danh mục)** | Game tạm ngưng: soft-delete, còn 30 ngày retention, người chơi vẫn thấy trong Yêu thích. Danh mục ngưng dùng: biến khỏi bộ lọc, game cũ chạy bình thường |
| **Gỡ publish so với xoá game** | Gỡ publish đưa game về nháp, **không** đụng save state. Xoá là soft-delete kèm retention. Hai nút khác nhau (`admin/games.md` §5) |
| **Bình luận so với đánh giá** | Bình luận là chữ, nhiều bài một người. Đánh giá là sao, **một người một lần** cho một game. Hai bảng, hai luồng kiểm duyệt |

---

## 6. Quy tắc bảo trì bảng này

- Thêm khái niệm mới vào RD thì **thêm dòng ở đây trong cùng lần sửa**, không để lần sau.
- Đổi tên một khái niệm là **đổi ở mọi tầng cùng lúc** (RD, BD, DD, code, message key) — nếu chưa làm được
  cả chuỗi thì chưa đổi.
- Cột "Không gọi là" quan trọng ngang cột nghĩa: phần lớn drift đến từ hai người dùng hai từ cho một thứ mà
  không ai thấy.
