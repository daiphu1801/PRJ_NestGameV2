# BD màn hình — Admin Control Center

> Nguồn: `02-rd/screens/admin_dashboard.md` · Bounded Context tiêu thụ: `iam` · `catalog` ·
> `interaction` · Cập nhật: 2026-08-03
>
> Tham chiếu ý tưởng layout: `09-layoutBase/designs/NestGame Admin.dc.html` — **design intent**, không
> phải spec thi công. Token: `02-rd/screens/ui_ux_guidelines.md` (light-primary,
> `DEC-2026-0803-light-mode-primary`).

## 1. Mục đích & phạm vi

Một màn duy nhất, 6 tab, cho admin quan sát tình trạng hệ thống và thao tác quản trị: người dùng, game
và ROM, kiểm duyệt bình luận, phân quyền, nhật ký.

**Không thuộc màn này:** cơ chế RBAC và cách kiểm quyền (`03-bd/security/`) · bảng và migration
(`03-bd/database/`) · cơ chế outbox và audit relay (`03-bd/architecture/` §3.A và §3.B) · hợp đồng
endpoint (`04-dd/api/api.md`).

## 2. Vùng layout

```
+----------------------------------------------------------------------+
| A. Sidebar (244px)  |  B. Header (pill, cao 56-60px)                 |
|  - Logo + nhãn      |  - Tiêu đề + mô tả (đổi theo tab)              |
|  - Badge route       |  - Ô tìm kiếm (max 320px)                     |
|  - Nav 6 mục        |  - Nút hành động chính + nút tròn phụ          |
|  - Khối tình trạng  +-----------------------------------------------+
|    hệ thống         |  C. Vùng dữ liệu (flex: 1)                    |
|  - Chip user        |     Nội dung đổi theo tab đang chọn           |
+---------------------+-----------------------------------------------+
```

| Vùng                | Mô tả                                                                                                                     |
| :------------------ | :------------------------------------------------------------------------------------------------------------------------ |
| **A. Sidebar**      | Cố định trái, 244px, kính cấp 1, `rounded-panel`. Chứa điều hướng 6 tab và khối tình trạng hệ thống.                      |
| **B. Header**       | Dạng pill (`rounded-full`), kính cấp 1. Tiêu đề và mô tả đổi theo tab; ô tìm kiếm; nút hành động chính theo ngữ cảnh tab. |
| **C. Vùng dữ liệu** | Chiếm phần còn lại. Mỗi tab render một cụm panel riêng.                                                                   |

**Khung ngoài:** `max-width: 1560px`, padding `22px 26px`, gap giữa các vùng 18px.

**Responsive (`02-rd/screens/admin_dashboard.md` §2):** dưới 1320px, mỗi bảng ở vùng C và ma trận phân
quyền nằm trong khung `overflow-x: auto` **riêng của nó**. Body **không bao giờ** cuộn ngang. Ma trận
phân quyền **ghim cột đầu** (tên chức năng) khi cuộn ngang — cuộn mà không đọc được tên hàng thì ma trận
vô dụng. Không cắt cột, không ẩn chức năng theo kích thước màn.

**Hiệu năng:** `backdrop-filter` chỉ đặt trên A, B, và các panel lớn của C — đếm phải `<= 8` phần tử mỗi
tab. Thẻ nhỏ lặp lại (KPI card, comment card) dùng `.glass-card-flat`, không backdrop-filter
(`02-rd/screens/ui_ux_guidelines.md` §1).

## 3. Danh mục thành phần

### Chung (A + B)

| #   | Thành phần                   | Loại       | Vùng | Dữ liệu nguồn   | Ghi chú                                                                       |
| :-- | :--------------------------- | :--------- | :--- | :-------------- | :---------------------------------------------------------------------------- |
| 1   | Logo + nhãn "CONTROL CENTER" | tĩnh       | A    | —               | `font-press-start`, chuỗi ngắn không dấu                                      |
| 2   | Badge route được bảo vệ      | tĩnh       | A    | —               | Nhãn chỉ báo route yêu cầu `ROLE_ADMIN`. **Không hiển thị giá trị đường dẫn** |
| 3   | Nav 6 mục                    | điều hướng | A    | state cục bộ    | Mục active: nền trắng + shadow + dot tím                                      |
| 4   | Khối tình trạng hệ thống     | chỉ báo    | A    | thống kê        | 3 thanh tiến trình: CPU node emu, lưu trữ ROM, phiên đang chơi                |
| 5   | Chip user hiện tại           | tĩnh       | A    | phiên đăng nhập | Tên + vai trò                                                                 |
| 6   | Tiêu đề + mô tả tab          | tĩnh       | B    | state cục bộ    | Đổi theo tab                                                                  |
| 7   | Ô tìm kiếm                   | input      | B    | —               | Debounce; phạm vi tìm theo tab đang mở                                        |
| 8   | Nút hành động chính          | nút        | B    | —               | Nhãn đổi theo tab (ví dụ "Thêm game" ở tab Game)                              |

