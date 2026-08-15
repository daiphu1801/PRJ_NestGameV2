# Màn Hình Chơi Game & Giả Lập (Game Playroom)

Màn hình này tích hợp bộ giả lập để chơi game trực tiếp trên trình duyệt, kết hợp với các công cụ lưu tiến
trình chơi (Save/Load) và phòng chat STOMP thời gian thực.

> **Cập nhật 2026-08-13.** Hai thay đổi: (1) §2 viết lại thành **modal overlay hai chế độ, mở bằng nút,
> không phím tắt** theo `DEC-2026-0813-saveload-modal-no-hotkey` — bản cũ mô tả panel nằm dưới canvas, trái
> `req.md` mục C; (2) thêm §0 về **ba engine phát** theo `DEC-2026-0813-three-play-engines`. Yêu cầu chung ở
> `02-rd/screens/README.md` §3.

---

## 0. Ba engine phát — màn này có ba nhánh, không phải một

Engine lấy theo thuộc tính của hệ máy (`req.md` mục B), không phải điều kiện rải trong code:

| Engine | Hệ máy | Save/Load | Khác biệt trên màn hình |
| :--- | :--- | :--- | :--- |
| `libretro` | 16 hệ máy console/handheld | Có, qua core | Nhánh đầy đủ: CRT overlay, save slot, chat |
| `flash` | `flash` (`.swf`) | **Không** | **Ẩn hẳn nút Save/Load** kèm một dòng giải thích tại chỗ. Không hiện 5 slot rỗng như thể lưu được |
| `j2me` | `j2me` (`.jar`) | Có, qua bridge `postMessage` | Chạy trong iframe; bridge phải chốt **origin cụ thể**, không dùng `'*'` |

Ba nhánh dùng **chung** thanh điều khiển, chung modal save/load, chung khung chat — chỉ khác phần render và
đường lấy state. Vẽ ba màn riêng là nhân ba chi phí cho mọi thay đổi sau này.

Legacy đã có đủ ba nhánh nhưng cài bằng chuỗi điều kiện `game?.system === 'flash'` rải khắp trang
(`01-legacy/.../app/games/[id]/play/page.tsx:198-235`) — không lặp lại cách đó.

---

## 1. Emulator Viewport (Vùng Giả lập CRT)

*  **Khung màn hình giả lập (Emulator Canvas Casing):**
    *   Mô phỏng một chiếc Tivi CRT cổ điển với lớp viền kính bo cong nhẹ ở 4 góc.
    *   **CRT Scanline Overlay:** Phủ một lớp giả lập quét vân màn hình CRT có thể bật/tắt linh hoạt thông qua một switch nút gạt lồng kính ở góc dưới màn hình.
    *   **Ambilight Effect:** Một div mờ lớn nằm sau canvas, tự động lấy gam màu trung bình của khung hình game đang render để phát sáng mờ ảo ra nền kính phía sau, tạo trải nghiệm điện ảnh cao cấp.

### 1.1 Nạp engine và ROM — trạng thái phải thấy được

Bổ sung 2026-08-13 (đợt 4). Đây là 5-15 giây đầu tiên của mọi lượt chơi và là chỗ dễ để màn trắng nhất.

Bốn giai đoạn, hiển thị **theo giai đoạn**, không phải một vòng xoay chung:

| Giai đoạn | Yêu cầu hiển thị |
| :--- | :--- |
| 1. Nạp core giả lập (WASM) | Nói rõ đang tải trình giả lập. Core `libretro` nặng vài MB và **được cache lại** — lượt sau phải nhanh hơn hẳn |
| 2. Lấy đường dẫn ROM | Backend cấp **Presigned URL hạn 10 phút** (`req.md` mục B). Bước này nhanh; lỗi ở đây là lỗi quyền hoặc game đã bị gỡ |
| 3. Tải ROM | **Có thanh tiến độ theo phần trăm** khi biết dung lượng. ROM arcade có thể hàng chục MB — vòng xoay không mốc làm người dùng tưởng treo |
| 4. Khởi động | Khung game xuất hiện; chỉ lúc này mới bật đồng hồ đo thời lượng (§4) |

