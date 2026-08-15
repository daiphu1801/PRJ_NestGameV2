## 1. Đặc tả Yêu cầu Chức năng (Functional Requirements - PRD)

> **Đánh số lại 2026-08-13.** Hai mục của file này trước đây là `## 5` và `## 7` — số của một dàn ý RD
> toàn cục mà `§2` `§3` `§4` `§6` không tồn tại ở đâu, trong khi 11 file còn lại của `02-rd/` đều đánh số
> cục bộ từ 1. Nay đánh số cục bộ cho nhất quán: `§1` PRD, `§2` NFR.
> Tham chiếu theo **chữ** không đổi: "mục A2", "mục D", "NFR §F" vẫn trỏ đúng chỗ như trước.

NestGame v2 bao gồm 5 Module chức năng chính, mỗi module có các yêu cầu kỹ thuật và trải nghiệm người dùng cụ thể:

### A. Module IAM & Auth (Identity & Access Management)
* **Đăng ký / Đăng nhập & Mã hóa:**
  - Hỗ trợ đăng ký bằng Email, mật khẩu được băm bằng thuật toán **BCrypt** (rounds = 10).
  - Cấp phát Access Token (JWT hết hạn sau 15 phút, lưu trong Header `Authorization: Bearer <token>`) và Refresh Token (hết hạn sau 7 ngày, lưu trong HTTP-Only Cookie, `SameSite=Strict`, `Secure`).
  - Hỗ trợ luồng Đăng xuất (Logout) vô hiệu hóa Refresh Token trong Redis Blacklist (`jwt:blacklist:{jti}`).
* **Tích hợp OAuth2 / PKCE & Liên kết Tài khoản (Social Auth & Account Linking):**
  - Tích hợp đăng nhập bên thứ ba qua luồng PKCE an toàn. **Phase 1 chỉ một provider: Google** — cập nhật 2026-08-13 theo `DEC-2026-0813-oauth-google-only`. Bản cũ ghi "Google, Github..." và màn `auth_modal` từng vẽ thêm Facebook; cả hai bỏ. Thêm provider về sau phải làm được **bằng cấu hình**, không sửa logic.
  - Tra cứu theo cặp `(provider, provider_user_id)` trong bảng `iam.user_social_accounts`.
  - **Quy tắc Xung đột Email (Account Conflict Policy):** 
    + *(a) Đã liên kết:* Đăng nhập thành công, cấp Access + Refresh Token.
    + *(b) Email đã tồn tại nhưng chưa liên kết:* Từ chối tự động liên kết (chống lỗ hổng Account Takeover qua Pre-registration). Trả mã lỗi `EMAIL_ALREADY_REGISTERED` (409) yêu cầu đăng nhập bằng mật khẩu rồi vào Cài đặt để liên kết.
    + *(c) Người dùng mới:* Tự động sinh `username` theo email + hậu tố số ngẫu nhiên, `password_hash = NULL`. Bắt buộc `email_verified = true` từ Provider.
  - Cho phép liên kết/hủy liên kết mạng xã hội từ trang Cài đặt (chỉ khi còn ít nhất 1 phương thức đăng nhập hợp lệ).
* **Quên Mật khẩu & OTP:**
  - Gửi mã OTP 6 chữ số qua Email (Spring Mailer bất đồng bộ qua luồng ảo Virtual Threads). Mã OTP lưu trong Redis với TTL 5 phút, giới hạn thử lại tối đa 3 lần.
  - **Xác thực email khi đăng ký cũng dùng đúng cơ chế OTP này** — bổ sung 2026-08-13 theo `DEC-2026-0813-register-otp-verify`. Đăng ký bằng email phải nhập OTP trước khi tài khoản dùng được; đăng nhập qua Google thì không (`email_verified = true` do Provider cấp). Không xác thực email lúc đăng ký thì bất kỳ ai cũng chiếm trước được địa chỉ email của người khác, và chính quy tắc xung đột email ở trên (`EMAIL_ALREADY_REGISTERED`) sẽ khoá chủ thật ra ngoài — đúng kiểu tấn công *Pre-registration* mà quy tắc đó sinh ra để chặn.
  - Gửi lại mã: khoá **60 giây** giữa hai lần, tối đa **5 lần/giờ** cho một email. Gửi mã mới thì mã cũ hết hiệu lực ngay.
  - Ba câu trả lời phải phân biệt được: **mã sai** (còn mấy lần), **mã hết hạn**, **hết lượt thử**. Chi tiết hiển thị ở `02-rd/screens/user/auth_modal.md` §3.
* **Hồ sơ Cá nhân & Phân quyền (Profile & RBAC):**
  - Quản lý Avatar (Upload lên S3/MinIO bucket `nestgame-avatars`), Bio, và Cấu hình Keybinding (lưu dạng JSON).
  - Mô hình Phân quyền 3 cấp **Role -> Function -> Action** (ví dụ: `ROLE_ADMIN` -> `USER_MANAGEMENT` -> `UPDATE`).
* **Đặc tả Giao diện (Screen Spec):**
  - **Màn hình Login/Register Modal & Page:** Form thiết kế Liquidglass chuẩn WCAG 2.1 AA, nút Social Login nổi bật, Toggle ẩn/hiện mật khẩu, Toast Notification hiển thị lỗi dựa trên `error.code`.
  - **Trang Cài đặt Hồ sơ (Profile Settings Page):** Avatar Cropper & Preview Modal, Form đổi mật khẩu, JSON Keybinding Re-mapper (cho phép bấm phím bàn phím để gán nút Joypad giả lập), Bảng danh sách Tài khoản Liên kết với nút Toggle Link/Unlink.

