## 5. Đặc tả Yêu cầu Chức năng (Functional Requirements - PRD)

NestGame v2 bao gồm 5 Module chức năng chính, mỗi module có các yêu cầu kỹ thuật và trải nghiệm người dùng cụ thể:

### A. Module IAM & Auth (Identity & Access Management)
* **Đăng ký / Đăng nhập:**
  - Hỗ trợ đăng ký bằng Email, mật khẩu được băm bằng thuật toán **BCrypt** (độ phức tạp rounds = 10).
  - Tích hợp đăng nhập bên thứ ba (Google, Facebook, Github, Yahoo...) sử dụng luồng PKCE an toàn, hỗ trợ liên kết nhiều tài khoản mạng xã hội vào cùng một tài khoản chính thông qua bảng liên kết riêng.
* **Quy tắc xử lý xung đột Email khi đăng nhập OAuth (Account Conflict Policy):**
  - Khi người dùng đăng nhập OAuth, hệ thống tra bảng `iam.user_social_accounts` theo cặp `(provider, provider_user_id)` và xử lý theo 3 nhánh:

| Nhánh | Điều kiện | Xử lý |
| :--- | :--- | :--- |
| **(a) Đã liên kết** | Tìm thấy bản ghi `(provider, provider_user_id)` | Đăng nhập thành công, cấp Access + Refresh Token |
| **(b) Email đã tồn tại nhưng chưa liên kết** | Không tìm thấy bản ghi liên kết, **nhưng** email từ provider đã tồn tại trong `iam.users.email` | **Từ chối đăng nhập.** Trả lỗi `EMAIL_ALREADY_REGISTERED` (HTTP 409) với hướng dẫn: *"Email này đã được đăng ký. Vui lòng đăng nhập bằng mật khẩu, sau đó vào Cài đặt → Tài khoản liên kết để kết nối {provider}."* **Tuyệt đối không tự động liên kết** |
| **(c) Hoàn toàn mới** | Không có bản ghi liên kết, email chưa tồn tại | Tạo user mới + bản ghi liên kết. `password_hash = NULL`. Sinh `username` tự động từ email, thêm hậu tố số nếu trùng |

  - **Vì sao không tự động liên kết ở nhánh (b):** Đây là lỗ hổng **Account Takeover qua Pre-registration**. Kẻ tấn công đăng ký tài khoản NestGame bằng email của nạn nhân (`victim@gmail.com`) trước, chờ nạn nhân đăng nhập bằng Google. Nếu hệ thống tự động liên kết, nạn nhân sẽ đăng nhập vào chính tài khoản mà kẻ tấn công đang giữ mật khẩu → kẻ tấn công đọc được toàn bộ dữ liệu của nạn nhân. Chiều ngược lại cũng nguy hiểm: nếu provider không xác thực email (`email_verified = false`), kẻ tấn công tạo tài khoản OAuth khai email của nạn nhân để chiếm tài khoản có sẵn.
  - **Điều kiện tiên quyết bắt buộc:** chỉ chấp nhận email từ provider khi trường `email_verified` (Google) / `verified` (Github) trả về `true`. Nếu provider không cung cấp email hoặc email chưa xác thực → không tạo user, yêu cầu người dùng bổ sung và xác thực email qua OTP trước.
* **Liên kết tài khoản mạng xã hội (Account Linking):**
  - Việc liên kết **chỉ được thực hiện từ trạng thái đã đăng nhập**: người dùng vào Cài đặt → Tài khoản liên kết → chọn provider → hoàn tất luồng OAuth → hệ thống gắn `provider_user_id` vào chính `user_id` đang đăng nhập.
  - Nếu `(provider, provider_user_id)` đó đã liên kết với một user khác → trả lỗi `SOCIAL_ACCOUNT_ALREADY_LINKED` (409).
  - Cho phép hủy liên kết, **trừ khi** đó là phương thức đăng nhập cuối cùng còn lại (user có `password_hash = NULL` và chỉ còn 1 liên kết) → trả lỗi `LAST_AUTH_METHOD` (409) để tránh người dùng tự khóa mình khỏi tài khoản.
  - Cấp phát Access Token (JWT hết hạn sau 15 phút, lưu trong Header) và Refresh Token (hết hạn sau 7 ngày, lưu trong HTTP-Only cookie, SameSite=Strict).
* **Quên mật khẩu & OTP:**
  - Hệ thống gửi mã OTP 6 chữ số qua Email (sử dụng Spring Mailer bất đồng bộ qua luồng ảo, cấu hình Gmail SMTP hoặc SendGrid). Mã OTP lưu trong Redis với TTL là 5 phút.
  - Giới hạn thử lại OTP tối đa 3 lần. Nếu quá giới hạn, OTP lập tức bị vô hiệu hóa để chặn brute force.
