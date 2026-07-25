# 📺 Hiệu Ứng Màn Hình Tivi Cổ (CRT Scanlines Effect)

Tài liệu này chứa mã nguồn CSS/Tailwind mẫu để tạo lớp phủ mô phỏng các dòng quét màn hình CRT của Tivi cổ điển phía trên khung hình chơi game.

---

## 1. Cấu hình CSS (`globals.css`)

Thêm đoạn CSS sau vào file style toàn cục của ứng dụng:

```css
.crt-screen {
  position: relative;
  overflow: hidden;
}

.crt-screen::before {
  content: " ";
  display: block;
  position: absolute;
  top: 0; left: 0; bottom: 0; right: 0;
  /* Tạo các sọc ngang CRT mờ và dải màu RGB mảnh */
  background: linear-gradient(rgba(18, 16, 16, 0) 50%, rgba(0, 0, 0, 0.25) 50%), 
              linear-gradient(90deg, rgba(255, 0, 0, 0.06), rgba(0, 255, 0, 0.02), rgba(0, 0, 255, 0.06));
  z-index: 10;
  background-size: 100% 4px, 6px 100%;
  pointer-events: none;
  opacity: 0.15;
  
  /* Tạo hiệu ứng cuộn quét (flicker) */
  animation: crt-flicker 0.15s infinite;
}

@keyframes crt-flicker {
  0% { opacity: 0.15; }
  50% { opacity: 0.18; }
  100% { opacity: 0.15; }
}
```

---

## 2. Cách Sử Dụng Trong Component

Bọc thẻ Canvas giả lập chơi game bằng một thẻ div có class `crt-screen`:

```html
<div class="crt-screen rounded-lg overflow-hidden border border-white/10 shadow-glassInner">
  <!-- Canvas chơi game giả lập WASM -->
  <canvas id="emulator-canvas" class="w-full h-full bg-black"></canvas>
</div>
```