### A2. Module Admin & Audit (Quản trị Hệ thống)
* **Dashboard Thống kê & Quản lý CRUD Tập trung:**
  - Dashboard hiển thị các KPI Card: Tổng User, Total Games, Tổng lượt chơi, Bình luận mới. Đồ thị thống kê lượt chơi theo thời gian (Chart.js / Recharts).
  - Quản lý CRUD tập trung cho Users (Ban/Unban, đổi Role), Games, Categories, Systems (Hệ máy), Comments, Ratings.
* **Chính sách khoá tài khoản và vòng đời game** — chốt 2026-08-13:
  - **Khoá tài khoản bắt buộc có lý do** (`DEC-2026-0813-user-ban-policy`): lý do ghi vào Audit Log **và** hiển thị cho chính người bị khoá lúc họ đăng nhập. Khoá là **vô thời hạn cho tới khi admin mở**; Phase 1 không có khoá tạm theo hạn.
  - **Admin không xoá được tài khoản người dùng, chỉ khoá.** Xoá tài khoản kéo theo chính sách cho save state, bình luận và số liệu thống kê — chưa quyết thì không mở cửa cho một thao tác không hoàn tác được.
  - **Game có hai trạng thái tách rời: nháp và đã publish** (`DEC-2026-0813-game-draft-publish`). Có ROM không tự động thành publish — admin phải chủ động publish. Game nháp không xuất hiện ở bất kỳ đâu phía người chơi.
  - **Chỉ `ROLE_ADMIN` được tải lên ROM** ở Phase 1. Không có vai trò biên tập viên riêng.
  - **Danh mục (Thể loại / Hệ máy) đang có game thì không xoá, chỉ ngưng sử dụng** (`DEC-2026-0813-taxonomy-deactivate-not-delete`): danh mục ngưng sử dụng biến khỏi bộ lọc và khỏi ô chọn khi tạo game mới, nhưng game cũ vẫn chạy bình thường. Xoá cứng chỉ khi không còn game nào dùng.
* **Trang Quản lý Phân quyền (Permissions Management):**
  - Quản lý động danh sách Roles (`iam.roles`), Functions (`iam.functions`) và Actions (`iam.actions`).
  - Cho phép Admin tích chọn cấp quyền trực tiếp trên ma trận phân quyền (Role × Function × Action).
  - **Ranh giới của chữ "động"** — chốt 2026-08-13 theo `DEC-2026-0813-rbac-dynamic-roles`: **Role tạo/sửa/xoá được trên giao diện**; **Function và Action là dữ liệu seed, chỉ đọc** trên giao diện. Lý do: mỗi `FUNCTION:ACTION` phải có chỗ tương ứng trong code (`@PreAuthorize`) mới có tác dụng — cho admin thêm một Function mới trên giao diện là tạo ra quyền không gác cửa nào kiểm, tức là một ô tick không làm gì cả.
  - **Không xoá được Role đang có người dùng**, và không xoá được `ROLE_USER` / `ROLE_ADMIN` (hai vai trò hệ thống).
* **Nhật ký Hoạt động (Audit Log System):**
  - Sử dụng Spring AOP (`@AuditLog`) để tự động ghi vết mọi thao tác thay đổi dữ liệu của Admin vào bảng `iam.audit_logs`: `admin_user_id`, `action`, `target_type`, `target_id`, `details` (JSON diff trước/sau khi sửa), `ip_address`, `timestamp`.
* **Đặc tả Giao diện (Screen Spec):**
  - **Admin Layout:** Sidebar thu gọn (Collapsible Sidebar), cố định mốc hiển thị `min-width: 1320px`.
  - **Trang Ma trận Phân quyền:** Grid table hiển thị danh sách Function theo hàng, Action theo cột với Checkbox toggle real-time.
  - **Trang Audit Log:** Bảng dữ liệu có Filter theo Ngày/Admin/Hành động, tích hợp Modal JSON Viewer để soi chi tiết biến động dữ liệu.

### B. Module Game Catalog (Kho Game & Quản lý ROM)
* **Quản lý Game & Bảo mật File ROM:**
  - Admin CRUD game: Tên, Mô tả, Thể loại, Hệ máy, Ảnh Cover, File ROM.
  - File ROM lưu trữ trên S3/MinIO bucket `nestgame-roms`. Backend sinh **Presigned URL** có thời hạn hết hạn ngắn (10 phút) khi người dùng bấm "Play Game" để chặn leech link ROM trực tiếp.
* **Hệ máy là danh mục động, không phải enum** — cập nhật 2026-08-13 theo `DEC-2026-0813-systems-dynamic-catalog`:
  - Hệ máy là bản ghi trong `catalog.systems`, **admin CRUD được** (nhất quán với mục A2 bên dưới). Không hardcode danh sách trong code.
  - Mỗi hệ máy khai: slug, tên hiển thị (dịch qua `catalog.system_translations`), **phần mở rộng ROM cho phép**, **engine phát**, màu nhận diện cho badge.
  - Tập seed ban đầu **18 hệ máy** lấy theo bộ legacy đã chạy được (`01-legacy/NestGameNextLibrary/frontend/src/components/admin/GameGeneralInfoForm.tsx:7-25`): `nes`, `snes`, `genesis`, `gba`, `gb`, `gbc`, `arcade`, `neogeo`, `sms`, `gamegear`, `tg16`, `ngpc`, `atari2600`, `sega32x`, `vb`, `wswan`, `flash`, `j2me`.
  - Bản cũ của tài liệu này ghi "NES, GBA, SNES" — **sai phạm vi**, không phải quyết định thu hẹp. Legacy để cột `system` là String tự do không có bảng danh mục (`01-legacy/.../entity/Game.java:58`); v2 làm bảng danh mục thật để ràng buộc giá trị và dịch được tên hệ máy.
