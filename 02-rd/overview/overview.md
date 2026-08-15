# Tài liệu Định nghĩa Yêu cầu (Requirements Document - RD)
## Dự án: NestGame v2 - Arcade Hub & Cloud Emulator Platform (Modular Monolith)

Tài liệu **RD (Requirements Document)** này định nghĩa các nền tảng lý thuyết cốt lõi, môi trường phát triển, thiết kế cấu trúc codebase ban đầu, và đặc tả chi tiết các yêu cầu chức năng cho dự án **NestGame v2** hướng theo kiến trúc **Modular Monolith** (Đơn khối phân mô-đun). Đây là bước khởi đầu trong quy trình phát triển chuẩn: **RD (Requirements Document) -> BD (Basic Design) -> Prototype -> DD (Detailed Design)**.

---

## 1. Lý thuyết Nền tảng Cốt lõi (Core Foundational Theories)

Để hệ thống v2 đạt hiệu năng cao, bảo mật tốt và dễ bảo trì, chúng ta cần làm rõ và tuân thủ các nguyên lý công nghệ sau:

### A. Domain-Driven Design (DDD) - Thiết kế hướng Tên miền
DDD giúp giải quyết sự phức tạp của nghiệp vụ bằng cách phân chia hệ thống thành các vùng hiểu biết độc lập:
* **Bounded Context (Bối cảnh giới hạn):** Mỗi nghiệp vụ lớn (như IAM, Game Catalog, Save State) được đóng gói trong một Bounded Context riêng biệt. Trong mô hình Modular Monolith, mỗi context sẽ được triển khai thành một module độc lập (ví dụ: Maven child modules: `nestgame-iam`, `nestgame-catalog`, `nestgame-savestate`).
* **Ubiquitous Language (Ngôn ngữ thống nhất):** Đảm bảo thuật ngữ sử dụng trong code (class, variable, method) trùng khớp 100% với thuật ngữ nghiệp vụ (ví dụ: `SaveState`, `Slot`, `PlayHistory`, `ROM`).
* **Mô hình Domain cốt lõi:**
  - **Aggregate Root (Gốc tập hợp):** Thực thể chính quản lý vòng đời của các thực thể phụ bên trong nó (ví dụ: `User` quản lý các thông tin cá nhân và quyền; `Game` quản lý metadata). Mọi truy cập từ bên ngoài vào Aggregate phải thông qua Aggregate Root.
  - **Value Object (Đối tượng giá trị):** Đối tượng không có định danh (Identity), chỉ mang giá trị thuộc tính (ví dụ: `RatingValue` giới hạn từ 1-5 sao, `EmailAddress` kiểm tra định dạng email). Value Object là bất biến (immutable).
  - **Domain Event (Sự kiện miền):** Sự kiện đã xảy ra trong Domain (ví dụ: `GamePlayedEvent`, `UserRegisteredEvent`). Trong kiến trúc Modular Monolith, các sự kiện này được phát đi bằng bộ phát sự kiện nội bộ của Spring (`ApplicationEventPublisher`) để các module khác lắng nghe và xử lý bất đồng bộ, giúp tách rời logic (decouple) mà không chịu chi phí mạng.

### B. Clean Architecture (Kiến trúc Sạch)
Đảm bảo mã nguồn độc lập với Frameworks, UI, Database và các tác nhân bên ngoài:
* **Quy tắc phụ thuộc (Dependency Rule):** Các lớp bên ngoài chỉ được phép phụ thuộc vào các lớp bên trong, lõi Domain không biết gì về cơ sở dữ liệu hay thư viện Spring Boot.
* **Tách biệt các tầng** — bố cục thư mục cụ thể ở `02-rd/system/codebase_structure.md` §3, chốt theo `DEC-2026-0810-ports-in-out-cqrs`:
  1. **Domain Layer (Lõi):** Aggregates, Value Objects, Domain Services, và **cổng RA** (`domain/ports/out` — repository, hasher, lock). Không có annotation JPA (`@Entity`) hay Spring (`@Component`).
  2. **Application Layer:** **cổng VÀO** (`application/ports/in`, mỗi ca sử dụng một interface một phương thức) + `command/` (handler làm đổi trạng thái) + `query/` (handler chỉ đọc). Ví dụ: `SaveStateCommandHandler` nhận Command, mở transaction, gọi cổng ra để nén và lưu.
  3. **Infrastructure Layer (Adapters):** hiện thực các cổng của Domain/Application (JPA entity, Spring Data, S3/MinIO, Redisson, cấu hình Security).
  4. **Presentation Layer:** điểm tiếp nhận request (REST Controllers, WebSocket endpoints).

  Hai điểm dễ nhầm: **cổng vào không đặt trong `domain`** (chữ ký của nó nhận Command/Query thuộc tầng application, đặt trong domain là import ngược lên application — đúng thứ Dependency Rule cấm); và **`application/usecase/` không còn** — thay bằng cặp `command` / `query`, vì đường ghi cần đi qua aggregate còn đường đọc cần đúng hình dạng màn hình.

