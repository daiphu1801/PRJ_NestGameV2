# Cấu Hình Tailwind CSS & Fonts (Liquidglass Theme)

Tài liệu này định nghĩa bộ token Tailwind cho giao diện **Liquidglass** của NestGame v2.

> **Viết lại 2026-08-03 — sửa hai chỗ lệch cùng lúc:**
>
> 1. **Cú pháp.** Bản cũ viết cho **Tailwind v3** (`tailwind.config.ts`, `@import` Google Fonts). Dự án
>   thực tế chạy **Tailwind v4 CSS-first**: token nằm trong khối `@theme` của
>   `05-coding/frontend/src/app/globals.css`, **không có `tailwind.config.ts`**. Font tự host qua
>   `next/font/google` trong `app/[locale]/layout.tsx`, không gọi `fonts.googleapis.com` lúc runtime
>   (nhanh hơn, và không phải mở CSP). Chính `globals.css:6` đã ghi chú yêu cầu sửa tài liệu này.
> 2. **Trục theme.** Light mode giờ là chính, dark là phụ —
>   `.nexa/control/decision-registry.md → DEC-2026-0803-light-mode-primary`.
>
> **SoT của token là CODE**, không phải file này. Khi hai bên lệch, `globals.css` thắng — nhưng phải sửa
> tài liệu ngay để không trôi tiếp. Giá trị thẩm mỹ gốc: `09-layoutBase/`; quy chuẩn dùng:
> `02-rd/screens/ui_ux_guidelines.md`.

---

## 1. Nạp Font

Không dùng `@import` CSS. Nạp bằng `next/font/google` trong layout:

```tsx
// app/[locale]/layout.tsx
import { Press_Start_2P, Orbitron, Outfit } from 'next/font/google';

const pressStart = Press_Start_2P({
  weight: '400',
  subsets: ['latin'],
  variable: '--font-press-start-2p',
});
const orbitron = Orbitron({
  weight: ['400', '500', '700', '900'],
  subsets: ['latin', 'latin-ext'],
  variable: '--font-orbitron',
});
const outfit = Outfit({
  weight: ['200', '300', '400', '500', '600'],
  subsets: ['latin', 'latin-ext'],
  variable: '--font-outfit',
});
```

**Bắt buộc có subset `latin-ext`** cho Orbitron và Outfit — dấu tiếng Việt nằm trong `latin-ext`.
Thiếu nó thì chữ có dấu rơi về font hệ thống còn chữ không dấu thì không, ra kết quả lệch font ngay
trong một câu. Press Start 2P chỉ có `latin` (font pixel, không phủ dấu) nên chỉ dùng cho chuỗi rất
ngắn, không dấu.

---

## 2. Token — khối `@theme` trong `globals.css`

Tailwind v4 sinh utility class trực tiếp từ tên biến: `--color-x` → `bg-x` / `text-x`,
`--shadow-x` → `shadow-x`, `--blur-x` → `blur-x`, `--radius-x` → `rounded-x`.

```css
@import 'tailwindcss';

@theme {
  /* ── Nền sáng (mặc định) ── */
  --color-app-bg: #eef0f8;
  --color-glass-border: rgb(255 255 255 / 0.95);

  /* ── Màu thương hiệu — KHÔNG đổi khi đảo theme ── */
  --color-retro-purple: #7c3aed;
  --color-retro-rose: #f43f5e;

  /* ── Text trên nền sáng ── */
  --color-ink: #191634;          /* text chính */
  --color-ink-2: #3d3a5c;        /* text phụ */
  --color-ink-3: #5c5a78;
  --color-ink-4: #6a6788;

  /* ── Điểm dừng gradient (bổ sung 2026-08-13) ── */
  --color-purple-400: #a78bfa;   /* gradient icon/bar, đầu sáng */
  --color-purple-500: #8b5cf6;   /* gradient nút, đầu sáng */
  --color-purple-700: #6d28d9;   /* gradient nút + icon/bar, đầu đậm */
  --color-rose-400: #fb7185;
  --color-rose-600: #e11d48;

  /* ── Màu chữ trạng thái (đủ tương phản trên nền kính sáng) ── */
  --color-link-ink: #4c1d95;     /* text link, đậm nhất */
  --color-violet-ink: #5b21b6;   /* chữ trên tag tím */
  --color-danger-ink: #b91c1c;   /* chữ trên tag đỏ / hành động phá huỷ trong bảng */
  --color-success: #10b981;
  --color-success-ink: #047857;  /* chữ trên tag xanh */
  --color-info: #0284c7;
  --color-info-soft: #a5d8fd;

  /* ── Viền nhạt trên nền sáng (không phải viền kính) ── */
  --color-hairline: rgb(45 32 86 / 0.06);    /* đường kẻ giữa các dòng bảng */
  --color-hairline-2: rgb(45 32 86 / 0.1);   /* viền ô nhập, nút phụ */
  --color-hairline-3: rgb(45 32 86 / 0.12);  /* viền switch tắt */

  /* ── Dark mode (phụ) — thang trung tính, chốt 2026-08-05 ── */
  --color-retro-black: #070707;  /* nền body dark. KHÔNG dùng #000000 */
  --color-retro-dark: #121212;   /* panel dark. Trước là #0f0f23 (xanh-tím) */
  --color-glass-border-dark: rgb(255 255 255 / 0.08);

  /* ── Font ── */
  --font-press-start: var(--font-press-start-2p), monospace;
  --font-orbitron: var(--font-orbitron), sans-serif;
  --font-outfit: var(--font-outfit), sans-serif;

  /* ── Bóng ── */
  --shadow-soft-lg: 0 32px 62px -30px rgb(45 32 86 / 0.32);
  --shadow-glass-inner: inset 1px 1px 0 rgb(255 255 255 / 1);
  --shadow-neon-purple: 0 0 15px rgb(124 58 237 / 0.3);   /* chỉ dark mode */
  --shadow-neon-rose: 0 0 15px rgb(244 63 94 / 0.45);     /* chỉ dark mode */

  /* ── Nhòe kính ── */
  --blur-glass-md: 18px;   /* panel lớn */
  --blur-glass-lg: 20px;   /* sidebar / header */

  /* ── Bo góc ── */
  --radius-panel: 30px;
  --radius-card: 27px;
  --radius-panel-sm: 20px;
  --radius-control: 12px;
  --radius-tag: 8px;       /* tag / badge trạng thái */
}
```