* **Ba engine phát game** — theo `DEC-2026-0813-three-play-engines`:

| Engine | Hệ máy | Cách phát | Save state |
| :--- | :--- | :--- | :--- |
| `libretro` | 16 hệ máy console/handheld | EmulatorJS, WASM core | Lấy state trực tiếp từ core |
| `flash` | `flash` (`.swf`) | Ruffle | **Không hỗ trợ** — Ruffle không expose state của AVM |
| `j2me` | `j2me` (`.jar`) | J2ME-For-Web nhúng iframe | Qua bridge `postMessage`, **origin chốt cứng**, không dùng `'*'` |

  - Hệ máy nào dùng engine nào là thuộc tính của bản ghi hệ máy, không phải điều kiện `if` rải trong code.
  - Với engine `flash`, giao diện phải nói rõ **"hệ máy này không hỗ trợ lưu tiến trình"** — không hiển thị 5 slot rỗng như thể lưu được.
  - Bridge J2ME của legacy gọi `postMessage(..., '*')` (`01-legacy/.../components/game/J2mePlayer.tsx:93`) — bất kỳ frame nào cũng đọc được dữ liệu save. Không lặp lại.
* **Chơi thử cho khách chưa đăng nhập** — chốt 2026-08-13 theo `DEC-2026-0813-guest-trial-play`:
  - Khách **chơi được** game, giới hạn **5 phút mỗi lượt**. Hết thời gian: dừng giả lập, mời đăng nhập, **không** đóng màn.
  - Trong lúc chơi thử: hiện đồng hồ đếm ngược; **Save/Load vô hiệu hoá** kèm lý do (save state gắn với tài khoản); Yêu thích và bình luận vẫn cần đăng nhập.
  - Lượt chơi của khách **tăng `play_count`** nhưng **không sinh bản ghi `play_history`** — bảng đó khoá theo `user_id`.
  - Hệ quả bắt buộc nhớ: "lượt chơi" có hai cách đếm. `play_count` tính cả khách, `play_history` chỉ tính người đăng nhập. Mọi số liệu thống kê phải nói rõ đang đếm cái nào.
  - Con số 5 phút là **chốt tạm ở mức sản phẩm**, đổi được không ảnh hưởng kiến trúc. Legacy đặt **10 giây** (`01-legacy/.../features/emulator/hooks/useTrialMode.ts:5`) — ngắn hơn cả thời gian tải ROM, không dùng lại.
* **Tìm kiếm & Phân trang Hiệu năng cao:**
  - API tìm kiếm hỗ trợ phân trang (`page`, `size`), sắp xếp theo Rating, lượt chơi, ngày thêm mới.
  - Tích hợp **PostgreSQL Trigram Index (`pg_trgm`)** trên cột `title` để tìm kiếm fuzzy search tiếng Việt không dấu và sửa lỗi gõ sai chính tả.
  - **Không có kết quả thì trả về game gần đúng nhất bằng chính chỉ số tương đồng trigram** (hạ ngưỡng của cùng một truy vấn), không dựng thêm cơ chế gợi ý "có phải bạn muốn tìm" riêng — bổ sung 2026-08-13. Kết quả gần đúng phải được nói rõ là gần đúng. Hiển thị ở `02-rd/screens/user/home_discovery.md` §2.2.
* **Đặc tả Giao diện (Screen Spec):**
  - **Trang Game Catalog (Trang chủ/Kho Game):** Banner Hero Game Nổi bật (Featured Games Carousel), Bộ lọc Multi-select theo Hệ máy/Thể loại, Thanh tìm kiếm Instant Search (Debounce 300ms với gợi ý Popup), Grid Card hiển thị Cover Art + Rating Star + Lượt chơi.
  - **Trang Chi tiết Game (Game Detail Page):** Layout 2 cột — Cột trái chứa Thumbnail, Nút "Chơi ngay" lớn, Nút Yêu thích; Cột phải chứa Mô tả game, Thông tin Hệ máy, Carousel Ảnh chụp màn hình, Phần Bình luận & Đánh giá.

### C. Module Save State (Lưu Tiến trình Chơi Game)
* **Cơ chế Quản lý Slot & Khóa Đồng thời:**
  - Mỗi người dùng có tối đa 5 Slots lưu game cho mỗi đầu game.
  - Bản ghi Save State lưu thông tin Slot Index (1-5), S3 Presigned URL file state, Screenshot Thumbnail Base64, Ngày lưu.
  - Sử dụng **Redisson Distributed Lock** với Key `lock:save-state:user:{userId}:game:{gameId}:slot:{slotIndex}` để chặn ghi đè slot đồng thời từ 2 tab/thiết bị khác nhau.
