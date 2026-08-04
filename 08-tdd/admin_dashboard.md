# Tiêu chí nghiệm thu — Admin Control Center

> Nguồn: `02-rd/screens/admin_dashboard.md` · `03-bd/screens/admin_dashboard.md` ·
> `03-bd/architecture/architecture.md` §3.B · `04-dd/api/api.md` §F · Cập nhật 2026-08-03
>
> Ngôn ngữ nghiệp vụ, không phải test case kỹ thuật. Test case sinh từ file này bằng skill
> `testcase-generation`. Luật dùng: `.claude/rules/tdd-mode.md`.

---

## A. Kiểm soát truy cập

| ID | Tiền điều kiện | Hành động | Kết quả mong đợi |
| :--- | :--- | :--- | :--- |
| AC-01 | Người dùng có vai trò `ROLE_USER` | Truy cập URL màn admin trực tiếp | Bị từ chối. **Server** trả lỗi phân quyền; không phụ thuộc việc client có ẩn nút hay không |
| AC-02 | Chưa đăng nhập | Truy cập URL màn admin trực tiếp | Bị từ chối, chuyển về luồng đăng nhập |
| AC-03 | Admin có `ADMIN_DASHBOARD:READ`, thiếu `USER_MANAGEMENT:UPDATE` | Mở tab Người dùng | Xem được danh sách; nút đổi vai trò và khoá tài khoản **không** khả dụng |
| AC-04 | Cùng tiền điều kiện AC-03 | Gọi trực tiếp API đổi vai trò (bỏ qua UI) | **Server từ chối.** Đây là tiêu chí phân biệt bảo vệ thật với ẩn nút |
| AC-05 | Biết đường dẫn tuỳ chỉnh của route admin, tài khoản chỉ có `ROLE_USER` | Truy cập đúng đường dẫn đó | Bị từ chối. Biết đường dẫn **không** đem lại quyền truy cập nào |
| AC-06 | Mã nguồn đã build | Tìm giá trị đường dẫn admin trong repository | Không tìm thấy giá trị thật trong git; chỉ có placeholder trong `.env.example` |

## B. Quản lý người dùng

| ID | Tiền điều kiện | Hành động | Kết quả mong đợi |
| :--- | :--- | :--- | :--- |
| AC-07 | Hệ thống có nhiều người dùng hơn một trang | Mở tab Người dùng | Chỉ tải dữ liệu của trang hiện tại; tổng số hiển thị đúng. **Không** tải toàn bộ rồi phân trang ở client |
| AC-08 | Đang ở tab Người dùng | Gõ liên tiếp nhiều ký tự vào ô tìm kiếm | Chỉ gọi tìm kiếm sau khi ngừng gõ, không gọi theo từng ký tự |
| AC-09 | Chọn một người dùng đang hoạt động | Bấm khoá tài khoản | Hiện hộp xác nhận **nêu rõ hệ quả**; chỉ thực hiện sau khi xác nhận |
| AC-10 | Tiếp AC-09 | Xác nhận khoá | Trạng thái người dùng chuyển sang bị khoá; sinh bản ghi Audit Log; hiện thông báo kết quả |
| AC-11 | Tiếp AC-09 | Huỷ hộp xác nhận | Không có gì thay đổi; **không** sinh Audit Log |
| AC-12 | Người dùng đang bị khoá | Đăng nhập bằng tài khoản đó | Bị từ chối |
| AC-13 | Chọn một người dùng | Đổi vai trò và xác nhận | Vai trò cập nhật; sinh Audit Log ghi cả vai trò cũ và vai trò mới |
| AC-14 | Bộ lọc cho ra 0 kết quả | Quan sát vùng dữ liệu | Hiện trạng thái rỗng **nêu bộ lọc hiện tại** và cách xoá bộ lọc; không phải bảng trống không lời |

## C. Quản lý Game và ROM

