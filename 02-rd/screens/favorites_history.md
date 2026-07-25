# ⭐️ Màn Hình Yêu Thích & Lịch Sử Chơi (Favorites & History)

Đặc tả các trang theo dõi lịch sử trải nghiệm cá nhân của người chơi và danh sách các tựa game được lưu trữ yêu thích.

---

## 1. Trang Danh Sách Game Yêu Thích (Favorites)

*   **Bố cục:** Lưới các thẻ game kính mỏng tương tự trang chủ nhưng tối giản hơn.
*   **Tính năng:**
    *   Hiển thị tất cả các game người dùng đã bấm thích (bắn tim).
    *   Hỗ trợ bộ lọc nhanh theo hệ máy (NES, GBA, J2ME).
    *   Nút "Bỏ thích" ngay trên góc card game. Khi bấm, áp dụng **Optimistic Update** để ẩn card đi lập tức trên UI trước khi API trả về kết quả thành công, tạo cảm giác phản hồi tức thì cực kỳ mượt mà.

---

## 2. Trang Nhật Ký Chơi Game (Play History)

*   **Bố cục:** Bảng danh sách lồng kính chia theo các mốc thời gian (Hôm nay, Hôm qua, Tuần này...).
*   **Nội dung hiển thị trên mỗi bản ghi lịch sử:**
    *   Ảnh bìa game nhỏ (Thumbnail).
    *   Tên game (font `Orbitron`).
    *   Ngày giờ chơi gần nhất.
    *   Tổng thời gian đã chơi (Ví dụ: "45 phút").
*   **Hành động nhanh:** Nút "Chơi tiếp" (Play Again) màu tím neon ở cuối mỗi dòng để mở nhanh lại game và tiếp tục trải nghiệm.