* **Quản lý Hồ sơ Cá nhân (Profile):**
  - Người dùng có thể cập nhật ảnh đại diện (upload avatar lên MinIO/S3 bucket `nestgame-avatars`), sửa tiểu sử (bio) và tùy chỉnh cấu hình phím điều khiển (keybinding config lưu dạng JSON).
* **Hệ thống Phân quyền (RBAC - Role-Based & Fine-Grained Authorization):**
  - Hệ thống sử dụng mô hình phân quyền dựa trên mối quan hệ **Role (Vai trò) -> Function (Chức năng) -> Action (Hành động)** theo sơ đồ ERD của hệ thống:
    * **Role:** Nhóm vai trò người dùng (ví dụ: `ROLE_USER`, `ROLE_ADMIN`).
    * **Function:** Các tài nguyên/chức năng hệ thống cần bảo vệ (ví dụ: `USER_PROFILE`, `USER_MANAGEMENT`, `GAME_CATALOG`, `SAVE_STATE`, `COMMENT`, `TOURNAMENT`, `ADMIN_DASHBOARD`, `AUDIT_LOG`).
    * **Action:** Hành động cụ thể trên chức năng đó (ví dụ: `CREATE`, `READ`, `UPDATE`, `DELETE`).
  - **Ma trận Phân quyền (Role - Function - Action Matrix):**

| Chức năng (Function) | Hành động (Action) | ROLE_USER | ROLE_ADMIN | Mô tả |
| :--- | :--- | :---: | :---: | :--- |
| **USER_PROFILE** | `UPDATE` | | | Cập nhật hồ sơ cá nhân |
| **USER_MANAGEMENT** | `READ` / `UPDATE` | | | Xem danh sách user, ban/unban, phân vai trò |
| **GAME_CATALOG** | `READ` | | | Xem danh sách game, tìm kiếm, tải ROM game |
| | `CREATE` / `UPDATE` / `DELETE` | | | Quản trị game và hệ máy (CRUD) |
| **SAVE_STATE** | `READ` / `CREATE` / `DELETE` | | | Tải, tạo và xóa các file save state cá nhân |
| **COMMENT** | `CREATE` / `DELETE_OWN` | | | Đăng bình luận và tự xóa bình luận của mình |
| | `DELETE_ANY` (MODERATE) | | | Xóa bình luận của bất kỳ ai (kiểm duyệt) |
| **TOURNAMENT** | `READ` / `JOIN` | | | Đăng ký tham gia giải đấu và xem kết quả |
| | `CREATE` / `UPDATE` / `DELETE` | | | Tạo giải đấu, xếp lịch, duyệt kết quả đấu |
| **ADMIN_DASHBOARD** | `READ` | | | Xem dashboard báo cáo và thống kê toàn hệ thống |
| **AUDIT_LOG** | `READ` | | | Xem nhật ký hoạt động của các Admin |

### A2. Module Admin & Audit (Quản trị Hệ thống)
* **Dashboard Thống kê:**
  - Hiển thị tổng số user, game, lượt chơi, bình luận mới, đánh giá trung bình hệ thống.
* **Quản lý CRUD tập trung:**
  - Admin có toàn quyền CRUD đối với: Users (ban/unban, đổi role), Games (thêm/sửa/xóa, toggle featured), Categories, Systems (Hệ máy), Comments, Ratings.
* **Trang Quản lý Phân quyền (Permissions Management):**
  - Hiển thị ma trận phân quyền dạng bảng (Role × Function × Action) cho phép Admin xem và chỉnh sửa trực quan quyền hạn của từng vai trò.
  - Hỗ trợ tạo/sửa/xóa **Role** mới (ví dụ: `ROLE_MODERATOR`) và gán các quyền hành động (Function-Action) tương ứng bằng giao diện checkbox.
  - Hỗ trợ tạo/sửa/xóa **Function** mới khi có module nghiệp vụ mới được bổ sung vào hệ thống.
  - Mọi thay đổi phân quyền đều được ghi vào Audit Log để truy vết.
* **Nhật ký hoạt động (Audit Log):**
  - Mọi thao tác của admin được ghi lại: ai thực hiện (`admin_user_id`), hành động gì (`action`), lên đối tượng nào (`target_type`, `target_id`), chi tiết (`details`) và IP address.

### B. Module Game Catalog (Kho Game & Quản lý ROM)
* **Quản lý Game (CRUD):**
  - Chỉ tài khoản có quyền `ROLE_ADMIN` mới được thêm, sửa, xóa thông tin game và tải file ROM game lên hệ thống.
  - File ROM (`.nes`, `.gba`...) được tải lên S3/MinIO và tạo đường dẫn ký danh bảo mật (Presigned URL) có thời gian hết hạn ngắn (ví dụ: 10 phút) để tránh việc chia sẻ link tải trực tiếp ra ngoài.