Ba nhánh lỗi bắt buộc:

- **Presigned URL hết hạn.** URL sống 10 phút. Người mở màn rồi đi pha cà phê 15 phút mới bấm chơi sẽ gặp
  URL chết. Màn hình **tự xin URL mới rồi tải lại**, không hiện lỗi cho người dùng. Chỉ khi xin lại cũng
  thất bại mới báo lỗi. Cùng cơ chế đó áp cho **tải/lưu save state** — file state cũng đi qua presigned URL
  (`req.md` mục C), và một lượt chơi dài hơn 10 phút là chuyện bình thường.
- **Tải ROM hỏng giữa chừng** (mất mạng, đứt kết nối): cho **thử lại tại chỗ**, không đá về trang chi tiết
  game. Không tự thử lại vô hạn — tối đa 2 lần rồi hỏi người dùng.
- **Trình duyệt không chạy được engine** (không hỗ trợ WebAssembly, hoặc chặn iframe với `j2me`): nói rõ là
  trình duyệt không hỗ trợ và gợi ý trình duyệt khác. Không hiện khung đen im lặng.

**Không tải ROM trước khi người dùng thực sự vào màn chơi.** ROM là file lớn và URL có hạn; tải sẵn ở màn
chi tiết game là vừa tốn băng thông vừa làm URL hết hạn trước khi dùng.

---

## 2. Modal Lưu Tiến Trình (Save/Load State Modal)

**Một modal duy nhất, hai chế độ** (`save` và `load`), hiển thị mờ đè lên vùng chơi game. Chứa 5 slot lưu
game cá nhân của người dùng cho đầu game đang chơi.

*  **Cách mở:** hai nút **Save** và **Load** trên thanh điều khiển của màn chơi. Nút quyết định chế độ modal
   mở ra.
*  **Không gán phím tắt bàn phím.** Bản cũ của `req.md` ghi `F5` / `F8`: `F5` trùng reload của trình duyệt
   nên muốn dùng phải `preventDefault()` — nuốt một phím hệ thống ở đúng màn dễ cần reload nhất. `Escape`
   thì đã dành cho thoát fullscreen và xác nhận thoát. Chi tiết:
   `DEC-2026-0813-saveload-modal-no-hotkey`.
*  **Chọn modal, không chọn panel dưới canvas.** Panel luôn hiển thị sẽ ăn chiều cao của khung emulator trên
   desktop; modal chỉ chiếm chỗ khi cần. Đây cũng là cái legacy đã chạy được
   (`01-legacy/.../components/game/PlaySaveModal.tsx:24`).
*  **Trạng thái hiển thị của mỗi Slot:**
    *   *Trạng thái trống (`EMPTY`):* nét đứt mảnh kèm icon "+" để lưu nhanh tiến trình hiện tại.
    *   *Trạng thái đã dùng (`USED`):* ảnh chụp màn hình nhỏ (Thumbnail) lúc nhấn Save, ngày giờ lưu **định
        dạng theo locale** (`README.md` §3.2 — không hardcode `DD/MM/YYYY`), và dung lượng file đã nén.
*  **Các nút hành động trên Slot:**
    *   **Lưu đè (Save):** Ghi đè trạng thái RAM giả lập hiện tại vào slot này. Slot đã có dữ liệu thì nhãn
        phải là "Lưu đè", không phải "Lưu" — người dùng cần biết mình đang mất cái gì.
    *   **Tải lại (Load):** Nạp lại trạng thái game từ slot này. Vô hiệu hoá với slot rỗng.
    *   **Xóa (Delete):** Xóa dữ liệu slot.
    *   *UX lưu ý:* Khi nhấn giữ nút Xóa, viền slot chuyển đỏ và mờ dần trong 1.5 giây để tránh việc click
        nhầm làm mất dữ liệu của người dùng.