| ID | Tiền điều kiện | Hành động | Kết quả mong đợi |
| :--- | :--- | :--- | :--- |
| AC-15 | Đang ở tab Game | Bật cờ "nổi bật" cho một game | Cập nhật ngay, **không** cần hộp xác nhận (hành động đảo được); sinh Audit Log |
| AC-16 | Chọn một game đang có save state của nhiều người dùng | Bấm xoá game | Bước 1 hiện **thống kê ảnh hưởng**: số save state và số người dùng liên quan, lấy từ dữ liệu thật chứ không phải chữ chung |
| AC-16a | Tiếp AC-16 | Quan sát bước 2 | Yêu cầu gõ lại **slug hoặc ID** của game. Gõ đúng tên tiếng Việt có dấu **không** được chấp nhận thay thế |
| AC-16b | Tiếp AC-16a | Gõ sai slug rồi bấm xác nhận | Bị từ chối, game không bị xoá, không sinh Audit Log |
| AC-17 | Tiếp AC-16a | Gõ đúng slug và xác nhận | Game chuyển **soft-delete** (không xoá cứng); sinh Audit Log; phát `GameSoftDeletedEvent` |
| AC-17a | Sau AC-17, chờ worker xử lý event | Kiểm tra S3 | **ROM và thumbnail đã bị dọn.** File save state của người chơi **vẫn còn** |
| AC-17b | Sau AC-17 | Gọi `POST /admin/games/{id}/restore` trong vòng 30 ngày | Game hoạt động lại; **save state của người chơi còn nguyên**; sinh Audit Log. ROM ở trạng thái thiếu, phải upload lại |
| AC-17c | Game soft-delete đã quá 30 ngày, job retention đã chạy | Gọi `restore` | **Bị từ chối kèm lý do.** Không được im lặng khôi phục một game mà save state đã bị dọn |
| AC-17d | Game soft-delete, chưa tới 30 ngày | Chạy job retention | Game đó **không** bị chọn; `SaveStatePurgeEvent` không phát |
| AC-17e | Game đã purge (quá 30 ngày), người chơi từng chơi game đó | Người chơi mở Yêu thích và Lịch sử | Game **không còn xuất hiện** ở cả hai danh sách. Không có dòng rỗng, không có badge nào |
| AC-17f | Tiếp AC-17e | Kiểm tra bảng `play_history` | Bản ghi lịch sử **vẫn còn trong DB**. Việc biến mất là lọc ở tầng hiển thị, không phải xoá dữ liệu thống kê |
| AC-18 | Có file ROM hợp lệ | Tải lên cho một game | Tải thành công; ROM lưu ở bucket private, **không** commit vào git; sinh Audit Log |
| AC-19 | Có file vượt giới hạn dung lượng hoặc sai định dạng | Tải lên | Bị từ chối kèm lý do cụ thể (giới hạn là bao nhiêu, định dạng nào được phép) |
| AC-20 | Đang tải ROM lên | Quan sát UI | Chỉ khoá thao tác tải lên của đúng game đó; các dòng khác trong bảng vẫn dùng được |

## D. Kiểm duyệt bình luận

| ID | Tiền điều kiện | Hành động | Kết quả mong đợi |
| :--- | :--- | :--- | :--- |
| AC-21 | Có bình luận bị báo cáo | Mở tab Kiểm duyệt | Thấy nội dung đầy đủ, người viết, game liên quan, lý do báo cáo và **số lần** bị báo cáo |
| AC-22 | Chọn một bình luận bị báo cáo | Bấm duyệt | Bình luận được giữ; các báo cáo liên quan đóng lại; bình luận rời khỏi danh sách chờ; sinh Audit Log |
| AC-23 | Chọn một bình luận bị báo cáo | Bấm xoá kèm cảnh báo | Hiện hộp xác nhận; sau khi xác nhận thì bình luận bị xoá, người viết nhận cảnh báo, sinh Audit Log |
| AC-24 | Nội dung bình luận chứa mã HTML hoặc script | Mở tab Kiểm duyệt | Nội dung hiển thị dạng văn bản thuần, **không** thực thi. Bình luận bị báo cáo là dữ liệu do người dùng nhập, đây là bề mặt XSS |

