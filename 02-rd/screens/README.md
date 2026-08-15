# 02-rd/screens — Trục màn hình của RD

Thư mục này giữ **yêu cầu** theo màn hình. Nó nói _màn này cần gì_; cách trình bày (vùng layout, cây
component, danh mục thành phần) thuộc `03-bd/screens/`, chi tiết kỹ thuật thuộc `04-dd/screens/`.

> Tạo 2026-08-13. **Chia thư mục theo actor** cùng ngày: `user/` · `admin/` · `shared/`.
> Tập màn chốt theo `DEC-2026-0813-rd-screen-set` (đã amend khi chia actor).

---

## 1. Cấu trúc theo actor

```
02-rd/screens/
├── README.md                  yêu cầu chung cho MỌI màn (§3) + tập màn (§2)
├── ui_ux_guidelines.md        quy chuẩn thẩm mỹ dùng chung — không phải màn hình
├── shared/                    dùng cho cả hai actor, hoặc không thuộc actor nào
├── user/                      màn người chơi
└── admin/                     màn quản trị
```

**Vì sao chia theo actor:** khu vực admin có nhiều trang (thống kê, người dùng, game, kiểm duyệt, phân
quyền, nhật ký) với ràng buộc hoàn toàn khác phía người chơi — RBAC ở mọi endpoint, audit ở mọi mutation,
mốc `min-width: 1320px`. Để chung một thư mục phẳng thì hai nhóm ràng buộc đó lẫn vào nhau, và không nhìn ra
được trang nào cần quyền gì.

## 2. Tập màn hình

### 2.1 `shared/` — 2 màn

| Slug | Màn | Trạng thái |
| :--- | :--- | :--- |
| `shared/app_shell` | Header, điều hướng chính, đổi ngôn ngữ, trạng thái đăng nhập | Mới 2026-08-13 |
| `shared/error_pages` | Trang lỗi 401 / 403 / 404 / 500 + banner mất mạng | Mới 2026-08-13 |

### 2.2 `user/` — 7 màn

| Slug | Màn | Trạng thái RD |
| :--- | :--- | :--- |
| `user/home_discovery` | Trang chủ & khám phá | Đủ (bổ sung đợt 4: hero, sắp xếp, phân trang, tìm 0 kết quả) |
| `user/systems_browse` | Duyệt theo hệ máy (`/systems`, `/systems/{slug}`) | Đủ |
| `user/game_detail` | Chi tiết game (gồm vùng Bình luận & Đánh giá) | Đủ |
| `user/auth_modal` | Đăng nhập / Đăng ký / Quên mật khẩu | Đủ (viết lại đợt 4: OTP, 409, Modal vs Page, validate) |
| `user/game_playroom` | Chơi game & giả lập (3 engine) | Đủ (bổ sung đợt 4: nạp ROM/WASM, đo lượt chơi, chat, mất mạng) |
| `user/profile_settings` | Hồ sơ & cấu hình phím | Đủ (viết lại đợt 4: mật khẩu, tài khoản liên kết, Bio, ngôn ngữ) |
| `user/favorites_history` | Yêu thích & lịch sử chơi — **một route `/library` hai tab** | Đủ (viết lại đợt 4) |

### 2.3 `admin/` — 8 màn

| Slug | Màn | Trạng thái RD |
| :--- | :--- | :--- |
| `admin/admin_shell` | Kiểm soát truy cập · phạm vi thiết bị · ràng buộc chung · cảnh báo Outbox | Tách 2026-08-13 |
| `admin/overview` | Thống kê chung | Tách 2026-08-13 |
| `admin/users` | Quản lý người dùng | Tách 2026-08-13 |
| `admin/games` | Quản lý game và ROM (soft-delete) | Tách 2026-08-13 |
| `admin/taxonomy` | Danh mục: **Thể loại + Hệ máy** (2 tab) | Mới 2026-08-13 |
| `admin/moderation` | Kiểm duyệt nội dung: **Bình luận + Đánh giá** (2 tab, xem toàn bộ) | Tách + gộp 2026-08-13 |
| `admin/permissions` | Ma trận phân quyền (RBAC) | Tách 2026-08-13 |
| `admin/audit_logs` | Nhật ký hệ thống | Tách 2026-08-13 |

