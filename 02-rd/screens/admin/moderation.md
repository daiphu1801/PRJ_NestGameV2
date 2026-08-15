# Trang Kiểm Duyệt Nội Dung (Admin Moderation)

Kiểm duyệt **nội dung do người dùng tạo**: bình luận và đánh giá.

> Tách 2026-08-13 từ `admin_dashboard.md` cũ §3.4 (file gộp 6 tab, đã xoá sau khi tách), gộp thêm tab
> **Đánh giá** mà `req.md` mục A2 đòi, và viết lại theo `DEC-2026-0813-admin-only-moderation`:
> **không có luồng báo cáo của người dùng** — kiểm duyệt là việc admin chủ động.
> Yêu cầu chung của khu vực admin ở `admin_shell.md`; yêu cầu chung mọi màn ở `02-rd/screens/README.md` §3.

---

## 1. Phạm vi

Trang này hiển thị **toàn bộ** bình luận và đánh giá của hệ thống, không phải một tập con nào. Admin đọc và
xoá cái vi phạm.

Người dùng **không gửi báo cáo** — không có nút "báo cáo", không có lý do báo cáo, không có số lần bị báo
cáo, và **không có hành động "Duyệt"** (không còn báo cáo nào để đóng).

**Xem được toàn bộ là điều kiện bắt buộc, không phải tiện dụng.** Bỏ luồng báo cáo mà tab này chỉ xem được
một tập con thì không còn đường nào tìm ra nội dung vi phạm.

Bình luận và đánh giá chung một trang, hai tab: cả hai là nội dung người dùng trên cùng một đối tượng (một
game), cùng loại hành động, và admin xử lý chúng trong cùng một phiên làm việc. Tách hai trang là buộc người
kiểm duyệt nhảy qua lại để xem cùng một người dùng đang làm gì.

---

## 2. Tab Bình luận

### 2.1 Cần hiển thị

Danh sách bình luận **phân trang từ server**, **mới nhất lên trên**. Mỗi dòng: người viết, game liên quan,
thời điểm, và **nội dung đầy đủ**.

Nội dung đầy đủ là bắt buộc — không cắt ngắn. Không quyết được nếu chỉ thấy nửa câu.

### 2.2 Tìm và lọc — đây là công cụ làm việc chính

Không có báo cáo dẫn đường thì tìm kiếm **là** cách tìm ra vi phạm. Cần:

| Công cụ | Vì sao cần |
| :--- | :--- |
| Tìm theo **nội dung** | Quét từ khoá tục / spam / liên kết lạ |
| Lọc theo **người viết** | Một người viết một bình luận vi phạm thường có nhiều cái khác |
| Lọc theo **game** | Xử lý gọn theo từng game |
| Lọc theo **khoảng thời gian** | Soát định kỳ phần mới, không đọc lại từ đầu |
| Sắp xếp mới nhất lên trên | Mặc định |

Tìm kiếm có debounce (`admin_shell.md` §3).

### 2.3 Hành động

| Hành động | Ràng buộc |
| :--- | :--- |
| **Xoá kèm cảnh báo người viết** | Hành động phá huỷ — xác nhận trước, sinh Audit Log |

Chỉ một hành động. Không có "Duyệt", không có "đánh dấu đã xem" — thêm trạng thái đã-xem-chưa-xem là dựng
lại luồng báo cáo bằng tên khác.

---

## 3. Tab Đánh giá (Ratings)

Yêu cầu từ `req.md` mục A2 ("Quản lý CRUD tập trung cho ... Ratings").

### 3.1 Cần hiển thị

Danh sách đánh giá phân trang, mỗi dòng: người đánh giá, game, số sao, thời điểm. Lọc theo game, theo người
đánh giá, và theo số sao.

Lọc theo số sao là công cụ thật: 1 sao hàng loạt trong thời gian ngắn là dấu hiệu review bombing.

### 3.2 Hành động

**Xoá một đánh giá** — hành động phá huỷ, xác nhận trước, sinh Audit Log.

Xoá đánh giá **phải kéo theo tính lại `avg_rating`** của game đó. Nếu không, điểm trung bình hiển thị cho
người chơi sẽ tính trên một đánh giá không còn tồn tại — sai số vĩnh viễn, và không ai phát hiện được vì
không có chỗ nào đối chiếu.

### 3.3 Không sửa điểm của người khác

Admin **xoá** được đánh giá, **không sửa** số sao. Sửa điểm của người khác rồi giữ tên họ trên đó là mạo
danh, và Audit Log không cứu được chuyện đó — người chơi vẫn thấy tên mình gắn với điểm mình không đặt.

---

## 4. Hiển thị nội dung người dùng — bắt buộc

Nội dung bình luận là dữ liệu người dùng viết. Trang này **không render HTML thô**, kể cả khi nội dung đã
qua sanitizer ở server — cùng ràng buộc như phía người chơi (`user/game_detail.md` §4.3). Trang quản trị
không phải vùng an toàn: nó là nơi nội dung độc hại chắc chắn sẽ được mở ra xem.

---

## 5. Quan hệ với nút Xoá phía người chơi

Cùng một quyền, hai chỗ dùng (`req.md` mục D):

| Ai | Xoá được gì | Ở đâu |
| :--- | :--- | :--- |
| Chủ bình luận | Bình luận **của mình** | `user/game_detail` §4.2 |
| `ROLE_ADMIN` | **Bất kỳ** bình luận, kèm cảnh báo người viết | Trang này, và cả `user/game_detail` |

Admin đọc màn chi tiết game cũng thấy nút xoá ngay tại đó — không phải quay về trang quản trị mới xoá được.
Ẩn nút ở client chỉ là tiện dụng; chặn thật nằm ở server.

**Không có vai trò `Moderator`** — hệ thống chỉ có `ROLE_USER` và `ROLE_ADMIN`.

---

## 6. Hai mục treo — chốt 2026-08-13

| Mục | Chốt |
| :--- | :--- |
| "Cảnh báo người viết" gửi qua đâu | **Email**, dùng đúng hạ tầng gửi mail đã có cho OTP. Thuộc **nhóm 4** của i18n — backend dịch theo `preferred_locale` của người nhận (`req.md` mục G). Hệ thống **không có thông báo trong ứng dụng**, dựng riêng một hệ thống thông báo chỉ để phục vụ việc này là không cân xứng |
| Giới hạn tần suất viết bình luận | **Có** — 1 bình luận / 15 giây và 20 bài / giờ; chat 5 tin / 10 giây (`req.md` mục D, `DEC-2026-0813-content-rate-limit`) |

Nội dung email cảnh báo phải nói được **bình luận nào** (trích đoạn) và **ở game nào**, nếu không người nhận
không biết mình vi phạm ở đâu. **Không** gửi email khi chủ bình luận tự xoá bình luận của mình.
