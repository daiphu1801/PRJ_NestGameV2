# Tag Trạng Thái (Status Tag Preset)

> Mới 2026-08-13. Tag xuất hiện ở gần như mọi màn — vai trò, trạng thái tài khoản, hệ máy, loại hành động
> audit, badge "tạm ngưng phát hành", delta KPI, trạng thái Outbox — nhưng `02-rd/input/` trước đây không có
> preset nào, nên mỗi màn sẽ tự chọn một sắc độ đỏ khác nhau.
>
> Giá trị lấy từ `09-layoutBase/designs/NestGame Admin.dc.html:397-405` (hàm `tag(text, tone)`).

---

## 1. Bốn tông, không thêm tông thứ năm

| Tông | Nền | Viền | Chữ | Dùng cho |
| :--- | :--- | :--- | :--- | :--- |
| `violet` | `retro-purple/11` | `retro-purple/28` | `violet-ink` | Thay đổi dữ liệu, vai trò thường, hệ máy chính |
| `rose` | `retro-rose/12` | `retro-rose/30` | `danger-ink` | Phá huỷ, bị khoá, `ROLE_ADMIN` |
| `green` | `success/12` | `success/30` | `success-ink` | Thành công, đang hoạt động, đã xác thực |
| `slate` | `white/85` | `glass-border` | `ink-3` | Trung tính, hệ thống, "khác" |

**Chữ luôn dùng token `*-ink` riêng**, không dùng màu nền: `#F43F5E` trên nền hồng nhạt chỉ khoảng 2.5:1,
dưới ngưỡng WCAG 2.1 AA. Xem `02-rd/system/tailwind_config.md` §2, ghi chú về cặp token.

---

## 2. Preset

```html
<span class="inline-flex items-center rounded-tag px-2.5 py-[5px]
             border border-retro-purple/28 bg-retro-purple/11
             font-orbitron text-[9px] font-bold uppercase tracking-[.08em] text-violet-ink
             whitespace-nowrap">
  ROLE_USER
</span>
```

Đổi tông = đổi ba class (`border-*`, `bg-*`, `text-*`) theo bảng §1. Trong code nên gói thành một component
`<Tag tone="rose">` với map tông, không rải class ở từng chỗ dùng — nếu không thì ba tháng nữa sẽ có bốn
sắc đỏ khác nhau trong cùng một màn.

---

## 3. Tag phải đọc được không cần màu

Ràng buộc xuyên suốt (`02-rd/screens/README.md` §3.1, NFR §F): **màu không bao giờ là dấu hiệu duy nhất.**

| Đừng | Làm |
| :--- | :--- |
| Chấm màu trơn cho trạng thái | Chấm màu **kèm nhãn chữ** |
| Mũi tên / tam giác cho delta KPI | `tăng 4,2%` · `giảm 6` |
| Dấu tích cho "đã xác thực" | Chữ `Đã xác thực` |
| Đỏ-vàng-xanh làm mức độ | Chữ `Cảnh báo` · `Lỗi` · `Bình thường` |

Đây cũng là lý do dự án không dùng emoji ở bất kỳ đâu (`.claude/rules/no-emoji.md`) — pictograph làm nhãn
trạng thái thì không grep được, không sort được, và encoding vỡ tuỳ console.

---

## 4. Nhóm tag đã dùng trong hệ thống

Giữ danh sách này để không sinh tông mới tuỳ tiện:

| Nhóm | Tông | Ghi chú |
| :--- | :--- | :--- |
| Vai trò | `ROLE_ADMIN` rose · `ROLE_USER` slate | Bộ layout gốc |
| Trạng thái tài khoản | `ACTIVE` green · `BANNED` rose | |
| Hệ máy | Theo **màu nhận diện của bản ghi hệ máy** trong `catalog.systems`, không phải 4 tông này | `DEC-2026-0813-systems-dynamic-catalog` |
| Hành động audit | Phá huỷ rose · thay đổi violet · hệ thống slate | `admin/audit_logs` |
| Game tạm ngưng | slate + chữ "Game tạm ngưng phát hành" | `user/favorites_history` §3 |
| Delta KPI | green khi tăng · rose khi giảm, **kèm chữ** | `glass_cards.md` §5 |
| Trạng thái Outbox | `Cảnh báo` rose · `Bình thường` green | `admin/admin_shell` §4 |

**Hệ máy là ngoại lệ có chủ đích:** màu của nó là dữ liệu do admin đặt (`admin/taxonomy` §2.1), nên không
nằm trong 4 tông cố định. Nhưng nó vẫn phải đủ tương phản cho chữ — ràng buộc đó thuộc trang quản lý hệ máy.