### Tab 3.1 Thống kê chung

| #   | Thành phần                | Loại      | Dữ liệu nguồn | Ghi chú                                                                         |
| :-- | :------------------------ | :-------- | :------------ | :------------------------------------------------------------------------------ |
| 9   | 4 thẻ KPI                 | thẻ       | thống kê      | Mỗi thẻ: nhãn, số, tag biến động (xanh tăng / đỏ giảm). Dùng `.glass-card-flat` |
| 10  | Biểu đồ 14 ngày           | biểu đồ   | thống kê      | 2 chuỗi: phiên chơi, người dùng mới. Có legend                                  |
| 11  | Bảng game chơi nhiều nhất | danh sách | thống kê      | Badge hạng                                                                      |
| 12  | Danh sách việc cần xử lý  | danh sách | thống kê      | Mỗi dòng có tag loại + nút điều hướng sang tab tương ứng                        |
| 13  | Hoạt động admin gần đây   | danh sách | audit log     | Rút gọn, có link sang tab Nhật ký                                               |

### Tab 3.2 Quản lý người dùng

| #   | Thành phần         | Loại       | Dữ liệu nguồn  | Ghi chú                                                                                                              |
| :-- | :----------------- | :--------- | :------------- | :------------------------------------------------------------------------------------------------------------------- |
| 14  | Bộ lọc dạng pill   | lọc        | —              | Tất cả / theo vai trò / bị khoá                                                                                      |
| 15  | Bảng người dùng    | bảng       | danh sách user | Cột: người dùng, email, vai trò, giờ chơi, trạng thái, hành động. Tỉ lệ tham chiếu `2.2fr 1.4fr 1fr .9fr .9fr 1.5fr` |
| 16  | Nút đổi vai trò    | nút        | —              | **Hành động phá huỷ** — mở hộp xác nhận (#31)                                                                        |
| 17  | Nút khoá / bỏ khoá | nút        | —              | **Hành động phá huỷ** — mở hộp xác nhận (#31)                                                                        |
| 18  | Phân trang         | điều hướng | tổng số        | Server-side; hiển thị "đang xem N / tổng"                                                                            |

### Tab 3.3 Quản lý Game và ROM

| #   | Thành phần         | Loại             | Dữ liệu nguồn  | Ghi chú                                                                                                 |
| :-- | :----------------- | :--------------- | :------------- | :------------------------------------------------------------------------------------------------------ |
| 19  | Bảng game          | bảng             | danh sách game | Cột: game, hệ máy, ROM, lượt chơi, nổi bật, hành động. Tỉ lệ tham chiếu `2.4fr 1fr 1.2fr 1fr 1fr 1.4fr` |
| 20  | Ảnh bìa game       | ảnh              | catalog        | 52x40, `rounded-control`. Cần ảnh thật, prototype dùng placeholder                                      |
| 21  | Công tắc "nổi bật" | switch           | —              | Mutation ngay, không cần xác nhận (đảo được)                                                            |
| 22  | Nút tải lên ROM    | nút + file input | —              | Nêu giới hạn dung lượng và định dạng cho phép                                                           |
| 23  | Nút sửa / xoá game | nút              | —              | Xoá là **hành động phá huỷ** — xác nhận, và nêu hệ quả với save state                                   |

### Tab 3.4 Kiểm duyệt bình luận

| #   | Thành phần                    | Loại | Dữ liệu nguồn | Ghi chú                                                                                                |
| :-- | :---------------------------- | :--- | :------------ | :----------------------------------------------------------------------------------------------------- |
| 24  | Lưới thẻ bình luận bị báo cáo | thẻ  | interaction   | 2 cột. Mỗi thẻ: người viết, game, thời điểm, tag lý do kèm số lần, nội dung đầy đủ. `.glass-card-flat` |
| 25  | Nút duyệt                     | nút  | —             | Giữ bình luận, đóng báo cáo                                                                            |
| 26  | Nút xoá kèm cảnh báo          | nút  | —             | **Hành động phá huỷ** — xác nhận                                                                       |

### Tab 3.5 Cấu hình phân quyền

| #   | Thành phần                        | Loại        | Dữ liệu nguồn  | Ghi chú                                                                                                    |
| :-- | :-------------------------------- | :---------- | :------------- | :--------------------------------------------------------------------------------------------------------- |
| 27  | Tab chọn vai trò                  | điều hướng  | danh sách role | `ROLE_USER` / `ROLE_ADMIN`                                                                                 |
| 28  | Ma trận 8 chức năng x 4 hành động | bảng switch | ma trận quyền  | Cột đầu (tên + mô tả chức năng) **ghim khi cuộn ngang**. Mỗi ô có nhãn trợ năng `role · function · action` |
| 29  | Chỉ báo tự-thu-hồi-quyền          | cảnh báo    | —              | Chặn admin tắt quyền khiến chính mình mất truy cập màn này (RD §3.5)                                       |

### Tab 3.6 Nhật ký hệ thống

| #   | Thành phần                                    | Loại    | Dữ liệu nguồn     | Ghi chú                                                                                                              |
| :-- | :-------------------------------------------- | :------ | :---------------- | :------------------------------------------------------------------------------------------------------------------- |
| 30  | Bảng nhật ký                                  | bảng    | audit log         | Cột: thời điểm, admin, hành động, đối tượng, IP. Tỉ lệ tham chiếu `1.2fr 1.4fr 1.2fr 1.6fr 1.1fr`. Mới nhất lên trên |
| 30a | Nhãn "đang ghi" trên dòng chưa relay xong     | chỉ báo | trạng thái outbox | Theo RD §4 và `DEC-2026-0803-audit-outbox-async`. Phân biệt "chưa ghi xong" với "không được ghi"                     |
| 30b | Lọc theo admin / hành động / khoảng thời gian | lọc     | —                 |                                                                                                                      |

### Dùng chung

| #   | Thành phần                     | Loại        | Ghi chú                                                                                                                         |
| :-- | :----------------------------- | :---------- | :------------------------------------------------------------------------------------------------------------------------------ |
| 31  | Hộp xác nhận hành động phá huỷ | modal       | Bắt buộc cho: đổi vai trò, khoá tài khoản, xoá game, xoá bình luận, thu hồi quyền. Nêu rõ hệ quả, không chỉ hỏi "có chắc không" |
| 32  | Thông báo kết quả              | toast       | Thành công, hoặc thất bại kèm lý do                                                                                             |
| 33  | Skeleton khi tải               | placeholder | Cho mọi bảng và biểu đồ                                                                                                         |

## 4. Trạng thái màn hình

| Trạng thái               | Khi nào                            | Hiển thị gì                                                                                                      |
| :----------------------- | :--------------------------------- | :--------------------------------------------------------------------------------------------------------------- |
| Đang tải lần đầu         | Chưa có dữ liệu tab                | Skeleton theo hình dạng bảng hoặc biểu đồ của tab đó, không dùng spinner giữa màn                                |
| Đang tải trang tiếp      | Đổi trang, đổi bộ lọc              | Giữ dữ liệu cũ, làm mờ và khoá tương tác trong bảng                                                              |
| Rỗng                     | Bộ lọc không ra kết quả            | Nêu bộ lọc hiện tại và cách xoá bộ lọc. Không hiển thị bảng trống không lời                                      |
| Rỗng lần đầu             | Chưa có dữ liệu nào trong hệ thống | Khác với trạng thái trên: nêu cách tạo dữ liệu đầu tiên                                                          |
| Lỗi mạng                 | Request thất bại                   | Thông báo trong đúng panel bị lỗi, kèm nút thử lại. Không làm sập cả màn                                         |
| Đang thực hiện hành động | Mutation đang bay                  | Khoá đúng nút vừa bấm, không khoá cả bảng                                                                        |
| Không có quyền           | Thiếu quyền `FUNCTION:ACTION`      | Ẩn hành động không được phép; nếu vào trực tiếp bằng URL thì hiện thông báo từ chối. Server vẫn là nơi chặn thật |
| Audit đang ghi           | Bản ghi chưa relay xong            | Nhãn "đang ghi" trên dòng đó (#30a)                                                                              |
| Outbox tồn đọng          | Vượt ngưỡng cảnh báo               | Banner trong tab Nhật ký. Hành động admin **vẫn hoạt động** (`DEC-2026-0803-audit-outbox-async` D5)              |

## 5. API tiêu thụ

Chỉ liệt kê. Hợp đồng chi tiết ở `04-dd/api/api.md` — **không** chép request/response vào đây.

| Thao tác                   | Endpoint                            | Hợp đồng chi tiết                             |
| :------------------------- | :---------------------------------- | :-------------------------------------------- |
| Thống kê tổng quan         | `GET /admin/dashboard`              | [04-dd/api/api.md §F](../../04-dd/api/api.md) |
| Danh sách người dùng       | `GET /admin/users`                  | [§F](../../04-dd/api/api.md)                  |
| Khoá / bỏ khoá             | `PUT /admin/users/{id}/ban`         | [§F](../../04-dd/api/api.md)                  |
| Đổi vai trò                | `PUT /admin/users/{id}/role`        | [§F](../../04-dd/api/api.md)                  |
| Danh sách vai trò          | `GET /admin/roles`                  | [§F](../../04-dd/api/api.md)                  |
| Ma trận quyền của vai trò  | `GET /admin/roles/{id}/permissions` | [§F](../../04-dd/api/api.md)                  |
| Cập nhật ma trận quyền     | `PUT /admin/roles/{id}/permissions` | [§F](../../04-dd/api/api.md)                  |
| Danh sách chức năng        | `GET /admin/functions`              | [§F](../../04-dd/api/api.md)                  |
| Nhật ký hoạt động          | `GET /admin/audit-logs`             | [§F](../../04-dd/api/api.md)                  |
| Danh sách game (admin)     | `GET /admin/games`                  | [§F](../../04-dd/api/api.md)                  |
| Tải lên ROM                | `POST /admin/games/{id}/rom`        | [§F](../../04-dd/api/api.md)                  |
| Sửa thông tin game         | `PUT /admin/games/{id}`             | [§F](../../04-dd/api/api.md)                  |
| Xoá game                   | `DELETE /admin/games/{id}`          | [§F](../../04-dd/api/api.md)                  |
| Bật / tắt nổi bật          | `PUT /admin/games/{id}/featured`    | [§F](../../04-dd/api/api.md)                  |
| Bình luận bị báo cáo       | `GET /admin/comments/reported`      | [§F](../../04-dd/api/api.md)                  |
| Duyệt bình luận            | `PUT /admin/comments/{id}/approve`  | [§F](../../04-dd/api/api.md)                  |
| Xoá bình luận kèm cảnh báo | `DELETE /admin/comments/{id}`       | [§F](../../04-dd/api/api.md)                  |

## 6. Điều hướng

| Từ đâu tới                    | Đi đâu                                         | Điều kiện                                               |
| :---------------------------- | :--------------------------------------------- | :------------------------------------------------------ |
| Chip user ở màn bất kỳ        | Màn này                                        | Có quyền `ADMIN_DASHBOARD:READ`                         |
| Truy cập URL trực tiếp        | Màn này                                        | Server kiểm `@PreAuthorize`; không đủ quyền thì từ chối |
| Dòng trong "Việc cần xử lý"   | Tab tương ứng (Game / Kiểm duyệt / Phân quyền) | Đổi tab tại chỗ, không reload                           |
| Link "Nhật ký" ở tab Thống kê | Tab Nhật ký                                    | Đổi tab tại chỗ                                         |
| Đổi tab                       | Tab khác                                       | State cục bộ; tiêu đề và mô tả header đổi theo          |

## 7. Quyền truy cập

Vào màn: cần `ADMIN_DASHBOARD:READ`.

Từng hành động cần quyền riêng, và **server là nơi chặn thật** — client chỉ ẩn nút:

| Hành động                   | Quyền                                       |
| :-------------------------- | :------------------------------------------ |
| Xem danh sách người dùng    | `USER_MANAGEMENT:READ`                      |
| Đổi vai trò, khoá tài khoản | `USER_MANAGEMENT:UPDATE`                    |
| Xem, sửa game               | `GAME_CATALOG:READ` / `GAME_CATALOG:UPDATE` |
| Tải ROM, tạo game           | `GAME_CATALOG:CREATE`                       |
| Xoá game                    | `GAME_CATALOG:DELETE`                       |
| Duyệt bình luận             | `COMMENT:UPDATE`                            |
| Xoá bình luận               | `COMMENT:DELETE`                            |
| Xem ma trận quyền           | `ADMIN_DASHBOARD:READ`                      |
| Đổi ma trận quyền           | `ADMIN_DASHBOARD:UPDATE`                    |
| Xem nhật ký                 | `AUDIT_LOG:READ`                            |

Cơ chế RBAC: `03-bd/security/`. Route dùng đường dẫn tuỳ chỉnh từ biến môi trường như lớp bổ sung —
**không** phải cơ chế bảo vệ (`DEC-2026-0803-admin-route-defense-in-depth`).

## 8. Chưa chốt

| Mục                                                                                                 | Ai quyết                            |
| :-------------------------------------------------------------------------------------------------- | :---------------------------------- |
| Xoá game thì save state của người chơi xử lý thế nào — quyết định này đổi nội dung hộp xác nhận #31 | Chủ nhà                             |
| Thư viện biểu đồ cho #10 — `05-coding/frontend` chưa có dependency biểu đồ nào                      | Chốt khi viết DD                    |
| Ngưỡng tồn đọng outbox để hiện banner ở #30/§4                                                      | Quyết khi viết `03-bd/architecture` |
