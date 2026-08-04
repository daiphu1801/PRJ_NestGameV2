# Màn Hình Yêu Thích & Lịch Sử Chơi (Favorites & History)

Đặc tả các trang theo dõi lịch sử trải nghiệm cá nhân của người chơi và danh sách các tựa game được lưu trữ yêu thích.

---

## 1. Trang Danh Sách Game Yêu Thích (Favorites)

*  **Bố cục:** Lưới các thẻ game kính mỏng tương tự trang chủ nhưng tối giản hơn.
*  **Tính năng:**
    *   Hiển thị tất cả các game người dùng đã bấm thích (bắn tim).
    *   Hỗ trợ bộ lọc nhanh theo hệ máy (NES, GBA, J2ME).
    *   Nút "Bỏ thích" ngay trên góc card game. Khi bấm, áp dụng **Optimistic Update** để ẩn card đi lập tức trên UI trước khi API trả về kết quả thành công, tạo cảm giác phản hồi tức thì cực kỳ mượt mà.

---

## 2. Trang Nhật Ký Chơi Game (Play History)

*  **Bố cục:** Bảng danh sách lồng kính chia theo các mốc thời gian (Hôm nay, Hôm qua, Tuần này...).
*  **Nội dung hiển thị trên mỗi bản ghi lịch sử:**
    *   Ảnh bìa game nhỏ (Thumbnail).
    *   Tên game (font `Orbitron`).
    *   Ngày giờ chơi gần nhất.
    *   Tổng thời gian đã chơi (Ví dụ: "45 phút").
*  **Hành động nhanh:** Nút "Chơi tiếp" (Play Again) màu tím neon ở cuối mỗi dòng để mở nhanh lại game và tiếp tục trải nghiệm.

---

## 3. Game đã bị quản trị viên ngưng phát hành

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

### Sau khi hết 30 ngày

Chốt 2026-08-05: dòng game **biến mất hẳn** khỏi cả Yêu thích và Lịch sử. Không giữ lại bản ghi rỗng,
không đổi badge sang trạng thái khác. Badge "tạm ngưng phát hành" chỉ tồn tại trong 30 ngày retention —
sau đó game không còn "tạm ngưng" nữa, nên giữ nhãn đó là nói sai.

**Biến mất khỏi hiển thị, không phải xoá bản ghi `play_history`.** Đây là phân biệt bắt buộc:

- Bản ghi trong `play_history` **giữ nguyên**. Nó là dữ liệu thống kê và đã được partition theo thời gian
  (`04-dd/jobs/jobs.md` §3); xoá dòng khỏi bảng chỉ-tăng sẽ làm sai mọi số liệu tổng hợp đã tính, và làm
  hỏng cả partition.
- Truy vấn hiển thị Yêu thích và Lịch sử **lọc bỏ** game đã purge.

Hệ quả cần xử lý khi implement: nếu màn này hiển thị **tổng thời gian đã chơi** thì con số đó sẽ không
bằng tổng các dòng đang nhìn thấy. Chọn một và ghi rõ vào DD: hoặc tổng cũng lọc theo cùng điều kiện
(số nhỏ lại, khớp những gì thấy), hoặc giữ tổng đầy đủ kèm một dòng giải thích. Không để hai chỗ tính
theo hai cách.
