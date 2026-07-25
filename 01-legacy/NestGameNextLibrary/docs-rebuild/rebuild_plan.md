# 🎮 Kế hoạch Tái cấu trúc & Xây dựng mới NestGame v2 (Arcade Hub)

Tài liệu này vạch ra kế hoạch hoàn chỉnh từ ý tưởng, kiến trúc hệ thống (hướng Modular Monolith và Microservices), các công cụ kiểm soát chất lượng code, bảo mật nâng cao cho đến lộ trình thời gian chi tiết để xây dựng dự án **NestGame v2** từ đầu.

---

## 💡 1. Ý tưởng Cốt lõi (Core Concept)

**NestGame v2** là một nền tảng **Web-based Retro Gaming Hub** cho phép người dùng chơi các trò chơi cổ điển (NES, SNES, GBA, J2ME...) trực tiếp trên trình duyệt web mà không cần cài đặt. Hệ thống mới sẽ được xây dựng lại từ đầu (Greenfield Project) để phục vụ mục tiêu học tập và thực hành các công nghệ tiên tiến nhất trong thiết kế hệ thống, tối ưu hóa hiệu năng, lập trình đa luồng và bảo mật phần mềm.

### Các trụ cột phát triển chính:
1. **Cloud Emulator:** Chơi game đa hệ máy cực mượt thông qua WebAssembly, tối ưu hóa độ trễ đầu vào.
2. **Cloud Save & Progress Sync:** Lưu trạng thái game (Save State) tức thời lên đám mây, tự động chụp màn hình làm thumbnail, đồng bộ giữa các thiết bị.
3. **Social & Arcade Community:** Chat nhóm thời gian thực, tạo phòng chơi chung, hệ thống thành tựu (Achievements), bình luận, đánh giá và bảng xếp hạng người chơi.
4. **Admin Control Center:** Quản lý kho game, phân tích dữ liệu chơi game, theo dõi tài nguyên lưu trữ và giám sát bảo mật hệ thống.

---

## 🏗️ 2. Thiết kế Hệ thống (System Design)

Hệ thống v2 có thể bắt đầu với mô hình **Modular Monolith** để giảm thiểu chi phí vận hành ban đầu, sau đó dễ dàng nâng cấp lên **Microservices** nhờ việc phân rã rõ ràng các Bounded Contexts.

### A. Phương án 1: Kiến trúc Modular Monolith
Toàn bộ hệ thống chạy chung một process nhưng mã nguồn được chia thành các module độc lập ở tầng Domain, giao tiếp nội bộ qua Domain Events của Spring.

```mermaid
graph TD
    %% Client Layer
    FE[Next.js Client App] -->|HTTPS / JWT| Gateway[Spring Security Gateway]
    FE -->|WebSocket| WS[Spring WebSocket Server]

    %% Monolith Boundary
    subgraph Monolith [Spring Boot Modular Monolith]
        Gateway --> IAM[IAM Module]
        Gateway --> Catalog[Game Catalog Module]
        Gateway --> SaveState[Save State Module]
        Gateway --> Interaction[Interaction & Community Module]
        
        IAM -.->|Spring Domain Events| Interaction
        Catalog -.->|Spring Domain Events| SaveState
    end

    %% Storage & Cache Layer
    SaveState -->|CompletableFuture / Async| S3[(MinIO / S3 Object Storage)]
    Catalog -->|Cache-Aside / Redis JSON| Cache[Redis Cache]
    Interaction -->|ZSet / Sorted Set| Leaderboard[Redis In-Memory DB]
    
    IAM -->|JDBC / JPA| DB[(PostgreSQL Main DB)]
    Catalog -->|JDBC / JPA| DB
    SaveState -->|JDBC / JPA| DB
```

---

### B. Phương án 2: Chuyển dịch sang kiến trúc Microservices
Nếu hệ thống mở rộng quy mô lớn (ví dụ: lượng người chơi chơi game và lưu save state tăng đột biến gây nghẽn I/O), hệ thống sẽ được phân rã thành các dịch vụ độc lập (Microservices):

