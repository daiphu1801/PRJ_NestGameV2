# Màn Hình Xác Thực (Auth Pages & Modal)

Đặc tả **yêu cầu** cho ba luồng xác thực: Đăng nhập, Đăng ký, Quên mật khẩu — ở cả hai dạng trình bày
(modal đè lên màn đang xem, và trang độc lập).

> **Cập nhật 2026-08-13 (đợt 4).** Bổ sung phần trước đây thiếu hẳn: bước OTP, luồng 409 khi email đã tồn
> tại, quy tắc Modal so với Page, danh sách trường và ràng buộc nhập liệu. Đợt trước (cùng ngày) đã bỏ nền
> starfield và token nền tối theo `DEC-2026-0803-light-mode-primary`, và rút OAuth về một nút Google theo
> `DEC-2026-0813-oauth-google-only`.
>
> Yêu cầu chung (trạng thái tối thiểu, i18n, thiết bị, hiệu năng) ở `02-rd/screens/README.md` §3.

---

## 1. Modal hay Page — chốt cả hai, có quy tắc

Cùng một form, hai cách trình bày. **Không** làm hai bản nội dung khác nhau.

| Vào từ đâu | Trình bày | Vì sao |
| :--- | :--- | :--- |
| Nút đăng nhập ở header, nút Yêu thích, khung bình luận, hết giờ chơi thử | **Modal** đè lên màn đang xem | Người dùng đang ở giữa một việc; đá sang trang khác là mất ngữ cảnh (`shared/app_shell.md` §2) |
| Truy cập thẳng `/login`, `/register`, `/forgot-password`; điều hướng từ trang lỗi 401 | **Trang độc lập** | Không có màn nền nào để đè lên |
| Quay lại từ Google OAuth | **Trang độc lập** `/auth/callback` | Trình duyệt vừa rời ứng dụng, state modal đã mất |

Ba ràng buộc bắt buộc:

- **Deep-link được.** Ba route `/login` `/register` `/forgot-password` phải tồn tại thật và mở đúng luồng —
  đây là đường mà email, tài liệu và trang 401 trỏ tới.
- **Mở modal phải đổi URL** sang route tương ứng (và đóng thì trả URL về chỗ cũ). Không đổi thì nút Back của
  trình duyệt sẽ rời hẳn màn đang xem thay vì đóng modal, và người dùng không chia sẻ được liên kết.
- **Đăng nhập xong quay lại đúng chỗ đang đứng.** Với modal: đóng modal, giữ nguyên màn và trạng thái. Với
  trang: quay về `redirect` đã ghi trước đó, mặc định là trang chủ. `redirect` chỉ nhận **đường dẫn nội bộ**
  — nhận URL tuyệt đối là mở lỗ chuyển hướng mở (open redirect) cho trang lừa đảo.

---

## 2. Trường nhập liệu và ràng buộc

Kiểm ở client là **tiện dụng** — báo sớm cho người dùng. Kiểm thật nằm ở server; client không được coi là
lớp bảo vệ (`README.md` §3.1).

| Luồng | Trường | Ràng buộc |
| :--- | :--- | :--- |
| Đăng nhập | Email | Bắt buộc, đúng định dạng email |
| | Mật khẩu | Bắt buộc, hiện/ẩn được (`req.md` mục A, Screen Spec) |
| Đăng ký | Email | Bắt buộc, đúng định dạng, **duy nhất** — trùng thì báo ở bước gửi, không dò trước theo từng ký tự (§7) |
| | Tên người dùng | 3-20 ký tự, chỉ chữ thường / số / `_`, duy nhất không phân biệt hoa thường |
| | Mật khẩu | Tối thiểu **8 ký tự**, có cả chữ và số, **tối đa 72 byte** |
| | Nhập lại mật khẩu | Phải khớp; kiểm ngay khi rời ô, không đợi tới lúc gửi |
| Quên mật khẩu | Email | Bắt buộc, đúng định dạng |
| | Mã OTP | Đúng **6 chữ số** (§3) |
| | Mật khẩu mới + nhập lại | Cùng ràng buộc với đăng ký |

