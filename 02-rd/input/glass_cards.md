# Thẻ Kính (Glass Card Presets)

Preset cho panel và thẻ kính trên **nền sáng**. Quy tắc chung của thư mục: `README.md`.

> Viết lại 2026-08-13 theo `09-layoutBase/README.md` (công thức panel kính) —
> `DEC-2026-0803-light-mode-primary`. Bản cũ là kính tối `bg-white/[0.03] border-white/10` + neon glow.

---

## 1. Hai cấp kính, chọn đúng cấp

| Cấp | Class | `backdrop-filter` | Dùng cho |
| :--- | :--- | :--- | :--- |
| **1** | `.glass-surface` | Có — `blur(18px) saturate(160%)` | Panel lớn, sidebar, header. **Tối đa ~8 phần tử/màn** |
| **2** | `.glass-card-flat` | **Không** — gradient đặc | Thẻ lặp nhiều lần: thẻ game, KPI, bình luận, dòng xếp hạng |

Chọn sai cấp là lỗi hiệu năng, không phải lỗi thẩm mỹ: `backdrop-filter` là thứ tốn GPU nhất trong UI này,
và một lưới 24 thẻ game đều mang nó sẽ rớt FPS trên máy yếu — đúng nhóm thiết bị NFR §F phải đỡ.

Cả hai class định nghĩa ở `globals.css` (`tailwind_config.md` §3), không viết lại công thức trong component.

---

## 2. Panel kính cấp 1

```html
<section class="glass-surface rounded-panel p-6">
  <h3 class="font-orbitron text-xs font-bold uppercase tracking-[.16em] text-ink">Tiêu đề khu vực</h3>
  <p class="mt-3 font-outfit text-[13px] leading-[1.7] text-ink-3">
    Nội dung mô tả trong panel.
  </p>
</section>
```

`rounded-panel` = 30px. Padding panel 22-26px (`p-6` = 24px). Gap giữa các panel 18px (`gap-[18px]`).

---

## 3. Thẻ nhỏ cấp 2 — dùng cho thẻ lặp lại

```html
<article class="glass-card-flat rounded-card p-5">
  <h4 class="font-orbitron text-[13px] font-bold text-ink">Tên game</h4>
  <p class="mt-1 font-outfit text-[11px] text-ink-4">NES · 12.480 lượt chơi</p>
</article>
```

`rounded-card` = 27px (thang gốc 26-28px).

---

## 4. Thẻ tương tác

Hover trên nền sáng là **nền sáng thêm + bóng mềm sâu hơn**, không phải hào quang neon. Neon glow không
đọc được trên nền trắng — nó chỉ còn hợp trong dark mode.

```html
<article
  class="glass-card-flat rounded-card p-5 cursor-pointer transition-all duration-200
         hover:-translate-y-px hover:border-retro-purple/40 hover:shadow-soft-lg
         focus-visible:outline-2 focus-visible:outline-retro-purple">
  <h4 class="font-orbitron text-[13px] font-bold text-ink">Thẻ tương tác</h4>
  <p class="mt-1 font-outfit text-[11px] text-ink-4">Nổi lên 1px khi hover.</p>
</article>
```

Thẻ bấm được thì phải là `<button>` hoặc `<a>`, không phải `<div>` có `onClick` — nếu không thì không
tab tới được và trình đọc màn hình không thấy nó là thứ tương tác được.

---

## 5. Thẻ KPI

Đúng bộ giá trị của `09-layoutBase/README.md` (KPI number 34px/900, delta tag bo 8px):

```html
<article class="glass-card-flat rounded-card px-5 py-4">
  <p class="font-orbitron text-[10px] font-bold uppercase tracking-[.1em] text-ink-4">Người dùng</p>
  <div class="mt-2 flex items-end gap-2">
    <span class="font-orbitron text-[34px] font-black tracking-[-.02em] leading-none text-ink">12.480</span>
    <span class="rounded-tag border border-success/30 bg-success/12 px-2 py-1
                 font-orbitron text-[9px] font-bold text-success-ink">tăng 4,2%</span>
  </div>
</article>
```

Delta viết bằng **chữ** ("tăng" / "giảm"), không phải mũi tên hay dấu tam giác — xem `tags.md` §3.