* **Xử lý Bất đồng bộ & Nén Dữ liệu 2 Lớp:**
  - **Lớp 1 (Client):** Xử lý nén (trước khi upload) và giải nén (sau khi download) dữ liệu nhị phân state emulator trong một **Web Worker** tách biệt để không làm đơ UI Thread / rớt FPS game.
  - **Lớp 2 (Server):** Backend sử dụng Java Virtual Threads nén GZIP Stream trước khi ghi lên S3/MinIO để giảm 60-70% dung lượng lưu trữ.
* **Đặc tả Giao diện (Screen Spec):** — cập nhật 2026-08-13 theo `DEC-2026-0813-saveload-modal-no-hotkey`
  - **Modal Overlay Save/Load State:** **Một modal duy nhất, hai chế độ** (`save` / `load`), hiển thị mờ đè lên vùng chơi game. Mở bằng **nút Save** và **nút Load** trên thanh điều khiển của màn chơi.
  - **Không gán phím tắt bàn phím** cho Save/Load. Bản cũ ghi `F5` / `F8`: `F5` trùng reload của trình duyệt nên phải `preventDefault()` mới dùng được — nuốt một phím hệ thống ở đúng màn dễ cần reload nhất; `Escape` thì đã dành cho thoát fullscreen / xác nhận thoát.
  - **Slot Card Layout:** Grid 5 Slot cards hiển thị Ảnh chụp màn hình tại thời điểm lưu (Thumbnail), Thời gian lưu, Dung lượng state, Trạng thái slot (`EMPTY` / `USED`), kèm nút "Save Override", "Load", và "Delete". Progress Bar hiển thị trạng thái Cloud Syncing.
  - Legacy làm 3 slot và nhân đôi component (`PlaySaveModal` + `SaveStateModal` gần như trùng nhau, `01-legacy/.../features/emulator/hooks/usePlaySaveState.ts:12`). v2 làm **một** component, **5** slot.
  - Với hệ máy chạy engine `flash`: nút Save/Load **không hiển thị**, kèm một dòng giải thích tại chỗ.

### D. Module Interaction & Engagement (Tương tác Cộng đồng)
* **Bình luận & Đánh giá (Comments & Ratings):**
  - Người dùng đánh giá 1-5 sao và viết bình luận.
  - Nội dung bình luận được lọc qua **Jsoup HTML Sanitizer** (chỉ cho phép thẻ định dạng an toàn như `<b>`, `<i>`, `<code>`).
  - Sử dụng Database Trigger / Async Event để tính toán lại Điểm đánh giá trung bình (`avg_rating`) của game.
* **Giới hạn tần suất cho nội dung người dùng** — bổ sung 2026-08-13 theo `DEC-2026-0813-content-rate-limit`. Cùng cơ chế Token Bucket (Bucket4j + Redis) đang dùng cho login/register/OTP (`overview.md` §1.E), đếm theo **tài khoản**:

| Hành động | Ngưỡng | Thêm |
| :--- | :--- | :--- |
| Viết bình luận | 1 bài / **15 giây** và 20 bài / giờ | Bình luận dài tối đa **2000 ký tự** |
| Sửa / gửi đánh giá sao | 30 lần / giờ | Một người một đánh giá cho một game, bấm lại là sửa |
| Gửi tin nhắn chat | 5 tin / **10 giây** | Tin dài tối đa **500 ký tự** |

  - Bị chặn thì API trả mã lỗi kèm **thời gian chờ còn lại**, giao diện hiển thị con số đó chứ không nói suông "thử lại sau".
  - Ngưỡng là **chốt tạm ở mức sản phẩm**, đổi bằng cấu hình, không đổi kiến trúc.
  - Đây là điều kiện đi kèm bắt buộc của quyết định bỏ luồng báo cáo: không có rate limit thì spam dồn hết sang việc admin ngồi đọc và xoá tay (`DEC-2026-0813-admin-only-moderation`).
* **Badge danh hiệu người dùng** — chốt 2026-08-13. Phase 1 có đúng **hai** badge, cả hai đều suy ra được từ dữ liệu đã có, không thêm bảng nào:
  - **Admin** — người dùng có `ROLE_ADMIN`.
  - **Top Player** — có tên trong **top 10** của `leaderboard:top_players:week`. Badge này **hết hạn theo tuần**, đúng bản chất bảng xếp hạng 7 ngày.
  - Không có hệ thống danh hiệu tự định nghĩa, không có huy hiệu theo số bình luận. Thêm badge sau là mở rộng, không phải làm lại.
* **Kiểm duyệt nội dung: việc của admin, KHÔNG có luồng báo cáo** — chốt 2026-08-13 theo `DEC-2026-0813-admin-only-moderation`:
  - **Người dùng không gửi báo cáo.** Không có nút "báo cáo bình luận", không có bảng report, không có lý do báo cáo hay số lần bị báo cáo.
  - **Kiểm duyệt là việc admin chủ động:** trang `admin/moderation` hiển thị **toàn bộ** bình luận và đánh giá, mới nhất lên trên, có tìm kiếm và lọc theo game / người viết; admin đọc và xoá cái vi phạm. Đây là điều kiện bắt buộc đi kèm — bỏ báo cáo mà tab kiểm duyệt chỉ xem được một tập con thì không còn đường nào tìm ra nội dung vi phạm.
  - **Quyền xoá một bình luận: chủ bình luận HOẶC `ROLE_ADMIN`.** Chủ xoá bình luận của mình; admin xoá bất kỳ, kèm cảnh báo người viết. Cả hai đều là hành động phá huỷ nên phải xác nhận trước; hành động của admin sinh Audit Log.
  - **Không có vai trò `Moderator`.** Bản cũ của mục này ghi "chủ bình luận hoặc Moderator" trong khi ma trận phân quyền chỉ có `ROLE_USER` và `ROLE_ADMIN` — một vai trò không tồn tại. Nay chốt là `ROLE_ADMIN`.
  - **Bỏ hành động "Duyệt" (approve)** — không còn báo cáo nào để đóng.
  - Đánh dấu rõ để không hiểu lệch: phát hiện vi phạm nay phụ thuộc admin tự đọc. Ở quy mô lớn hơn đây là điểm yếu thật; khi cần thì thêm luồng báo cáo là **mở rộng**, không phải làm lại — bảng bình luận không đổi, chỉ thêm bảng report trỏ vào nó.
