### H. Chiến lược Caching Redis (Key Patterns & TTL)

Redis được sử dụng cho 4 mục đích chính trong hệ thống, mỗi loại có cấu trúc key và thời gian sống (TTL) riêng biệt:

| Mục đích | Cấu trúc Key | Kiểu dữ liệu Redis | TTL | Mô tả |
| :--- | :--- | :--- | :--- | :--- |
| Cache danh sách Game | `cache:games:page:{page}:size:{size}` | `STRING (JSON)` | 10 phút | Cache kết quả phân trang danh sách game |
| Cache chi tiết Game | `cache:game:{gameId}` | `STRING (JSON)` | 30 phút | Cache thông tin chi tiết 1 game |
| Cache Game nổi bật | `cache:games:featured` | `STRING (JSON)` | 15 phút | Danh sách game nổi bật hiển thị trên trang chủ |
| Bảng xếp hạng lượt chơi | `leaderboard:games` | `SORTED SET` | Không hết hạn | Score = tổng lượt chơi, dùng `ZREVRANGE` để lấy Top N |
| Mã OTP xác thực | `otp:forgot-password:{email}` | `STRING` | 5 phút | Mã OTP 6 chữ số, tự hủy sau 5 phút |
| Đếm thử OTP | `otp:attempts:{email}` | `STRING (counter)` | 5 phút | Giới hạn tối đa 3 lần thử, reset khi hết TTL |
| Khóa phân tán Save State | `lock:save-state:user:{userId}:game:{gameId}:slot:{slot}` | `STRING (Redisson Lock)` | 30 giây | Chặn ghi đè đồng thời từ nhiều thiết bị |
| Trạng thái Online | `presence:user:{userId}` | `STRING` | 60 giây | Heartbeat cập nhật mỗi 30 giây, hết hạn = offline |
| Rate Limiting | `rate-limit:{ip}:{endpoint}` | `STRING (Bucket4j)` | Tùy endpoint | Token Bucket cho từng IP |

> [!IMPORTANT]
> **Chiến lược xóa Cache (Cache Invalidation):** Khi Admin thêm/sửa/xóa game hoặc khi có sự kiện `GamePlayedEvent`, hệ thống sẽ xóa các key cache liên quan bằng pattern `cache:games:*` và `cache:game:{gameId}` để đảm bảo dữ liệu hiển thị luôn nhất quán.

### I. Chiến lược Lưu trữ S3/MinIO (Bucket & Object Key Structure)

Hệ thống sử dụng MinIO (tương thích AWS S3 API) để lưu trữ các file nhị phân. Cấu trúc bucket và key được thiết kế như sau:

| Bucket | Mục đích | Cấu trúc Object Key | Ví dụ |
| :--- | :--- | :--- | :--- |
| `nestgame-roms` | Lưu file ROM game | `roms/{systemCode}/{gameId}.{ext}` | `roms/NES/550e8400-e29b.nes` |
| `nestgame-avatars` | Lưu ảnh đại diện người dùng | `avatars/{userId}.{ext}` | `avatars/7c9e6679-7425.webp` |
| `nestgame-savestates` | Lưu file Save State nhị phân (đã nén GZIP) | `savestates/{userId}/{gameId}/slot-{index}.gz` | `savestates/7c9e6679/550e8400/slot-3.gz` |
| `nestgame-thumbnails` | Lưu ảnh thumbnail game và screenshot Save State | `thumbnails/games/{gameId}.webp` hoặc `thumbnails/savestates/{saveId}.png` | `thumbnails/games/550e8400.webp` |

**Cơ chế bảo mật truy cập file ROM & Tải dữ liệu gián tiếp:**
* File ROM **không được phép** truy cập công khai (Public Access bị tắt hoàn toàn).
* **Luồng Tải ROM (Download):** Khi người dùng đã xác thực bấm "Play Game", Backend sinh ra một **Presigned GET URL** có thời hạn ngắn (10 phút) và trả về cho Frontend. Frontend dùng URL này để tải ROM trực tiếp từ S3/MinIO mà không đi qua Backend, giúp giảm tải băng thông cho máy chủ.
* **Luồng Lưu tiến trình (Upload Save State - Chống nghẽn băng thông Backend):** Thay vì gửi file nhị phân lớn từ Frontend qua Backend rồi mới đẩy lên S3 (gây quá tải cổng mạng của Backend khi có hàng ngàn người chơi cùng lưu game), hệ thống áp dụng luồng tải lên gián tiếp:
  1. Frontend gọi API `POST /api/v1/save-states/request-upload` (chỉ gửi thông tin metadata: `gameId`, `slotIndex`).
  2. Backend kiểm tra quyền hạn, tạo bản ghi trong bảng `savestate.save_states` với trạng thái `PENDING`. Sau đó, gọi S3/MinIO để tạo một **Presigned PUT URL** có thời hạn 5 phút và trả về cho Frontend.
  3. Frontend sử dụng Web Worker để nén dữ liệu Save State (GZIP) rồi thực hiện tải lên trực tiếp bằng phương thức `PUT` đến **Presigned PUT URL** được cung cấp.
  4. Sau khi tải lên thành công, Frontend gọi API xác nhận `POST /api/v1/save-states/confirm-upload` (hoặc MinIO gửi Webhook ngược lại Backend) để chuyển trạng thái bản ghi từ `PENDING` sang `COMPLETED`.