## E. Cấu hình phân quyền (RBAC Matrix)

| ID | Tiền điều kiện | Hành động | Kết quả mong đợi |
| :--- | :--- | :--- | :--- |
| AC-25 | Mở tab Phân quyền | Quan sát ma trận | 8 chức năng x 4 hành động, chuyển được giữa `ROLE_USER` và `ROLE_ADMIN` |
| AC-26 | Đang xem ma trận của một vai trò | Bật một quyền | Ghi xuống database; sinh Audit Log ghi rõ vai trò, chức năng, hành động, và giá trị trước sau |
| AC-27 | Một người dùng thuộc vai trò vừa bị thu hồi quyền | Người dùng đó gọi chức năng tương ứng | Bị từ chối, không cần đăng nhập lại |
| AC-28 | Admin đang đăng nhập | Thử tắt quyền khiến chính mình mất truy cập màn admin | Bị chặn kèm giải thích. Không được tạo ra tình trạng không ai vào lại được |
| AC-29 | Màn hình rộng dưới 1320px | Cuộn ngang ma trận | Cột tên chức năng **vẫn nhìn thấy** (ghim). Trang không cuộn ngang toàn cục |

## F. Nhật ký hệ thống và độ trễ audit

| ID | Tiền điều kiện | Hành động | Kết quả mong đợi |
| :--- | :--- | :--- | :--- |
| AC-30 | Vừa thực hiện một hành động admin | Mở tab Nhật ký ngay | Thấy bản ghi tương ứng, mang nhãn **"đang ghi"** nếu relay chưa xử lý xong |
| AC-31 | Tiếp AC-30 | Chờ relay xử lý xong rồi tải lại | Nhãn "đang ghi" mất; bản ghi hiển thị bình thường với đủ thông tin |
| AC-32 | Relay outbox bị dừng | Thực hiện một hành động admin | **Hành động vẫn thành công.** Không bị chặn vì audit chưa ghi được |
| AC-33 | Tiếp AC-32 | Khởi động lại relay | Bản ghi audit xuất hiện đầy đủ, **không mất**. Đây là tiêu chí chứng minh outbox ghi cùng transaction |
| AC-34 | Relay xử lý lại cùng một dòng outbox (mô phỏng crash giữa chừng) | Quan sát bảng nhật ký | Chỉ có **một** bản ghi audit, không nhân đôi |
| AC-35 | Dòng `PENDING` cũ nhất kẹt **quá 5 phút** | Mở **bất kỳ** tab | Chỉ số Outbox trong khối "Tình trạng hệ thống" ở sidebar báo cảnh báo — thấy được **không cần** mở tab Nhật ký. Hành động admin **vẫn dùng được** |
| AC-35a | Tiếp AC-35 | Mở tab Nhật ký | Banner chi tiết liệt kê event kẹt |
| AC-35b | Tổng số dòng `PENDING` vượt **500** dù dòng cũ nhất mới kẹt 1 phút | Quan sát | Vẫn cảnh báo — hai điều kiện là **OR**, không phải AND |
| AC-35c | Chỉ có **499** dòng `PENDING`, nhưng dòng cũ nhất kẹt **3 tiếng** | Quan sát | **Vẫn cảnh báo.** Đây là ca mà điều kiện chỉ-đếm-số-lượng sẽ bỏ sót |
| AC-35d | Một event hết 5 lần retry và chuyển `FAILED` | Quan sát log và UI | Log mức **ERROR** (không phải WARN); cảnh báo hiện ở cả hai kênh |
| AC-36 | Có nhiều bản ghi nhật ký | Mở tab Nhật ký | Mới nhất lên trên; phân trang từ server |
| AC-37 | Mở tab Nhật ký | Lọc theo admin, theo loại hành động, theo khoảng thời gian | Kết quả đúng theo từng bộ lọc và theo tổ hợp bộ lọc |
| AC-38 | Một tài khoản admin đã bị xoá khỏi hệ thống | Xem bản ghi nhật ký do admin đó tạo trước đây | Vẫn đọc được tên admin tại thời điểm ghi. Audit không được mất nghĩa vì đối tượng liên quan đã bị xoá |

