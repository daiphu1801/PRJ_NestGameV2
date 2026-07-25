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

## 4. Rate Limiting (Chống Brute Force & DDoS)

Sử dụng Redis-based rate limiter (Bucket4j + Redis) với các ngưỡng giới hạn:

| Endpoint                     | Giới hạn     | Cửa sổ thời gian |
| ---------------------------- | ------------ | ---------------- |
| `POST /auth/login`           | 10 lần       | 1 phút / IP      |
| `POST /auth/register`        | 5 lần        | 1 giờ / IP       |
| `POST /auth/forgot-password` | 5 lần        | 10 phút / IP     |
| General API                  | 300 requests | 1 phút / IP      |
