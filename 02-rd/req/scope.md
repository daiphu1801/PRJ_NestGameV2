# Phạm Vi Phase 1 (Scope & Out-of-scope)

Tài liệu này trả lời đúng một câu: **Phase 1 làm gì và không làm gì.**

> Tạo 2026-08-13 (đợt rà RD lần 4). Trước đó "Phase 2" được nhắc rải rác ở 4 chỗ trong `req.md` mà không có
> chỗ nào nói Phase 1 gồm gì — nên mọi câu hỏi "cái này có làm không" đều phải suy đoán.
> Chốt theo `DEC-2026-0813-phase1-scope`.

---

## 1. Mục tiêu Phase 1

Một người lạ vào `nestgame.me`, **tìm được game, chơi được ngay trên trình duyệt, lưu được tiến trình, và
quay lại chơi tiếp** — với một khu quản trị đủ để vận hành kho game mà không cần đụng vào database.

Ba thứ đo được coi là đạt:

- Chơi được **cả ba engine** (`libretro`, `flash`, `j2me`) — `DEC-2026-0813-three-play-engines`.
- **Save/Load state** chạy đúng qua cloud, không mất dữ liệu người dùng.
- Admin **tự thêm được hệ máy, thể loại, game và ROM** qua giao diện.

---

## 2. Trong phạm vi Phase 1

| Mảng | Có gì | Màn / mục |
| :--- | :--- | :--- |
| **Xác thực** | Đăng ký bằng email **có xác thực OTP** · đăng nhập · quên mật khẩu · **Google OAuth (chỉ Google)** · liên kết/gỡ liên kết tài khoản | `user/auth_modal` · `user/profile_settings` |
| **Hồ sơ** | Avatar · tên người dùng · Bio · ngôn ngữ ưa thích · đổi mật khẩu · thiết bị đang đăng nhập · gán phím | `user/profile_settings` |
| **Kho game** | Trang chủ + lưới game + lọc + tìm kiếm fuzzy · duyệt theo hệ máy (`/systems`) · chi tiết game | `user/home_discovery` · `user/systems_browse` · `user/game_detail` |
| **Chơi game** | Ba engine · chơi thử 5 phút cho khách · lobby chat theo game · danh sách người trong lobby | `user/game_playroom` |
| **Save State** | 5 slot mỗi game · nén 2 lớp · khoá chống ghi đồng thời | `user/game_playroom` §2 |
| **Tương tác** | Bình luận · đánh giá 1-5 sao · yêu thích · lịch sử chơi · hai bảng xếp hạng | `user/game_detail` · `user/favorites_history` |
| **Quản trị** | Thống kê · người dùng · game và ROM · danh mục (thể loại + hệ máy) · kiểm duyệt · phân quyền · nhật ký | 8 màn trong `02-rd/screens/admin/` |
| **Đa ngôn ngữ** | `vi` + `en` **ngay từ đầu**, cả 4 nhóm nội dung (`req.md` mục G) | Xuyên suốt |
| **Nền tảng** | RBAC 3 cấp · Audit Log qua Outbox · rate limit · trang lỗi · khung app/admin | `shared/` · `admin/admin_shell` |

---

## 3. Ngoài phạm vi Phase 1 — hoãn, không bỏ

| Hoãn | Vì sao | Nguồn |
| :--- | :--- | :--- |
| **Toàn bộ module Tournament** (bracket, speedrun, replay chống gian lận) | Mảng lớn nhất và xa nhất; cơ chế server-side headless replay chưa có nguyên mẫu nào để biết màn hình cần gì | `req.md` mục F · `02-rd/screens/README.md` §2.4 |
| **Netplay đối kháng thời gian thực** | Tự đánh dấu Phase 2 sẵn trong RD | `req.md` mục F |
| **Dịch mô tả game** (`catalog.game_translations`) | Thiết kế hiện tại không cản trở; thêm bảng theo đúng mẫu `category_translations` là xong | `req.md` mục G |
| **Hồ sơ công khai của người dùng** (`/users/{username}`) | Bỏ khái niệm bạn bè thì trang này gần như trống, mà lại mở thêm bề mặt kiểm duyệt | `DEC-2026-0813-no-public-profile` |
| **Thông báo trong ứng dụng** | Việc duy nhất cần tới nó (cảnh báo người bị xoá bình luận) đã giải quyết bằng email | `admin/moderation.md` §6 |
| **Luồng báo cáo nội dung của người dùng** | Kiểm duyệt Phase 1 là admin chủ động; thêm báo cáo sau là **mở rộng**, bảng bình luận không đổi | `DEC-2026-0813-admin-only-moderation` |
| **Khoá tài khoản có thời hạn** | Admin mở khoá tay được; thêm hạn là thêm job và thêm trạng thái | `DEC-2026-0813-user-ban-policy` |
| **Thêm OAuth provider ngoài Google** | Phải làm được **bằng cấu hình**, không sửa logic | `DEC-2026-0813-oauth-google-only` |
| **Outbox dùng cho việc khác ngoài audit** | Spring Modulith Phase 1 chỉ dùng để verify ranh giới module | `DEC-2026-0810-modulith-verify-only` |
| **Ứng dụng di động, thanh toán, quảng cáo** | Chưa từng có trong RD; ghi ra đây để không ai giả định ngầm | — |

