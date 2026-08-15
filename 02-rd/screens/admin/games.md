# Trang Quản Lý Game và ROM (Admin Games)

> Tách 2026-08-13 từ `admin_dashboard.md` cũ §3.3 — file gộp 6 tab, đã xoá sau khi tách. Yêu cầu chung của khu vực admin ở
> `admin_shell.md`; yêu cầu chung mọi màn ở `02-rd/screens/README.md` §3.

---

## 1. Cần hiển thị

Danh sách game **phân trang từ server**, mỗi dòng xem được: hệ máy, trạng thái ROM, lượt chơi, cờ "nổi bật".

## 2. Hành động

**Tải lên ROM** · **sửa thông tin game** · **xoá game** · **khôi phục game** · **bật/tắt nổi bật**.

Khi tạo hoặc sửa game, hệ máy **chọn từ danh mục `catalog.systems`** (`DEC-2026-0813-systems-dynamic-catalog`),
không phải gõ tay. Phần mở rộng ROM hợp lệ lấy theo bản ghi hệ máy — chọn hệ máy `nes` thì không nhận `.gba`.

**Bản ghi game tạo được trước khi có ROM.** Khi đó phía người chơi thấy nút "Chơi ngay" vô hiệu hoá kèm lý do
(`user/game_detail.md` §3), không phải lỗi.

## 3. Xoá game là soft-delete, không xoá cứng

Theo `DEC-2026-0805-game-soft-delete-retention`:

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

Phía người chơi: xem `02-rd/screens/user/favorites_history.md` §3.

## 4. Hệ máy dùng engine đặc biệt

Ba engine (`DEC-2026-0813-three-play-engines`) ảnh hưởng trang này:

| Engine | Hệ quả khi quản lý game |
| :--- | :--- |
| `libretro` | Bình thường |
| `flash` | Game hệ máy này **không có save state** — bước 1 của xác nhận xoá không có số save state để hiện, phải nói rõ thay vì hiện số 0 trông như chưa ai chơi |
| `j2me` | ROM là `.jar`, không phải file ROM console |

## 5. Vòng đời game — chốt 2026-08-13

`DEC-2026-0813-game-draft-publish`.

| Trạng thái | Nghĩa | Phía người chơi |
| :--- | :--- | :--- |
| **Nháp** | Bản ghi đã tạo, đang nhập liệu, có thể chưa có ROM | **Không xuất hiện ở bất kỳ đâu** — không trong kho game, không tìm ra, URL trực tiếp trả 404 |
| **Đã publish** | Admin chủ động bấm publish | Hiện bình thường |
| **Tạm ngưng** (soft-delete) | §3 | Hiện ở Yêu thích / Lịch sử, không mở được |

- **Có ROM không tự thành publish.** Ranh giới do người quyết, không do dữ liệu: một game đủ file nhưng mô
  tả còn dở vẫn chưa nên lộ ra ngoài.
- **Publish là điều kiện có ROM.** Game chưa có ROM thì nút publish vô hiệu hoá kèm lý do — trạng thái "đã
  publish mà bấm chơi thì lỗi" là thứ trang này phải chặn từ đầu, khác hẳn trường hợp bản ghi nháp ở §2.
- **Gỡ publish về nháp được**, và đó **không phải** soft-delete: không đụng tới save state, không có 30 ngày
  retention. Hai việc khác nhau, đừng gộp nút.
- **Chỉ `ROLE_ADMIN` tải lên ROM** ở Phase 1. Không có vai trò biên tập viên riêng — thêm vai trò thì làm
  được ngay ở `permissions.md` §4 mà không sửa code.
