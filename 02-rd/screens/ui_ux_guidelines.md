# 💎 Quy Chuẩn Giao Diện Liquidglass (UI/UX Guidelines)

Tài liệu này định nghĩa các nguyên tắc thiết kế, màu sắc, phông chữ và hiệu ứng chuyển cảnh dùng chung để đảm bảo tính nhất quán thẩm mỹ trên toàn hệ thống NestGame v2.

---

## 1. Hệ thống Lớp Kính (Glass Layers)

*   **Lớp nền ứng dụng (App Background):** 
    *   Gradient hướng chéo từ màu tối sâu thẳm sang đen huyền ảo: `bg-gradient-to-br from-[#0F0F23] to-[#070714]`.
    *   Tích hợp hiệu ứng hạt đốm sáng chuyển động chậm (`animate-pulse` tốc độ rất chậm dưới nền) tạo chiều sâu không gian.
*   **Kính cấp 1 (Base Glass Card - Các khối hiển thị lớn):** 
    *   Lớp CSS: `bg-white/[0.03] backdrop-blur-md border border-white/10`
    *   Mục đích: Sử dụng cho các khung chứa chính, sidebar, hoặc panel lớn.
    *   *Chế độ sáng (Light Mode - fallback):* `bg-white/80 backdrop-blur-md border border-slate-200`.
*   **Kính cấp 2 (Active/Hovered Card - Trạng thái khi tương tác):**
    *   Lớp CSS: `bg-white/[0.06] backdrop-blur-lg border border-purple-500/30 shadow-[0_0_15px_rgba(124,58,237,0.25)] transition-all duration-200`
    *   Mục đích: Áp dụng khi người chơi di chuột (hover) qua các thẻ game hoặc khối có thể tương tác.

---

## 2. Nút Bấm Hành Động (Action Buttons)

*   **Nút bấm chính (Primary Button - Purple Neon):**
    *   Lớp CSS: `bg-purple-700 hover:bg-purple-600 border border-purple-500/40 text-white shadow-[0_0_10px_rgba(124,58,237,0.3)] hover:shadow-[0_0_20px_rgba(124,58,237,0.6)]`
    *   Sử dụng cho các hành động quan trọng như: Chơi tiếp, Đăng nhập, Lưu cấu hình.
*   **Nút bấm nhấn mạnh (Accent Button - Rose Neon):**
    *   Lớp CSS: `bg-rose-600 hover:bg-rose-500 text-white border border-rose-500/40 shadow-[0_0_10px_rgba(244,63,94,0.3)] hover:shadow-[0_0_20px_rgba(244,63,94,0.6)]`
    *   Sử dụng cho các hành động như: Lưu tiến trình, Xóa slot, Tạo giải đấu mới.

---

## 3. Quy chuẩn Font chữ & Typography

*   **Tiêu đề trò chơi / Arcade (Font Pixel):**
    *   Font chữ: `Press Start 2P`.
    *   Quy định sử dụng: Cỡ chữ nhỏ (thường 8px - 14px), viết hoa toàn bộ (uppercase) với khoảng cách chữ rộng (tracking-wider). Chỉ sử dụng cho tiêu đề chính, điểm số, hoặc nhãn trạng thái ngắn mang phong cách retro.
*   **Tiêu đề phụ / Chỉ số kỹ thuật (Font Futuristic):**
    *   Font chữ: `Orbitron`.
    *   Quy định sử dụng: Áp dụng cho các đề mục lớn, số thứ tự, thời gian lưu game, tên người dùng.
*   **Nội dung chính / Nhãn Form (Font Sans-Serif):**
    *   Font chữ: `Outfit` hoặc `Inter`.
    *   Quy định sử dụng: Sử dụng cho tất cả nội dung mô tả, bình luận, nhãn nhập liệu để đảm bảo khả năng đọc tốt nhất và tuân thủ độ tương phản WCAG 2.1 AA (tỷ lệ ≥ 4.5:1).
