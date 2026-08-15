# 02-rd/input — Preset UI Liquidglass

Mã mẫu để dựng giao diện nhanh, **không phải spec**. Spec thẩm mỹ là
`02-rd/screens/ui_ux_guidelines.md`; token là `02-rd/system/tailwind_config.md`; giá trị gốc là
`09-layoutBase/`.

> **Viết lại toàn bộ 2026-08-13.** Cả 4 file cũ đều là preset **nền tối** (`bg-white/[0.03]`,
> `border-white/10`, `shadow-neonPurple`, chữ `text-slate-200`) — trái
> `DEC-2026-0803-light-mode-primary` đã đảo trục từ 2026-08-03. Dùng lại chúng là dựng ra UI sai theme
> ngay từ dòng đầu.

---

## 1. Quy tắc của thư mục này

1. **Giá trị lấy từ `09-layoutBase/`, không tự nghĩ.** Mọi con số trong các file này đối chiếu được với
   `09-layoutBase/README.md` (mục Design Tokens) hoặc inline style trong
   `09-layoutBase/designs/NestGame Admin.dc.html`.
2. **Không hex thô, không arbitrary value.** Dùng token của `tailwind_config.md` §2. Cần màu mới thì
   thêm một dòng `--color-*` vào `@theme` trước, không viết `bg-[#7C3AED]`.
3. **Tailwind v4 CSS-first.** Không có `tailwind.config.ts`. Utility sinh từ tên biến:
   `--color-ink` → `text-ink`, `--radius-card` → `rounded-card`, `--shadow-soft-lg` → `shadow-soft-lg`.
4. **Ngân sách `backdrop-filter`: tối đa ~8 phần tử mỗi màn**, chỉ panel lớn. Thẻ nhỏ lặp nhiều lần dùng
   `.glass-card-flat` (gradient đặc). Đây là ràng buộc hiệu năng bắt buộc, không phải gợi ý — NFR §F.
5. **Mọi transition ≤ 200ms** (`duration-200`, tương ứng `.22s` của bộ layout gốc).
6. **Màu không bao giờ là dấu hiệu duy nhất.** Trạng thái phải có nhãn chữ đi kèm (WCAG 2.1 AA).

## 2. Các file

| File | Dùng cho |
| :--- | :--- |
| `glass_cards.md` | Panel kính cấp 1, thẻ nhỏ cấp 2, thẻ tương tác |
| `buttons.md` | Nút chính, nút phá huỷ, nút tròn phụ trợ, nút mềm trong bảng |
| `inputs.md` | Ô tìm kiếm dạng pill, ô nhập nhãn nổi |
| `switches.md` | Công tắc kính — dùng ở ma trận phân quyền và cột "Nổi bật" |
| `tables.md` | Bảng dữ liệu kính, hover dòng, cuộn ngang trong khung riêng |
| `tags.md` | Tag trạng thái 4 tông (tím, đỏ, xanh lá, xám) |
| `crt_effects.md` | Lớp phủ quét dòng CRT cho khung giả lập |

Năm file đầu là bộ dùng chung. `crt_effects.md` chỉ dùng ở `user/game_playroom`.

## 3. Ba thứ preset không giải quyết

- **Bố cục.** Vùng layout của từng màn thuộc `03-bd/screens/`.
- **Trạng thái.** Đang tải, rỗng, lỗi — thuộc RD của từng màn (`02-rd/screens/README.md` §3.1).
- **Dark mode.** Bộ này là light. Dark là chế độ phụ, token riêng
  (`--color-retro-black`, `--color-retro-dark`, `--color-glass-border-dark`) và **là nơi duy nhất neon
  glow còn hợp lệ**.
