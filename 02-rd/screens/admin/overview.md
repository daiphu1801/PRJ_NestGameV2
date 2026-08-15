# Trang Thống Kê Chung (Admin Overview)

> Tách 2026-08-13 từ `admin_dashboard.md` cũ §3.1 — file gộp 6 tab, đã xoá sau khi tách. Yêu cầu chung của khu vực admin (kiểm soát
> truy cập, phạm vi thiết bị, phân trang, audit) ở `admin_shell.md` — không chép lại. Yêu cầu chung cho mọi
> màn ở `02-rd/screens/README.md` §3.

---

## 1. Mục đích

Xem nhanh tình trạng hệ thống và biết việc gì đang cần xử lý. Đây là trang đầu tiên admin thấy sau khi vào,
nên nó phải trả lời được "có gì cần làm ngay không" trong một lần nhìn.

## 2. Cần hiển thị

| Nhóm | Yêu cầu |
| :--- | :--- |
| Chỉ số đếm tổng | Người dùng · phiên chơi trong ngày · game đã publish · **bình luận mới trong ngày** — mỗi chỉ số kèm **mức biến động so với kỳ trước** |
| Biểu đồ | Lượt chơi và người dùng mới theo **14 ngày** |
| Game được chơi nhiều nhất | Danh sách xếp hạng |
| Việc cần xử lý | Danh sách có **đường dẫn sang đúng trang** xử lý việc đó. Nguồn là **trạng thái thật của hệ thống** (ROM thiếu, game chờ publish, Outbox tồn đọng) — **không** phải báo cáo của người dùng, thứ đó không tồn tại (`DEC-2026-0813-admin-only-moderation`) |
| Hoạt động admin gần đây | Tóm lược, dẫn sang `audit_logs.md` |

## 3. Hai điều bắt buộc về con số

- **"Lượt chơi" có hai cách đếm** (`DEC-2026-0813-guest-trial-play`): `play_count` tính cả khách chơi thử,
  `play_history` chỉ tính người đã đăng nhập. Mỗi chỉ số trên trang này phải nói rõ đang đếm cái nào. Để
  hai con số cùng tên "lượt chơi" mà lệch nhau là lỗi nghiêm trọng của một trang thống kê.
- **Chỉ số đếm tổng phải loại game đã soft-delete** (`DEC-2026-0805-game-soft-delete-retention`) khi đếm
  "game đã publish" — game đang trong 30 ngày retention không mở được, đếm vào là nói sai.

## 4. Bộ chỉ số — chốt 2026-08-13

Bốn thẻ, mỗi thẻ ghi rõ nguồn ngay trên nhãn:

| Thẻ | Đếm gì | Nguồn |
| :--- | :--- | :--- |
| Người dùng | Tổng tài khoản, tách riêng số đang bị khoá | `iam.users` |
| **Lượt chơi hôm nay** | **Gồm cả khách chơi thử** — nhãn phải nói điều đó | `play_count` |
| Game đang publish | Loại game nháp và game đã soft-delete (§3) | `catalog.games` |
| Bình luận mới hôm nay | | `interaction.comments` |

**Kỳ so sánh của "mức biến động": cùng kỳ 7 ngày trước** (thứ Hai so với thứ Hai). So với hôm qua thì cuối
tuần luôn đỏ và thứ Hai luôn xanh, không nói lên điều gì; so với tháng trước thì phản ứng quá chậm để dùng
hằng ngày.

Con số "lượt chơi" theo `play_history` (chỉ người đăng nhập) **vẫn cần**, nhưng nó thuộc biểu đồ 14 ngày ở
§2 — chỗ đã có trục thời gian để đặt hai đường cạnh nhau và giải thích được. Không đặt hai con số cùng tên
"lượt chơi" cạnh nhau trong dãy thẻ KPI.