### C. Java 21, Spring Boot 4 & Virtual Threads (Luồng ảo)
* **Nền tảng đã chốt:** **JDK 21 (LTS)** + **Spring Boot 4.0** (chạy trên Spring Framework 7, Jakarta EE 11, Spring Security 7). Spring Boot 4 lấy JDK 17 làm mức tối thiểu; dự án chọn 21 để dùng Virtual Threads ổn định (GA từ Java 21) và có sẵn record pattern / pattern matching for switch cho tầng Domain.
* **Virtual Threads (Project Loom):** Khác với Platform Threads ánh xạ 1-1 với luồng hệ điều hành (OS Thread) rất tốn tài nguyên (1MB/thread), Virtual Threads là các luồng cực nhẹ do JVM quản lý (chỉ tốn vài KB bộ nhớ).
* **Cơ chế hoạt động:** Khi một luồng ảo thực hiện chặn I/O (ví dụ: truy vấn PostgreSQL hoặc upload file lên S3), JVM sẽ nhấc luồng ảo đó ra khỏi OS thread (carrier thread) và gán luồng ảo khác vào xử lý. Nhờ đó, hệ thống đơn khối có thể xử lý hàng chục nghìn request đồng thời với tài nguyên tối thiểu.

### D. WebAssembly (WASM) & Emulation
* **WebAssembly:** Định dạng mã nhị phân có hiệu năng gần như native chạy trực tiếp trên sandbox của trình duyệt.
* **Cơ chế giả lập:** Trình duyệt tải core giả lập NES/GBA (được biên dịch từ ngôn ngữ C/C++ sang WASM). Khi người dùng tải file ROM game nhị phân, giả lập WASM sẽ trực tiếp render khung hình lên thẻ HTML5 `<canvas>` và phát âm thanh qua Web Audio API. Tác vụ giả lập hoàn toàn chạy ở client-side, giải phóng hoàn toàn gánh nặng CPU cho server.

### E. Quy chuẩn An toàn thông tin (Bảo mật theo OWASP Top 10)
* **SQL Injection (SQLi):** Xảy ra khi dữ liệu nhập vào của người dùng được nối chuỗi trực tiếp tạo thành câu lệnh SQL. Khắc phục bằng cách sử dụng **Prepared Statements (Parameterized Queries)** trong đó biến truyền vào được coi là giá trị tĩnh chứ không phải mã thực thi.
* **Cross-Site Scripting (XSS):** Kẻ tấn công tiêm các mã script độc hại vào hệ thống để thực thi trên trình duyệt người dùng khác. Khắc phục bằng cách sử dụng **HTML Sanitizer (Jsoup)** để lọc bỏ toàn bộ các thẻ `<script>`, `onload`, `onerror` và cấu hình HTTP Header **Content-Security-Policy (CSP)**.
* **Cross-Site Request Forgery (CSRF):** Kẻ xấu lừa trình duyệt của nạn nhân gửi request độc hại đến server có lưu session/cookie của họ. Khắc phục bằng cách sử dụng cấu hình **CSRF Token** (mỗi request thay đổi trạng thái đều phải mang một mã token ngẫu nhiên chỉ client hợp lệ mới có) kết hợp cookie `SameSite=Strict`.
* **Rate Limiting (Chống DDoS & Brute Force):** Sử dụng giải thuật **Token Bucket** (Bucket4j + Redis) giới hạn tần suất request dựa trên IP và JWT Token. Áp dụng ngưỡng nghiêm ngặt cho các endpoint nhạy cảm: login, register, reset password OTP.

---