## G. Yêu cầu chung

| ID | Tiền điều kiện | Hành động | Kết quả mong đợi |
| :--- | :--- | :--- | :--- |
| AC-39 | Mạng chậm hoặc API lỗi | Mở một tab bất kỳ | Hiện thông báo lỗi **trong đúng panel bị lỗi** kèm nút thử lại; các panel khác vẫn hoạt động; không màn trắng |
| AC-40 | Tab đang tải lần đầu | Quan sát | Hiện skeleton theo hình dạng bảng hoặc biểu đồ của tab đó |
| AC-41 | Đổi trang hoặc đổi bộ lọc | Quan sát | Dữ liệu cũ giữ lại và làm mờ, không nhảy về skeleton |
| AC-42 | Màn hình rộng dưới 1320px | Xem mọi tab | Bảng cuộn ngang trong khung riêng; **body không cuộn ngang**; không cột nào bị cắt bỏ; không chức năng nào bị ẩn |
| AC-43 | Bất kỳ hành động phá huỷ nào | Thực hiện | Có hộp xác nhận trước, và có bản ghi Audit Log sau |
| AC-44 | Dùng bàn phím, không dùng chuột | Điều hướng 6 tab và thao tác trong bảng | Tới được mọi control; có viền focus nhìn thấy được |
| AC-45 | Bật `prefers-reduced-motion` | Mở màn admin | Hiệu ứng kính và animation nền bị tắt; nội dung vẫn đọc được bình thường |

---

## Bảng truy vết

Cập nhật khi test case được sinh và khi chạy thật.

| Nhóm | Số AC | Test case | Trạng thái |
| :--- | :---: | :--- | :--- |
| A. Kiểm soát truy cập | 6 | *(chưa sinh)* | chưa chạy |
| B. Quản lý người dùng | 8 | *(chưa sinh)* | chưa chạy |
| C. Game và ROM | 6 | *(chưa sinh)* | chưa chạy |
| D. Kiểm duyệt | 4 | *(chưa sinh)* | chưa chạy |
| E. Phân quyền | 5 | *(chưa sinh)* | chưa chạy |
| F. Nhật ký và audit | 9 | *(chưa sinh)* | chưa chạy |
| G. Yêu cầu chung | 7 | *(chưa sinh)* | chưa chạy |
| **Tổng** | **45** | | |

## Chưa phủ được

| Mục | Vì sao |
| :--- | :--- |
| Gửi cảnh báo ra ngoài (Email/Slack/Telegram) | Phase 2. Phase 1 chỉ có `AlertNotificationService` dạng interface ngỏ, chưa thi công phần gửi — không có gì để nghiệm thu |
| Tổng thời gian đã chơi trên màn Yêu thích/Lịch sử có lọc theo game đã purge hay không | Quyết khi viết DD màn `favorites_history`. AC-17e chỉ phủ việc dòng game biến mất, chưa phủ con số tổng — nếu tổng không lọc thì nó sẽ không bằng tổng các dòng đang thấy |

**Đã đóng 2026-08-05, cả ba mục trước đó viết lỏng tới mức không kiểm được:**

| Trước | Giờ |
| :--- | :--- |
| Hệ quả xoá game với save state | AC-16 đến AC-17f (10 tiêu chí) |
| Con số ngưỡng tồn đọng outbox | AC-35 đến AC-35d (5 tiêu chí) |
| Trạng thái sau purge | AC-17e, AC-17f |
