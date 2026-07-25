# 🎮 Màn Hình Chơi Game & Giả Lập (Game Playroom)

Màn hình này tích hợp bộ giả lập WebAssembly để chơi game trực tiếp trên trình duyệt, kết hợp với các công cụ lưu tiến trình chơi (Save/Load) và phòng chat STOMP thời gian thực.

---

## 1. Emulator Viewport (Vùng Giả lập CRT)

*   **Khung màn hình giả lập (Emulator Canvas Casing):**
    *   Mô phỏng một chiếc Tivi CRT cổ điển với lớp viền kính bo cong nhẹ ở 4 góc.
    *   **CRT Scanline Overlay:** Phủ một lớp giả lập quét vân màn hình CRT có thể bật/tắt linh hoạt thông qua một switch nút gạt lồng kính ở góc dưới màn hình.
    *   **Ambilight Effect:** Một div mờ lớn nằm sau canvas, tự động lấy gam màu trung bình của khung hình game đang render để phát sáng mờ ảo ra nền kính phía sau, tạo trải nghiệm điện ảnh cao cấp.

---

## 2. Bảng Điều Khiển Lưu Tiến Trình (Save Slots Dashboard)

Đặt ngay phía dưới màn hình chơi game, gồm 5 Slots lưu game cá nhân dạng thẻ kính nằm ngang:

*   **Trạng thái hiển thị của mỗi Slot:**
    *   *Trạng thái trống:* Hiển thị nét đứt mảnh kèm icon "+" để lưu nhanh tiến trình hiện tại.
    *   *Trạng thái sẵn sàng:* Hiển thị ảnh chụp màn hình nhỏ (Thumbnail) lúc nhấn Save, ngày giờ lưu cụ thể (`HH:mm DD/MM/YYYY`) và dung lượng file đã nén.
*   **Các nút hành động trên Slot:**
    *   **Lưu đè (Save):** Ghi đè trạng thái RAM giả lập hiện tại vào slot này.
    *   **Tải lại (Load):** Nạp lại trạng thái game từ slot này.
    *   **Xóa (Delete):** Xóa dữ liệu slot.
    *   *UX lưu ý:* Khi nhấn giữ nút Xóa, viền slot chuyển đỏ rực và mờ dần trong 1.5 giây để tránh việc click nhầm làm mất dữ liệu của người dùng.

---

## 3. Lobby Chat Sidebar (Phòng Chat Thời Gian Thực)

*   **Vị trí:** Cột bên phải màn hình (chiếm 25% chiều rộng).
*   **Thiết kế:** Khung kính đứng cao sát viền màn hình (`h-[calc(100vh-100px)]`).
*   **Tính năng:**
    *   Kết nối phòng chat chung của game hiện tại thông qua giao thức WebSocket (STOMP).
    *   Danh sách tin nhắn tự động cuộn xuống dưới, tên người dùng hiển thị màu sắc phân biệt theo vai trò (`ROLE_USER` màu xanh nhạt, `ROLE_ADMIN` màu đỏ neon).
    *   Nội dung chat được làm sạch bằng Jsoup Sanitizer trước khi render để ngăn chặn các cuộc tấn công XSS chèn thẻ `<script>`.
    *   Khung nhập chat cố định ở đáy sidebar, hỗ trợ bảng chọn Emoji dạng popup lồng kính.