Sáu file đầu tiên trong nhóm này tách ra từ `admin_dashboard.md` cũ (172 dòng, 6 tab trong một file). Nội
dung không đổi khi tách — chỉ đổi chỗ và bổ sung mục treo riêng của từng trang.

Hai điều chỉnh cùng ngày, để bù ba chỗ `req.md` mục A2 đòi mà 6 tab cũ không có:

- **`admin/taxonomy` mới** — CRUD Thể loại và Hệ máy. Hai danh mục phẳng của cùng một Bounded Context, CRUD
  giống nhau, đều cần bảng dịch nên chung một trang hai tab. **Hệ máy là trang bắt buộc**: hệ máy giờ là
  danh mục động (`DEC-2026-0813-systems-dynamic-catalog`), không có trang này thì không ai thêm được hệ máy.
- **`admin/comments` đổi thành `admin/moderation`** — thêm tab Đánh giá (Ratings), và viết lại theo
  `DEC-2026-0813-admin-only-moderation`: **không có luồng báo cáo của người dùng**, trang này xem **toàn bộ**
  bình luận và đánh giá, admin chủ động tìm và xoá cái vi phạm.

### 2.4 Đang hoãn — Tournament

Ba màn của module F (`req.md` mục F) **chưa viết RD**, có chủ đích:

| Màn hoãn | `req.md` |
| :--- | :--- |
| Interactive Bracket View (zoom/pan) | mục F, Screen Spec |
| Tournament Leaderboard + Replay Viewer | mục F, Screen Spec |
| Tạo giải / đăng ký tham gia | mục F, chưa có screen spec |

Lý do hoãn: đây là mảng lớn nhất và xa nhất; phần Netplay đã tự đánh dấu Phase 2 (`req.md` mục F); và cơ
chế chống gian lận (server-side headless replay) chưa có nguyên mẫu nào để biết màn hình cần hiển thị gì.
Viết bây giờ là viết trước 3 tháng, trái nguyên tắc của `06-plan/DOC_FIX_PLAN.md`.

**Khi nào viết:** khi có quyết định làm module Tournament trong một slice cụ thể. Chúng thuộc `user/`.

### 2.5 Hai thứ không phải màn hình

- **`ui_ux_guidelines.md`** — quy chuẩn thẩm mỹ dùng chung, không có bản BD/DD tương ứng.
- **`README.md`** (file này) — yêu cầu chung cho mọi màn.

**Khung Bình luận & Đánh giá không phải slug riêng.** Nó là một vùng của `user/game_detail` (`req.md` mục D
nói rõ "nằm dưới màn chi tiết game"). Tách ra thành màn riêng sẽ sinh hai chỗ định nghĩa cùng một thứ.

**Không có màn bạn bè.** Bản đầu của tập slug (cùng ngày 2026-08-13) có `friends_activity`; đã xoá theo
`DEC-2026-0813-drop-friends-concept` — hệ thống không có khái niệm bạn bè. Cơ chế trạng thái online còn lại
chỉ phục vụ **danh sách người đang trong lobby chat**, đặc tả trong `user/game_playroom.md` §3.1.

---

## 3. Yêu cầu chung cho MỌI màn

Đặt ở đây một lần. File từng màn **chỉ ghi phần riêng của nó**, không chép lại mục này.

Ba tầng, từ rộng tới hẹp — mỗi mục viết đúng một chỗ:

| Tầng | Ở đâu | Nội dung |
| :--- | :--- | :--- |
| Mọi màn | **file này** §3 | Trạng thái tối thiểu · i18n · phạm vi thiết bị · hiệu năng |
| Mọi màn của một actor | `shared/app_shell.md` · `admin/admin_shell.md` | Header/sidebar, điều hướng, RBAC, ràng buộc chung của khu vực |
| Một màn | file của màn đó | Phần riêng |

