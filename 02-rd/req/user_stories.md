# User Story & Tiêu Chí Chấp Nhận (Phase 1)

`req.md` liệt kê **tính năng**; file này diễn đạt cùng phạm vi đó thành **việc người dùng cần làm được** và
điều kiện để coi là làm được. Đây là đầu vào để viết test và để nghiệm thu.

> Tạo 2026-08-13 (đợt rà RD lần 4). Phạm vi bám đúng `02-rd/req/scope.md` §2 — không có story nào cho phần
> đã hoãn ở §3.
>
> **Quan hệ với `08-tdd/`:** file này ở tầng RD, viết theo ngôn ngữ nghiệp vụ, một AC là một câu.
> `08-tdd/<module>.md` là bộ tiêu chí nghiệm thu chi tiết (`AC-nn` dạng Precondition / Action / Expected
> result), viết **cùng lúc với DD của module đó** (`.claude/rules/tdd-mode.md`). Hiện `08-tdd/` mới có
> `admin_dashboard.md` — phần còn lại viết dần theo từng slice, không viết trước hàng loạt.
>
> Ký hiệu: **Cho** (bối cảnh) · **Khi** (hành động) · **Thì** (kết quả) — Given/When/Then.

---

## 1. Xác thực và tài khoản (`iam`)

**US-01 · Đăng ký bằng email.** Là **khách**, tôi muốn tạo tài khoản bằng email và mật khẩu, để lưu được
tiến trình chơi.
- Cho email chưa có trong hệ thống, **Khi** gửi form hợp lệ, **Thì** hệ thống gửi OTP 6 số và chuyển sang
  bước nhập mã.
- Cho mã OTP đúng còn hạn, **Khi** nhập, **Thì** tài khoản dùng được và người dùng đăng nhập luôn.
- Cho mật khẩu dưới 8 ký tự hoặc quá 72 byte, **Khi** gửi, **Thì** bị từ chối kèm lý do cụ thể.
- `user/auth_modal.md` §2, §3

**US-02 · Xác thực OTP có giới hạn.** Là **hệ thống**, tôi cần giới hạn số lần thử mã, để chặn dò mã.
- Cho đã nhập sai 2 lần, **Khi** nhập sai lần 3, **Thì** mã bị huỷ và luồng quay về bước nhập email.
- Cho mã quá 5 phút, **Khi** nhập, **Thì** báo **hết hạn** (khác câu "mã sai") kèm nút gửi lại.
- Cho vừa gửi mã, **Khi** bấm gửi lại trong 60 giây, **Thì** nút vẫn khoá kèm đồng hồ đếm.

**US-03 · Đăng nhập.** Là **người dùng**, tôi muốn đăng nhập bằng email và mật khẩu, để vào tài khoản của
mình.
- Cho sai email **hoặc** sai mật khẩu, **Khi** gửi, **Thì** nhận **một câu chung**, không lộ trường nào sai.
- Cho tài khoản bị khoá, **Khi** đăng nhập đúng mật khẩu, **Thì** thấy thông báo bị khoá **kèm lý do**.
- Cho sai 5 lần trong 15 phút với cùng email, **Khi** thử tiếp, **Thì** bị chặn kèm thời gian chờ còn lại.

**US-04 · Đăng nhập bằng Google.** Là **khách**, tôi muốn vào bằng tài khoản Google, để không phải nhớ thêm
mật khẩu.
- Cho email Google chưa có trong hệ thống, **Khi** đăng nhập, **Thì** tài khoản được tạo và vào thẳng, không
  cần OTP.
- Cho email đó **đã đăng ký bằng mật khẩu**, **Khi** đăng nhập Google, **Thì** bị từ chối (409) kèm khối
  hướng dẫn và nút chuyển sang form đăng nhập điền sẵn email.
- `user/auth_modal.md` §5

