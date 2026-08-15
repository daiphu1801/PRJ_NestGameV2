# Khung Quản Trị (Admin Shell)

Yêu cầu **dùng chung cho mọi trang admin**: kiểm soát truy cập, phạm vi thiết bị, ràng buộc chung, và khối
cảnh báo tình trạng hệ thống. Các trang admin **không chép lại** mục nào ở đây.

> Tách 2026-08-13 khi chia thư mục screens theo actor, từ §1 · §2 · §5 · §6 của `admin_dashboard.md` cũ
> (file gộp 6 tab, đã xoá sau khi tách). Nội dung không đổi, chỉ đổi chỗ. Quyết định gốc:
> `DEC-2026-0803-admin-route-defense-in-depth`, `DEC-2026-0803-audit-outbox-async`.
>
> Yêu cầu chung cho **mọi màn của hệ thống** (trạng thái tối thiểu, i18n, hiệu năng) ở
> `02-rd/screens/README.md` §3 — mục này chỉ nói phần **riêng của khu vực admin**.

---

## 1. Kiểm soát truy cập

**Cơ chế bảo vệ thật là RBAC, không phải đường dẫn.**

- Mọi endpoint admin yêu cầu quyền `FUNCTION:ACTION` resolve từ database, kiểm ở server bằng
  `@PreAuthorize`. Kiểm ở client chỉ để điều hướng, **không** được coi là biện pháp bảo vệ.
- Mọi hành động admin sinh bản ghi Audit Log.
- Route admin dùng một **đường dẫn tuỳ chỉnh** thay cho `/admin`, giá trị đặt trong **biến môi trường**,
  không commit vào git. `.env.example` chỉ chứa placeholder.

**Đường dẫn tuỳ chỉnh KHÔNG chịu tải bảo mật.** Nó là lớp phòng thủ bổ sung (defense-in-depth), tác dụng
duy nhất là cắt các scanner mù quét những path phổ biến (`/admin`, `/wp-admin`). Nó **không** che được
người đã truy cập ứng dụng: đây là route segment của Next.js App Router nên vẫn xuất hiện trong route
manifest phía client. Mất đường dẫn này thì hệ thống **không** yếu đi, vì RBAC vẫn chặn.

Legacy làm ngược lại — dùng URL khó đoán như biện pháp bảo vệ chính; chuỗi đó là route prefix thật đã
commit vào repo (`01-legacy/.../AdminController.java:24`). Không lặp lại.

Hai điểm bắt buộc khi triển khai:

- **Dùng giá trị mới, không tái dùng chuỗi của legacy.** Chuỗi cũ là route prefix thật trong source
  legacy đã commit vào repo này (`01-legacy/.../AdminController.java:24` và ~5 file frontend) — ai đọc
  được repo là có nó.
- **Chỉ áp dụng cho route frontend.** Legacy còn đặt prefix đó cho cả API backend
  (`@RequestMapping`). Không làm theo: API backend đã có `@PreAuthorize`, thêm prefix bí mật chỉ làm URL
  khó đọc mà không tăng bảo mật.

**Truy cập sai quyền trả về 404, không phải 403** — xem `02-rd/screens/shared/error_pages.md` §2. Trả 403
cho một đường dẫn đoán đúng là xác nhận với người quét rằng họ đã đoán đúng chỗ.

---

## 2. Phạm vi thiết bị

Màn admin **tối ưu hiển thị cho desktop** (`min-width: 1320px`) và **có hỗ trợ responsive**.

Dưới 1320px: bảng dữ liệu và ma trận phân quyền **cuộn ngang trong khung riêng của chúng**; trang không
bao giờ cuộn ngang toàn cục. Không cắt bớt cột và không ẩn chức năng theo kích thước màn.

---

## 3. Yêu cầu chung cho mọi trang admin

- **Phân trang từ server**, không tải toàn bộ rồi lọc ở client.
- **Tìm kiếm có debounce**, không gọi API theo từng ký tự.
- **Mọi hành động phá huỷ phải xác nhận trước** (khoá tài khoản, xoá game, xoá bình luận, thu hồi quyền).
- **Mọi mutation sinh Audit Log.**
- Có trạng thái đang tải, trạng thái rỗng, và thông báo khi lỗi mạng — không để màn trắng.
- Có phản hồi kết quả sau mỗi hành động (thành công, hoặc thất bại kèm lý do).

---

## 4. Cảnh báo tình trạng Outbox

Chốt 2026-08-05 (`DEC-2026-0803-audit-outbox-async`). Hai lớp hiển thị:

- **Sidebar, khối "Tình trạng hệ thống"** — chỉ số Outbox nhúng vào đây, **luôn hiển thị ở mọi trang
  admin**. Tồn đọng ảnh hưởng audit trail của mọi hành động, không riêng trang Nhật ký, nên cảnh báo không
  được nằm ở chỗ admin có thể không bao giờ mở.
- **Trang Nhật ký** — banner chi tiết, liệt kê event lỗi hoặc kẹt. Lớp chuyên sâu thứ hai. Xem
  `audit_logs.md`.

Ngưỡng:

| Mức | Điều kiện |
| :--- | :--- |
| **Cảnh báo (WARN)** | Dòng `PENDING` cũ nhất kẹt quá **5 phút**, HOẶC tổng số dòng `PENDING` cùng lúc vượt **500** |
| **Lỗi (ERROR)** | Bất kỳ event chuyển sang `FAILED` (hết 5 lần retry) |

Điều kiện độ trễ thuần là bắt buộc: nếu chỉ đếm số lượng thì 499 event kẹt 3 tiếng ở giờ thấp điểm sẽ
không báo gì.

**Hành động admin không bị chặn** khi có cảnh báo — bản ghi audit không thể mất, chỉ có thể chậm.

---

## 5. Điều hướng giữa các trang admin

Sidebar thu gọn được, liệt kê các trang ở `02-rd/screens/README.md` §1 (nhóm admin). Trang đang mở phải
nhìn thấy được là đang mở.

Danh sách "việc cần xử lý" ở trang Thống kê phải dẫn sang **đúng trang** xử lý việc đó (xem `overview.md`).
