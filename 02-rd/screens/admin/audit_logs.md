# Trang Nhật Ký Hệ Thống (Admin Audit Logs)

> Tách 2026-08-13 từ `admin_dashboard.md` cũ §3.6 và §4 — file gộp 6 tab, đã xoá sau khi tách. Yêu cầu chung của khu vực admin ở
> `admin_shell.md`; yêu cầu chung mọi màn ở `02-rd/screens/README.md` §3.

---

## 1. Cần hiển thị

Bảng nhật ký, **mới nhất lên trên**, phân trang từ server. Mỗi dòng: thời điểm, admin thực hiện (định danh
và tên), hành động, đối tượng chịu tác động, địa chỉ IP.

Lọc theo **admin**, theo **loại hành động**, theo **khoảng thời gian**.

## 2. Xem chi tiết biến động dữ liệu

Bản ghi audit chứa `details` là **JSON diff trước/sau khi sửa** (`req.md` mục A2). Cần một cách xem được nội
dung đó — modal xem JSON, có định dạng, đọc được.

Không có chỗ xem diff thì cột `details` là dữ liệu chết: ghi mà không ai đọc được thì không dùng để đối
chiếu trách nhiệm được.

## 3. Trang này eventually consistent

Audit Log ghi **bất đồng bộ qua Transactional Outbox** (`DEC-2026-0803-audit-outbox-async`) — **không** ghi
tức thời.

Hệ quả về yêu cầu:

- Bản ghi đã phát sinh nhưng chưa ghi xong phải hiển thị **trạng thái "đang ghi"**, để admin phân biệt được
  "chưa ghi xong" với "không được ghi".
- **Không dùng optimistic update** dựng sẵn một dòng chưa tồn tại trong database. Bảng này dùng để đối chiếu
  trách nhiệm; hiển thị bản ghi không có thật là tạo bằng chứng giả.
- Bản ghi audit **không thể mất** — nó được ghi cùng transaction với chính hành động nghiệp vụ. Nó chỉ có
  thể chậm.

## 4. Banner tình trạng Outbox

Lớp chuyên sâu thứ hai của cảnh báo Outbox (lớp một là khối "Tình trạng hệ thống" ở sidebar, luôn hiển thị
mọi trang — `admin_shell.md` §4).

Banner ở trang này **liệt kê event lỗi hoặc kẹt** cụ thể. Ngưỡng WARN/ERROR ở `admin_shell.md` §4.

Hành động admin **không bị chặn** khi có cảnh báo.

## 5. Chưa chốt

*(không còn mục nào treo cho trang này)*