```mermaid
graph TD
    FE[Next.js Client App] -->|Route requests| APIGateway[Spring Cloud API Gateway]
    
    subgraph Microservices [Dịch vụ phân tán]
        APIGateway -->|Auth & User API| IAMService[IAM Service]
        APIGateway -->|Game Metadata API| CatalogService[Catalog Service]
        APIGateway -->|Save State Uploads| SaveStateService[Save State Service]
        APIGateway -->|Chat & Lobby| RealtimeService[Realtime & WS Service]
        APIGateway -->|Comments & Ratings| InteractionService[Interaction Service]
    end

    %% Registry & Config
    Discovery[Eureka / Consul Service Registry] -.-> APIGateway
    Discovery -.-> IAMService
    Discovery -.-> SaveStateService

    %% Message Broker for Async Event-Driven
    IAMService -->|Publish UserCreatedEvent| Broker{Apache Kafka / RabbitMQ}
    InteractionService -->|Publish GamePlayedEvent| Broker
    Broker -->|Subscribe & Sync Counters| CatalogService
    Broker -->|Subscribe & Unlock Achievements| InteractionService

    %% Databases
    IAMService --> DB1[(IAM PostgreSQL)]
    CatalogService --> DB2[(Catalog PostgreSQL)]
    SaveStateService --> S3[(MinIO / AWS S3)]
    InteractionService --> DB3[(Interaction PostgreSQL)]
    InteractionService --> Redis[(Redis Leaderboard & Locks)]
```

#### Khi chuyển sang Microservices, các cấu phần thay đổi thế nào?
1. **Phân rã Cơ sở dữ liệu (Database per Service):** Mỗi dịch vụ quản lý một database riêng. Ví dụ: `SaveStateService` không truy cập trực tiếp bảng `users` của `IAMService`, mà chỉ nhận diện qua `user_id`.
2. **API Gateway (Spring Cloud Gateway):** Đóng vai trò là điểm đầu vào duy nhất. Thực hiện routing, giới hạn băng thông (Rate Limiting với Redis), validate JWT tập trung và đính kèm thông tin người dùng vào headers trước khi forward vào các dịch vụ bên trong.
3. **Service Discovery (Eureka / Consul):** Giúp các dịch vụ tự động đăng ký địa chỉ IP/Port và tìm thấy nhau một cách động mà không cần cấu hình cứng.
4. **Event-Driven Broker (Kafka / RabbitMQ):** Dùng để đồng bộ dữ liệu bất đồng bộ. Khi người dùng hoàn thành màn chơi, `InteractionService` bắn event lên Kafka. `CatalogService` lắng nghe để cộng dồn lượt chơi (`play_count`) mà không tạo ra các cuộc gọi HTTP đồng bộ (REST/gRPC) gây nghẽn luồng.
5. **Cấu hình tập trung (Spring Cloud Config / Consul KV):** Lưu cấu hình của tất cả các dịch vụ ở một kho chung (như Git repository), cho phép thay đổi cấu hình nóng (refresh scope) mà không cần deploy lại code.

---

## 🚀 3. Các Tính năng Nâng cao Kỹ năng (Skill Builder Features)

### A. Lập trình Java Nâng cao (Java Advanced) & Đa luồng (Multithreading)
1. **Java 21 Virtual Threads:**
   - Cấu hình Spring Boot Tomcat sử dụng luồng ảo để xử lý các kết nối tải ROM game và upload file save state. Đảm bảo hệ thống chịu tải cao mà không bị cạn kiệt luồng (thread starvation).
2. **Xử lý Save State Bất đồng bộ & Nén Dữ liệu:**
   - Khi người dùng nhấn Save, Frontend sẽ gửi dữ liệu nhị phân (.state) thô. Backend sử dụng luồng bất đồng bộ (`CompletableFuture` + `ExecutorService` tùy chỉnh) để nén dữ liệu bằng thuật toán GZIP nhằm giảm kích thước file trước khi đẩy lên MinIO/S3, rút ngắn thời gian phản hồi API về mức < 100ms.
3. **Khóa phân tán (Redis Distributed Lock) cho Save Slot:**
   - Sử dụng **Redisson** để khóa tài nguyên khi người chơi thực hiện ghi đè hoặc tạo Save State mới trên cùng một slot. Ngăn chặn triệt để xung đột ghi dữ liệu (Race Condition) trong môi trường phân tán hoặc khi client spam nút Save liên tục.
4. **Cơ chế Event-Driven trong Monolith (Spring Events) hoặc Kafka (Microservices):**
   - Sử dụng Spring Application Events bất đồng bộ (Monolith) hoặc Apache Kafka (Microservices) để xử lý các tác vụ tách rời như: khi người dùng hoàn thành một trò chơi, hệ thống sinh ra `GamePlayedEvent`, module thành tựu lắng nghe và mở khóa danh hiệu mà không làm chậm giao dịch chính.