* **Lịch sử Chơi & Xếp Hạng Xu Hướng (Play History & Trending):**
  - Bảng `play_history` lưu `user_id`, `game_id`, `played_at`, `duration_seconds` và được **Range Partitioned** theo Tháng (`played_at`) để tối ưu truy vấn lớn.
  - Bấm "Play Game" kích hoạt sự kiện `@Async` luồng ảo `GamePlayedEvent` tăng `play_count` và cập nhật **Redis Sorted Set** (`leaderboard:trending_games`) phục vụ bảng xếp hạng Game Top Xu Hướng trong ngày/tuần mà không tạo ghi đè DB liên tục.
  - **Sorted Set thứ hai — xếp hạng người chơi** (thêm 2026-08-13 theo `DEC-2026-0813-home-two-leaderboards`): `leaderboard:top_players:week`, điểm xếp hạng là **tổng `duration_seconds` trong 7 ngày gần nhất**, không phải số lượt chơi. Số lượt thưởng cho hành vi bấm vào rồi thoát ngay; thời lượng phản ánh chơi thật.
  - Chỉ lượt chơi của người đã đăng nhập vào được bảng xếp hạng người chơi — lượt chơi thử không ghi `play_history` (mục B).
* **Đặc tả Giao diện (Screen Spec):**
  - **Khung Bình luận & Đánh giá (Comment Section):** Nằm dưới màn chi tiết game, chứa Widget chọn sao tương tác, Khung nhập tin nhắn Markdown mỏng nhẹ, Danh sách bình luận phân trang có hiển thị Avatar + Badge danh hiệu người dùng (ví dụ: *Top Player*, *Admin*), nút Xóa (chỉ hiển thị cho **chủ bình luận** hoặc **`ROLE_ADMIN`** — xem mục Kiểm duyệt ở trên).
  - **Trang Lịch sử & Yêu thích (History & Favorites Page):** Dạng danh sách Timeline hiển thị các game đã chơi gần đây kèm tổng thời gian đã chơi (định dạng `HH:mm`) và nút "Chơi tiếp".

### E. Module Real-time & WebSocket (Tương tác Thời gian thực)
* **Lobby & Chat Room (STOMP Protocol):**
  - **Kiến trúc Kết nối:** Tích hợp WebSocket (STOMP protocol qua SockJS fallback) tại endpoint `/ws-stomp`. Client xác thực kết nối bằng JWT Token đính kèm trong Header của STOMP `CONNECT` frame (được kiểm tra qua `ChannelInterceptor`).
  - **Kênh Chat theo Game:** Người dùng khi vào màn chơi game sẽ tự động subscribe vào kênh Pub/Sub `/topic/game.{gameId}.chat`.
  - **Bảo mật & Sanitize:** Toàn bộ nội dung tin nhắn chat phải đi qua bộ lọc **Jsoup HTML Sanitizer** trước khi broadcast để loại bỏ các ký tự/thẻ chứa mã độc XSS.
  - **Lưu trữ Lịch sử Chat:** 30 tin nhắn gần nhất của mỗi Game Lobby được lưu trữ trong Redis List (`chat:history:game:{gameId}`) với TTL 24h, giúp người dùng mới vào lobby xem được ngay lịch sử trò chuyện mà không cần truy vấn RDBMS.
  - **Đặc tả Giao diện (Screen Spec):** Khung chat thiết kế dạng Floating Widget hoặc Collapsible Side Drawer nằm cạnh khung Game Emulator (Canvas). Tách riêng luồng Re-render của Chat UI (`React.memo` + Virtualized List) để đảm bảo tần số hiển thị 60 FPS của trình giả lập không bị ảnh hưởng khi nổ tin nhắn liên tục.

* **Trạng thái Hoạt động (Activity Status & Heartbeat)** — viết lại 2026-08-13 theo `DEC-2026-0813-drop-friends-concept`.