**Bổ sung 2026-08-13 — bốn nhóm token thêm vào ở trên.** Chúng có trong `09-layoutBase/README.md` (mục
Design Tokens) và được dùng thật trong `designs/NestGame Admin.dc.html`, nhưng bản trước của khối `@theme`
này không khai — nên mọi preset ở `02-rd/input/` buộc phải viết hex thô, đúng thứ §4 cấm. Bốn nhóm:
điểm dừng gradient · màu chữ trạng thái · viền nhạt · `--radius-tag`.

Lưu ý về **màu chữ trạng thái**: `--color-success` (`#10B981`) dùng cho nền và viền tag, còn
`--color-success-ink` (`#047857`) dùng cho **chữ** — cùng một trạng thái nhưng hai giá trị, vì `#10B981`
trên nền kính trắng chỉ đạt khoảng 2.5:1, dưới ngưỡng WCAG 2.1 AA cho chữ thường. Cặp
`retro-rose` / `danger-ink` và `retro-purple` / `violet-ink` cũng vậy. **Đừng gộp lại thành một token** —
gộp là hoặc mất tương phản chữ, hoặc mất đúng màu nhận diện của nền tag.

`saturate()` không biểu diễn được bằng một token đơn — đặt nó cùng `backdrop-filter` trong class
`glass-surface` (§3).

### Thang dark mode (`DEC-2026-0803-light-mode-primary` → `dark_ramp`, chốt 2026-08-05)

| Token | Giá trị | Ghi chú |
| :--- | :--- | :--- |
| `--color-retro-black` | `#070707` | Nền body. **Không dùng `#000000`**: đen tuyệt đối gây smearing khi cuộn trên OLED, và làm viền kính trắng thành gắt, mất hiệu ứng thuỷ tinh |
| `--color-retro-dark` | `#121212` | Panel. Thay `#0f0f23` — nền body đã trung tính thì để panel ở tông xanh-tím sẽ đọc thành lỗi màu chứ không phải chủ ý |
| `--color-glass-border-dark` | `rgb(255 255 255 / 0.08)` | Viền kính trong dark |

**Viền kính có HAI giá trị theo chế độ** — light `0.95`, dark `0.08`. Đó là lý do chúng là **hai token
riêng**, không phải một token bị ghi đè. Nếu sau này gộp thành một, phải đổi theo `prefers-color-scheme`,
không được để giá trị dark thắng ở light mode.

Bóng `--shadow-neon-purple` / `--shadow-neon-rose` chỉ dùng trong dark — neon glow không đọc được trên
nền sáng.

---

## 3. Class `glass-surface` — bắt buộc

Mọi phần tử dùng `backdrop-filter` **phải** mang class này. Nó gom công thức kính về một chỗ và cho phép
tắt hiệu ứng ở nơi cần:

```css
@layer components {
  .glass-surface {
    background: linear-gradient(150deg, rgb(255 255 255 / 0.72), rgb(255 255 255 / 0.44));
    backdrop-filter: blur(var(--blur-glass-md)) saturate(160%);
    border: 1px solid var(--color-glass-border);
    box-shadow: var(--shadow-glass-inner), var(--shadow-soft-lg);
  }
  /* Thẻ nhỏ lặp nhiều lần: gradient đặc, KHÔNG backdrop-filter */
  .glass-card-flat {
    background: linear-gradient(150deg, rgb(255 255 255 / 0.82), rgb(255 255 255 / 0.62));
    border: 1px solid var(--color-glass-border);
  }
}

@media (prefers-reduced-motion: reduce) {
  .glass-surface { backdrop-filter: none; }
}
@supports not (backdrop-filter: blur(1px)) {
  .glass-surface { background: rgb(255 255 255 / 0.9); }
}
```

`backdrop-filter` tốn GPU nhất trong UI này (NFR §F): **tối đa ~8 phần tử/màn**, chỉ panel lớn. Thẻ
nhỏ lặp lại dùng `.glass-card-flat`.

---

## 4. Nguyên tắc dùng

- **Không viết hex thô, không dùng arbitrary value** kiểu `bg-[#7C3AED]`. Thêm màu = thêm một dòng
  `--color-*` vào `@theme`.
- Transition ≤ 200ms (`all .22s` cho hover) — NFR §F.
- `:focus-visible` có outline 2px `retro-purple` ở mức global; **không** bỏ nó ở từng component.

---

## 5. Việc còn phải làm

`globals.css` hiện tại **chưa** khớp tài liệu này — vẫn là bộ token nền tối, blur `2/12/24px`, chưa có
màu text, bo góc, bóng mềm. Bảng chênh lệch đầy đủ: `02-rd/screens/ui_ux_guidelines.md` §6.

Sửa `globals.css` là thay đổi code dưới `05-coding/frontend/` → phải chạy `pnpm check` và commit trong
submodule `05-coding`, không phải repo cha.
