# Cronjobs & Background Workers (Lập lịch & Tác vụ chạy ngầm)

Chi tiết thiết kế các cronjob định kỳ tự động phân vùng bảng play_history, quét transactional outbox và xử lý dọn dẹp save state lỗi.

> Trạng thái: file này còn mỏng. Chỉ job nào đã có quyết định đi kèm mới được đặc tả ở đây; phần còn lại
> viết khi tới lúc, theo nguyên tắc của `06-plan/DOC_FIX_PLAN.md`.

---

## 1. Outbox Poller

Đã đặc tả tại `03-bd/architecture/architecture.md` §3.A — không nhắc lại ở đây.

Tóm: Spring Scheduler quét mỗi 1-2 giây, đọc dòng `PENDING`, phát vào `ApplicationEventPublisher`, retry
tối đa 5 lần rồi chuyển `FAILED`.

Ngưỡng cảnh báo khi poller không theo kịp: `03-bd/architecture/architecture.md` §3.B.

---

## 2. Retention Purge cho Save State của game đã soft-delete

Nguồn: `DEC-2026-0805-game-soft-delete-retention`.

| Thuộc tính | Giá trị |
| :--- | :--- |
| Kích hoạt | Định kỳ, mỗi ngày một lần, giờ thấp điểm |
| Điều kiện chọn | Game có `deleted_at` cũ hơn **30 ngày** và **chưa** được khôi phục |
| Hành động | Phát `SaveStatePurgeEvent` qua Outbox cho từng game đủ điều kiện |
| Bên nhận | Worker dọn file save state của game đó trên S3, rồi đánh dấu bản ghi save state là đã purge |

**Job này chỉ phát event, không tự gọi S3.** Lý do: nó phải đi qua cùng cơ chế Outbox như mọi hành động
phá huỷ khác, để có bản ghi audit và có retry. Một job tự gọi S3 rồi crash giữa chừng sẽ để lại trạng
thái nửa vời không ai truy được.

**Không đảo được.** Sau khi purge, khôi phục game vẫn chạy nhưng save state đã mất — đó là khác biệt duy
nhất giữa khôi phục trong 30 ngày và ngoài 30 ngày. Endpoint `POST /admin/games/{id}/restore` phải
**từ chối** thay vì im lặng khôi phục một game không còn tiến trình (`04-dd/api/api.md` §F).

Thứ tự dọn khi soft-delete, để khỏi lẫn:

| Dữ liệu | Thời điểm dọn | Vì sao |
| :--- | :--- | :--- |
| ROM, thumbnail | **Ngay** khi nhận `GameSoftDeletedEvent` | Tái tạo được bằng cách upload lại |
| Save state người chơi | Sau **30 ngày**, qua `SaveStatePurgeEvent` | **Không tái tạo được** — hàng chục giờ chơi của người dùng |

---

## 3. Partition bảng theo thời gian

`play_history` và `audit_logs` đều chỉ tăng và luôn truy vấn theo khoảng thời gian, nên partition theo
tháng (`PARTITION BY RANGE (created_at)`).

Cần một job định kỳ tạo partition của tháng kế tiếp **trước khi** tới tháng đó — thiếu partition là chặn
mọi lệnh ghi. Chưa đặc tả chi tiết: cấu trúc bảng thuộc `03-bd/database/`, và
`03-bd/architecture/architecture.md` §3.B.3 đã chốt nguyên tắc "partition ngay từ thiết kế, không thêm
sau".

---

## Chưa đặc tả

| Job | Chờ gì |
| :--- | :--- |
| Dọn save state ở trạng thái `PENDING` treo vĩnh viễn | `06-plan/DOC_FIX_PLAN.md` B1.4 mục (1) đang mở |
| Tạo partition tháng kế tiếp | Chốt cấu trúc bảng ở `03-bd/database/` trước |
| Thi công bất kỳ job nào | `05-coding/backend/` chưa tồn tại — toàn bộ file này hiện là thiết kế |
