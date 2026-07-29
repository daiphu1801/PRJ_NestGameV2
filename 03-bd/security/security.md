# 🔑 Thiết kế Bảo mật Hệ thống (Security Design)

Trong mô hình Modular Monolith, Spring Security đóng vai trò là chốt chặn xác thực duy nhất cho toàn bộ hệ thống tại cổng `8080`.

---

## 1. Cơ chế Double Token (Access Token & Refresh Token Cookie)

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

---

## 2. Cấu hình Security Filter Chain mẫu (Java)

```java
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
```

---

## 3. Tích hợp Phân quyền (Role-Function-Action) vào Spring Security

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
```

---

## 3b. Bảo mật luồng OAuth2 & Liên kết tài khoản

Chính sách nghiệp vụ đã đặc tả ở `02-rd/req/req.md` mục A. Phần này đặc tả các chốt kiểm tra bảo mật bắt buộc khi hiện thực.

### A. Luồng đăng nhập OAuth — 3 nhánh xử lý

```mermaid
flowchart TD
    Start([Callback OAuth: nhận provider_user_id + email + email_verified]) --> V{email_verified<br/>= true?}
    V -->|Không| Reject[❌ 400 OAUTH_EMAIL_NOT_VERIFIED<br/>Không tạo user, không đăng nhập]
    V -->|Có| Q1{Tồn tại bản ghi<br/>provider + provider_user_id?}

    Q1 -->|Có| A["✅ Nhánh a — Đăng nhập thành công<br/>Cấp Access + Refresh Token"]
    Q1 -->|Không| Q2{Email đã tồn tại<br/>trong iam.users?}

    Q2 -->|Có| B["❌ Nhánh b — 409 EMAIL_ALREADY_REGISTERED<br/>KHÔNG tự động liên kết<br/>Hướng dẫn: đăng nhập bằng mật khẩu<br/>rồi liên kết trong Cài đặt"]
    Q2 -->|Không| C["✅ Nhánh c — Tạo user mới<br/>password_hash = NULL<br/>+ tạo bản ghi liên kết"]

    classDef ok fill:#dfd,stroke:#2a2;
    classDef bad fill:#fdd,stroke:#a22;
    class A,C ok;
    class B,Reject bad;
```

### B. Các chốt kiểm tra bắt buộc (Security Controls)

| # | Chốt kiểm tra | Rủi ro nếu bỏ qua |
| :---: | :--- | :--- |
| 1 | Chỉ chấp nhận email khi provider trả `email_verified = true` | Kẻ tấn công tạo tài khoản ở provider với email của nạn nhân → chiếm tài khoản NestGame có sẵn |
| 2 | **Không bao giờ** tự động liên kết khi email trùng (nhánh b) | **Account Takeover qua Pre-registration:** kẻ tấn công đăng ký trước bằng email nạn nhân, chờ nạn nhân login OAuth → hai người dùng chung một tài khoản, kẻ tấn công có mật khẩu |
| 3 | Liên kết tài khoản **chỉ** thực hiện được khi đã đăng nhập (có JWT hợp lệ) | Kẻ tấn công gắn tài khoản social của mình vào tài khoản nạn nhân → có thêm một đường đăng nhập vĩnh viễn |
| 4 | Bắt buộc PKCE (`code_challenge` = S256) cho mọi provider | Authorization Code Interception — code bị chặn giữa đường và dùng lại |
| 5 | Tham số `state` sinh ngẫu nhiên, lưu server-side (Redis, TTL 10 phút), verify khi callback rồi **xóa ngay** | CSRF trên luồng OAuth (kẻ tấn công lừa nạn nhân hoàn tất luồng OAuth của mình) |
| 6 | Whitelist `redirect_uri` tuyệt đối, so khớp chính xác — **không** dùng so khớp prefix hay wildcard | Open Redirect → authorization code bị gửi tới domain của kẻ tấn công |
| 7 | `authorization_code` chỉ dùng một lần, hết hạn ngắn | Replay attack |
| 8 | Khi hủy liên kết: kiểm tra user còn ít nhất một phương thức đăng nhập (`password_hash IS NOT NULL` **hoặc** còn ≥ 1 liên kết khác) | User tự khóa mình khỏi tài khoản vĩnh viễn |
| 9 | Ghi Audit Log mọi hành vi liên kết/hủy liên kết (`linked_at`, IP) | Không truy vết được khi có tranh chấp chiếm tài khoản |
| 10 | Rate limit endpoint callback OAuth như endpoint login | Brute force / spam tạo tài khoản |

> [!WARNING]
> Chốt số 2 là điểm dễ làm sai nhất vì "tự động liên kết" cho trải nghiệm người dùng mượt hơn hẳn, và nhiều hướng dẫn trên mạng làm đúng như vậy. Đánh đổi ở đây là **có chủ đích**: chấp nhận thêm một bước thủ công cho người dùng để loại bỏ hoàn toàn một lỗ hổng chiếm tài khoản. Nếu sau này muốn nới lỏng, cách an toàn duy nhất là buộc người dùng xác thực quyền sở hữu tài khoản cũ trước (nhập mật khẩu hoặc xác thực OTP qua email) rồi mới liên kết.

---

## 4. Rate Limiting (Chống Brute Force & DDoS)

Sử dụng Redis-based rate limiter (Bucket4j + Redis) với các ngưỡng giới hạn:

| Endpoint                     | Giới hạn     | Cửa sổ thời gian |
| ---------------------------- | ------------ | ---------------- |
| `POST /auth/login`           | 10 lần       | 1 phút / IP      |
| `POST /auth/register`        | 5 lần        | 1 giờ / IP       |
| `POST /auth/forgot-password` | 5 lần        | 10 phút / IP     |
| General API                  | 300 requests | 1 phút / IP      |
