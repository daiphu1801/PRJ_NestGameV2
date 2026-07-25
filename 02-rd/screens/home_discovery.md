# 🏠 Màn Hình Trang Chủ & Khám Phá (Home & Discovery)

Màn hình Trang chủ là cổng vào chính của người dùng, được xây dựng theo bố cục Bento Grid lồng kính hiện đại để hiển thị nội dung phong phú và cho phép lọc tìm game tốc độ cao.

---

## 1. Cấu trúc Bố cục (Layout Wireframe)

Giao diện trang chủ chia làm 3 cấu phần chính:
1.  **Floating Header (Thanh điều hướng nổi):**
    *   Bo tròn viền kính `rounded-full mx-4 my-2 px-6 py-3 bg-white/[0.03] backdrop-blur-md border border-white/10`.
    *   Bên trái: Logo game phông chữ pixel (`Press Start 2P`).
    *   Ở giữa: Tabs liên kết chuyển đổi nhanh giữa các trang hệ máy (NES, GBA, J2ME).
    *   Bên phải: Trạng thái đăng nhập (Hiển thị Avatar tròn lồng kính và Tên người dùng hoặc nút đăng nhập).
2.  **Hero Carousel (Khu vực Nổi bật):**
    *   Khung kính lớn ở trên cùng chiếm 2/3 chiều rộng màn hình.
    *   Hiển thị ảnh nền mờ chất lượng cao của game hot, giới thiệu ngắn và nút "QUICK PLAY" hiệu ứng Neon Rose nổi bật.
3.  **Bento Grid Modules (Các ô thông tin phụ):**
    *   *Module Bảng xếp hạng (Leaderboard):* Top 5 người chơi hoạt động nhiều nhất tuần (lấy từ Redis `ZSet`). Mỗi dòng là một thanh kính mỏng có index phát sáng neon.
    *   *Module Lịch sử chơi gần đây:* Danh sách 3 game đã chơi gần nhất của user hiện tại để tiếp tục nhanh.

---

## 2. Lưới Game & Bộ Lọc (Game Explorer Grid)

*   **Bộ lọc hệ máy (System Filter Tabs):**
    *   Tabs kính chuyển đổi giữa `TẤT CẢ`, `NES`, `GBA`, `J2ME`.
    *   Khi tab được chọn (active): Đường viền phát sáng tím rực rỡ (`shadow-neonPurple`), chữ màu trắng sáng. Tab không được chọn có độ trong suốt 50%.
*   **Thanh Tìm kiếm (Search Input):**
    *   Input lồng kính tích hợp icon tìm kiếm SVG.
    *   Sử dụng logic **Debounced Search** với thời gian trễ 300ms nhằm hạn chế request liên tục xuống cơ sở dữ liệu.
    *   Khi focus vào input: Viền kính sáng bừng màu tím (`focus:border-purple-500/50 focus:shadow-neonPurple`).
*   **Thẻ Game (Game Card Component):**
    *   Mỗi game hiển thị dạng card kính chứa ảnh bìa (Cover Art), tiêu đề game (font `Orbitron`), badge hệ máy (NES: màu đỏ, GBA: màu xanh lá, J2ME: màu cam).
    *   **Hiệu ứng Hover:** Card phóng to nhẹ (`scale-102`), viền kính chuyển sang màu chủ đạo của hệ máy đó và nút bấm "PLAY NOW" xuất hiện dạng overlay mượt mà.
