# Handoff: NestGame V2 — Liquid Glass UI

Repo nguồn: `daiphu1801/PRJ_NestGameV2` (branch `main`, tài liệu ở `02-rd/`).

## Overview
Bộ thiết kế hi-fi cho web chơi game retro NestGame: Trang chủ, Thư viện game, Hướng dẫn và Admin Control Center. Toàn bộ dùng một hệ hình "liquid glass" sáng: nền gradient trắng-tím, các panel kính mờ có viền sáng và bóng đổ mềm.

## About the Design Files
Các file trong `designs/` là **design reference viết bằng HTML** — prototype mô tả giao diện và hành vi mong muốn, **không phải code production để copy thẳng**. Nhiệm vụ là **dựng lại các thiết kế này trong codebase thật** (NestGame V2 hiện dùng React + TypeScript ở frontend, Spring Boot ở backend) theo pattern, component library và convention sẵn có của repo. Mọi state trong prototype là dữ liệu giả, cần thay bằng API thật.

Mở file `.dc.html` bằng trình duyệt để xem (cần cả `support.js` nằm cùng thư mục). Đọc phần markup inline-style để lấy giá trị chính xác.

## Fidelity
**High-fidelity.** Màu, typography, spacing, bo góc, bóng, transition đều là giá trị cuối. Hãy dựng lại pixel-perfect bằng thư viện sẵn có của codebase (Tailwind/CSS module tuỳ repo), không đổi giá trị trừ khi có lý do kỹ thuật.

## Design Tokens

**Màu**
| Token | Hex |
|---|---|
| Nền app | `#eef0f8` / gradient `radial-gradient(125% 95% at 10% 4%, #ffffff, #f4f4fc 44%, #eceafa)` |
| Tím chính | `#7C3AED` |
| Tím gradient | `#8B5CF6 → #6D28D9` (nút), `#A78BFA → #6D28D9` (icon/bar) |
| Tím đậm (text link) | `#4c1d95`, `#5B21B6` |
| Đỏ hồng (nguy hiểm / admin) | `#F43F5E`, `#E11D48`, text `#B91C1C` |
| Xanh lá (thành công) | `#10B981`, text `#047857` |
| Xanh dương (phụ) | `#0284C7`, `#a5d8fd` |
| Text chính | `#191634` |
| Text phụ | `#3d3a5c`, `#5c5a78`, `#6a6788` |
| Viền kính | `rgba(255,255,255,.95)` |
| Viền nhạt trên nền sáng | `rgba(45,32,86,.06 – .12)` |

**Công thức panel kính (glass)**
```css
background: linear-gradient(150deg, rgba(255,255,255,.72), rgba(255,255,255,.44));
backdrop-filter: blur(18px) saturate(160%);   /* sidebar/header: blur(20px) saturate(165%) */
border: 1px solid rgba(255,255,255,.95);
box-shadow: inset 1px 1px 0 rgba(255,255,255,1),
            0 32px 62px -30px rgba(45,32,86,.32);
```
Thẻ nhỏ lặp nhiều lần (KPI, comment card) **không dùng backdrop-filter** — thay bằng `linear-gradient(150deg, rgba(255,255,255,.82), rgba(255,255,255,.62))` để giữ hiệu năng. Đây là quy tắc bắt buộc: chỉ dùng backdrop-filter cho panel lớn (≤ ~8 phần tử/màn).

**Bo góc:** panel lớn 30px · card 26–28px · panel nhỏ 20px · ô nhỏ/nút 10–15px · pill/nút chính 999px.

**Typography**
- `Press Start 2P` — logo, số thứ hạng (7–11px, chỉ dùng cực ít).
- `Orbitron` 400/500/700/900 — heading, nhãn, số liệu, nút. Heading section: 12px/700/`letter-spacing:.16em`/uppercase. KPI number: 34px/900/`-.02em`.
- `Outfit` 200–600 — body text, mô tả (10–13px, line-height 1.7 cho đoạn văn).

**Spacing:** gap chủ đạo 18px giữa panel, 12–14px trong panel, padding panel 22–26px.

**Transition:** `all .22s` cho hover; switch knob `left .24s cubic-bezier(.32,.72,0,1)`.

**Animation nền** (3 blob radial-gradient, `filter: blur(40–44px)`, chu kỳ 24–34s, `pointer-events:none`) + `lg-pulse` cho dot trạng thái. Tôn trọng `prefers-reduced-motion` khi implement.