**Vì sao chặn ở 72 byte:** BCrypt (`req.md` mục A: rounds = 10) chỉ băm 72 byte đầu và **âm thầm bỏ phần
dư**. Không chặn thì hai mật khẩu khác nhau từ ký tự thứ 73 trở đi vẫn đăng nhập được vào cùng một tài
khoản. Với tiếng Việt có dấu, 72 byte ngắn hơn 72 ký tự — thông báo phải nói theo ký tự người dùng thấy,
không nói "byte".

Thanh đo độ mạnh mật khẩu là **gợi ý**, không phải điều kiện chặn: chặn theo điểm số của thư viện đo thì
quy tắc trở nên không đoán được, người dùng thử đi thử lại mà không biết mình sai gì.

---

## 3. Bước OTP — dùng ở hai luồng

Mã **6 chữ số**, gửi qua email, lưu ở Redis với **TTL 5 phút**, sai tối đa **3 lần** (`req.md` mục A).
Cùng một cơ chế, dùng ở hai chỗ:

| Luồng | Vai trò của OTP |
| :--- | :--- |
| **Đăng ký bằng email** | Xác thực địa chỉ email trước khi tài khoản dùng được — `DEC-2026-0813-register-otp-verify` |
| **Quên mật khẩu** | Chứng minh quyền sở hữu hòm thư trước khi cho đặt mật khẩu mới |

Yêu cầu hiển thị của bước nhập OTP, chung cho cả hai:

| Yêu cầu | Chi tiết |
| :--- | :--- |
| Ô nhập | 6 ô rời hoặc một ô 6 ký tự — dán được cả mã 6 số một lần (người dùng copy từ email), tự chuyển ô khi gõ |
| Bàn phím di động | Kiểu nhập số (`inputmode="numeric"`, `autocomplete="one-time-code"`) |
| Đồng hồ đếm ngược | Hiện thời gian còn lại của mã. Hết hạn thì nói rõ **"mã đã hết hạn"** và mời gửi lại — khác hẳn "mã sai" |
| Số lần còn lại | Sai lần 1 và lần 2 phải nói **còn mấy lần**. Sai lần 3: **huỷ mã**, bắt bắt đầu lại từ bước nhập email |
| Gửi lại mã | Nút gửi lại **khoá 60 giây**, có đồng hồ đếm. Tối đa **5 lần/giờ** cho một email (§7) |
| Quay lại | Sửa được email đã nhập mà không phải tải lại trang — gõ sai email là lỗi thường gặp nhất ở bước này |

**Gửi lại mã thì mã cũ hết hiệu lực ngay.** Để cả hai mã cùng sống là mở rộng cửa đoán mã đúng bằng số lần
thử gấp đôi.

**Email OTP thuộc nhóm 4 của i18n** (`req.md` mục G): backend dịch theo `preferred_locale`; với người chưa
có tài khoản thì theo locale của trang lúc gửi yêu cầu.

---

## 4. Luồng quên mật khẩu — ba bước

1. **Nhập email** → hệ thống gửi mã.
2. **Nhập mã OTP** (§3).
3. **Đặt mật khẩu mới** → đăng nhập luôn, không bắt đăng nhập lại.

Hai ràng buộc bắt buộc:

- **Không tiết lộ email có tồn tại hay không.** Bước 1 luôn trả cùng một câu ("nếu email có trong hệ thống,
  mã đã được gửi") và cùng một thời gian phản hồi, dù email không tồn tại. Trả lời khác nhau là biến màn này
  thành công cụ dò danh sách người dùng.
- **Đổi mật khẩu xong phải vô hiệu hoá phiên cũ.** Refresh token hiện có bị thu hồi
  (`jwt:blacklist:{jti}`, `req.md` mục A) — người vừa đổi mật khẩu vì nghi bị chiếm tài khoản phải đá được
  kẻ kia ra. Màn hình phải nói rõ "các thiết bị khác đã bị đăng xuất".

Tài khoản đăng nhập bằng Google và **chưa từng đặt mật khẩu** (`password_hash = NULL`, `req.md` mục A):
luồng này vẫn chạy, kết quả là **đặt mật khẩu lần đầu** — không báo lỗi. Nhưng vẫn không được tiết lộ điều
đó ở bước 1.

---

## 5. Google OAuth và luồng 409

Một nút **Google** (`DEC-2026-0813-oauth-google-only`), đặt ở đáy form, dạng nút kính có nhãn chữ. Hover đổi
sang màu thương hiệu provider. Bố cục phải chịu được việc thêm provider sau bằng cấu hình — một nút hôm nay,
nhưng không hardcode thành một nút.

Ba nhánh kết quả theo `req.md` mục A (Quy tắc Xung đột Email) và `DEC-2026-0726-oauth-email-conflict`:

| Nhánh | Màn hình phải làm gì |
| :--- | :--- |
| **(a) Đã liên kết** | Đăng nhập thành công, quay về chỗ đang đứng (§1) |
| **(b) Email đã tồn tại, chưa liên kết** — `EMAIL_ALREADY_REGISTERED` (409) | Xem bên dưới |
| **(c) Người dùng mới** | Tạo tài khoản, vào thẳng. **Không** bắt nhập lại OTP — email đã được Google xác thực (`email_verified = true`) |

**Nhánh (b) là chỗ dễ làm hỏng nhất.** Người dùng vừa bấm Google và bị từ chối — nếu chỉ hiện một toast đỏ
"Email đã được đăng ký" rồi thôi thì họ mắc kẹt: không biết mình từng đăng ký bằng mật khẩu, cũng không biết
phải làm gì tiếp. Yêu cầu:

- Hiện một khối giải thích **tại chỗ** (không phải toast biến mất sau 3 giây): email này đã có tài khoản
  đăng nhập bằng mật khẩu.
- Kèm **nút chuyển sang form đăng nhập**, điền sẵn email đó.
- Kèm một dòng chỉ đường: đăng nhập xong vào **Cài đặt hồ sơ** để liên kết Google
  (`user/profile_settings.md` §4), lần sau bấm Google là vào thẳng.
- **Không** hỏi mật khẩu ngay trong màn kết quả OAuth và cũng **không** tự liên kết — đó đúng là lỗ hổng
  chiếm tài khoản qua đăng ký chặn trước mà quy tắc này sinh ra để chặn.

Hai nhánh còn lại phải xử lý: người dùng **huỷ** ở màn Google (quay về form, không báo lỗi đỏ), và Google
**không trả email** hoặc trả email chưa xác thực (từ chối, nói rõ lý do — hệ thống bắt buộc
`email_verified = true`).

---

## 6. Trạng thái và thông báo lỗi

Hiển thị theo **`error.code`**, không dùng `error.message` (`README.md` §3.2). Bảng dưới là nội dung cần có,
chuỗi thật nằm ở file dịch namespace `errors`.

| Tình huống | Yêu cầu hiển thị |
| :--- | :--- |
| Sai email hoặc mật khẩu | **Một câu chung** "Email hoặc mật khẩu không đúng" — không nói trường nào sai (§7) |
| Tài khoản bị khoá | Nói rõ là bị khoá **kèm lý do** (`admin/users.md` §4) và đường liên hệ. Không dùng chung câu với sai mật khẩu |
| Đăng ký trùng email | Ở bước gửi, không dò trước. Kèm lối sang đăng nhập và quên mật khẩu |
| Mã OTP sai / hết hạn / hết lượt | Ba câu **khác nhau** (§3) |
| Gửi quá nhanh (rate limit) | Nói rõ **còn bao lâu** mới thử lại được, không chỉ "thử lại sau" |
| Mất mạng giữa chừng | Giữ nguyên dữ liệu đã nhập trong form, cho gửi lại. Không xoá trắng form |
| Đang gửi | Nút khoá lại (chống bấm đúp) kèm hiệu ứng đang xử lý — hiệu ứng shimmer quét chéo nút |

Mật khẩu và mã OTP **không bao giờ** vào log, URL hay thông báo lỗi.

---

## 7. Ràng buộc bảo mật riêng của màn này

- **Chống dò tài khoản (enumeration).** Ba chỗ phải trả lời như nhau bất kể email có tồn tại: quên mật khẩu
  (§4), đăng nhập (§6), và **không** có API kiểm tra email trống/đã dùng theo từng ký tự khi đang gõ.
- **Rate limit** — Token Bucket theo IP và theo email (`overview.md` §1.E):

  | Hành động | Ngưỡng |
  | :--- | :--- |
  | Đăng nhập sai | 10 lần / 15 phút cho một IP; 5 lần / 15 phút cho một email |
  | Đăng ký | 5 lần / giờ cho một IP |
  | Gửi / gửi lại OTP | 1 lần / 60 giây và 5 lần / giờ cho một email |

  Ngưỡng cụ thể là **chốt tạm ở mức sản phẩm**, đổi được bằng cấu hình. Điều bắt buộc là màn hình **hiển thị
  được thời gian chờ còn lại** khi bị chặn.
- **Không lưu token vào `localStorage`.** Access token giữ trong bộ nhớ, refresh token ở cookie HTTP-Only
  (`req.md` mục A). Legacy đọc access token thẳng từ `localStorage`
  (`01-legacy/NestGameNextLibrary/frontend/src/app/phuiumit02022024/images/page.tsx:41`) — không lặp lại.
- **Form phải dùng `<form>` thật** với `autocomplete` đúng (`email`, `current-password`, `new-password`,
  `one-time-code`) để trình quản lý mật khẩu hoạt động, và Enter gửi được không cần chuột.

---

## 8. Thiết kế form (Glass Auth Card)

- **Vị trí:** căn giữa. Nền sáng của hệ thống + animation blob theo `ui_ux_guidelines.md` §1, **tôn trọng
  `prefers-reduced-motion`**.
- **Bố cục:** thẻ kính cấp 1 bo góc rộng, rộng tối đa cỡ một cột form. Token (blur, viền, bóng, bo góc) ở
  `ui_ux_guidelines.md` §1 và §4 — **không viết class hay hex thô trong tài liệu này**.
- **Ô nhập nhãn nổi:** nhãn nằm trong ô như placeholder; khi focus **hoặc đã có chữ**, nhãn thu nhỏ và bay
  lên viền. Chỉ bắt `focus` mà bỏ trạng thái "đã có chữ" là nhãn rơi xuống đè lên chữ khi rời ô — lỗi đã ghi
  ở `02-rd/input/inputs.md`.
- **Nút gửi:** khoá lại khi đang gửi, kèm dải sáng quét chéo (shimmer) báo đang giao tiếp với backend.
- **Chuyển giữa ba luồng** (đăng nhập ↔ đăng ký ↔ quên mật khẩu) không tải lại trang và **giữ email đã gõ**.

---

## 9. Hai điểm chốt kèm, để không ai phải hỏi lại

- **Không có ô "ghi nhớ đăng nhập".** Refresh token luôn 7 ngày (`req.md` mục A) cho mọi lần đăng nhập. Một
  ô tick đổi thời hạn phiên là thêm một trạng thái phải test mà không đổi gì về trải nghiệm ở mức này.
- **Tên người dùng là bắt buộc khi đăng ký bằng email** (§2). Đăng nhập bằng Google thì hệ thống tự sinh
  (`req.md` mục A, nhánh c) và người dùng đổi được ở `user/profile_settings.md` §2.