**US-05 · Quên mật khẩu.** Là **người dùng quên mật khẩu**, tôi muốn đặt lại mật khẩu qua email, để lấy lại
tài khoản.
- Cho email bất kỳ (tồn tại hay không), **Khi** gửi yêu cầu, **Thì** nhận **cùng một câu trả lời**.
- Cho đặt mật khẩu mới thành công, **Khi** hoàn tất, **Thì** mọi thiết bị khác bị đăng xuất và màn hình nói
  rõ điều đó.

**US-06 · Đổi mật khẩu và quản lý phiên.** Là **người dùng**, tôi muốn đổi mật khẩu và xem thiết bị đang
đăng nhập, để tự xử lý khi nghi bị chiếm tài khoản.
- Cho không nhập đúng mật khẩu hiện tại, **Khi** gửi, **Thì** từ chối.
- Cho đang có 3 phiên, **Khi** bấm đăng xuất một thiết bị, **Thì** phiên đó mất hiệu lực ngay, phiên hiện
  tại giữ nguyên.
- `user/profile_settings.md` §3

**US-07 · Liên kết và gỡ liên kết Google.** Là **người dùng**, tôi muốn tự quản lý cách đăng nhập của mình.
- Cho tài khoản chỉ có Google và **chưa đặt mật khẩu**, **Khi** mở khối tài khoản liên kết, **Thì** nút Gỡ
  liên kết vô hiệu hoá kèm lý do và lối sang đặt mật khẩu.
- Cho liên kết hoặc gỡ thành công, **Khi** hoàn tất, **Thì** hệ thống gửi email báo cho chủ tài khoản.

**US-08 · Hồ sơ cá nhân.** Là **người dùng**, tôi muốn đổi avatar, tên, Bio và ngôn ngữ, để hồ sơ đúng ý
mình.
- Cho file ảnh quá 2 MB hoặc định dạng `svg`, **Khi** chọn, **Thì** bị từ chối **trước khi upload** kèm lý
  do.
- Cho vừa đổi tên người dùng, **Khi** đổi lại trong 30 ngày, **Thì** bị chặn kèm ngày đổi được tiếp theo.
- Cho đổi ngôn ngữ ưa thích, **Khi** lưu, **Thì** giao diện đổi ngay và email hệ thống gửi sau đó theo ngôn
  ngữ mới.

---

## 2. Khám phá kho game (`catalog`)

**US-09 · Duyệt trang chủ.** Là **khách**, tôi muốn thấy game nổi bật và game xu hướng ngay khi vào, để biết
chơi gì.
- Cho chưa đăng nhập, **Khi** mở trang chủ, **Thì** thấy đủ hero, lưới game và hai bảng xếp hạng; riêng ô
  "Lịch sử gần đây" thành lời mời đăng nhập (không bị ẩn).
- Cho không có game nào được đánh dấu Nổi bật, **Khi** mở trang chủ, **Thì** khối hero ẩn hẳn, không hiện
  khung rỗng.
- `user/home_discovery.md` §1

**US-10 · Tìm game.** Là **người dùng**, tôi muốn tìm game theo tên kể cả gõ thiếu dấu hoặc sai chính tả.
- Cho gõ "pokemon", **Khi** tìm, **Thì** ra game có dấu tương ứng.
- Cho từ khoá không khớp game nào, **Khi** tìm, **Thì** thấy danh sách **gần đúng** được ghi rõ là gần đúng,
  không phải màn trống.
- Cho gõ 1 ký tự, **Khi** dừng gõ, **Thì** chưa gọi tìm kiếm và có gợi ý nhập thêm.

**US-11 · Lọc và sắp xếp.** Là **người dùng**, tôi muốn lọc theo hệ máy, thể loại và sắp xếp, để thu hẹp lựa
chọn.
- Cho đang ở trang 3 và đổi bộ lọc, **Khi** áp dụng, **Thì** về trang 1.
- Cho đã lọc và sắp xếp, **Khi** sao chép URL sang tab khác, **Thì** thấy đúng kết quả đó.
- `user/home_discovery.md` §2.1