## Screens / Views

### 1. Admin Control Center — `designs/NestGame Admin.dc.html`
Layout: full-height flex, container `max-width:1560px; min-width:1320px; padding:22px 26px`, sidebar `244px` + main `flex:1`, gap 18px. Chỉ thiết kế cho desktop.

**Sidebar (glass, radius 30px):** logo NESTGAME + nhãn "CONTROL CENTER"; badge "SECURE ROUTE" (nền `rgba(244,63,94,.09)`, dot đỏ nhấp nháy) — biểu thị route được bảo vệ bởi `ROLE_ADMIN`; nav 6 mục (Thống kê chung, Người dùng `12.4k`, Game & ROMs `834`, Kiểm duyệt `18`, Phân quyền, Nhật ký) — mục active có nền trắng + shadow + dot tím phát sáng; khối "Tình trạng hệ thống" (3 progress bar: CPU node emu 38%, Lưu trữ ROM 41.2/80 GB, Phiên đang chơi 1.284); chip user `phudai · ROLE_ADMIN` dưới cùng.

**Header (pill, radius 999px):** tiêu đề + mô tả đổi theo tab; ô tìm kiếm (`max-width:320px`, icon kính lúp, focus đổi viền tím); nút chính "THÊM GAME" (gradient tím); nút tròn 38px xuất báo cáo.