*  **Progress Bar trạng thái Cloud Syncing** khi đang nén / upload / download state (`req.md` mục C). Nén
   chạy trong Web Worker để không rớt FPS — yêu cầu ở màn này là **thấy được tiến độ**, không phải đứng im.
*  **Một component cho cả hai chế độ.** Legacy có hai component gần như trùng nhau (`PlaySaveModal` và
   `SaveStateModal`) và chỉ làm 3 slot (`01-legacy/.../hooks/usePlaySaveState.ts:12`). v2 làm một, 5 slot.

### 2.1 Các nhánh lỗi phải xử lý

| Tình huống | Yêu cầu hiển thị |
| :--- | :--- |
| Slot đang bị khoá (ghi đồng thời từ tab/thiết bị khác) | Nói rõ slot đang được ghi ở nơi khác, chờ rồi thử lại. Không ghi đè im lặng |
| Chưa đăng nhập (đang chơi thử) | Nút Save/Load **vô hiệu hoá** kèm lý do "cần đăng nhập để lưu tiến trình" — không mở modal rồi mới báo lỗi |
| Hệ máy chạy engine `flash` | Nút Save/Load **không hiển thị** (§0) |
| Emulator chưa sẵn sàng | Nút Save vô hiệu hoá — không có state để lấy |
| Lưu/tải thất bại | Giữ modal mở, hiện lý do, cho thử lại. Không đóng modal rồi báo lỗi ở chỗ khác |

---

## 2.2 Chơi thử cho khách chưa đăng nhập

Chốt 2026-08-13 theo `DEC-2026-0813-guest-trial-play`. Khách **chơi được**, giới hạn **5 phút mỗi lượt**.

| Yêu cầu | Chi tiết |
| :--- | :--- |
| Đồng hồ đếm ngược | Hiện thời gian còn lại trong suốt lượt chơi thử. Đặt ở chỗ thấy được nhưng **không che khung game** |
| Hết thời gian | **Dừng giả lập**, hiện lời mời đăng nhập đè lên canvas. **Không** đóng màn, không điều hướng đi — người dùng còn thấy mình đang ở game nào |
| Đăng nhập ngay tại chỗ | Mở `auth_modal` dạng modal, không rời màn. Đăng nhập xong thì chơi lại được, **nhưng tiến trình lượt thử đã mất** — phải nói trước điều này, không để người dùng tưởng chơi tiếp được |
| Save/Load | Vô hiệu hoá suốt lượt thử (§2.1) |
| Chat | Xem được lịch sử, **không gửi được** tin nhắn |
| Đo lượt chơi | Tăng `play_count`, **không** sinh bản ghi `play_history` (`req.md` mục B) |

Con số 5 phút là **chốt tạm ở mức sản phẩm**. Legacy đặt 10 giây
(`01-legacy/.../features/emulator/hooks/useTrialMode.ts:5`) — ngắn hơn cả thời gian tải ROM, không dùng lại.

---

## 3. Lobby Chat Sidebar (Phòng Chat Thời Gian Thực)

*  **Vị trí:** Cột bên phải màn hình (chiếm 25% chiều rộng).
*  **Thiết kế:** Khung kính đứng cao sát viền màn hình (`h-[calc(100vh-100px)]`).
*  **Tính năng:**
    *   Kết nối phòng chat chung của game hiện tại thông qua giao thức WebSocket (STOMP).
    *   Danh sách tin nhắn tự động cuộn xuống dưới, tên người dùng phân biệt theo vai trò bằng token màu của `ui_ux_guidelines.md` §2 (`ROLE_ADMIN` dùng tông hồng đỏ `#F43F5E`). **Màu không được là dấu hiệu duy nhất** — vai trò phải có nhãn chữ đi kèm.
    *   Nội dung chat được làm sạch bằng Jsoup Sanitizer trước khi render để ngăn chặn các cuộc tấn công XSS chèn thẻ `<script>`.
    *   Khung nhập chat cố định ở đáy sidebar, hỗ trợ bảng chọn Emoji dạng popup lồng kính.