---

## 3. Giao tiếp Bất đồng bộ qua Spring Application Events

Thay vì sử dụng Message Broker Kafka phức tạp, các Module con giao tiếp bất đồng bộ thông qua cơ chế sự kiện nội bộ của Spring Framework. Điều này giúp tối ưu hóa hiệu năng (chạy in-memory trong JVM) và giữ các module tách biệt.

```mermaid
sequenceDiagram
    autonumber
    participant PlayUsecase as PlayHistoryUseCase (Interaction Module)
    participant Publisher as ApplicationEventPublisher (JVM)
    participant Listener as GamePlayedListener (Catalog Module)
    participant DB as PostgreSQL (catalog.games)

    PlayUsecase->>PlayUsecase: Lưu Lịch sử chơi game vào interaction.play_history
    PlayUsecase->>Publisher: publishEvent(GamePlayedEvent)
    Note over PlayUsecase: Kết thúc Request nhanh chóng,<br/>trả kết quả về cho Client (HTTP 200)

    Note over Listener: Sự kiện được đẩy vào luồng ảo chạy bất đồng bộ (@Async)
    Publisher->>Listener: OnApplicationEvent(GamePlayedEvent)
    Listener->>DB: Tăng play_count của Game tương ứng
    Note over Listener: Cập nhật cache Redis cho Top Hot Games
```

### Cấu trúc mã nguồn Event mẫu (Java):

```java
// 1. Định nghĩa Sự kiện Miền (Domain Event)
public record GamePlayedEvent(
    UUID eventId,
    UUID userId,
    UUID gameId,
    int durationSeconds,
    LocalDateTime timestamp
) {}

// 2. Class Lắng nghe Sự kiện ở Module Catalog (Asynchronous Listener)
@Component
public class GamePlayedListener {

    private final GameRepository gameRepository;
    private final RedisTemplate<String, Object> redisTemplate;

    public GamePlayedListener(GameRepository gameRepository, RedisTemplate<String, Object> redisTemplate) {
        this.gameRepository = gameRepository;
        this.redisTemplate = redisTemplate;
    }

    @Async // Chạy bất đồng bộ trên Virtual Thread
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT) // Chỉ chạy sau khi DB gốc đã Commit thành công
    public void handleGamePlayedEvent(GamePlayedEvent event) {
        // Tăng lượt chơi trong PostgreSQL
        gameRepository.incrementPlayCount(event.gameId());

        // Đồng thời cập nhật Redis Leaderboard
        redisTemplate.opsForZSet().incrementScore("leaderboard:games", event.gameId().toString(), 1);
    }
}
```

> [!TIP]
> **Cấu hình Virtual Threads (Spring Boot 4.0, JDK 21):** Để kích hoạt việc sử dụng Virtual Threads (luồng ảo) cho các tác vụ bất đồng bộ `@Async` và toàn bộ request HTTP nhằm tối ưu tài nguyên, ta thêm cấu hình sau vào `application.properties`:
> ```properties
> spring.threads.virtual.enabled=true
> ```

---

### A. Đảm bảo tính tin cậy của Sự kiện qua Transactional Outbox Pattern

Để phòng ngừa rủi ro mất mát dữ liệu sự kiện khi hệ thống bị crash hoặc gặp sự cố ngay sau khi Transaction gốc của DB đã commit (khiến Event Listener không nhận được sự kiện), hệ thống áp dụng thiết kế **Transactional Outbox Pattern**:

1. **Bảng lưu trữ sự kiện (`outbox_events`):** Mỗi Module phát ra sự kiện sẽ sở hữu một bảng Outbox riêng trong schema của mình để đảm bảo tính độc lập và khả năng tách thành microservices độc lập.
   Ví dụ, trong schema `interaction`:
   ```sql
   CREATE TABLE interaction.outbox_events (
       id UUID PRIMARY KEY,
       event_type VARCHAR(100) NOT NULL,    -- Ví dụ: 'GamePlayedEvent'
       payload TEXT NOT NULL,               -- Dữ liệu sự kiện được tuần tự hóa dạng JSON
       status VARCHAR(20) DEFAULT 'PENDING',-- PENDING, PROCESSED, FAILED
       retry_count INT DEFAULT 0,
       created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
       processed_at TIMESTAMP WITH TIME ZONE
   );
   ```

2. **Quy trình thực thi bền vững:**
   * **Ghi đồng thời (Transactional Write):** Khi `PlayHistoryUseCase` thực hiện ghi nhận lịch sử chơi vào bảng `play_history`, nó đồng thời ghi một bản ghi sự kiện `GamePlayedEvent` vào bảng `interaction.outbox_events` **trong cùng một Transaction**. Điều này đảm bảo tính toàn vẹn dữ liệu thông qua cơ chế ACID của PostgreSQL.
   * **Quét và phát sự kiện (Outbox Poller):** Một luồng quét (Spring Scheduler chạy ngầm mỗi 1-2 giây) sẽ đọc các dòng sự kiện có trạng thái `PENDING` trong bảng `outbox_events`.
   * **Cam kết & Thử lại (Retry Guarantee):** Luồng quét phát sự kiện vào `ApplicationEventPublisher`. Nếu module nhận (Catalog) xử lý thành công, status của sự kiện được chuyển sang `PROCESSED`. Nếu xảy ra lỗi (Database timeout, Redis sập, v.v.), hệ thống sẽ tăng `retry_count` và tiếp tục thử lại ở chu kỳ tiếp theo (tối đa 5 lần) trước khi chuyển trạng thái thành `FAILED` để quản trị viên giám sát.

---

## 4. Cơ chế Bảo mật Spring Security JWT Tích hợp

Trong mô hình Modular Monolith, Spring Security đóng vai trò là chốt chặn xác thực duy nhất cho toàn bộ hệ thống tại cổng `8080`.

### A. Cơ chế Double Token (Access Token & Refresh Token Cookie)

Để đạt hiệu năng cao và ngăn chặn triệt để các rủi ro bảo mật XSS/CSRF, hệ thống áp dụng cơ chế Double Token:

1. **Access Token (JWT):**
   * **Thời hạn:** Ngắn (15 phút).
   * **Lưu trữ:** Lưu trực tiếp trên **RAM** của ứng dụng Next.js (biến Javascript / Zustand state). Không lưu vào `localStorage` hay `sessionStorage` để triệt tiêu nguy cơ bị đánh cắp qua lỗ hổng XSS (Cross-Site Scripting).
   * **Sử dụng:** Gửi kèm header `Authorization: Bearer <Access_Token>` khi thực hiện các yêu cầu API.

2. **Refresh Token:**
   * **Thời hạn:** Dài (7 ngày, lưu hash trong bảng `iam.refresh_tokens`).
   * **Lưu trữ:** Đặt trong Cookie của trình duyệt với các cờ bảo mật bắt buộc:
     * `HttpOnly`: Cấm Javascript truy cập cookie này, bảo vệ khỏi XSS.
     * `Secure`: Chỉ truyền cookie qua kết nối mã hóa HTTPS.
     * `SameSite=Strict`: Ngăn chặn cookie bị đính kèm trong các request liên trang, bảo vệ khỏi CSRF.
     * `Path=/api/v1/auth/refresh`: Chỉ gửi cookie khi gọi API cấp lại Access Token mới.


```text
[HTTP Request]
      │
      ↓
SecurityFilterChain (Spring Security)
      │
      ├─→ JwtAuthenticationFilter (Verify JWT & Đính kèm SecurityContext)
      │
      ↓
Controller Dispatcher (MVC)
      │
      ├─→ Endpoint API (Yêu cầu xác thực như Save State)
      └─→ Endpoint Công khai (Như xem danh mục Game)
```

### B. Cấu hình Security Filter Chain mẫu (Java):