**US-12 · Duyệt theo hệ máy.** Là **người dùng**, tôi muốn xem danh mục hệ máy và game của từng hệ máy.
- Cho hệ máy chưa có game nào, **Khi** mở `/systems`, **Thì** vẫn thấy hệ máy đó ở trạng thái vô hiệu hoá
  kèm nhãn "chưa có game".
- Cho slug không tồn tại hoặc hệ máy đã ngưng sử dụng, **Khi** mở `/systems/{slug}`, **Thì** nhận trang 404.

**US-13 · Xem chi tiết game.** Là **người dùng**, tôi muốn xem mô tả, ảnh, đánh giá trước khi chơi.
- Cho game chạy engine `flash`, **Khi** mở màn chi tiết, **Thì** thấy cảnh báo **không lưu được tiến trình**
  trước khi bấm chơi.
- Cho game chưa có ROM, **Khi** mở màn, **Thì** nút "Chơi ngay" vô hiệu hoá kèm lý do.
- Cho game đang ở trạng thái nháp, **Khi** mở URL trực tiếp, **Thì** nhận 404.

**US-14 · Yêu thích game.** Là **người dùng**, tôi muốn đánh dấu game để tìm lại nhanh.
- Cho chưa đăng nhập, **Khi** bấm Yêu thích, **Thì** được mời đăng nhập **tại chỗ**, không rời màn.
- Cho bỏ thích thất bại ở server, **Khi** API trả lỗi, **Thì** thẻ game quay lại danh sách kèm thông báo.

**US-15 · Xem lại game đã chơi.** Là **người dùng**, tôi muốn xem game đã chơi và tổng thời gian, để chơi
tiếp.
- Cho đang ở múi giờ khác server, **Khi** xem lịch sử, **Thì** mốc "Hôm nay / Hôm qua" tính theo giờ máy
  mình.
- Cho một game đã bị gỡ quá 30 ngày, **Khi** xem lịch sử, **Thì** dòng đó biến mất và **tổng thời gian tính
  lại theo đúng các dòng đang hiển thị**.
- `user/favorites_history.md` §4.2

---

## 3. Chơi game và lưu tiến trình (`catalog`, `savestate`)

**US-16 · Chơi game trên trình duyệt.** Là **người dùng**, tôi muốn bấm là chơi được, không cài gì thêm.
- Cho đang tải ROM, **Khi** chờ, **Thì** thấy tiến độ theo phần trăm, không phải màn trắng.
- Cho trình duyệt không hỗ trợ WebAssembly, **Khi** mở màn chơi, **Thì** nhận thông báo rõ ràng, không phải
  khung đen.

**US-17 · Chơi thử không cần tài khoản.** Là **khách**, tôi muốn thử game trước khi đăng ký.
- Cho đang chơi thử, **Khi** hết 5 phút, **Thì** giả lập dừng và hiện lời mời đăng nhập **đè lên canvas**,
  không rời màn.
- Cho đang chơi thử, **Khi** bấm Save, **Thì** nút đã vô hiệu hoá sẵn kèm lý do (không mở modal rồi mới báo
  lỗi).
- Cho khách chơi xong, **Khi** phiên kết thúc, **Thì** `play_count` tăng nhưng **không** sinh `play_history`.

**US-18 · Lưu tiến trình.** Là **người dùng**, tôi muốn lưu tiến trình để hôm sau chơi tiếp.
- Cho slot đã có dữ liệu, **Khi** mở modal Save, **Thì** nhãn nút là **"Lưu đè"**, không phải "Lưu".
- Cho đang lưu, **Khi** nén và upload, **Thì** thấy tiến độ và game không rớt khung hình.
- Cho slot đang bị ghi từ tab khác, **Khi** bấm lưu, **Thì** bị chặn kèm giải thích, không ghi đè im lặng.