---

## 4. Bỏ hẳn — không phải hoãn

Khác nhóm trên. Những thứ này **đã có trong tài liệu hoặc trong legacy rồi bị gỡ**, và không có kế hoạch
quay lại. Ghi ra để lần sau không ai "khôi phục lại cho đủ".

| Bỏ | Thay bằng | Quyết định |
| :--- | :--- | :--- |
| Khái niệm **bạn bè** (thêm bạn, danh sách bạn, trạng thái bạn bè) | Trạng thái online chỉ phục vụ danh sách người trong lobby chat | `DEC-2026-0813-drop-friends-concept` |
| Vai trò **`Moderator`** | `ROLE_ADMIN` | `DEC-2026-0813-admin-only-moderation` |
| **Phím tắt `F5` / `F8`** cho Save/Load | Nút trên thanh điều khiển, modal hai chế độ | `DEC-2026-0813-saveload-modal-no-hotkey` |
| **Tabs hệ máy trên header** và enum 3 hệ máy | Danh mục động 18 hệ máy + route `/systems` | `DEC-2026-0813-systems-dynamic-catalog` |
| Nút **Github / Facebook** ở màn đăng nhập | Chỉ Google | `DEC-2026-0813-oauth-google-only` |
| **Nền tối làm mặc định** (starfield, neon glow) | Light mode là chính | `DEC-2026-0803-light-mode-primary` |
| Token trong **`localStorage`**, `ddl-auto: update`, ROM commit vào git | Cookie HTTP-Only + Liquibase + MinIO | `CLAUDE.md` mục Rules ("Legacy làm sai thì làm khác") |

---

## 5. Phase 1 coi là xong khi

Đây là điều kiện phát hành, không phải danh sách tính năng:

1. **17 màn RD** đều có bản dựng chạy được (`02-rd/screens/README.md` §2), gồm cả trạng thái rỗng, lỗi và
   chưa đăng nhập — không phải chỉ đường đi thuận lợi.
2. **Cả hai ngôn ngữ** đầy đủ, không còn chuỗi hardcode; email gửi đúng theo `preferred_locale`.
3. **Cổng chất lượng xanh**: `pnpm check` phía frontend, `./mvnw verify` phía backend với JaCoCo ≥ 80%
   (Application + Domain), Spring Modulith `verify()` không báo vi phạm ranh giới
   (`02-rd/system/environment.md`).
4. **Hạ tầng dựng lại được từ số không**: `docker-compose up` ra đủ Postgres + Redis + MinIO, Liquibase chạy
   hết migration, seed 18 hệ máy vào được. *(Hiện chưa đạt — ba file hạ tầng chưa tồn tại, xem
   `02-rd/system/codebase_structure.md` §5.)*
5. **Không còn mục treo nào chặn** ở `02-rd/screens/` — mục treo còn lại phải là loại "chốt khi viết BD".

---

## 6. Nguyên tắc khi có việc phát sinh

Việc mới xin vào Phase 1 phải trả lời được: **thiếu nó thì mục tiêu ở §1 có còn đạt không?**

- Không đạt → vào Phase 1, ghi thêm vào §2.
- Vẫn đạt → vào §3, kèm một dòng lý do.

Không có nhóm thứ ba "làm nếu kịp" — đó là cách một phạm vi phình ra mà không ai quyết gì cả.