`````java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity // Kích hoạt @PreAuthorize cho phân quyền Method-level
public class SecurityConfig {

    private final JwtAuthenticationFilter jwtAuthFilter;

    @Value("${app.frontend.url}")
    private String frontendUrl;

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())
            .cors(cors -> cors.configurationSource(corsConfigurationSource()))
            .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/v1/auth/**").permitAll()
                .requestMatchers(HttpMethod.GET, "/api/v1/games/**").permitAll()
                .requestMatchers(HttpMethod.GET, "/api/v1/categories/**").permitAll()
                .requestMatchers("/api/v1/ws/**").permitAll()
                // Phân quyền dựa trên URL chung cho Admin Dashboard
                .requestMatchers("/api/v1/admin/dashboard").hasAuthority("ADMIN_DASHBOARD:READ")
                .anyRequest().authenticated()
            )
            .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class);
        return http.build();
    }

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(List.of(frontendUrl));
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE", "OPTIONS"));
        config.setAllowedHeaders(List.of("*"));
        config.setAllowCredentials(true);
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", config);
        return source;
    }
}
`````

### C. Tích hợp Phân quyền (Role-Function-Action) vào Spring Security
Khi người dùng đăng nhập hoặc xác thực qua JWT, hệ thống sẽ thực hiện truy vấn kết hợp (JOIN) các bảng `user_roles`, `role_function_actions`, `functions` và `actions` để nạp các quyền hạn tương ứng dưới dạng các `GrantedAuthority` có định dạng `FUNCTION:ACTION` (ví dụ: `TOURNAMENT:CREATE`, `COMMENT:DELETE_ANY`).

Sau đó, ta sử dụng `@PreAuthorize` trên các Controller endpoint để kiểm soát truy cập:

```java
@RestController
@RequestMapping("/api/v1/tournaments")
public class TournamentController {

    @PostMapping
    @PreAuthorize("hasAuthority('TOURNAMENT:CREATE')")
    public ResponseEntity<TournamentResponse> createTournament(@RequestBody CreateTournamentDto dto) {
        // Chỉ admin hoặc role có quyền CREATE trên TOURNAMENT mới vào được đây
        return ResponseEntity.ok(tournamentService.create(dto));
    }

    @DeleteMapping("/{id}")
    @PreAuthorize("hasAuthority('TOURNAMENT:DELETE')")
    public ResponseEntity<Void> deleteTournament(@PathVariable UUID id) {
        tournamentService.delete(id);
        return ResponseEntity.noContent().build();
    }
}
`````

### D. Rate Limiting (Chống Brute Force & DDoS)

Sử dụng Redis-based rate limiter (Bucket4j + Redis) với các ngưỡng giới hạn:

| Endpoint                     | Giới hạn     | Cửa sổ thời gian |
| ---------------------------- | ------------ | ---------------- |
| `POST /auth/login`           | 10 lần       | 1 phút / IP      |
| `POST /auth/register`        | 5 lần        | 1 giờ / IP       |
| `POST /auth/forgot-password` | 5 lần        | 10 phút / IP     |
| General API                  | 300 requests | 1 phút / IP      |

---

## 5. Thiết lập Môi trường chạy Docker Compose (`docker-compose.yml`)

Để phát triển local nhanh chóng, toàn bộ các dịch vụ hạ tầng phụ trợ (Backing Services) được cấu hình trong 1 file Docker Compose duy nhất:

```yaml
version: "3.8"

services:
  # Database chính PostgreSQL
  postgres:
    image: postgres:16-alpine
    container_name: nestgame-postgres
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: nestgame_db
      POSTGRES_USER: nestgame_admin
      POSTGRES_PASSWORD: admin_password_secure
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./database/init.sql:/docker-entrypoint-initdb.d/init.sql # Tự động tạo schemas & dữ liệu mẫu khi khởi chạy lần đầu
    networks:
      - nestgame-net

  # Redis Cache & Distributed Locks
  redis:
    image: redis:7-alpine
    container_name: nestgame-redis
    ports:
      - "6379:6379"
    volumes:
      - redisdata:/data
    command: redis-server --appendonly yes
    networks:
      - nestgame-net

  # MinIO Object Storage (Giả lập AWS S3)
  minio:
    image: minio/minio:RELEASE.2024-01-18T22-51-58Z
    container_name: nestgame-minio
    ports:
      - "9000:9000" # API Endpoint
      - "9001:9001" # Web Console
    environment:
      MINIO_ROOT_USER: minio_admin
      MINIO_ROOT_PASSWORD: minio_password_secure
    volumes:
      - miniodata:/data
    command: server /data --console-address ":9001"
    networks:
      - nestgame-net

volumes:
  pgdata:
  redisdata:
  miniodata:

networks:
  nestgame-net:
    driver: bridge
```