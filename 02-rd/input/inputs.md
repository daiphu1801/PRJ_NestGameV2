# Ô Nhập Liệu (Form Input Presets)

Preset ô nhập trên **nền sáng**. Quy tắc chung của thư mục: `README.md`.

> Viết lại 2026-08-13 theo `09-layoutBase/designs/NestGame Admin.dc.html:92-93` (ô tìm kiếm) —
> `DEC-2026-0803-light-mode-primary`. Bản cũ là ô kính tối `bg-white/[0.02] border-white/15` chữ trắng +
> `focus:shadow-neonPurple`.

---

## 1. Ô tìm kiếm dạng pill

Đúng giá trị của bộ layout gốc: pill, nền trắng 70%, viền nhạt, **bóng inset** (lõm vào — đây là thứ làm ô
nhập trông "chìm" trong khi panel "nổi"), focus đổi viền tím và nền thành trắng đặc.

```html
<div class="relative flex items-center">
  <span class="pointer-events-none absolute left-[15px] flex text-ink-4">
    <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor"
         stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
      <circle cx="11" cy="11" r="8" /><path d="m21 21-4.3-4.3" />
    </svg>
  </span>
  <input
    type="search"
    aria-label="Tìm game"
    placeholder="Tìm game, hệ máy…"
    class="w-full rounded-full border border-hairline-2 bg-white/70 py-[11px] pl-[37px] pr-[15px]
           font-outfit text-[13px] text-ink placeholder:text-ink/40
           shadow-[inset_0_1px_3px_rgb(45_32_86/0.07)] outline-none transition-all duration-200
           focus:border-retro-purple/45 focus:bg-white" />
</div>
```

`max-width: 320px` trong bộ gốc — đặt ở phần tử cha, không ép vào preset.

**Tìm kiếm phải debounce 300ms** (`req.md` mục B). Preset không lo phần đó.

---

## 2. Ô nhập nhãn nổi (Floating Label)

Dùng ở form đăng nhập / đăng ký (`user/auth_modal`).

```html
<div class="relative">
  <input
    id="email"
    type="email"
    placeholder=" "
    class="peer w-full rounded-control border border-hairline-2 bg-white/70 px-4 py-3
           font-outfit text-[13px] text-ink
           shadow-[inset_0_1px_3px_rgb(45_32_86/0.07)] outline-none transition-all duration-200
           focus:border-retro-purple/45 focus:bg-white" />
  <label
    for="email"
    class="pointer-events-none absolute left-4 top-3 origin-left font-outfit text-[13px] text-ink-4
           transition-all duration-200
           peer-focus:-translate-y-7 peer-focus:scale-[.85] peer-focus:text-retro-purple
           peer-[:not(:placeholder-shown)]:-translate-y-7 peer-[:not(:placeholder-shown)]:scale-[.85]">
    Email
  </label>
</div>
```

Ba điểm dễ làm sai:

- **`placeholder=" "`** (một khoảng trắng) là thứ trigger `:placeholder-shown`. Thiếu nó thì nhãn không bao
  giờ bay lên.
- **Phải có cả `peer-[:not(:placeholder-shown)]`**, không chỉ `peer-focus`. Chỉ có `peer-focus` thì rời
  chuột khỏi ô đã nhập chữ là nhãn rơi xuống đè lên chữ. Bản cũ của file này thiếu đúng chỗ này.
- **`<label>` thật, có `for`** — không dùng `<span>` giả nhãn. Nhãn nổi mà không phải `<label>` thì trình
  đọc màn hình đọc ô nhập là ô trống không tên.

---

## 3. Trạng thái lỗi

```html
<input
  aria-invalid="true"
  aria-describedby="email-error"
  class="... border-retro-rose/50 focus:border-retro-rose" />
<p id="email-error" class="mt-1.5 font-outfit text-[11px] text-danger-ink">
  Email không đúng định dạng.
</p>
```

Hai điều bắt buộc: **`aria-invalid` + `aria-describedby`** trỏ tới câu lỗi (viền đỏ một mình thì người dùng
trình đọc màn hình không biết ô nào sai), và **câu lỗi là chữ**, dịch từ `error.code`, không phải
`error.message` thô từ API (`02-rd/screens/README.md` §3.2).

---

## 4. Ô nhập mật khẩu có nút ẩn/hiện

Yêu cầu ở `req.md` mục A. Nút toggle là `<button type="button">` — nếu để `<button>` mặc định thì nó submit
form.

```html
<div class="relative">
  <input id="password" type="password" placeholder=" " class="peer w-full ... pr-11" />
  <label for="password" class="...">Mật khẩu</label>
  <button type="button" aria-label="Hiện mật khẩu" aria-pressed="false"
          class="absolute right-3 top-1/2 -translate-y-1/2 text-ink-4
                 transition-colors duration-200 hover:text-retro-purple">
    <svg width="16" height="16" aria-hidden="true"><!-- eye --></svg>
  </button>
</div>
```

`aria-pressed` phải đổi theo trạng thái thật, và `aria-label` đổi giữa "Hiện mật khẩu" / "Ẩn mật khẩu".