### 3.1 Trạng thái tối thiểu

Mỗi màn phải đặc tả đủ các trạng thái sau; màn nào không có trạng thái nào thì ghi rõ "không áp dụng"
kèm lý do, không bỏ trống.

| Trạng thái | Yêu cầu |
| :--- | :--- |
| Đang tải | Skeleton giữ đúng chỗ của nội dung thật, **không** để màn trắng và không nhảy layout khi dữ liệu về |
| Rỗng | Câu giải thích vì sao rỗng + một hành động thoát ra (ví dụ "Chưa có game yêu thích — Khám phá kho game") |
| Lỗi | Nói được là lỗi mạng hay lỗi hệ thống, kèm nút thử lại. Không hiện `error.message` thô từ API (xem 3.2) |
| Chưa đăng nhập | Với vùng cần đăng nhập: hiện lời mời đăng nhập tại chỗ, **không** đá người dùng ra khỏi màn |
| Không có quyền | Với vùng cần quyền: ẩn hoặc vô hiệu hoá kèm lý do. Kiểm ở client chỉ để điều hướng, không phải bảo vệ |

Mọi hành động phá huỷ phải **xác nhận trước**. Mọi hành động phải có **phản hồi kết quả** (thành công,
hoặc thất bại kèm lý do).

### 3.2 Đa ngôn ngữ (i18n)

Theo `req.md` mục G và `DEC-2026-0726-i18n-next-intl`:

- **Không hardcode chuỗi** trong màn. Mọi nhãn, tiêu đề, thông báo đi qua message key.
- **Thông báo lỗi hiển thị theo `error.code`**, không phải `error.message`. `error.message` chỉ dùng cho
  log và debug, **cấm** hiển thị trực tiếp cho người dùng.
- **URL chứa locale**: `nestgame.me/...` (vi, mặc định) và `nestgame.me/en/...`. Mọi liên kết trong màn
  phải giữ locale hiện tại.
- Ngày tháng, số, thời lượng chơi định dạng qua `Intl.*` theo locale — **không** hardcode `DD/MM/YYYY`.
- Chuỗi có số lượng dùng pluralization của ICU MessageFormat, không nối chuỗi thủ công.
- **Chỗ đổi ngôn ngữ:** hai nơi, có chủ đích. (1) Header của mọi màn người chơi — cho khách chưa đăng nhập,
  ghi cookie `NEXT_LOCALE` (`shared/app_shell.md` §3). (2) Trong `user/profile_settings.md` — ghi xuống
  `preferred_locale` của tài khoản, backend dùng giá trị này để chọn template email.

### 3.3 Phạm vi thiết bị

Theo `req.md` mục NFR §F: **tối ưu hiển thị cho desktop, có hỗ trợ responsive**. Khi khung nhìn hẹp hơn
bố cục đã thiết kế: bảng dữ liệu và ma trận cuộn ngang **trong khung riêng của chúng**; trang **không bao
giờ** cuộn ngang toàn cục; không cắt bớt cột và không ẩn chức năng theo kích thước màn.

Mốc cụ thể từng màn chốt khi viết BD của màn đó. Khu vực admin đã chốt `min-width: 1320px`
(`admin/admin_shell.md` §2).

### 3.4 Hiệu năng giao diện

- Ngân sách `backdrop-filter`: **tối đa khoảng 8 phần tử mỗi màn**, chỉ dùng cho panel lớn. Thẻ nhỏ lặp
  nhiều lần (card game, card KPI, card bình luận) dùng gradient đặc.
- Mọi hiệu ứng hover / đổi trạng thái / chuyển trang **≤ 200ms**.
- Tôn trọng `prefers-reduced-motion`: tắt hiệu ứng chuyển động nền, giảm blur.

