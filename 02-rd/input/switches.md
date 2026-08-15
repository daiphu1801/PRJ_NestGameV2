# Công Tắc Kính (Glass Switch Preset)

> Mới 2026-08-13. Bộ layout gốc dùng switch ở **hai chỗ bắt buộc** — ma trận phân quyền
> (`admin/permissions`, mỗi ô là một switch) và cột "Nổi bật" của bảng game (`admin/games`) — nhưng
> `02-rd/input/` trước đây không có preset nào cho nó, nên mỗi người sẽ tự dựng một kiểu.
>
> Giá trị lấy từ `09-layoutBase/designs/NestGame Admin.dc.html:371-389` (hàm `sw(on)`).

---

## 1. Kích thước và chuyển động

| Thuộc tính | Giá trị |
| :--- | :--- |
| Kích thước | 46 × 25 px |
| Knob | 19 × 19 px, `top: 2px`, `left: 3px` (tắt) → `left: 23px` (bật) |
| Chuyển động knob | `left .24s cubic-bezier(.32,.72,0,1)` |
| Nền bật | gradient `purple-400 → purple-700` |
| Nền tắt | `rgb(238 239 250 / 0.9)` + bóng inset (lõm) |
| Viền bật / tắt | `rgb(255 255 255 / 0.6)` / `--color-hairline-3` |

Knob dùng easing riêng (`cubic-bezier(.32,.72,0,1)`), khác `all .22s` của hover — đó là chủ ý của bộ gốc:
knob trượt phải cảm giác "bắt" vào vị trí.

---

## 2. Preset

```html
<button
  type="button"
  role="switch"
  aria-checked="true"
  aria-label="Nổi bật: Super Mario Bros"
  class="relative h-[25px] w-[46px] shrink-0 rounded-full p-0 transition-all duration-200
         border border-white/60
         bg-gradient-to-br from-purple-400 to-purple-700
         shadow-[inset_0_1px_1px_rgb(255_255_255/0.5),0_8px_18px_-8px_rgb(124_58_237/0.6)]
         focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-retro-purple
         aria-[checked=false]:border-hairline-3
         aria-[checked=false]:bg-[rgb(238_239_250/0.9)]
         aria-[checked=false]:bg-none
         aria-[checked=false]:shadow-[inset_0_1px_3px_rgb(45_32_86/0.14)]">
  <span
    class="absolute top-[2px] left-[23px] block size-[19px] rounded-full bg-white
           shadow-[0_3px_8px_-2px_rgb(45_32_86/0.4),inset_0_1px_1px_rgb(255_255_255/1)]
           transition-[left] duration-[240ms] ease-[cubic-bezier(.32,.72,0,1)]
           peer-aria-[checked=false]:left-[3px]"></span>
</button>
```

Trong React thì đừng dựa vào biến thể `aria-[checked=false]:` cho cả knob — truyền `on` xuống rồi đặt
`left-[23px]` / `left-[3px]` trực tiếp. Rõ hơn và không phụ thuộc thứ tự sibling.

---

## 3. Bốn điều bắt buộc về khả năng truy cập

1. **`<button role="switch">` + `aria-checked`.** Không dùng `<div onClick>`: không tab tới được, không có
   `Space`/`Enter`, trình đọc màn hình không biết đó là công tắc.
2. **`aria-label` phải nói rõ công tắc này của cái gì.** Trong ma trận phân quyền có 32 switch (8 chức năng
   × 4 hành động); nhãn "Bật" thì vô nghĩa. Bộ gốc đặt `title = role · function · action` — làm đúng thế,
   ví dụ `aria-label="ROLE_USER · GAME_CATALOG · UPDATE"`.
3. **Trạng thái không chỉ nằm ở màu.** Ma trận dày switch thì phải nhóm được bằng heading hàng/cột, và
   `aria-checked` là thứ trình đọc màn hình dựa vào.
4. **Không tự ý dùng switch cho hành động phá huỷ.** Switch nghĩa là "đổi được ngay, đổi lại được ngay". Thu
   hồi quyền qua switch thì vẫn phải xác nhận trước (`02-rd/screens/README.md` §3.1) và **sinh Audit Log**.

---

## 4. Switch trong ma trận phân quyền — hai ràng buộc riêng

- **Ghi ngay xuống database**, và bản ghi audit đi qua Outbox nên **có thể chậm** — hai thứ này không được
  trông giống nhau (`admin/permissions.md` §3).
- **Chặn admin tự thu hồi quyền của chính mình** tới mức không vào lại được (`admin/permissions.md` §2). Đây
  là ràng buộc nghiệp vụ, preset không lo được — nhưng switch phải hiển thị được trạng thái **bị vô hiệu
  hoá kèm lý do**, nên cần `disabled` + `title`.
