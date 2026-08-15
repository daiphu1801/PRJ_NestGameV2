# Màn Yêu Thích & Lịch Sử Chơi (Favorites & History)

Đặc tả **yêu cầu** cho khu vực cá nhân của người chơi: danh sách game đã thích và nhật ký game đã chơi.

> **Cập nhật 2026-08-13 (đợt 4).** Chốt **một route hai tab** thay vì để ngỏ, bổ sung phân trang, hành vi
> nút "Chơi tiếp", múi giờ của mốc thời gian, và **chốt cách tính tổng thời gian sau khi game bị purge**
> (mục treo từ 2026-08-05). Sửa bộ lọc hệ máy vốn còn liệt kê cứng ba hệ máy — hệ máy là danh mục động
> (`DEC-2026-0813-systems-dynamic-catalog`).
>
> Yêu cầu chung (trạng thái, i18n, thiết bị, hiệu năng) ở `02-rd/screens/README.md` §3.

---

## 1. Một route, hai tab

Chốt: **`/library`** với hai tab, tab đang mở nằm trong URL — `?tab=favorites` (mặc định) và `?tab=history`.
`DEC-2026-0813-favorites-history-one-route`.

Vì sao không tách hai route:

- Hai tab **cùng một câu hỏi** của người dùng ("game của tôi ở đâu"), cùng thẻ game, cùng bộ lọc. Tách ra là
  bắt họ nhớ hai đường dẫn cho một việc.
- Header chỉ có **một** mục "Yêu thích" (`shared/app_shell.md` §1); hai route thì phải thêm mục thứ hai hoặc
  giấu một cái đi.
- Tab nằm trong URL nên vẫn **chia sẻ và tải lại được** đúng chỗ đang xem — thứ duy nhất mà hai route riêng
  làm tốt hơn thì cách này cũng có.

Trang **cần đăng nhập**. Khách vào thì gặp 401 kèm lời mời đăng nhập giữ đường quay lại
(`shared/error_pages.md` §2), không phải trang rỗng.

---

## 2. Tab Yêu thích

- **Bố cục:** lưới thẻ game, dùng lại thẻ của trang chủ (`home_discovery.md` §2) — không thiết kế biến thể.
- **Bộ lọc hệ máy** đọc **động** từ `catalog.systems`, chỉ hiện những hệ máy người dùng thực sự có game
  trong danh sách. Bản cũ liệt kê cứng "NES, GBA, J2ME" — sai từ khi hệ máy thành danh mục động.
- **Sắp xếp:** mới thích nhất lên trước (mặc định) · tên A-Z · lượt chơi.
- **Phân trang từ server**, **24 game mỗi trang**, cùng khuôn với trang chủ.
- **Nút "Bỏ thích"** ở góc thẻ. Dùng **Optimistic Update** — ẩn thẻ ngay, không đợi API. Thất bại thì **trả
  thẻ về chỗ cũ kèm thông báo**; không im lặng, vì người dùng đã thấy nó biến mất.
- **Bỏ thích không cần xác nhận** (khác luật hành động phá huỷ ở `README.md` §3.1): nó hoàn tác được bằng
  đúng một cú bấm ở màn game, và không mất dữ liệu nào.

---

## 3. Tab Lịch sử chơi

- **Bố cục:** danh sách theo dòng, nhóm theo mốc thời gian (Hôm nay · Hôm qua · Tuần này · Cũ hơn).
- **Mỗi dòng:** ảnh bìa nhỏ, tên game (font `Orbitron`), **lần chơi gần nhất**, **tổng thời gian đã chơi**
  game đó, nút "Chơi tiếp".
- **Một game một dòng**, gộp mọi phiên — không liệt kê từng phiên rời rạc. Người dùng muốn biết "tôi đã chơi
  game gì", không phải nhật ký từng lần mở.
- **Phân trang từ server**, **20 dòng mỗi trang**.

### 3.1 Múi giờ của mốc thời gian

Server trả mốc thời gian dạng UTC; màn hình quy đổi và nhóm theo **múi giờ của trình duyệt người dùng**,
định dạng qua `Intl.*` theo locale (`README.md` §3.2).

Đây là ràng buộc bắt buộc chứ không phải chi tiết: nhóm theo giờ server thì một người chơi lúc 23h sẽ thấy
phiên của mình nằm ở "Hôm qua", và không cách nào giải thích được.

### 3.2 Nút "Chơi tiếp"