### 3.5 Không viết gì vào đây

| Nội dung | Viết ở |
| :--- | :--- |
| Bảng, cột, index, migration | `03-bd/database/` |
| Cơ chế xác thực, RBAC, OWASP | `03-bd/security/` |
| Event, outbox, giao tiếp giữa module | `03-bd/architecture/` |
| Bucket, presigned URL, retention | `03-bd/storage/` |
| Hợp đồng endpoint (request/response/lỗi) | `04-dd/api/<module>.md` |
| Vùng layout, cây component, state của màn | `03-bd/screens/` |
| Màn này có thuộc Phase 1 không, cái gì hoãn | `02-rd/req/scope.md` |
| Gọi một khái niệm là gì cho đúng | `02-rd/overview/glossary.md` |
| User Story và tiêu chí chấp nhận | `02-rd/req/user_stories.md` (RD) · `08-tdd/<module>.md` (`AC-nn`, viết cùng DD) |

File trong thư mục này nói **yêu cầu nghiệp vụ và trải nghiệm**. Nếu đang viết về transaction, lock hay
tên cột thì đã sai thư mục.

---

## 4. Độ sâu: RD tới đâu, BD tới đâu

Chốt 2026-08-13, sau câu hỏi "nhiều trang thế thì để RD hay chi tiết ở BD".

**Chia file theo trang ở CẢ hai tầng, độ sâu khác nhau.** Không phải RD một file to rồi BD tám file.

| Tầng | Mỗi trang viết gì | Cỡ điển hình |
| :--- | :--- | :--- |
| **RD** (`02-rd/screens/`) | Dữ liệu cần thấy · hành động và ràng buộc nghiệp vụ · cái gì phải xác nhận · cái gì sinh audit · mục treo | 40-60 dòng, xem ngoại lệ bên dưới |
| **BD** (`03-bd/screens/`) | Vùng layout · danh mục thành phần · cột của bảng · trạng thái màn · API tiêu thụ (chỉ liệt kê + link) · điều hướng · quyền | 150-250 dòng |
| **DD** (`04-dd/screens/`) | FSD slice map · props component · validation client · i18n key · state | tuỳ màn |

Hai lý do không để hai tầng chia khác nhau:

1. **Slug chain vỡ.** Cả ba tầng dùng cùng slug để `grep` một tên ra cả chuỗi RD → BD → DD → code. RD một
   file mà BD bảy file thì không map được 1-1.
2. **Diff không đọc được.** Sửa một trang admin mà phải diff một file 400 dòng thì review mất ý nghĩa.

Ngược lại, cũng không dồn chi tiết trình bày vào RD: §3.5 ở trên đã chia rõ cái gì viết ở đâu.

### 4.1 Ngoại lệ về độ dài — bổ sung 2026-08-13 (đợt 4)

Khuôn 40-60 dòng là **mặc định cho một màn một luồng**. Bốn màn vượt khuôn có chủ đích, vì bản thân nghiệp
vụ của chúng có nhiều nhánh chứ không phải vì viết dài:

| Màn | Dòng | Vì sao vượt |
| :--- | ---: | :--- |
| `user/game_playroom` | ~218 | Ba engine × (nạp ROM · save/load · chơi thử · chat · mất mạng · đo lượt chơi) |
| `user/auth_modal` | ~206 | Ba luồng (đăng nhập / đăng ký / quên mật khẩu) × hai dạng trình bày, cộng OTP và nhánh 409 |
| `user/profile_settings` | ~167 | Bốn khối độc lập trong một trang (hồ sơ · bảo mật · liên kết · gán phím) |
| `user/game_detail` | ~139 | Màn xem game cộng toàn bộ vùng Bình luận & Đánh giá |

Thước đo đúng không phải số dòng mà là: **mỗi dòng có phải là ràng buộc nghiệp vụ mà sai thì code sai theo
không.** Dòng nào nói về bố cục, cây component hay tên cột thì cắt — sai thư mục (§3.5).
