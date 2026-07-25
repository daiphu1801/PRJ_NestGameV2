# 👤 Màn Hình Cá Nhân & Cấu Hình Phím (Profile & Settings)

Đặc tả trang quản lý thông tin cá nhân của người dùng, thay đổi ảnh đại diện (avatar) trực tuyến và thiết lập sơ đồ gán phím bấm chơi game tùy chọn.

---

## 1. Avatar Customizer (Tùy chỉnh ảnh đại diện)

*   **Giao diện:** Khung tròn thủy tinh lớn nằm ở góc trái trang cá nhân.
*   **Tương tác:**
    *   Khi di chuột qua avatar, hiển thị một lớp overlay màu tối mờ đè lên kèm biểu tượng Camera SVG.
    *   Khi click vào: Mở ra một modal popup lồng kính cho phép người dùng kéo thả ảnh mới vào.
    *   Hệ thống hỗ trợ Crop ảnh hình tròn trực quan trước khi gửi request upload dữ liệu ảnh nhị phân lên AWS S3/MinIO bucket `nestgame-avatars`.

---

## 2. Interactive Keybinding Matrix (Bảng gán phím tay cầm)

Mô phỏng hình ảnh một tay cầm chơi game retro lồng kính (hoặc sơ đồ phím ảo của bàn phím máy tính):

*   **Danh sách phím gán:** Gồm các phím điều hướng (Up, Down, Left, Right) và các phím hành động (A, B, Select, Start).
*   **Luồng tương tác gán phím (UX Flow):**
    1.  Người dùng click chuột vào ô hiển thị của một nút ảo trên màn hình (Ví dụ: ô phím "A").
    2.  Nút đó chuyển sang trạng thái nhấp nháy đỏ rực kèm chữ "Press key...".
    3.  Người dùng nhấn phím thật bất kỳ trên bàn phím máy tính của họ (Ví dụ: phím "J").
    4.  Hệ thống ghi nhận mã phím (Key Code), gán nhãn phím mới là "J", kết thúc trạng thái nhấp nháy đỏ và tỏa sáng viền tím nhẹ.
*   **Lưu trữ:** Cấu hình phím bấm sau khi chỉnh sửa được lưu tự động xuống database dưới dạng chuỗi JSON gắn với tài khoản người dùng hiện tại để đồng bộ khi đăng nhập ở thiết bị khác.
*   **Nút Khôi phục mặc định (Reset to Default):** Khôi phục lại toàn bộ sơ đồ phím về cấu hình chuẩn ban đầu chỉ bằng 1-click.
