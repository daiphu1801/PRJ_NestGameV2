## 🎯 5. Đặc tả Yêu cầu Chức năng (Functional Requirements - PRD)

NestGame v2 bao gồm 5 Module chức năng chính, mỗi module có các yêu cầu kỹ thuật và trải nghiệm người dùng cụ thể:

### A. Module IAM & Auth (Identity & Access Management)
* **Đăng ký / Đăng nhập:**
  - Hỗ trợ đăng ký bằng Email, mật khẩu được băm bằng thuật toán **BCrypt** (độ phức tạp rounds = 10).
  - Tích hợp đăng nhập bên thứ ba (Google, Facebook, Github, Yahoo...) sử dụng luồng PKCE an toàn, hỗ trợ liên kết nhiều tài khoản mạng xã hội vào cùng một tài khoản chính thông qua bảng liên kết riêng.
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
| **USER_PROFILE** | `UPDATE` | ✅ | ✅ | Cập nhật hồ sơ cá nhân |
| **USER_MANAGEMENT** | `READ` / `UPDATE` | ❌ | ✅ | Xem danh sách user, ban/unban, phân vai trò |
| **GAME_CATALOG** | `READ` | ✅ | ✅ | Xem danh sách game, tìm kiếm, tải ROM game |
| | `CREATE` / `UPDATE` / `DELETE` | ❌ | ✅ | Quản trị game và hệ máy (CRUD) |
| **SAVE_STATE** | `READ` / `CREATE` / `DELETE` | ✅ | ✅ | Tải, tạo và xóa các file save state cá nhân |
| **COMMENT** | `CREATE` / `DELETE_OWN` | ✅ | ✅ | Đăng bình luận và tự xóa bình luận của mình |
| | `DELETE_ANY` (MODERATE) | ❌ | ✅ | Xóa bình luận của bất kỳ ai (kiểm duyệt) |
| **TOURNAMENT** | `READ` / `JOIN` | ✅ | ✅ | Đăng ký tham gia giải đấu và xem kết quả |
| | `CREATE` / `UPDATE` / `DELETE` | ❌ | ✅ | Tạo giải đấu, xếp lịch, duyệt kết quả đấu |
| **ADMIN_DASHBOARD** | `READ` | ❌ | ✅ | Xem dashboard báo cáo và thống kê toàn hệ thống |
| **AUDIT_LOG** | `READ` | ❌ | ✅ | Xem nhật ký hoạt động của các Admin |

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

---

---

## ⚙️ 7. Yêu cầu Phi chức năng (Non-Functional Requirements - NFR)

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
  - Nếu trình duyệt không hỗ trợ `backdrop-filter` (ví dụ một số trình duyệt cũ hoặc thiết bị di động cấu hình quá yếu), hệ thống tự động chuyển sang chế độ dự phòng hiển thị nền màu tối không trong suốt (`bg-slate-950/95`).