**US-19 · Tải lại tiến trình.** Là **người dùng**, tôi muốn nạp lại đúng chỗ đã lưu.
- Cho slot rỗng, **Khi** mở chế độ Load, **Thì** nút Tải vô hiệu hoá.
- Cho phiên chơi đã dài hơn 10 phút (URL tải file hết hạn), **Khi** bấm Load, **Thì** hệ thống tự xin URL
  mới và nạp được, không báo lỗi cho người dùng.
- `user/game_playroom.md` §1.1

**US-20 · Game Flash không có save state.** Là **người dùng**, tôi cần biết trước game nào không lưu được.
- Cho hệ máy chạy engine `flash`, **Khi** vào màn chơi, **Thì** **không thấy** nút Save/Load, thay bằng một
  dòng giải thích — không phải 5 slot rỗng.

**US-21 · Chat trong lobby.** Là **người dùng**, tôi muốn trò chuyện với người đang chơi cùng game.
- Cho vừa vào phòng, **Khi** khung chat mở, **Thì** thấy ngay **30 tin gần nhất**.
- Cho gửi quá 5 tin trong 10 giây, **Khi** gửi tiếp, **Thì** bị chặn kèm thời gian chờ.
- Cho mất kết nối STOMP, **Khi** đang mở chat, **Thì** thấy trạng thái mất kết nối, không phải phòng im lặng.

**US-22 · Rời màn chơi an toàn.** Là **người dùng**, tôi không muốn mất tiến trình vì bấm nhầm.
- Cho đã chơi được một lúc và chưa lưu, **Khi** rời màn, **Thì** có xác nhận nói rõ tiến trình chưa lưu sẽ
  mất, kèm lối mở modal Save.
- Cho mất mạng khi đang chơi, **Khi** kết nối đứt, **Thì** game vẫn chạy, chỉ chat và Save/Load bị vô hiệu
  hoá.

---

## 4. Bình luận, đánh giá, xếp hạng (`interaction`)

**US-23 · Viết bình luận.** Là **người dùng đã đăng nhập**, tôi muốn góp ý về game.
- Cho vừa gửi một bình luận, **Khi** gửi bài tiếp trong 15 giây, **Thì** bị chặn kèm thời gian chờ còn lại.
- Cho nội dung chứa thẻ HTML nguy hiểm, **Khi** gửi, **Thì** nội dung hiển thị đã được làm sạch, không thực
  thi.
- Cho chưa đăng nhập, **Khi** mở vùng bình luận, **Thì** **đọc được** toàn bộ, ô nhập thay bằng lời mời đăng
  nhập.

**US-24 · Đánh giá sao.** Là **người dùng**, tôi muốn chấm điểm game.
- Cho đã đánh giá game này, **Khi** chọn số sao khác, **Thì** bản đánh giá cũ được **sửa**, không tạo thêm.
- Cho điểm trung bình tính bất đồng bộ, **Khi** vừa đánh giá, **Thì** màn hình nói rõ "đang cập nhật", không
  hiện số cũ như số mới.

**US-25 · Xoá bình luận của mình.** Là **người dùng**, tôi muốn gỡ bình luận đã viết.
- Cho là chủ bình luận, **Khi** bấm Xoá, **Thì** có bước xác nhận rồi bình luận biến mất.
- Cho không phải chủ và không phải admin, **Khi** gọi API xoá trực tiếp, **Thì** server từ chối (ẩn nút ở
  giao diện không phải là biện pháp chặn).

**US-26 · Không có nút báo cáo.** Là **người dùng**, tôi không thấy và không cần luồng báo cáo nội dung.
- Cho đang xem bình luận của người khác, **Khi** tìm, **Thì** **không có** nút "báo cáo" ở bất kỳ đâu.

**US-27 · Xem bảng xếp hạng.** Là **khách**, tôi muốn biết game nào đang hot và ai chơi nhiều nhất tuần.
- Cho đang ở trang chủ, **Khi** xem, **Thì** thấy **hai khối riêng** với hai tiêu chí khác nhau, nhãn nói rõ
  từng khối đếm gì.
