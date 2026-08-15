# Quy Chuẩn Giao Diện Liquidglass (UI/UX Guidelines)

Tài liệu này định nghĩa nguyên tắc thiết kế, màu sắc, phông chữ và hiệu ứng chuyển cảnh dùng chung để
đảm bảo tính nhất quán thẩm mỹ trên toàn hệ thống NestGame v2.

> **Cập nhật 2026-08-03 — đảo trục theme.** Trước đây tài liệu này chốt **nền tối là chính**, light mode
> chỉ là fallback. Nay ngược lại: **light mode là chính, dark mode là phụ**, theo bộ layout
> `09-layoutBase/`. Quyết định: `.nexa/control/decision-registry.md → DEC-2026-0803-light-mode-primary`.
>
> `09-layoutBase/` là **tham chiếu ý tưởng** (5 màn HTML chủ nhà tự dựng để truyền đạt bố cục + màu),
> **không phải spec thi công**. Lấy ý tưởng và giá trị token từ đó; đừng đọc README trong đó như hợp đồng.
>
> **Code chưa đổi.** `05-coding/frontend/src/app/globals.css` vẫn đang là bộ token nền tối. Bảng delta
> ở §6 là việc còn phải làm, chưa làm.

---

## 1. Hệ thống Lớp Kính (Glass Layers)

### Lớp nền ứng dụng (App Background) — SÁNG

- Nền phẳng: `#eef0f8`
- Gradient chuẩn: `radial-gradient(125% 95% at 10% 4%, #ffffff, #f4f4fc 44%, #eceafa)`
- Animation nền: 3 khối blob `radial-gradient`, `filter: blur(40–44px)`, chu kỳ 24–34s,
  `pointer-events: none`. Bắt buộc tôn trọng `prefers-reduced-motion`.

### Kính cấp 1 — panel lớn

```css
background: linear-gradient(150deg, rgba(255,255,255,.72), rgba(255,255,255,.44));
backdrop-filter: blur(18px) saturate(160%);   /* sidebar/header: blur(20px) saturate(165%) */
border: 1px solid rgba(255,255,255,.95);
box-shadow: inset 1px 1px 0 rgba(255,255,255,1),
            0 32px 62px -30px rgba(45,32,86,.32);
```

Dùng cho khung chứa chính, sidebar, panel lớn.

### Kính cấp 2 — thẻ nhỏ lặp nhiều lần (KPI, comment card)

```css
background: linear-gradient(150deg, rgba(255,255,255,.82), rgba(255,255,255,.62));
/* KHÔNG backdrop-filter */
```

**Quy tắc hiệu năng, bắt buộc.** `backdrop-filter` chỉ dùng cho **panel lớn, tối đa ~8 phần tử/màn**.
Thẻ nhỏ lặp lại nhiều lần phải dùng gradient đặc thay thế. `backdrop-filter` là thứ tốn GPU nhất trong
UI này (NFR §F). Mọi phần tử có `backdrop-filter` phải mang class `glass-surface` — `globals.css` dùng
class đó để tắt hiệu ứng dưới `prefers-reduced-motion` và trên browser không hỗ trợ.

### Trạng thái hover

- Dòng bảng: nền `rgba(255,255,255,.78)`, `transition: all .22s`
- Nút chính: `translateY(-1px)` + tăng shadow
- Mục nav active: nền trắng + shadow + dot tím phát sáng

---

## 2. Bảng màu

| Vai trò | Giá trị |
| :--- | :--- |
| Nền app | `#eef0f8` + gradient ở §1 |
| **Tím chính** | `#7C3AED` — *không đổi từ bản cũ* |
| Tím gradient | `#8B5CF6 → #6D28D9` (nút) · `#A78BFA → #6D28D9` (icon/bar) |
| Tím đậm (text link) | `#4c1d95` · `#5B21B6` |
| **Hồng đỏ (nguy hiểm / admin)** | `#F43F5E` · `#E11D48` · text `#B91C1C` — *không đổi từ bản cũ* |
| Xanh lá (thành công) | `#10B981` · text `#047857` |
| Xanh dương (phụ) | `#0284C7` · `#a5d8fd` |
| Text chính | `#191634` |
| Text phụ | `#3d3a5c` · `#5c5a78` · `#6a6788` |
| Viền kính | `rgba(255,255,255,.95)` |
| Viền nhạt trên nền sáng | `rgba(45,32,86,.06 – .12)` |

**Không viết hex thô trong component.** Dùng token class; thêm màu = thêm một dòng `--color-*` vào khối
`@theme` của `globals.css`, không inline hex.

---

## 3. Nút Bấm Hành Động

- **Nút chính:** gradient tím `#8B5CF6 → #6D28D9`, chữ trắng, bo `999px` (pill).
  Hover: `translateY(-1px)` + tăng shadow. Dùng cho: Chơi tiếp, Đăng nhập, Lưu cấu hình, Thêm game.
