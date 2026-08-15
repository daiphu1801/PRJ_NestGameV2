# Màn Lỗi (Error Pages)

Đặc tả **yêu cầu** cho các trang lỗi toàn màn: 401, 403, 404, 500, và trạng thái mất mạng.

> Tạo 2026-08-13. Không có nguồn trực tiếp trong `req.md` — đây là khoảng trống phát hiện khi rà RD
> (`07-review/RD_SCREENS_GAP_260812.md` §2). Yêu cầu chung ở `02-rd/screens/README.md` §3.

---

## 1. Vì sao cần đặc tả riêng

Trang lỗi là chỗ duy nhất người dùng gặp khi mọi thứ khác đã thất bại. Không đặc tả thì Next.js dùng trang
mặc định — tiếng Anh, không theme, không đường thoát — và nó sẽ lọt lên production vì không ai test đường
lỗi.

Phân biệt rõ với **trạng thái lỗi trong màn** (`README.md` §3.1): trạng thái trong màn là khi một khối dữ
liệu lỗi mà phần còn lại của màn vẫn dùng được. Trang lỗi ở đây là khi **không còn màn nào để hiện**.

---

## 2. Bốn trang lỗi

| Mã | Khi nào | Cần hiển thị | Đường thoát |
| :--- | :--- | :--- | :--- |
| **404** | URL không tồn tại; slug game / hệ máy không có thật | Nói rõ không tìm thấy **cái gì** (game, hệ máy, trang) | Về trang chủ · sang `/systems` · ô tìm kiếm |
| **403** | Đã đăng nhập nhưng thiếu quyền `FUNCTION:ACTION` | Nói rõ là thiếu quyền, **không** nói "không tồn tại" | Về trang chủ · liên hệ admin |
| **401** | Chưa đăng nhập mà vào route cần đăng nhập | Mời đăng nhập, **giữ đường quay lại** đúng trang đang muốn vào | Mở `auth_modal` · về trang chủ |
| **500** | Lỗi server không lường trước | Thông báo trung tính + mã tham chiếu để đối chiếu log | Thử lại · về trang chủ |

Ba nguyên tắc bắt buộc:

- **Không lộ thông tin hệ thống.** Không stack trace, không tên class, không câu lệnh SQL, không
  `error.message` thô từ API (`README.md` §3.2). Trang 500 chỉ hiện **mã tham chiếu** để đối chiếu log.
- **401 khác 403.** 401 là "chưa biết bạn là ai", 403 là "biết rồi nhưng không được phép". Gộp làm một thì
  người dùng đã đăng nhập sẽ bị mời đăng nhập lại vô nghĩa.
- **404 với route admin trả về đúng 404**, không phải 403. Route admin dùng đường dẫn tuỳ chỉnh trong biến
  môi trường (`DEC-2026-0803-admin-route-defense-in-depth`); trả 403 cho một đường dẫn đoán đúng là xác
  nhận với người quét rằng họ đã đoán đúng chỗ.

---

## 3. Yêu cầu hiển thị

- **Đúng theme** của hệ thống (Liquidglass light, `DEC-2026-0803-light-mode-primary`) — không phải trang
  trắng của framework.
- **Đúng locale** đang xem, gồm cả `<html lang>` (`README.md` §3.2). Trang lỗi là chỗ hay bị bỏ sót i18n
  nhất vì nó nằm ngoài luồng chính.
- **Có header** để người dùng còn đường đi tiếp. Trang lỗi không có điều hướng là ngõ cụt.
- **Nhẹ.** Trang 500 phải hiện được cả khi API chết hoàn toàn — nghĩa là không gọi API nào để render, và
  không phụ thuộc dữ liệu người dùng.

---

## 4. Mất mạng (không phải một trang)

Khi mất kết nối mạng, **không** chuyển sang trang lỗi — người dùng sẽ mất ngữ cảnh đang làm. Yêu cầu:

- Một banner ở mức toàn ứng dụng: "Mất kết nối mạng — đang thử lại".
- Giữ nguyên nội dung đang hiển thị, vô hiệu hoá các hành động cần mạng.
- Tự phục hồi khi có mạng lại, không bắt tải lại trang thủ công.

Với `game_playroom` thì mất mạng có hệ quả riêng (đang chơi, có thể đang lưu state) — đặc tả ở màn đó.

---

## 5. Mục treo — chốt 2026-08-13

| Mục | Chốt |
| :--- | :--- |
| Trang lỗi có ảnh minh hoạ riêng không | **Không có file ảnh riêng.** Dựng bằng chữ + khối CSS sẵn có (khung CRT của `02-rd/input/crt_effects.md`). Trang 500 phải hiện được khi hạ tầng đang hỏng — càng ít phụ thuộc tài nguyên ngoài càng tốt (§3) |
| Mã tham chiếu ở trang 500 sinh thế nào | Vẫn chốt khi viết BD `03-bd/architecture/` — yêu cầu ở tầng RD chỉ là **phải có một mã đối chiếu được với log**, cách sinh là việc của BD |