* **Tìm kiếm & Phân trang:**
  - API tìm kiếm game hỗ trợ phân trang (`page`, `size`), sắp xếp theo điểm đánh giá, số lượt chơi hoặc ngày thêm mới.
  - Hỗ trợ tìm kiếm không dấu và fuzzy search sử dụng cấu hình Postgres Trigram Index.

### C. Module Save State (Lưu Tiến trình Chơi Game)
* **Cơ chế lưu slot:**
  - Mỗi tài khoản được cấp tối đa 5 Slots lưu game cho mỗi đầu game.
  - Khi lưu, Frontend gửi lên: `gameId`, `slotIndex` (1-5), `stateData` (chuỗi nhị phân trạng thái emulator) và `thumbnail` (ảnh screenshot base64 dạng PNG hiển thị trạng thái lúc lưu game).
* **Xử lý hiệu năng cao:**
  - Để tránh nghẽn luồng xử lý giao diện (UI Thread) gây giật lag hoặc tụt khung hình (FPS drop) khi đang chơi game giả lập, việc nén (trước khi upload) và giải nén (sau khi download) dữ liệu Save State nhị phân (dung lượng có thể lên tới vài MB) ở phía Client bắt buộc phải được xử lý bất đồng bộ trong một **Web Worker**.
  - File state nhị phân được Backend nén thêm một lần nữa bằng GZIP stream ở một thread bất đồng bộ tách biệt (Virtual Threads) trước khi đẩy lên S3/MinIO để tối ưu hóa không gian lưu trữ và băng thông truyền tải.
  - Sử dụng Redisson lock khóa slot theo cấu trúc key: `lock:save-state:user:{userId}:game:{gameId}:slot:{slotIndex}` để chặn ghi đè dữ liệu đồng thời từ các thiết bị khác nhau.

### D. Module Interaction & Engagement (Tương tác cộng đồng)
* **Bình luận & Đánh giá (Comments & Ratings):**
  - Người dùng có thể viết bình luận và chấm điểm đánh giá (1-5 sao) cho game.
  - Nội dung bình luận bắt buộc phải đi qua bộ lọc **Jsoup HTML Sanitizer** để loại bỏ hoàn toàn các ký tự mã độc XSS.
* **Lịch sử chơi & Yêu thích (History & Favorites):**
  - Mỗi khi người dùng bấm "Play Game", hệ thống lưu lại bản ghi lịch sử gồm `user_id`, `game_id`, `played_at`, `duration_seconds`. Bảng này được **Range Partitioned** theo thời gian để truy vấn tải cực nhanh.
  - Hệ thống tự động phát một sự kiện nội bộ `GamePlayedEvent` bất đồng bộ thông qua `@Async` và luồng ảo để đồng bộ và tăng số lượt chơi (`play_count`) của game, kết hợp cập nhật lên bảng xếp hạng Redis Sorted Set mà không tạo ra giao dịch block luồng chính.

### E. Module Real-time & WebSocket (Tương tác Thời gian thực)
* **Lobby & Chat room:**
  - Tích hợp WebSocket (STOMP protocol) để người dùng vừa chơi game vừa có thể chat trực tiếp với những người dùng khác đang chơi cùng game đó trong thời gian thực.
* **Trạng thái Hoạt động (Activity Status):**
  - Hiển thị danh sách bạn bè trực tuyến kèm trạng thái thời gian thực (ví dụ: "Đang chơi Super Mario Bros - Slot 2"). Trạng thái online/offline của người dùng được quản lý hiệu quả bằng Redis Key-Value Store với thời gian hết hạn ngắn (Heartbeat cơ chế).

### F. Module Tournament & Matchmaking (Giải đấu & Cặp đấu Đối kháng)
* **Tổ chức và Phân nhánh Giải đấu (Tournament Bracket):**
  - Cho phép Admin hoặc User đủ điều kiện tạo giải đấu. Tự động sinh sơ đồ nhánh đấu dạng loại trực tiếp (Single/Double Elimination) hoặc đấu vòng tròn.
* **Thể thức thi đấu:**
  - Đua tốc độ/điểm số bất đồng bộ (Asynchronous Speedrun/High Score) kết hợp cơ chế kiểm tra chống gian lận thông qua mã băm và kiểm tra tệp tin Replay phím bấm.
  - Đối kháng trực tiếp thời gian thực (Real-time Netplay Versus) đồng bộ hóa tín hiệu phím bấm giữa hai người chơi thông qua WebSockets và WebRTC DataChannel.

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

## 7. Yêu cầu Phi chức năng (Non-Functional Requirements - NFR)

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
  - Màn quản trị chốt mốc `min-width: 1320px` — xem `02-rd/screens/admin_dashboard.md` §2.
  - Các màn còn lại chốt mốc riêng khi viết BD của từng màn; nguyên tắc ở trên áp dụng cho mọi màn.