- **Nút nhấn mạnh / nguy hiểm:** nền `#F43F5E` (hoặc nền hồng nhạt + chữ `#B91C1C` cho hành động phá
  huỷ trong bảng). Dùng cho: Lưu tiến trình, Xoá slot, Xoá & cảnh báo, Khoá tài khoản.
- **Nút tròn phụ trợ:** 38px, kính cấp 1.

Bóng **neon glow** (`0 0 Npx rgba(...)`) của bản cũ **không còn dùng** trên nền sáng — thay bằng bóng
mềm ở §1. Neon chỉ còn hợp trong dark mode phụ.

---

## 4. Bo góc & Khoảng cách

| Thành phần | Bo góc |
| :--- | :--- |
| Panel lớn | `30px` |
| Card | `26–28px` |
| Panel nhỏ | `20px` |
| Ô nhỏ / nút | `10–15px` |
| Pill / nút chính | `999px` |

**Spacing:** gap 18px giữa các panel · 12–14px trong panel · padding panel 22–26px.

**Transition:** `all .22s` cho hover · switch knob `left .24s cubic-bezier(.32,.72,0,1)`.

---

## 5. Font chữ & Typography

| Font | Dùng cho | Quy định |
| :--- | :--- | :--- |
| **Press Start 2P** | Logo, số thứ hạng | 7–14px, uppercase, `tracking-widest`. **Chỉ chuỗi rất ngắn** |
| **Orbitron** | Heading, nhãn, số liệu, nút | 400/500/700/900. Heading section: 12px/700/`letter-spacing:.16em`/uppercase. KPI number: 34px/900/`-.02em` |
| **Outfit** | Body, mô tả — mặc định của `<body>` | 200–600, cỡ 10–13px, `line-height 1.7` cho đoạn văn. Phải đạt WCAG 2.1 AA (tương phản ≥ 4.5:1) |

Tải bằng `next/font/google`, subset `latin` **+ `latin-ext`** — dấu tiếng Việt nằm trong `latin-ext`,
bỏ nó là chữ có dấu rơi về font hệ thống.

> Bản cũ ghi *"`Outfit` hoặc `Inter`"* — **bỏ `Inter`**, dự án chỉ dùng 3 font trên.

---

## 6. Delta so với code hiện tại (việc còn phải làm)

`05-coding/frontend/src/app/globals.css` đang ở bộ token nền tối. Bảng này là danh sách chênh lệch, để
lúc sửa code không phải đối chiếu lại từ đầu.

| Token | `globals.css` hiện tại | Đích (tài liệu này) | Việc |
| :--- | :--- | :--- | :--- |
| `--color-retro-dark` | `#0f0f23` | **`#121212`** (panel dark) | **Sửa** — trung tính hoá, bỏ tông xanh-tím |
| `--color-retro-black` | `#070714` | **`#070707`** (nền body dark) | **Sửa** — chốt 2026-08-05, không dùng `#000000` |
| `--color-glass-border-dark` | *chưa có* | `rgb(255 255 255 / 0.08)` | **Thêm** — token riêng, không ghi đè viền light `0.95` |
| `--color-retro-purple` | `#7c3aed` | `#7C3AED` | Trùng, không đổi |
| `--color-retro-rose` | `#f43f5e` | `#F43F5E` | Trùng, không đổi |
| Nền sáng | *chưa có* | `#eef0f8` + gradient | **Thêm** |
| Màu text | *chưa có* | `#191634` `#3d3a5c` `#5c5a78` `#6a6788` | **Thêm** |
| `--shadow-neon-purple/rose` | `0 0 15px …` | chỉ còn cho dark phụ | Giữ, hạ phạm vi |
| Bóng mềm | *chưa có* | `0 32px 62px -30px rgba(45,32,86,.32)` | **Thêm** |
| `--shadow-glass-inner` | `inset 0 1px 1px rgb(255 255 255 / 0.1)` | `inset 1px 1px 0 rgba(255,255,255,1)` | **Sửa** — nền sáng cần inset đục hơn |
| `--blur-glass-{xs,md,lg}` | `2 / 12 / 24px`, không saturate | `18px saturate(160%)` · `20px saturate(165%)` | **Sửa** — thêm `saturate` |
| Thang bo góc | *chưa có* | `30 / 26-28 / 20 / 10-15 / 999` | **Thêm** |

**Phạm vi thiết bị — đã chốt 2026-08-03.** Tối ưu hiển thị cho desktop (`min-width: 1320px`) và **có**
hỗ trợ responsive. Dưới 1320px: bảng dữ liệu và ma trận nằm trong khung `overflow-x` **riêng của chúng**;
trang **không bao giờ** cuộn ngang toàn cục; không cắt cột, không ẩn chức năng theo kích thước màn.
Chi tiết áp dụng cho màn admin: `02-rd/screens/admin/admin_shell.md` §2 và
`03-bd/screens/admin/admin_dashboard.md` §2.

`02-rd/req/req.md` vẫn chưa có mục NFR responsive ở mức toàn hệ thống — câu trên hiện chỉ ràng buộc màn
admin. Các màn còn lại chốt khi viết BD của từng màn.