**Tab Thống kê chung**
- 4 KPI card (grid 4 cột): Người dùng `12.480` `+4,2%`; Phiên chơi hôm nay `9.312` `+11,8%`; Game publish `834` `+12`; Báo cáo mở `18` `-6`. Delta là tag bo 8px, xanh khi tăng / đỏ khi giảm.
- Grid `1fr 360px`: **Chart lượt chơi 14 ngày** (cột đôi — cột tím đặc 9px là phiên chơi, cột hồng viền 5px là user mới, khu vực cao 194px, có legend) và **Top 5 game** (rank badge: #1 đỏ, #2–3 tím, còn lại trắng).
- Grid 2 cột: **Cần xử lý** (4 dòng có tag ROM/REPORT/APPEAL/RBAC, nút "XEM" điều hướng sang đúng tab) và **Hoạt động admin gần đây** (4 dòng log rút gọn + link "Nhật ký").

**Tab Người dùng:** bảng glass, header grid `2.2fr 1.4fr 1fr .9fr .9fr 1.5fr` (Người dùng · Email · Vai trò · Giờ chơi · Trạng thái · Hành động). Mỗi dòng: avatar tròn 30px gradient (chữ cái đầu), tên + `ID #… · tháng tham gia`, tag role (`ROLE_ADMIN` đỏ / `ROLE_USER` xám), tag trạng thái `ACTIVE`/`BANNED`, nút "ĐỔI ROLE" và "KHOÁ/BỎ KHOÁ" (toggle được). Filter pill: Tất cả / ROLE_ADMIN / Bị khoá. Footer: "Hiển thị 8 / 12.480 người dùng" + phân trang.

**Tab Game & ROMs:** grid `2.4fr 1fr 1.2fr 1fr 1fr 1.4fr` (Game · Hệ máy · ROM · Lượt chơi · Nổi bật · Hành động). Thumbnail 52×40 bo 11px (trong prototype là pattern kẻ chéo — thay bằng ảnh bìa thật). Tag hệ máy: NES đỏ, GBA tím, khác xám. Cột "Nổi bật" là glass switch 46×25. Nút SỬA / XÓA.

**Tab Kiểm duyệt:** grid 2 cột card bình luận bị báo cáo — avatar + user + `game · thời gian` + tag lý do (SPAM ×7, TOXIC ×3, REPORT ×1), nội dung bình luận, 2 nút "DUYỆT" (gradient tím) / "XÓA & CẢNH BÁO" (đỏ nhạt).

**Tab Phân quyền (RBAC):** ma trận `Function × {CREATE, READ, UPDATE, DELETE}`, cột đầu `1.9fr` gồm tên function + mô tả. 8 function: `USER_PROFILE`, `USER_MANAGEMENT`, `GAME_CATALOG`, `SAVE_STATE`, `COMMENT`, `TOURNAMENT`, `ADMIN_DASHBOARD`, `AUDIT_LOG`. Tab chuyển `ROLE_USER` / `ROLE_ADMIN` (ROLE_ADMIN mặc định bật hết). Mỗi ô là switch, `title` = `role · function · action`. Ghi chú: mọi thay đổi phải ghi vào Audit Log.

**Tab Nhật ký:** grid `1.2fr 1.4fr 1.2fr 1.6fr 1.1fr` (Thời gian · Admin · Hành động · Đối tượng · IP). Tag hành động phân màu: hành vi phá huỷ (BAN_USER, DELETE_COMMENT) đỏ; thay đổi (UPDATE_PERM, UPLOAD_ROM, UPDATE_GAME, CREATE_TOURNAMENT) tím; hệ thống (BACKUP_DB, PRUNE_SAVES, TOGGLE_FEATURED, UNBAN_USER) xám. Filter theo admin: Tất cả / phudai / retro_king / sys_bot.

### 2. Trang chủ — `designs/NestGame Home Liquid Glass.dc.html`
Bản liquid glass chính thức (file `NestGame Home.dc.html` là bản khám phá đầu tiên, giữ để tham khảo animation nền). Có header nổi đầy đủ (Trang chủ / Thư viện / Nổi bật / Khám phá ▾ / Hướng dẫn, search, đổi EN-VI, sáng-tối, user chip), hero có vùng thả ảnh key art, gọn trong một khung hình không cần scroll. Hỗ trợ 2 chế độ: sáng (tím `#7C3AED`) và tối đơn sắc (kính xám trên nền `#070707`).

### 3. Thư viện — `designs/NestGame Library.dc.html`
Lưới thẻ game 6 cột, thanh filter, hover thẻ tăng sáng 10% + viền bóng, phân trang đặt dưới fold.

### 4. Hướng dẫn — `designs/NestGame Guide.dc.html`
Tài liệu một cột + rail mục lục dính bên cạnh.

## Interactions & Behavior
- Điều hướng tab admin: đổi state cục bộ, không reload; header title/description đổi theo tab.
- Hover dòng bảng: nền `rgba(255,255,255,.78)`, transition `.22s`.
- Hover nút chính: `translateY(-1px)` + tăng shadow.
- Switch: knob trượt `left 3px 23px`, nền chuyển gradient tím khi bật.
- Nút "XEM" trong hàng chờ điều hướng sang tab tương ứng.
- Cần bổ sung khi implement: loading skeleton cho bảng, empty state, xác nhận trước hành động phá huỷ (ban / xoá game / xoá bình luận), toast kết quả, lỗi mạng.

## State Management
Prototype dùng state cục bộ: `tab`, `role` (ROLE_USER/ROLE_ADMIN), `query`, `userFilter`, `logFilter`, `perms` (map `role|function|action → boolean`), `featured` (map game → boolean), `banned` (map userId → boolean).

Khi implement thật, thay bằng: dữ liệu phân trang server-side cho users/games/logs, search debounce, mutation cho ban/unban, đổi role, toggle featured, duyệt/xoá bình luận, cập nhật permission — mọi mutation phải sinh bản ghi audit log. Route admin phải được bảo vệ theo `ROLE_ADMIN` cả ở client lẫn server.

## Assets
Không dùng asset nhị phân. Font tải từ Google Fonts (Press Start 2P, Orbitron, Outfit). Icon là inline SVG stroke-width 2–2.4, `stroke-linecap:round` — thay bằng icon set của codebase (Lucide có sẵn các icon tương đương). Thumbnail game và ảnh hero là placeholder, cần ảnh thật.

## Files
```
designs/NestGame Admin.dc.html            ← màn admin (chính của lần handoff này)
designs/NestGame Home Liquid Glass.dc.html
designs/NestGame Library.dc.html
designs/NestGame Guide.dc.html
designs/NestGame Home.dc.html             ← bản khám phá đầu, tham khảo animation
designs/support.js                        ← runtime để mở file .dc.html trong trình duyệt
designs/image-slot.js                     ← ô kéo-thả ảnh dùng ở hero trang chủ
```

## Cách dùng với Claude Code
1. Giải nén thư mục này vào repo, ví dụ `docs/design_handoff_nestgame/`.
2. Mở Claude Code tại repo và yêu cầu, ví dụ:
   > Đọc `docs/design_handoff_nestgame/README.md` và file `designs/NestGame Admin.dc.html`. Dựng lại màn Admin Control Center trong frontend React của repo này, dùng router/component/style pattern sẵn có. Bám đúng token màu, typography và công thức glass trong README. Dữ liệu nối vào API thật, không hardcode.
3. Làm từng màn một, review xong mới sang màn kế tiếp.
