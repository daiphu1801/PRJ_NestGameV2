# Bảng Dữ Liệu Kính (Glass Table Preset)

> Mới 2026-08-13. Bốn trong tám trang admin là bảng dữ liệu (`users`, `games`, `moderation`,
> `audit_logs`) nhưng `02-rd/input/` trước đây không có preset bảng nào.
>
> Giá trị lấy từ `09-layoutBase/designs/NestGame Admin.dc.html:187-198` và mục Screens/Views của
> `09-layoutBase/README.md`.

---

## 1. Cấu trúc

Bảng là **panel kính cấp 1** bọc ngoài, bên trong là các dòng grid. Bộ gốc dùng `display:grid` cho từng
dòng thay vì `<table>` để chia cột theo `fr` — nhưng **HTML phải là `<table>` thật** (xem §4).

| Thuộc tính | Giá trị |
| :--- | :--- |
| Khung ngoài | `.glass-surface` + `rounded-panel` (30px) + `overflow-hidden` |
| Padding dòng | `12px 26px` |
| Gap giữa cột | `12px` |
| Đường kẻ dưới dòng | `1px solid` `--color-hairline` |
| Hover dòng | nền `rgb(255 255 255 / 0.78)`, `transition: background .22s` |
| Ví dụ tỉ lệ cột (bảng người dùng) | `2.2fr 1.4fr 1fr .9fr .9fr 1.5fr` |

---

## 2. Preset

```html
<div class="glass-surface rounded-panel overflow-hidden">
  <!-- Khung cuộn RIÊNG của bảng: trang không bao giờ cuộn ngang toàn cục -->
  <div class="overflow-x-auto">
    <table class="w-full min-w-[900px] border-collapse">
      <caption class="sr-only">Danh sách người dùng</caption>
      <thead>
        <tr class="border-b border-hairline text-left">
          <th scope="col" class="px-[26px] py-3 font-orbitron text-[9px] font-bold uppercase tracking-[.1em] text-ink-4">Người dùng</th>
          <th scope="col" class="px-[26px] py-3 font-orbitron text-[9px] font-bold uppercase tracking-[.1em] text-ink-4">Email</th>
          <th scope="col" class="px-[26px] py-3 font-orbitron text-[9px] font-bold uppercase tracking-[.1em] text-ink-4">Vai trò</th>
          <th scope="col" class="px-[26px] py-3 text-right font-orbitron text-[9px] font-bold uppercase tracking-[.1em] text-ink-4">Hành động</th>
        </tr>
      </thead>
      <tbody>
        <tr class="border-b border-hairline transition-colors duration-200 hover:bg-white/78">
          <td class="px-[26px] py-3">
            <div class="flex items-center gap-2.5">
              <span aria-hidden="true"
                    class="flex size-[30px] shrink-0 items-center justify-center rounded-full
                           bg-gradient-to-br from-purple-400 to-purple-500
                           font-orbitron text-[10px] font-bold text-white
                           shadow-[inset_1px_1px_2px_rgb(255_255_255/0.55)]">P</span>
              <div>
                <p class="font-outfit text-[12px] font-medium text-ink">phudai</p>
                <p class="font-outfit text-[10px] text-ink-4">ID #1042 · tham gia 03/2026</p>
              </div>
            </div>
          </td>
          <td class="px-[26px] py-3 font-outfit text-[12px] text-ink-3">phudai@nestgame.me</td>
          <td class="px-[26px] py-3"><!-- tag vai trò: xem tags.md --></td>
          <td class="px-[26px] py-3 text-right"><!-- nút: xem buttons.md §2b, §4 --></td>
        </tr>
      </tbody>
    </table>
  </div>
</div>
```

Avatar chữ cái đầu mang `aria-hidden` — tên người dùng đã nằm ngay cạnh, đọc lại chữ "P" là nhiễu.

---

## 3. Cuộn ngang — ràng buộc bắt buộc

NFR §F và `admin/admin_shell.md` §2: **bảng cuộn ngang trong khung riêng của nó; trang không bao giờ cuộn
ngang toàn cục. Không cắt bớt cột, không ẩn chức năng theo kích thước màn.**

Nghĩa là: `overflow-x-auto` đặt ở div bọc **bên trong** panel, `min-w-[...]` đặt ở `<table>`. Ba lỗi thường
gặp — để `overflow-x` ở `<body>`, dùng `hidden md:table-cell` để ẩn cột ở màn hẹp, hoặc gộp cột lại thành
một — cả ba đều vi phạm.

Khung cuộn phải **tab tới được** để người dùng bàn phím cuộn được: thêm `tabindex="0"` và
`aria-label="Bảng cuộn ngang"` vào div bọc khi bảng thực sự rộng hơn khung.

---

## 4. Vì sao `<table>` thật, không phải grid div

Bộ layout gốc dùng `display: grid` với `div` vì nó là prototype HTML tĩnh. Trong code phải là `<table>` +
`<thead>` + `<th scope="col">`:

- Trình đọc màn hình đọc được "Vai trò: ROLE_ADMIN" khi di chuyển trong ô, vì nó biết cột nào là header.
  Với grid div thì nó chỉ đọc "ROLE_ADMIN" — người dùng không biết đó là cột gì.
- `<caption class="sr-only">` cho biết bảng này là bảng gì.

Vẫn chia cột theo `fr` được: đặt `grid-template-columns` lên `<tr>` với `display: grid`, hoặc dùng
`table-fixed` + `width` %. Ngữ nghĩa HTML và tỉ lệ cột không xung đột nhau.

---

## 5. Ba trạng thái bắt buộc của mọi bảng

Theo `02-rd/screens/README.md` §3.1 — preset không thay được:

| Trạng thái | Yêu cầu |
| :--- | :--- |
| Đang tải | Skeleton **giữ đúng số dòng và chiều cao dòng** để không nhảy layout khi dữ liệu về |
| Rỗng | Câu giải thích + một hành động thoát ra. Phân biệt "chưa có dữ liệu" với "bộ lọc không ra kết quả" |
| Lỗi | Nút thử lại. Không hiện `error.message` thô từ API |

Phân trang **từ server** (`admin/admin_shell.md` §3), kèm dòng tóm tắt kiểu "Hiển thị 8 / 12.480 người dùng"
như bộ gốc.