- Cho một người chỉ chơi ở chế độ khách, **Khi** tính xếp hạng người chơi, **Thì** thời gian đó **không** được
  tính.

**US-28 · Badge danh hiệu.** Là **người dùng**, tôi muốn biết ai là admin và ai là người chơi hàng đầu.
- Cho người viết thuộc top 10 tuần, **Khi** hiển thị bình luận, **Thì** có badge **Top Player**; sang tuần
  sau không còn trong top thì badge mất.
- Cho tên người dùng hiển thị bất kỳ đâu, **Khi** bấm vào, **Thì** **không** có trang hồ sơ nào mở ra (Phase
  1 không có hồ sơ công khai).

---

## 5. Quản trị (`iam`, `catalog`, `interaction`)

**US-29 · Nắm tình hình hệ thống.** Là **admin**, tôi muốn nhìn một lần là biết có việc gì cần làm.
- Cho mở trang thống kê, **Khi** xem thẻ KPI, **Thì** mỗi thẻ ghi rõ nguồn số liệu (`play_count` hay
  `play_history`).
- Cho có game thiếu ROM hoặc Outbox tồn đọng, **Khi** xem, **Thì** danh sách "việc cần xử lý" dẫn thẳng sang
  đúng trang xử lý.

**US-30 · Quản lý người dùng.** Là **admin**, tôi muốn khoá tài khoản vi phạm.
- Cho khoá một tài khoản, **Khi** không nhập lý do, **Thì** không khoá được.
- Cho người bị khoá, **Khi** họ đăng nhập, **Thì** thấy thông báo bị khoá kèm lý do.
- Cho chính tài khoản admin đang đăng nhập, **Khi** thử tự khoá hoặc tự hạ vai trò, **Thì** bị chặn.

**US-31 · Quản lý game và ROM.** Là **admin**, tôi muốn thêm game mới vào kho.
- Cho hệ máy `nes`, **Khi** tải lên file `.gba`, **Thì** bị từ chối theo phần mở rộng khai ở bản ghi hệ máy.
- Cho game chưa có ROM, **Khi** bấm publish, **Thì** bị chặn kèm lý do.
- Cho game đang publish, **Khi** gỡ về nháp, **Thì** save state của người chơi **không** bị đụng tới.

**US-32 · Xoá game an toàn.** Là **admin**, tôi muốn gỡ game mà không làm mất dữ liệu người chơi.
- Cho xoá một game, **Khi** xác nhận bước 1, **Thì** thấy số save state và số người dùng bị ảnh hưởng.
- Cho đã xoá, **Khi** người chơi mở Yêu thích, **Thì** game vẫn hiện với badge "tạm ngưng phát hành", không
  biến mất.
- Cho khôi phục trong 30 ngày, **Khi** admin khôi phục, **Thì** save state của người chơi còn nguyên.

**US-33 · Quản lý danh mục.** Là **admin**, tôi muốn tự thêm hệ máy và thể loại.
- Cho thêm hệ máy mới, **Khi** lưu, **Thì** nó xuất hiện ngay ở bộ lọc và `/systems` mà không cần deploy.
- Cho hệ máy đang có game, **Khi** bấm xoá, **Thì** bị chặn; chỉ **ngưng sử dụng** được.
- Cho hệ máy có tên `vi` mà thiếu `en`, **Khi** xem danh sách, **Thì** trang chỉ ra chỗ thiếu bản dịch.

**US-34 · Kiểm duyệt nội dung.** Là **admin**, tôi muốn tìm và xoá nội dung vi phạm.
- Cho mở trang kiểm duyệt, **Khi** xem, **Thì** thấy **toàn bộ** bình luận và đánh giá, mới nhất trước.
- Cho tìm theo người viết hoặc theo game, **Khi** lọc, **Thì** thu hẹp được danh sách (đây là công cụ làm
  việc chính, không phải tiện ích).
