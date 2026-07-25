# 🔑 Màn Hình Xác Thực (Auth Pages & Modal)

Đặc tả các trang Đăng nhập, Đăng ký và Quên mật khẩu, hỗ trợ cả hai dạng: Trang độc lập và Modal popup lồng kính hiển thị đè lên màn hình chính.

---

## 1. Thiết kế Form Thủy Tinh (Glass Auth Card)

*   **Vị trí:** Căn giữa màn hình tuyệt đối trên nền các hạt sao lấp lánh (starfield particle effect) chuyển động xoay nhẹ.
*   **Bố cục:** Thẻ kính bo góc rộng `rounded-3xl p-8 max-w-md w-full bg-white/[0.03] backdrop-blur-lg border border-white/10 shadow-glassInner`.

---

## 2. Các Thành Phần Chi Tiết (Form Components)

*   **Floating Label Inputs (Input nhãn nổi):**
    *   Mặc định nhãn (label) hiển thị mờ bên trong ô nhập liệu như placeholder.
    *   Khi người dùng click vào ô (`focus`) hoặc đã nhập chữ: Nhãn chữ tự động thu nhỏ lại 85% và bay lên phía trên viền kính, viền ô nhập liệu phát sáng màu tím neon.
*   **Nút Bấm Gửi Yêu Cầu (Submit Button với hiệu ứng Shimmer):**
    *   Nút bấm màu đỏ Rose nổi bật.
    *   Khi người dùng nhấn "Đăng nhập" hoặc "Đăng ký", nút bấm được khóa lại (disabled) để tránh click đúp trùng lặp. Đồng thời, một dải sáng quét chéo qua nút bấm (Shimmer effect) biểu thị hệ thống đang giao tiếp xác thực với Backend.
*   **Liên kết OAuth Mạng xã hội:**
    *   Hàng nút bấm icon lồng kính tròn ở đáy form (Google, Github, Facebook).
    *   Khi hover: Icon tự động đổi màu sắc thương hiệu của mạng xã hội tương ứng.
