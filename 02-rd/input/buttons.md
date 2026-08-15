# Nút Bấm (Button Presets)

Preset nút trên **nền sáng**. Quy tắc chung của thư mục: `README.md`.

> Viết lại 2026-08-13 theo `09-layoutBase/designs/NestGame Admin.dc.html:95-96` (nút chính và nút tròn) —
> `DEC-2026-0803-light-mode-primary`. Bản cũ là nút đặc + `shadow-[0_0_20px_...]` neon glow, thuộc bộ nền
> tối và **không đọc được trên nền trắng**.

---

## 1. Nút chính — gradient tím, dạng pill

Dùng cho hành động chính: Chơi ngay, Chơi tiếp, Đăng nhập, Lưu cấu hình, Thêm game, Duyệt.

```html
<button
  class="inline-flex items-center gap-2 rounded-full border border-white/50 px-[18px] py-[11px]
         bg-gradient-to-br from-purple-500 to-purple-700 text-white
         font-orbitron text-[10.5px] font-bold uppercase tracking-[.1em]
         shadow-[inset_0_1px_1px_rgb(255_255_255/0.45),0_14px_30px_-12px_rgb(124_58_237/0.6)]
         transition-all duration-200 hover:-translate-y-px
         focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-retro-purple
         disabled:opacity-50 disabled:pointer-events-none">
  Thêm game
</button>
```

Ba điểm không được đổi: **pill** (`rounded-full`), **gradient** `purple-500 → purple-700` theo hướng 150deg
của bộ gốc (`bg-gradient-to-br` là xấp xỉ gần nhất của Tailwind), và **hover là `translateY(-1px)` + bóng
sâu hơn** chứ không phải `scale`. Bộ layout gốc không phóng to nút nào.

Bóng ở đây là arbitrary value vì nó gộp `inset` + bóng màu; nếu dùng lại ở nhiều chỗ thì đưa thành
`--shadow-btn-primary` trong `@theme` rồi thay bằng `shadow-btn-primary`.

---

## 2. Nút phá huỷ

Hai biến thể, chọn theo ngữ cảnh:

**2a. Nút đứng riêng** (Xoá game, Khoá tài khoản) — nền đỏ đặc:

```html
<button
  class="inline-flex items-center gap-2 rounded-full border border-white/50 px-[18px] py-[11px]
         bg-gradient-to-br from-rose-400 to-rose-600 text-white
         font-orbitron text-[10.5px] font-bold uppercase tracking-[.1em]
         transition-all duration-200 hover:-translate-y-px
         focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-retro-rose">
  Xoá &amp; cảnh báo
</button>
```

**2b. Nút trong dòng bảng** — nền hồng nhạt, chữ đỏ đậm. Một bảng 20 dòng mà mỗi dòng có một nút đỏ đặc
thì cả bảng đọc thành báo động:

```html
<button
  class="rounded-control border border-retro-rose/30 bg-retro-rose/12 px-3 py-1.5
         font-orbitron text-[9px] font-bold uppercase tracking-[.08em] text-danger-ink
         transition-all duration-200 hover:bg-retro-rose/20
         focus-visible:outline-2 focus-visible:outline-retro-rose">
  Khoá
</button>
```

Chữ dùng `text-danger-ink` (`#B91C1C`) chứ không phải `text-retro-rose` — `#F43F5E` trên nền hồng nhạt
không đạt 4.5:1.

**Mọi nút phá huỷ phải xác nhận trước khi thực hiện** (`02-rd/screens/README.md` §3.1). Preset chỉ là hình
thức, không thay được bước xác nhận.

---

## 3. Nút tròn phụ trợ — 38px

Dùng cho hành động thứ cấp có icon: xuất báo cáo, mở bộ lọc, toàn màn hình.

```html
<button
  title="Xuất báo cáo"
  class="flex size-[38px] shrink-0 items-center justify-center rounded-full
         border border-hairline-2 bg-white/72 text-ink-2 shadow-glass-inner
         transition-all duration-200 hover:border-retro-purple/40 hover:text-retro-purple
         focus-visible:outline-2 focus-visible:outline-retro-purple">
  <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor"
       stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
    <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4" /><path d="M7 10l5 5 5-5" /><path d="M12 15V3" />
  </svg>
</button>
```

Nút chỉ có icon **bắt buộc** có `title` và `aria-label`; `aria-hidden` trên `<svg>` để trình đọc màn hình
không đọc trùng.

---

## 4. Nút mềm trong bảng — hành động không phá huỷ

```html
<button
  class="rounded-control border border-hairline-2 bg-white/85 px-3 py-1.5
         font-orbitron text-[9px] font-bold uppercase tracking-[.08em] text-ink-3
         transition-all duration-200 hover:border-retro-purple/40 hover:text-retro-purple
         focus-visible:outline-2 focus-visible:outline-retro-purple">
  Đổi vai trò
</button>
```

---

## 5. Icon

Bộ gốc dùng inline SVG `stroke-width: 2-2.4`, `stroke-linecap: round`. Trong code dùng **Lucide** — có sẵn
icon tương đương, giữ `strokeWidth={2}`. Không trộn hai bộ icon trong cùng một màn.