- Cho admin xoá một bình luận, **Khi** hoàn tất, **Thì** người viết nhận **email** cảnh báo có trích đoạn nội
  dung và tên game.
- Cho xoá một đánh giá, **Khi** hoàn tất, **Thì** `avg_rating` của game được tính lại.

**US-35 · Phân quyền.** Là **admin**, tôi muốn cấp quyền theo vai trò.
- Cho tích một ô trên ma trận, **Khi** lưu, **Thì** quyền có hiệu lực ngay và sinh Audit Log.
- Cho một vai trò đang có người dùng, **Khi** bấm xoá vai trò, **Thì** bị chặn kèm số người đang giữ.
- Cho `ROLE_USER` hoặc `ROLE_ADMIN`, **Khi** thử xoá, **Thì** bị chặn.
- Cho danh sách Function/Action, **Khi** mở giao diện, **Thì** chỉ đọc được, không thêm được.

**US-36 · Nhật ký hệ thống.** Là **admin**, tôi muốn đối chiếu ai đã làm gì.
- Cho một thao tác vừa xảy ra, **Khi** bản ghi audit chưa ghi xong, **Thì** trang hiện trạng thái **"đang
  ghi"**, không hiện dòng giả.
- Cho một bản ghi có `details`, **Khi** mở, **Thì** xem được JSON diff trước/sau ở dạng đọc được.
- Cho Outbox tồn đọng quá ngưỡng, **Khi** admin ở bất kỳ trang nào, **Thì** vẫn thấy cảnh báo ở sidebar.

---

## 6. Xuyên suốt

**US-37 · Dùng hệ thống bằng hai ngôn ngữ.** Là **người dùng**, tôi muốn xem giao diện bằng tiếng Việt hoặc
tiếng Anh.
- Cho đang ở một trang bất kỳ, **Khi** đổi ngôn ngữ ở header, **Thì** ở lại **đúng trang đó**, chỉ đổi locale
  trong URL.
- Cho API trả lỗi, **Khi** hiển thị, **Thì** thông báo lấy theo `error.code` đã dịch, không phải
  `error.message` thô.
- Cho tên hệ máy và thể loại, **Khi** đổi ngôn ngữ, **Thì** đổi theo bảng dịch trong database.

**US-38 · Gặp lỗi vẫn còn đường đi.** Là **người dùng**, tôi không muốn rơi vào ngõ cụt.
- Cho URL không tồn tại, **Khi** mở, **Thì** thấy trang 404 đúng theme, đúng ngôn ngữ, có header và lối
  thoát.
- Cho chưa đăng nhập mà vào trang cần đăng nhập, **Khi** đăng nhập xong, **Thì** quay lại đúng trang định
  vào.
- Cho mất mạng, **Khi** đang xem một trang, **Thì** thấy banner mất kết nối và **giữ nguyên** nội dung đang
  hiển thị.

**US-39 · Truy cập khu quản trị an toàn.** Là **chủ hệ thống**, tôi muốn khu admin không lộ ra ngoài.
- Cho người dùng thường đoán đúng đường dẫn admin, **Khi** truy cập, **Thì** nhận **404**, không phải 403.
- Cho gọi thẳng API admin bằng token của người dùng thường, **Khi** gọi, **Thì** server từ chối theo
  `@PreAuthorize`.

---

## 7. Cách dùng file này

- **Một story = một lát cắt dùng được**, không phải một component. Story nào không kiểm chứng được bằng thao
  tác của người dùng thì viết sai chỗ — nó thuộc BD hoặc DD.
- AC ở đây là **điều kiện nghiệm thu tối thiểu**, không phải bộ test đầy đủ. Bộ đầy đủ (bao gồm ca biên và
  dữ liệu test) sinh từ DD + `08-tdd/` bằng skill `testcase-generation`.
- Sửa `req.md` thì **soát lại file này trong cùng lần sửa**. Hai file lệch nhau là chỗ drift bắt đầu.