### 3.1 Danh sách người đang trong lobby

Chốt 2026-08-13 theo `DEC-2026-0813-drop-friends-concept`. **Hệ thống không có khái niệm bạn bè** — cơ chế
trạng thái online (`user:online:{userId}`, TTL 45 giây, heartbeat 20 giây) còn lại chỉ phục vụ đúng một
việc: hiển thị **ai đang có mặt trong lobby chat của game này**. Nó nằm trong khung chat của màn này, không
phải drawer riêng ở góc màn hình như bản cũ của `req.md` mục E mô tả.

| Yêu cầu | Chi tiết |
| :--- | :--- |
| Nội dung mỗi dòng | Avatar, tên người dùng, nhãn trạng thái |
| Nhãn chữ bắt buộc | Trạng thái phải có **chữ**, không chỉ badge màu — người mù màu và trình đọc màn hình phải phân biệt được (NFR §F) |
| Độ trễ | Chuyển sang offline trễ **tối đa khoảng 45 giây** (TTL). Giao diện không hứa thời gian thực tuyệt đối |
| Mất kết nối STOMP | **Phải nhìn thấy được** — hiện "mất kết nối, đang thử lại". Danh sách đóng băng trông giống danh sách đang hoạt động, đây là chỗ dễ làm sai nhất |
| Kết nối lại | Tải lại toàn bộ danh sách, không tin state cũ trong bộ nhớ |
| Khách chưa đăng nhập | Xem được danh sách; bản thân khách **không** xuất hiện trong đó |

### 3.2 Quy tắc của khung chat

Bổ sung 2026-08-13 (đợt 4).

| Yêu cầu | Chi tiết |
| :--- | :--- |
| Lịch sử khi vào phòng | **30 tin gần nhất** hiện ngay (`req.md` mục E, Redis List TTL 24h). Không phải phòng trống rồi chờ tin mới |
| Khách chưa đăng nhập | **Đọc được, không gửi được** (§2.2). Ô nhập thay bằng lời mời đăng nhập, không ẩn hẳn khung chat |
| Giới hạn tần suất | **5 tin / 10 giây** cho một người (`req.md` mục D, phần giới hạn tần suất). Bị chặn thì nói rõ còn bao lâu |
| Độ dài tin nhắn | Tối đa **500 ký tự**, hiện số ký tự còn lại khi gần chạm ngưỡng |
| Mất kết nối STOMP | **Phải nhìn thấy được** — ô nhập vô hiệu hoá kèm "mất kết nối, đang thử lại". Chat đóng băng trông y hệt phòng vắng người |
| Kết nối lại | Tải lại 30 tin gần nhất, không ghép tiếp vào danh sách cũ. Tin gửi lúc mất mạng **không** tự gửi lại — giữ trong ô nhập để người dùng quyết |
| Tin của chính mình | Hiện ngay ở trạng thái "đang gửi", chuyển sang bình thường khi server xác nhận. Server từ chối thì đánh dấu lỗi tại tin đó |
| Hiệu năng | Chat không được làm rớt FPS của trình giả lập (`req.md` mục E). Danh sách tin phải ảo hoá khi dài |
| Thu gọn | Người chơi **đóng/mở được** khung chat; trạng thái đó ghi nhớ cho lần sau |

Nội dung chat đi qua Jsoup Sanitizer ở server trước khi broadcast; màn hình vẫn **không render HTML thô**
nhận từ kênh (`user/game_detail.md` §4.3 — cùng luật).

---

## 4. Đo lượt chơi và thời lượng