> **KHÔNG có khái niệm bạn bè.** Hệ thống không có thêm bạn, chấp nhận lời mời, xoá bạn, chặn người khác, và **không có danh sách bạn bè**. Bản cũ của mục này đặc tả rất chi tiết cách *hiển thị* trạng thái bạn bè nhưng không có một dòng nào về cách hai người trở thành bạn — nên phần hiển thị đó là chi phí chết. Chốt: bỏ khái niệm, giữ lại cơ chế trạng thái cho đúng một việc là **lobby chat theo game**.

  - **Phạm vi còn lại của trạng thái hoạt động:** hiển thị **ai đang có mặt trong lobby chat của game đang xem**. Không dùng cho mục đích nào khác.
  - **Quản lý bằng Redis Key-Value:** Key `user:online:{userId}`, Value JSON chứa `{ status, gameId, gameTitle, lastActiveTimestamp }`, TTL ngắn (**45 giây**). Bỏ `slotIndex` khỏi value — slot là thông tin nội bộ của người chơi, không có người xem nào cần nó nữa.
  - **Cơ chế Heartbeat:** Client gửi Heartbeat 20 giây/lần qua STOMP Destination `/app/heartbeat` để gia hạn TTL. Quá 45 giây không nhận được Heartbeat, Redis Key tự hết hạn.
  - **Thông báo Thay đổi Trạng thái:** listener sự kiện Redis Keyspace (`__keyevent@0__:expired`) push vào **kênh của lobby** (`/topic/game.{gameId}.presence`), để danh sách người đang trong lobby cập nhật không cần polling. Kênh `/topic/friends.status.{userId}` của bản cũ **bỏ**.
  - **Đặc tả Giao diện (Screen Spec):** danh sách người đang trong lobby nằm trong khung chat của màn chơi game (`02-rd/screens/user/game_playroom.md` §3) — **không** phải drawer riêng ở góc màn hình. Trạng thái phải có **nhãn chữ**, không chỉ badge màu (yêu cầu tương phản, NFR §F).
  - Nút *"Xem Trận đấu"* của bản cũ **bỏ** — nó phụ thuộc module Tournament đang hoãn (`02-rd/screens/README.md` §2).
  - Độ trễ chấp nhận được: trạng thái chuyển sang offline trễ **tối đa khoảng 45 giây**. Giao diện không được hứa thời gian thực tuyệt đối. **Mất kết nối STOMP phải nhìn thấy được** — danh sách đóng băng trông giống danh sách đang hoạt động.

### F. Module Tournament & Matchmaking (Giải đấu & Cặp đấu Đối kháng)
* **Tổ chức và Phân nhánh Giải đấu (Tournament Bracket):**
  - **Quản lý Thể thức:** Hỗ trợ tạo giải đấu theo thể thức **Loại trực tiếp (Single/Double Elimination)** hoặc **Đấu vòng tròn (Round-Robin)** cho Admin hoặc User đủ điều kiện.
  - **Cấu trúc Cây Nhánh đấu (Bracket Engine):** Hệ thống tự động khởi tạo sơ đồ nhánh đấu dạng cây (Binary Bracket Tree). Mỗi bản ghi Trận đấu (`tournament_matches`) lưu trữ `round_index`, `match_index`, `player1_id`, `player2_id`, `winner_id`, `next_match_id`.
  - **Đặc tả Giao diện (Screen Spec):** Màn hình hiển thị sơ đồ nhánh đấu trực quan (Interactive Bracket View) hỗ trợ Zoom/Pan, hiển thị Avatar người chơi, Tỷ số/Thời gian thi đấu, và Badge trạng thái trận đấu (`UPCOMING`, `LIVE`, `COMPLETED`).

* **Thể thức Thi đấu Speedrun / High Score Bất đồng bộ (Async Speedrun & Replay Anti-cheat):**
  - **Trích xuất Chỉ số từ RAM Giả lập (Emulator RAM Extraction):**
    - Trình giả lập EmulatorJS (WASM Core) xuất bộ nhớ RAM hệ thống ra JavaScript (`EJS_emulator.Module._retro_get_memory_data(0)`).
    - Hệ thống sử dụng bảng định nghĩa Memory Map theo từng game (ví dụ: Contra đọc địa chỉ `0x07E2-0x07E5` lấy Điểm, `0x0032` lấy Mạng; Duck Hunt đọc `0x00C7` lấy Điểm, `0x00B4` lấy Vịt trúng) để trích xuất chỉ số thi đấu trực tiếp từ RAM định kỳ mỗi 60 frame (1 giây/lần).
  - **Cơ chế Kiểm tra Chống Gian Lận (Replay Verification Workflow):**
    - **Ghi vệt phím bấm (Input Recording):** Trong suốt quá trình thi đấu giải, EmulatorJS tự động lưu lại toàn bộ chuỗi phím bấm Joypad theo số khung hình (`Input Log`).
    - **Upload & Hash:** Kết thúc lượt thi đấu, Client gửi gói tin mã hóa gồm: `input_log.bin` (kích thước siêu nhẹ ~10KB-50KB), Điểm số/Thời gian tự khai báo, và Mã băm HMAC SHA-256 của kết quả.
    - **Xác minh phía Server (Server-side Headless Replay):** Backend kích hoạt một Worker giả lập Libretro (chạy ẩn không đồ họa), nạp ROM + file `input_log.bin` và tua nhanh x1000 lần trên Server. Server đọc lại giá trị RAM ở cuối lượt replay:
      + Nếu Điểm số/Thời gian Server tự chạy khớp 100% với Client gửi lên → Trận đấu được đóng dấu **XÁC THỰC (`VERIFIED`)** và cập nhật Bảng xếp hạng.
      + Nếu lệch → Trả lỗi `CHEATING_DETECTED` (400) và tự động loại người chơi khỏi giải đấu.
  - **Đặc tả Giao diện (Screen Spec):** Bảng Xếp Hạng Giải Đấu (Leaderboard) hiển thị Rank, Username, Điểm số/Thời gian phá đảo, Badge trạng thái `Verified`, và nút *"Xem Replay"* cho phép phát lại video lượt chơi của người đi trước trực tiếp trên trình duyệt.