### B. Lập trình Frontend Nâng cao (Frontend Advanced)
1. **Feature-Sliced Design (FSD) Architecture:**
   - Tổ chức mã nguồn Next.js rõ ràng theo các tầng: `app`, `pages`, `widgets`, `features`, `entities`, `shared`. Giải quyết triệt để tình trạng code rác và phụ thuộc chéo.
2. **Lazy Loading Emulator & WASM Core:**
   - Chỉ tải các module giả lập (`Nostalgist.js` và file WebAssembly `.wasm`) bằng Dynamic Import của Next.js khi người dùng click vào nút "Play". Tối ưu hóa điểm số Lighthouse và tốc độ tải trang đầu tiên.
3. **Gamepad & Mapping API:**
   - Xây dựng lớp xử lý đầu vào nâng cao, tương tác trực tiếp với API Gamepad của trình duyệt để hỗ trợ kết nối tay cầm chơi game vật lý, cho phép người dùng tùy biến sơ đồ bàn phím của riêng họ.
4. **Hiệu ứng Retro Cyberpunk UI:**
   - Thiết kế giao diện cực đẹp kết hợp glassmorphism, hiệu ứng nhiễu quét CRT (CRT scanline overlay), glitch text khi hover, và các chuyển động mượt mà bằng **Framer Motion** và **Tailwind CSS**.

### C. Bảo mật Toàn diện (Security Hardening)
1. **Chống SQL Injection (SQLi):**
   - Áp dụng các quy tắc kiểm tra tĩnh (Static Analysis) và sử dụng JPA Criteria API hoặc Parameterized Query cho tất cả các câu truy vấn động. Cấm tuyệt đối việc cộng chuỗi trong native SQL queries.
2. **Chống Cross-Site Scripting (XSS):**
   - Tích hợp thư viện **Jsoup Sanitizer** ở tầng DTO/Service để làm sạch hoàn toàn các dữ liệu đầu vào chứa HTML/Script trong phần bình luận (comments), tên hiển thị (display name) trước khi lưu trữ vào cơ sở dữ liệu.
   - Triển khai HTTP Header **Content-Security-Policy (CSP)** chặt chẽ trên Next.js và Spring Boot để chặn mọi script inline không được cấp phép.
3. **Chống Cross-Site Request Forgery (CSRF):**
   - Thiết lập cơ chế bảo mật Double Token. JWT Access Token được lưu trữ trực tiếp trong bộ nhớ ứng dụng (React Context/Zustand), còn Refresh Token được lưu trong cookie có thuộc tính `HTTP-Only, Secure, SameSite=Strict`.
   - Sử dụng cơ chế kiểm tra token CSRF hoặc tùy biến Spring Security để loại bỏ hoàn toàn các vụ tấn công CSRF.
4. **Phòng chống DDoS & Scrapers (Rate Limiting):**
   - Áp dụng giải thuật Token Bucket qua **Bucket4j** kết hợp với Redis để giới hạn tần suất request (Rate Limiting) dựa trên IP và JWT Token. Đặc biệt áp dụng giới hạn nghiêm ngặt với API login, reset password OTP và tải file ROM game.

### D. Hệ thống Tương tác & Real-time nâng cao
1. **Bảng xếp hạng Real-time (Leaderboard):**
   - Sử dụng cấu trúc dữ liệu **Redis Sorted Set** (`ZSet`) để lưu điểm số và thời gian chơi của game thủ. Cho phép tính toán bảng xếp hạng toàn server tức thời với độ phức tạp thuật toán chỉ là $O(\log(N))$.
2. **WebSocket Chat Room & Trạng thái Online:**
   - Tích hợp Spring WebSocket + STOMP để tạo phòng chat toàn hệ thống hoặc phòng chat riêng biệt cho mỗi game, cho phép hiển thị trạng thái hoạt động (Đang chơi Contra, Online, Offline) của bạn bè theo thời gian thực.

---

### E. Công cụ Đảm bảo Chất lượng Code & Kiểm thử Bảo mật (QA & Security Automation)
Để đảm bảo code sạch, chuẩn và an toàn tuyệt đối trước các lỗ hổng OWASP Top 10, chúng ta sẽ áp dụng các bộ công cụ kiểm soát cực mạnh sau vào chu trình phát triển:

| Công cụ | Loại hình | Vai trò trong dự án NestGame v2 | Cách thiết lập / Tích hợp |
| :--- | :--- | :--- | :--- |
| **Spotless** | Code Formatter | Tự động định dạng mã nguồn Java theo chuẩn Google Java Style. Ngăn chặn việc đẩy code không đồng bộ định dạng lên Git. | Cài đặt làm Plugin Maven/Gradle. Chạy lệnh `mvn spotless:apply` trước khi commit hoặc ép buộc check khi build (`spotless:check`). |
| **Checkstyle** | Linter (Tĩnh) | Áp dụng bộ quy tắc coding standards nghiêm ngặt (độ dài method, số lượng tham số, cách đặt tên, thứ tự import). | Tích hợp file `checkstyle.xml` vào build pipeline. Build sẽ lỗi (failed) nếu phát hiện vi phạm quy tắc. |
| **SpotBugs** + *FindSecBugs* | SAST (Kiểm thử tĩnh bảo mật) | Quét bytecode để tìm các lỗi logic (Null Pointer, Resource Leak) và các lỗ hổng bảo mật nghiêm trọng (SQL Injection ẩn, Cryptography yếu, Path Traversal). | Chạy thông qua Maven Plugin trong pha đóng gói (`mvn spotbugs:check`). |
| **OWASP ZAP** | DAST (Kiểm thử động bảo mật) | Giả lập tấn công mạng (Penetration Testing) tự động vào các cổng API của hệ thống (quét SQLi, XSS, CSRF, cấu hình HTTP header sai lệch). | Chạy công cụ quét qua Docker Container định kỳ hoặc sau khi deploy code lên môi trường Staging/UAT để xuất báo cáo lỗ hổng. |
| **JaCoCo** | Code Coverage | Đo lường độ phủ của Unit Test/Integration Test đối với mã nguồn. | Cấu hình trong Maven để xuất báo cáo HTML và cài đặt ngưỡng chặn (ví dụ: tối thiểu 80% coverage cho module Domain/Application để build thành công). |

---

## 📅 4. Lộ trình Thực hiện & Thời gian (Timeline: 12 Tuần)

Lộ trình được thiết kế chia nhỏ thành các chặng chạy (Sprints), đảm bảo xây dựng hệ thống bền vững từ lõi ra ngoài.

```text
Tuần 01 - 02: Thiết lập Kiến trúc (Monolith hoặc Microservices), Cài đặt Tooling Quality (Spotless, Checkstyle, SpotBugs, Jacoco)
Tuần 03 - 04: Phát triển Module IAM & Bảo mật cốt lõi (XSS, CSRF, JWT Cookie)
Tuần 05 - 06: Quản lý Kho game, Tối ưu SQL & Object Storage (MinIO ROM Storage)
Tuần 07 - 08: Tích hợp Giả lập WASM & Xử lý Save State đa luồng bất đồng bộ (Redisson Lock)
Tuần 09 - 10: Xây dựng tính năng thời gian thực (Leaderboard Redis, WebSocket Chat)
Tuần 11 - 12: Load test (JMeter/k6), Quét bảo mật tự động bằng OWASP ZAP & Triển khai Production
```

### Chi tiết các Sprints:

#### 🏁 Sprint 1: Nền móng Hệ thống & Tooling Quality (Tuần 1 - 2)
* **Backend:**
  - Setup Maven multi-module (cho Monolith) hoặc khởi tạo khung Repo Spring Boot độc lập (cho Microservices: Gateway, Config, Eureka, IAM, Catalog, SaveState).
  - Cấu hình Spring Boot 3.2 chạy trên Java 21 với Virtual Threads.
  - Setup Docker Compose chạy PostgreSQL, Redis, và MinIO ở local.
  - **Tích hợp Chất lượng Code:** Thêm plugin **Spotless** (với Google Java Format), **Checkstyle** (định nghĩa file XML quy tắc chuẩn), và **SpotBugs** kèm plugin **FindSecBugs** vào file `pom.xml`. Thiết lập build sẽ dừng ngay nếu có lỗi Checkstyle hoặc SpotBugs.
  - Cấu hình plugin **JaCoCo** yêu cầu tối thiểu 80% code coverage cho các lớp xử lý nghiệp vụ chính.
* **Frontend:**
  - Setup cấu trúc thư mục Next.js 16 FSD. Cấu hình Tailwind CSS theo tông màu Retro-Futurism: background `#0F0F23`, primary `#7C3AED`, secondary `#A78BFA`, accent `#F43F5E`.

