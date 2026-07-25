# 👑 Màn Chỉ Huy Quản Trị (Admin Control Center)

Đặc tả giao diện quản lý hệ thống dành cho quản trị viên, được bảo vệ bằng đường dẫn an toàn ẩn danh (`phuiumit02022024`) và phân quyền nghiêm ngặt.

---

## 1. Bố Cục Tổng Quan (Admin Layout)

*   **Sidebar Điều Hướng Trái (Kính đục):**
    *   Cố định bên trái màn hình.
    *   Chứa các tab chuyển trang: Thống kê chung (Dashboard), Quản lý Người dùng, Quản lý Game & ROMs, Kiểm duyệt bình luận, Cấu hình Phân quyền (RBAC Matrix), Nhật ký hệ thống (Audit Logs).
*   **Vùng Dữ Liệu Phải (Data Viewport):**
    *   Sử dụng grid/table lồng kính để hiển thị dữ liệu trực quan.

---

## 2. Quản Lý Quyền Hạn Dạng Ma Trận (RBAC Permission Matrix)

Đây là thành phần tương tác nâng cao cho phép thay đổi quyền hạn hệ thống một cách trực quan:

*   **Bảng biểu ma trận (Grid Table):**
    *   **Dòng:** Danh sách các Chức năng tài nguyên (`USER_PROFILE`, `USER_MANAGEMENT`, `GAME_CATALOG`, `SAVE_STATE`, `COMMENT`, `TOURNAMENT`, `ADMIN_DASHBOARD`, `AUDIT_LOG`).
    *   **Cột:** Các Hành động cụ thể (`CREATE`, `READ`, `UPDATE`, `DELETE`).
*   **Công tắc lồng kính (Glass Switches):**
    *   Mỗi điểm giao nhau hiển thị một Switch lồng kính (Bật/Tắt).
    *   Admin có thể click trực tiếp để gán hoặc thu hồi quyền của từng Role (`ROLE_USER`, `ROLE_ADMIN`). Khi click, hệ thống tự động gọi API cập nhật tức thời xuống Database và ghi nhận thao tác vào Audit Logs.

---

## 3. Bảng Lịch Sử Hoạt Động (Audit Logs Viewer)

*   **Giao diện:** Bảng dữ liệu lồng kính hiển thị danh sách nhật ký theo thứ tự thời gian mới nhất lên trên.
*   **Thông tin hiển thị:** 
    *   Thời gian (Timestamp).
    *   Admin thực hiện (ID & Tên).
    *   Hành động (Action - ví dụ: `BAN_USER`).
    *   Đối tượng chịu tác động (Target - ví dụ: `USER_ID_102`).
    *   Địa chỉ IP thực hiện thao tác.
*   **Bộ lọc nâng cao:** Cho phép lọc nhanh theo tên Admin, loại Hành động hoặc khoảng thời gian.