* **Đối kháng Trực tiếp Thời gian thực (Real-time Netplay Versus - Định hướng Phase 2):**
  - Đồng bộ hóa tín hiệu phím bấm giữa hai người chơi thời gian thực thông qua WebSockets Signaling Server và WebRTC DataChannel (kết hợp thư viện Netcode Rollback/Lockstep).


### G. Yêu cầu Đa ngôn ngữ (Internationalization - i18n)

> [!IMPORTANT]
> i18n là yêu cầu **xuyên suốt (cross-cutting)**, không phải một module. Bắt buộc triển khai **ngay từ Phase 1**: bọc i18n cho một codebase đã có sẵn hàng trăm component là công việc tốn kém và dễ bỏ sót gấp nhiều lần.

* **Ngôn ngữ hỗ trợ:** Tiếng Việt (`vi`, mặc định) và Tiếng Anh (`en`). Kiến trúc phải cho phép thêm ngôn ngữ mới **chỉ bằng cách thêm file dịch**, không sửa logic.

* **Phân loại 4 nhóm nội dung cần dịch** (mỗi nhóm có cơ chế khác nhau):

| Nhóm | Ví dụ | Cơ chế dịch | Nơi lưu bản dịch |
| :--- | :--- | :--- | :--- |
| **1. Chuỗi giao diện tĩnh** | Nút "Chơi ngay", nhãn form, tiêu đề menu | `next-intl` với message key | File JSON trong FE (`messages/vi.json`, `messages/en.json`) |
| **2. Thông báo lỗi từ API** | "Email đã tồn tại", "Slot đang bị khóa" | **Backend chỉ trả `ErrorCode`**, Frontend map code → chuỗi đã dịch | File JSON trong FE (namespace `errors`) |
| **3. Dữ liệu danh mục** | Tên thể loại ("Nhập vai" / "RPG"), tên hệ máy | Bảng dịch trong database | `catalog.category_translations`, `catalog.system_translations` |
| **4. Email gửi đi** | Email OTP quên mật khẩu, email chào mừng | Spring `MessageSource` + template theo locale | `messages_vi.properties`, `messages_en.properties` ở Backend |

* **Nguyên tắc cốt lõi cho nhóm 2 — Backend không dịch cho API:**
  - Response lỗi của API **luôn** mang `error.code` (mã máy đọc, ví dụ `SAVE_SLOT_LOCKED`). Trường `error.message` chỉ là chuỗi tiếng Anh dùng cho log và debug, **Frontend không được hiển thị trực tiếp cho người dùng**.
  - Frontend nhận `code`, tra file dịch để hiển thị đúng ngôn ngữ đang chọn. Nhờ vậy Backend không cần biết gì về ngôn ngữ, và thêm ngôn ngữ mới không phải deploy lại Backend.
  - Ngoại lệ duy nhất là nhóm 4 (email): Backend **buộc** phải dịch vì nó là bên gửi nội dung trực tiếp tới người dùng.

* **Lưu ngôn ngữ ưa thích của người dùng:**
  - Thêm cột `preferred_locale VARCHAR(5) DEFAULT 'vi'` vào `iam.users`. Backend dùng giá trị này để chọn template khi gửi email (nhóm 4).
  - Với khách chưa đăng nhập: xác định locale theo thứ tự ưu tiên **URL path → cookie `NEXT_LOCALE` → header `Accept-Language` → mặc định `vi`**.

* **Yêu cầu về SEO (kéo theo từ NFR về SSR/SSG):**
  - URL phải chứa locale để search engine index được từng phiên bản ngôn ngữ: `nestgame.me/games/mario` (vi, mặc định) và `nestgame.me/en/games/mario` (en).
  - Mỗi trang phải sinh thẻ `hreflang` trỏ chéo giữa các phiên bản ngôn ngữ và thẻ `canonical`.
  - `<html lang="...">` phải khớp locale đang hiển thị (yêu cầu accessibility — trình đọc màn hình dựa vào thuộc tính này để chọn giọng đọc).

* **Định dạng theo vùng (Localization - l10n):**
  - Ngày tháng, số, thời lượng chơi game phải định dạng qua `Intl.DateTimeFormat` / `Intl.NumberFormat` theo locale, **không** hardcode `DD/MM/YYYY`.
  - Chuỗi có số lượng phải dùng cơ chế pluralization của ICU MessageFormat (ví dụ `{count, plural, =0 {chưa có bình luận} other {# bình luận}}`), không nối chuỗi thủ công.

* **Phạm vi KHÔNG dịch (quyết định có chủ đích):**
  - **Tên game (`catalog.games.title`)** giữ nguyên bản gốc — đây là danh từ riêng ("Super Mario Bros" không dịch sang tiếng Việt).
  - **Mô tả game (`catalog.games.description`)** không đa ngôn ngữ ở Phase 1–2. Nếu cần sau này, bổ sung bảng `catalog.game_translations` theo đúng mẫu của `category_translations` — thiết kế hiện tại không cản trở việc mở rộng này.
  - **Nội dung do người dùng tạo** (bình luận) không dịch tự động.

---

---

## 2. Yêu cầu Phi chức năng (Non-Functional Requirements - NFR)

Ngoài các yêu cầu chức năng, hệ thống cần đáp ứng các chỉ tiêu kỹ thuật phi chức năng sau:

