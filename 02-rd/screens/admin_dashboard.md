# Màn Chỉ Huy Quản Trị (Admin Control Center)

Đặc tả **yêu cầu** cho màn quản trị hệ thống. Tài liệu này nói _cần gì_; cách trình bày cụ thể (vùng
layout, tỉ lệ bảng, danh mục thành phần) thuộc `03-bd/screens/admin_dashboard.md`.

> Cập nhật 2026-08-03: viết lại mục kiểm soát truy cập theo
> `DEC-2026-0803-admin-route-defense-in-depth`, bổ sung 6 tab, chốt phạm vi thiết bị, và sửa mô tả
> audit theo `DEC-2026-0803-audit-outbox-async`.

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

Legacy làm ngược lại — dùng URL khó đoán như biện pháp bảo vệ chính, `07-review/DOC_REVIEW.md:27` đã
verify bằng code. Không lặp lại.

Hai điểm bắt buộc khi triển khai:

- **Dùng giá trị mới, không tái dùng chuỗi của legacy.** Chuỗi cũ là route prefix thật trong source
  legacy đã commit vào repo này (`01-legacy/.../AdminController.java:25` và ~5 file frontend) — ai đọc
  được repo là có nó.
- **Chỉ áp dụng cho route frontend.** Legacy còn đặt prefix đó cho cả API backend
  (`@RequestMapping`). Không làm theo: API backend đã có `@PreAuthorize`, thêm prefix bí mật chỉ làm URL
  khó đọc mà không tăng bảo mật.

---

## 2. Phạm vi thiết bị

Màn admin **tối ưu hiển thị cho desktop** (`min-width: 1320px`) và **có hỗ trợ responsive**.

Dưới 1320px: bảng dữ liệu và ma trận phân quyền **cuộn ngang trong khung riêng của chúng**; trang không
bao giờ cuộn ngang toàn cục. Không cắt bớt cột và không ẩn chức năng theo kích thước màn.

---

## 3. Sáu tab chức năng

### 3.1 Thống kê chung

Xem nhanh tình trạng hệ thống. Cần: các chỉ số đếm tổng (người dùng, phiên chơi trong ngày, game đã
publish, báo cáo đang mở) kèm mức biến động so với kỳ trước; biểu đồ lượt chơi và người dùng mới theo
14 ngày; danh sách game được chơi nhiều nhất; danh sách việc cần xử lý có đường dẫn sang đúng tab; tóm
lược hoạt động admin gần đây.

### 3.2 Quản lý người dùng

Cần: danh sách người dùng **phân trang từ server**, tìm kiếm theo tên hoặc email, lọc theo vai trò và
theo trạng thái bị khoá. Mỗi người dùng xem được: định danh, email, vai trò, thời lượng chơi, trạng thái.

Hành động: **đổi vai trò**, **khoá / bỏ khoá tài khoản**. Cả hai là hành động phá huỷ — phải xác nhận
trước khi thực hiện, và phải sinh Audit Log.

### 3.3 Quản lý Game và ROM

Cần: danh sách game phân trang, xem hệ máy, trạng thái ROM, lượt chơi, cờ "nổi bật".

Hành động: **tải lên ROM**, **sửa thông tin game**, **xoá game**, **khôi phục game**, **bật/tắt nổi bật**.

**Xoá game là soft-delete, không xoá cứng** (`DEC-2026-0805-game-soft-delete-retention`):

- **Xác nhận 2 bước.** Bước 1 hiển thị thống kê ảnh hưởng: số save state và số người dùng liên quan.
  Bước 2 admin gõ lại **slug hoặc ID** của game (không gõ tên tiếng Việt có dấu — ma sát thuần, không
  thêm an toàn).
- **ROM và thumbnail bị dọn vĩnh viễn ngay.** Hai thứ này tái tạo được bằng cách upload lại.
- **Save state của người chơi giữ lại 30 ngày.** Đây là dữ liệu **không tái tạo được** — hàng chục giờ
  chơi của người dùng. Không xoá cùng ROM.
- **Khôi phục được trong 30 ngày.** Game và save state hoạt động lại bình thường; ROM phải upload lại.
- **Sau 30 ngày** hệ thống tự dọn file save state.

Nếu save state bị xoá cùng ROM thì soft-delete chỉ là ảo giác hoàn tác: phục hồi được dòng game nhưng
phần không tái tạo được đã mất. Đó là lý do hai loại dữ liệu có hai chính sách lưu trữ khác nhau.

Phía người chơi: xem `02-rd/screens/favorites_history.md`.

### 3.4 Kiểm duyệt bình luận

Cần: danh sách bình luận bị báo cáo, kèm người viết, game liên quan, thời điểm, lý do báo cáo và số lần
bị báo cáo, nội dung đầy đủ.