- Mở `user/game_playroom.md` của game đó.
- **Không tự nạp save state.** Game khởi động từ đầu; nếu người dùng có slot đã lưu thì màn chơi gợi ý mở
  modal Load (`game_playroom.md` §2). Tự nạp slot mới nhất là đoán ý người dùng ở chỗ họ có thể đang muốn
  chơi lại từ đầu, và không có nút hoàn tác.
- Game đã bị soft-delete: nút **vô hiệu hoá** (§4).

---

## 4. Game đã bị quản trị viên ngưng phát hành

Bổ sung 2026-08-05 theo `DEC-2026-0805-game-soft-delete-retention`.

Khi quản trị viên xoá một game, đó là **soft-delete**. Game đó **vẫn hiển thị** trong cả Yêu thích và
Lịch sử của người chơi, nhưng:

*  Ở trạng thái **disabled** — không mở được, nút "Chơi tiếp" không khả dụng.
*  Kèm **badge "Game tạm ngưng phát hành"**.
*  **Dữ liệu và save state của người chơi được bảo toàn 30 ngày.** Nếu quản trị viên khôi phục game
   trong thời gian đó, mọi thứ hoạt động lại bình thường — tiến trình chơi không mất.

Không âm thầm xoá dòng khỏi danh sách. Người chơi đã bỏ hàng chục giờ vào game đó; để nó biến mất không
lời nào là làm họ tưởng mất dữ liệu.

Ảnh bìa (thumbnail) đã bị dọn khỏi S3 ngay khi soft-delete, nên dòng này hiển thị **ảnh giữ chỗ**, không
phải ảnh lỗi.

### 4.1 Sau khi hết 30 ngày

Chốt 2026-08-05: dòng game **biến mất hẳn** khỏi cả Yêu thích và Lịch sử. Không giữ lại bản ghi rỗng,
không đổi badge sang trạng thái khác. Badge "tạm ngưng phát hành" chỉ tồn tại trong 30 ngày retention —
sau đó game không còn "tạm ngưng" nữa, nên giữ nhãn đó là nói sai.

**Biến mất khỏi hiển thị, không phải xoá bản ghi `play_history`.** Đây là phân biệt bắt buộc:

- Bản ghi trong `play_history` **giữ nguyên**. Nó là dữ liệu thống kê và đã được partition theo thời gian
  (`04-dd/jobs/jobs.md` §3); xoá dòng khỏi bảng chỉ-tăng sẽ làm sai mọi số liệu tổng hợp đã tính, và làm
  hỏng cả partition.
- Truy vấn hiển thị Yêu thích và Lịch sử **lọc bỏ** game đã purge.

### 4.2 Tổng thời gian chơi tính thế nào — chốt

Mục treo từ 2026-08-05, chốt ở đợt 4: **mọi con số hiển thị trên màn này lọc theo đúng điều kiện của danh
sách đang hiển thị.** Tổng thời gian của người chơi = tổng các dòng họ đang nhìn thấy, không tính game đã bị
purge.

Lý do chọn hướng này thay vì giữ tổng đầy đủ kèm chú thích:

- Màn này là màn **cá nhân**, không phải báo cáo thống kê. Con số ở đây tồn tại để người dùng đối chiếu với
  danh sách ngay bên dưới nó — cộng lại không ra là lỗi hiển thị dưới mắt họ, dù có chú thích.
- Không cần một dòng giải thích về chuyện admin đã gỡ game nào — thứ người chơi không cần biết và không làm
  được gì với thông tin đó.
- Số liệu đầy đủ vẫn còn nguyên trong `play_history` cho phía admin (`admin/overview.md`). **Hai màn hai
  mục đích, và cả hai đều nói rõ mình đang đếm gì** — đó mới là điều bắt buộc, không phải hai màn ra cùng
  một số.

Hệ quả: tổng thời gian của một người **có thể giảm** sau khi một game bị purge. Đây là hành vi đã chọn, cần
ghi vào DD để không ai coi là lỗi.

---

## 5. Trạng thái rỗng

Ba trạng thái rỗng khác nhau, phải khác câu chữ (`README.md` §3.1):

| Khi nào | Hiển thị |
| :--- | :--- |
| Chưa thích game nào | "Chưa có game yêu thích" + lối sang kho game |
| Chưa chơi game nào | "Chưa có lịch sử chơi" + lối sang kho game |
| Có dữ liệu nhưng bộ lọc loại hết | Trạng thái rỗng **kèm nút xoá bộ lọc** |