### A. Hiệu năng (Performance)
* **Thời gian phản hồi API:** P95 ≤ 200ms cho các endpoint đọc dữ liệu (GET), P95 ≤ 500ms cho các endpoint ghi dữ liệu (POST/PUT).
* **Khả năng xử lý đồng thời:** Hệ thống hỗ trợ tối thiểu 500 người dùng trực tuyến đồng thời nhờ Virtual Threads.
* **Tải trang Frontend:** Largest Contentful Paint (LCP) ≤ 2.5 giây, First Input Delay (FID) ≤ 100ms, nhờ tối ưu SSR/SSG và Lazy loading WASM.

### B. Khả năng Mở rộng (Scalability)
* **Horizontal Scaling (tương lai):** Nhờ kiến trúc Modular Monolith + Loose Coupling giữa các schema, hệ thống sẵn sàng tách module thành Microservices khi quy mô người dùng vượt quá 10,000 CCU.
* **Database Partitioning:** Bảng `play_history` được Range Partition theo thời gian để duy trì hiệu năng truy vấn ngay cả khi dữ liệu tăng lên hàng triệu bản ghi.

### C. Độ tin cậy (Reliability)
* **Tỷ lệ khả dụng mục tiêu (Uptime):** ≥ 99.5% (tương đương ~3.6 giờ downtime/tháng).
* **Sao lưu dữ liệu:** PostgreSQL được cấu hình backup tự động hàng ngày (pg_dump) và lưu trữ 7 bản sao lưu gần nhất.
* **Khôi phục thảm họa (Disaster Recovery):** Dữ liệu S3/MinIO được cấu hình versioning để có thể khôi phục file ROM và Save State bị xóa nhầm.

### D. Bảo mật (Security)
* **Mã hóa:** Toàn bộ giao tiếp qua HTTPS/TLS 1.3. Mật khẩu được băm BCrypt (cost factor = 10).
* **Nguyên tắc tối thiểu quyền (Least Privilege):** Người dùng chỉ có các quyền tối thiểu cần thiết cho vai trò của mình thông qua ma trận Role-Function-Action.
* **Kiểm tra bảo mật:** Tích hợp SpotBugs + FindSecBugs vào CI/CD pipeline để quét lỗ hổng tự động trước mỗi lần merge code.

### E. Khả năng Bảo trì (Maintainability)
* **Tỷ lệ bao phủ Unit Test:** ≥ 80% đối với tầng Application (Use Cases) và Domain.
* **Quy chuẩn Code:** Bắt buộc tuân thủ Google Java Style (Spotless), ESLint + Prettier (Frontend) và Conventional Commits.
* **Tài liệu hóa:** Mọi API endpoint đều được tự động sinh tài liệu qua SpringDoc OpenAPI (Swagger UI) tại đường dẫn `/swagger-ui.html`.

### F. Quy chuẩn Giao diện Liquidglass (UI/UX Standards)
* **Độ tương phản (Contrast Ratio):** Tất cả các văn bản viết trên nền kính mỏng phải tuân thủ chuẩn WCAG 2.1 AA với độ tương phản tối thiểu là **4.5:1** đối với văn bản thường và **3:1** đối với văn bản lớn.
* **Chuyển động (Transitions):** Thời gian phản hồi của mọi hiệu ứng di chuột (hover), đổi trạng thái (active) và chuyển trang trong Next.js không được vượt quá **200ms** để giữ trải nghiệm mượt mà.
* **Khả năng tương thích thiết bị cấu hình thấp:**
  - Hệ thống sử dụng truy vấn phương tiện `@media (prefers-reduced-motion)` để tự động tắt các hiệu ứng nhấp nháy neon, hạt nền chuyển động và giảm độ nhòe `backdrop-filter` trên các máy cấu hình thấp nhằm tối ưu CPU/GPU.
  - Nếu trình duyệt không hỗ trợ `backdrop-filter` (ví dụ một số trình duyệt cũ hoặc thiết bị di động cấu hình quá yếu), hệ thống tự động chuyển sang chế độ dự phòng hiển thị nền **trắng mờ không trong suốt** (`rgb(255 255 255 / 0.9)`) — cập nhật 2026-08-03 theo `DEC-2026-0803-light-mode-primary`; nền dự phòng cũ là màu tối, không còn đúng khi light mode là chế độ chính.
* **Ngân sách `backdrop-filter`:** tối đa khoảng **8 phần tử mỗi màn**, chỉ dùng cho panel lớn. Thẻ nhỏ lặp lại nhiều lần (thẻ KPI, thẻ bình luận) phải dùng gradient đặc `.glass-card-flat`. `backdrop-filter` là thứ tốn GPU nhất trong giao diện này.
* **Phạm vi thiết bị:** giao diện **tối ưu hiển thị cho desktop**, và **có** hỗ trợ responsive. Khi khung nhìn hẹp hơn bố cục đã thiết kế, bảng dữ liệu và ma trận cuộn ngang **trong khung riêng của chúng**; trang **không bao giờ** cuộn ngang toàn cục; không cắt bớt cột và không ẩn chức năng theo kích thước màn.
  - Màn quản trị chốt mốc `min-width: 1320px` — xem `02-rd/screens/admin/admin_shell.md` §2.
  - Các màn còn lại chốt mốc riêng khi viết BD của từng màn; nguyên tắc ở trên áp dụng cho mọi màn.