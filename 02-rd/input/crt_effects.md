# Hiệu Ứng Màn Hình CRT (CRT Scanlines Effect)

Lớp phủ mô phỏng dòng quét CRT cho khung giả lập. Chỉ dùng ở `user/game_playroom`.

> Sửa 2026-08-13, hai lỗi thật trong bản cũ: (1) `animation: crt-flicker infinite` chạy **vô điều kiện**,
> vi phạm yêu cầu `prefers-reduced-motion` của NFR §F; (2) viền dùng `border-white/10` — token nền tối,
> trái `DEC-2026-0803-light-mode-primary`.

---

## 1. Khung giả lập vẫn tối, dù theme là light

Đây là ngoại lệ có chủ đích, không phải sót: **vùng canvas của máy giả lập luôn nền tối** kể cả ở light
mode. Game NES/GBA render trên nền đen; đặt canvas trên nền trắng sẽ làm viền game nhấp nháy và sai tương
phản với chính hình ảnh game. Cái đổi theo theme là **khung kính bọc ngoài**, không phải lòng màn hình.

---

## 2. CSS (`globals.css`)

```css
@layer components {
  .crt-screen {
    position: relative;
    overflow: hidden;
  }

  .crt-screen::before {
    content: "";
    position: absolute;
    inset: 0;
    z-index: 10;
    pointer-events: none;
    opacity: 0.15;
    /* Sọc ngang CRT + dải màu RGB mảnh */
    background:
      linear-gradient(rgb(18 16 16 / 0) 50%, rgb(0 0 0 / 0.25) 50%),
      linear-gradient(90deg, rgb(255 0 0 / 0.06), rgb(0 255 0 / 0.02), rgb(0 0 255 / 0.06));
    background-size: 100% 4px, 6px 100%;
    animation: crt-flicker 0.15s infinite;
  }

  @keyframes crt-flicker {
    0%, 100% { opacity: 0.15; }
    50%      { opacity: 0.18; }
  }

  /* BẮT BUỘC — NFR §F */
  @media (prefers-reduced-motion: reduce) {
    .crt-screen::before { animation: none; }
  }
}
```

Sọc tĩnh giữ lại khi `reduced-motion`; chỉ **flicker** bị tắt. Sọc là thẩm mỹ tĩnh, không gây triệu chứng;
nhấp nháy 0.15s thì có.

---

## 3. Dùng trong component

```html
<div class="glass-surface rounded-panel p-3">
  <div class="crt-screen rounded-panel-sm overflow-hidden bg-retro-black">
    <canvas id="emulator-canvas" class="block h-full w-full"></canvas>
  </div>
</div>
```

Khung ngoài là kính sáng (`glass-surface`), lòng trong là `bg-retro-black` (`#070707`, không phải `#000000`
— `tailwind_config.md` §2).

---

## 4. Bốn ràng buộc khi dùng

1. **Bật/tắt được.** `user/game_playroom` §1 yêu cầu một switch để tắt lớp phủ CRT — có người thấy nó đẹp,
   có người thấy mờ hình. Preset `switches.md`. Lựa chọn này nên nhớ giữa các lần chơi.
2. **Tự tắt cùng `prefers-reduced-motion`**, và khi đó switch phải phản ánh đúng trạng thái thật, không
   hiện "đang bật" trong khi hiệu ứng đã bị tắt.
3. **`pointer-events: none`** là bắt buộc — thiếu nó thì lớp phủ ăn hết click và chuột không tới được canvas.
4. **Không áp lên engine `flash` và `j2me`.** Ruffle và J2ME-For-Web render nội dung không phải khung hình
   console (`req.md` mục B, ba engine); phủ scanline lên game Java mobile là sai thời đại và làm chữ khó đọc.

## 5. Ambilight — không nằm ở đây

`user/game_playroom` §1 còn yêu cầu hiệu ứng Ambilight (div mờ sau canvas, lấy gam màu trung bình của khung
hình). Nó **không phải preset CSS**: nó cần đọc pixel từ canvas theo chu kỳ, tức là code JS có chi phí thật
mỗi frame. Thuộc DD của màn chơi game, kèm ràng buộc rõ về tần số lấy mẫu và cách tắt khi
`prefers-reduced-motion`.