#### 🔐 Sprint 2: Xác thực & Bảo mật (Tuần 3 - 4)
* **Backend:**
  - Viết dịch vụ IAM an toàn. Cấu hình Spring Security với JWT Authentication.
  - Viết API đăng ký, đăng nhập và cấp phát cặp token: Access Token (JSON body) và Refresh Token (HTTP-Only Cookie).
  - Tích hợp Rate limiting trên API xác thực bằng Redis và Bucket4j.
  - Viết Jsoup Sanitizer Filter để tự động lọc mã độc XSS ở mọi đầu vào văn bản.
* **Frontend:**
  - Tạo UI đăng ký/đăng nhập dạng Modal lồng kính (glassmorphism) đẹp mắt.
  - Cài đặt Axios Interceptor để xử lý tự động gia hạn token dưới nền khi nhận mã lỗi 401.

#### 📦 Sprint 3: Database & Quản lý ROM Game (Tuần 5 - 6)
* **Backend:**
  - Thiết kế database schema hoàn chỉnh. Tạo các composite indexes tối ưu cho truy vấn tìm kiếm và lọc game.
  - Xây dựng API quản lý game và category. Tải file ROM game trực tiếp lên MinIO bằng cơ chế bất đồng bộ, database chỉ lưu trữ metadata.
  - Viết API tìm kiếm game nâng cao dùng PostgreSQL Full-Text Search. Ngăn chặn hoàn toàn SQL Injection bằng parameterized SQL.
  - Tích hợp Redis cache cho các endpoint đọc nhiều: Featured Games, Categories.
* **Frontend:**
  - Xây dựng trang chủ chứa thanh tìm kiếm thông minh (có debounce), danh mục game, game nổi bật.
  - Thiết kế các thẻ game có hiệu ứng zoom, glow và hiệu ứng glitch retro khi di chuột qua.

#### 🕹️ Sprint 4: Giả lập NES & Cloud Save Engine (Tuần 7 - 8)
* **Backend:**
  - Viết API Save State: Nhận file `.state` và ảnh chụp màn hình `.png` dạng multipart.
  - Sử dụng `CompletableFuture.runAsync` để đẩy file lên MinIO song song nhằm giảm thời gian block luồng.
  - Áp dụng khóa phân tán Redisson Lock bảo vệ mỗi slot save để tránh tình trạng Race Condition ghi đè dữ liệu.
* **Frontend:**
  - Tích hợp giả lập NES (`Nostalgist`) chạy bằng WebAssembly. Tải động (lazy load) chỉ khi bắt đầu chơi.
  - Thiết kế bảng điều khiển giả lập dạng CRT monitor cổ điển.
  - Phát triển tính năng chụp màn hình canvas làm ảnh thumbnail và tải ngược lên API Save State bất đồng bộ.

#### 💬 Sprint 5: Real-time, Tính năng bổ sung & Tối ưu (Tuần 9 - 10)
* **Backend:**
  - Tích hợp Redis Sorted Set để cập nhật và trả về bảng xếp hạng người chơi chơi nhiều nhất theo tuần.
  - Setup Spring WebSocket Server phục vụ cho chat room dưới mỗi game và cập nhật trạng thái online của bạn bè.
  - Áp dụng Spring Events hoặc Kafka Message Listener để mở khóa thành tựu của người chơi một cách bất đồng bộ sau khi kết thúc lượt chơi game.
* **Frontend:**
  - Thiết kế cửa sổ Chat room ngay bên cạnh khung giả lập game.
  - Xây dựng trang cá nhân (Profile) chứa lịch sử chơi, huy hiệu thành tựu và danh sách game yêu thích với giao diện đẹp mắt.

#### 🛡️ Sprint 6: Load test, Security Scan & Đóng gói (Tuần 11 - 12)
* **Kiểm thử & Tối ưu:**
  - Sử dụng **k6** viết kịch bản load test giả lập 500 CCU đồng thời thực hiện thao tác chơi game và ghi nhận save state.
  - Chạy quét lỗ hổng ứng dụng tự động bằng **OWASP ZAP** trên môi trường Staging/Docker container để tìm kiếm các lỗi bảo mật XSS, SQLi, CSRF, cấu hình sai lầm SSL/TLS và session. Khắc phục tất cả các lỗi được ZAP phát hiện có mức độ nghiêm trọng từ Medium trở lên.
  - Tối ưu hóa dung lượng build Next.js, cấu hình nén gzip/brotli cho server.
* **Đóng gói:**
  - Viết Dockerfile cho các service Frontend, Backend (và Gateway/Discovery nếu chọn Microservices).
  - Setup quy trình CI/CD tự động chạy lint check (Spotless, Checkstyle), chạy test coverage (JaCoCo), build Docker image và deploy lên VPS/Staging.