Hành động: **duyệt** (giữ bình luận, đóng báo cáo) hoặc **xoá kèm cảnh báo người viết**. Xoá là hành động
phá huỷ — xác nhận trước.

### 3.5 Cấu hình phân quyền (RBAC Matrix)

Ma trận **Chức năng × Hành động**, chuyển được giữa các vai trò (`ROLE_USER`, `ROLE_ADMIN`).

- Dòng — 8 chức năng: `USER_PROFILE`, `USER_MANAGEMENT`, `GAME_CATALOG`, `SAVE_STATE`, `COMMENT`,
  `TOURNAMENT`, `ADMIN_DASHBOARD`, `AUDIT_LOG`.
- Cột — 4 hành động: `CREATE`, `READ`, `UPDATE`, `DELETE`.
- Mỗi ô là một công tắc bật/tắt quyền.

Đổi quyền **ghi xuống database ngay** và **sinh Audit Log**. Xem §4 về độ trễ hiển thị của bản ghi audit.

Cần chặn admin tự thu hồi quyền của chính mình tới mức không còn vào lại được màn này.

### 3.6 Nhật ký hệ thống (Audit Logs)

Bảng nhật ký, mới nhất lên trên, phân trang từ server. Hiển thị: thời điểm, admin thực hiện (định danh
và tên), hành động, đối tượng chịu tác động, địa chỉ IP.

Lọc theo admin, theo loại hành động, theo khoảng thời gian.

---

## 4. Độ trễ của Audit Log

Audit Log ghi **bất đồng bộ qua Transactional Outbox** (`DEC-2026-0803-audit-outbox-async`) — **không**
ghi tức thời.

Hệ quả về yêu cầu: tab Nhật ký là _eventually consistent_. Bản ghi đã phát sinh nhưng chưa ghi xong phải
hiển thị **trạng thái "đang ghi"**, để admin phân biệt được "chưa ghi xong" với "không được ghi". Không
dùng optimistic update dựng sẵn một dòng chưa tồn tại trong database — bảng này dùng để đối chiếu trách
nhiệm, hiển thị bản ghi không có thật là tạo bằng chứng giả.

Bản ghi audit **không thể mất**: nó được ghi cùng transaction với chính hành động nghiệp vụ. Nó chỉ có
thể chậm.

---

## 5. Yêu cầu chung cho mọi tab

- **Phân trang từ server**, không tải toàn bộ rồi lọc ở client.
- **Tìm kiếm có debounce**, không gọi API theo từng ký tự.
- **Mọi hành động phá huỷ phải xác nhận trước** (khoá tài khoản, xoá game, xoá bình luận, thu hồi quyền).
- **Mọi mutation sinh Audit Log.**
- Có trạng thái đang tải, trạng thái rỗng, và thông báo khi lỗi mạng — không để màn trắng.
- Có phản hồi kết quả sau mỗi hành động (thành công, hoặc thất bại kèm lý do).

---

## 6. Cảnh báo tình trạng Outbox

Chốt 2026-08-05 (`DEC-2026-0803-audit-outbox-async`). Hai lớp hiển thị:

- **Sidebar, khối "Tình trạng hệ thống"** — chỉ số Outbox nhúng vào đây, **luôn hiển thị ở mọi tab**.
  Tồn đọng ảnh hưởng audit trail của mọi hành động, không riêng tab Nhật ký, nên cảnh báo không được
  nằm ở chỗ admin có thể không bao giờ mở.
- **Tab Nhật ký** — banner chi tiết, liệt kê event lỗi hoặc kẹt. Lớp chuyên sâu thứ hai.

Ngưỡng:

| Mức | Điều kiện |
| :--- | :--- |
| **Cảnh báo (WARN)** | Dòng `PENDING` cũ nhất kẹt quá **5 phút**, HOẶC tổng số dòng `PENDING` cùng lúc vượt **500** |
| **Lỗi (ERROR)** | Bất kỳ event chuyển sang `FAILED` (hết 5 lần retry) |

Điều kiện độ trễ thuần là bắt buộc: nếu chỉ đếm số lượng thì 499 event kẹt 3 tiếng ở giờ thấp điểm sẽ
không báo gì.

**Hành động admin không bị chặn** khi có cảnh báo — bản ghi audit không thể mất, chỉ có thể chậm.

## 7. Chưa chốt

*(không còn mục nào treo cho màn này)*

Mục cuối — trạng thái sau khi purge — đã chốt 2026-08-05: game **biến mất hẳn** khỏi Yêu thích và Lịch sử
của người chơi (lọc ở tầng hiển thị, **không** xoá bản ghi `play_history`). Chi tiết:
`02-rd/screens/favorites_history.md` §3.