Bổ sung 2026-08-13 (đợt 4). Đây là nguồn của **hai** con số đi khắp hệ thống: `play_count` của game và
`play_history.duration_seconds` — thứ nuôi bảng xếp hạng người chơi tuần
(`DEC-2026-0813-home-two-leaderboards`). Không chốt mốc đo thì mỗi chỗ tính một kiểu.

| Câu hỏi | Chốt |
| :--- | :--- |
| Tính một lượt chơi từ lúc nào | Khi **emulator khởi động xong** (§1.1 giai đoạn 4). Không tính lúc mở màn hay lúc đang tải — tải thất bại không phải một lượt chơi |
| Đếm trùng khi tải lại trang | Cùng một người + cùng game trong **5 phút** chỉ tính **một** lượt. Không có mốc này thì `F5` mấy lần là thổi số |
| `duration_seconds` đo cái gì | **Thời gian trình giả lập thực sự chạy.** Không tính lúc tạm dừng, lúc mở modal save/load, và lúc tab bị ẩn quá **60 giây** |
| Gửi lên server lúc nào | Định kỳ trong lúc chơi **và** khi rời màn. Chỉ gửi lúc rời màn thì đóng tab đột ngột là mất trắng phiên đó |
| Trần một phiên | Tối đa **6 giờ**. Máy để quên qua đêm không được biến thành quán quân bảng xếp hạng |
| Khách chơi thử | Tăng `play_count`, **không** sinh `play_history` (§2.2, `DEC-2026-0813-guest-trial-play`) |

Hệ quả phải nhớ khi hiển thị bất kỳ đâu: **"lượt chơi" có hai cách đếm** — `play_count` gồm cả khách,
`play_history` chỉ người đăng nhập (`admin/overview.md` §3).

---

## 5. Rời màn, mất mạng, và tiến trình chưa lưu

| Tình huống | Yêu cầu |
| :--- | :--- |
| Bấm rời màn / đóng tab | **Xác nhận trước** nếu đã chơi được một lúc: nói rõ **tiến trình chưa lưu sẽ mất**, kèm lối tắt mở modal Save. Save state không tự động |
| Mất mạng khi đang chơi | Game **chạy tiếp bình thường** — emulator chạy ở client. Chỉ báo mất kết nối ở chat và vô hiệu hoá Save/Load, không dừng game và không hiện trang lỗi (`shared/error_pages.md` §4) |
| Có mạng lại | Tự nối lại chat và bật lại Save/Load, không bắt tải lại trang |
| Đang lưu thì mất mạng | Giữ modal mở, báo lỗi, cho thử lại (§2.1). **Không** báo đã lưu thành công khi chưa có xác nhận của server |
| Phiên đăng nhập hết hạn giữa lúc chơi | Làm mới token ngầm. Không làm mới được thì **không đá ra khỏi màn**: game chạy tiếp, Save/Load và chat chuyển sang cần đăng nhập lại tại chỗ |

---

## 6. Điều hướng và quyền truy cập

| Từ đâu | Điều kiện |
| :--- | :--- |
| Nút "Chơi ngay" ở `user/game_detail.md` §3 | Xem các nhánh ở màn đó |
| Nút "Chơi tiếp" ở `user/favorites_history.md` | Game chưa bị soft-delete |
| Đường dẫn trực tiếp tới màn chơi của một game | Luôn có; khách vào thì rơi vào chế độ chơi thử (§2.2) |

**Quyền truy cập:** công khai ở mức chơi thử 5 phút; chơi không giới hạn, lưu tiến trình và gửi chat cần
đăng nhập. Game đã bị soft-delete thì màn này **không mở được** — quay về `game_detail` kèm badge "tạm ngưng
phát hành" (`user/favorites_history.md` §3), không phải 404.

Đây là màn **không** cần index SEO (khác `game_detail`): nội dung của nó chỉ có nghĩa khi đang chơi.
