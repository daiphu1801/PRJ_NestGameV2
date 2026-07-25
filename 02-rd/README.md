# 📋 02-rd: Đặc Tả Yêu Cầu Nghiệp Vụ (Requirements Document)

Thư mục này chứa toàn bộ các tài liệu đặc tả nghiệp vụ, yêu cầu hệ thống và thiết kế trải nghiệm người dùng (UX/UI) cho dự án **NestGame v2**.

---

## 📂 Danh mục và Vai trò của từng thư mục/tệp tin

### 1. `overview/`
*   **[overview.md](file:///d:/prj_nestgameV2/02-rd/overview/overview.md):** 
    *   *Vai trò:* Giới thiệu tổng quan về tầm nhìn dự án, kiến trúc Domain-Driven Design (DDD), phân định ranh giới (Bounded Contexts) và bản đồ ngữ cảnh (Context Map). 
    *   *Mục đích:* Giúp thành viên mới nắm bắt nhanh mục tiêu nghiệp vụ chính.

### 2. `req/`
*   **[req.md](file:///d:/prj_nestgameV2/02-rd/req/req.md):**
    *   *Vai trò:* Chứa danh sách chi tiết các yêu cầu chức năng (PRD), ma trận phân quyền (RBAC) và yêu cầu phi chức năng (NFR) bao gồm cả tiêu chuẩn tương phản Liquidglass.
    *   *Mục đích:* Là nguồn đối chiếu khi viết test cases và nghiệm thu chức năng.

### 3. `system/`
Thư mục này đặc tả hạ tầng môi trường và cấu hình hệ thống:
*   **[environment.md](file:///d:/prj_nestgameV2/02-rd/system/environment.md):** Thiết lập JDK, Node.js, Docker, cùng với rule cho QA Tooling (Checkstyle, Spotless, JaCoCo, ESLint).
*   **[codebase_structure.md](file:///d:/prj_nestgameV2/02-rd/system/codebase_structure.md):** Cấu trúc Monorepo và sơ đồ phân tầng Clean Architecture chi tiết của các module Backend.
*   **[frontend_architecture.md](file:///d:/prj_nestgameV2/02-rd/system/frontend_architecture.md):** Cấu trúc FSD của Next.js, cơ chế Double Token bảo mật, Data Mapper, Error Boundaries và Sentry.
*   **[tailwind_config.md](file:///d:/prj_nestgameV2/02-rd/system/tailwind_config.md):** Cấu hình Tailwind CSS Extended Tokens và nạp các fonts cho giao diện Liquidglass.

### 4. `screens/`
Thư mục này chứa đặc tả giao diện và trải nghiệm (UX) chi tiết của từng màn hình:
*   **[ui_ux_guidelines.md](file:///d:/prj_nestgameV2/02-rd/screens/ui_ux_guidelines.md):** Các nguyên tắc chung về màu sắc, lớp kính, font chữ và nút bấm phong cách Liquidglass.
*   **[home_discovery.md](file:///d:/prj_nestgameV2/02-rd/screens/home_discovery.md):** Đặc tả chi tiết Trang chủ & Khám phá (Bento grid, bộ lọc hệ máy, tìm kiếm game).
*   **[game_playroom.md](file:///d:/prj_nestgameV2/02-rd/screens/game_playroom.md):** Đặc tả màn hình chơi game giả lập (Ambilight glow, CRT scanlines, 5 Save slots, STOMP chat).
*   **[auth_modal.md](file:///d:/prj_nestgameV2/02-rd/screens/auth_modal.md):** Đặc tả các trang/modal đăng nhập, đăng ký và quên mật khẩu.
*   **[profile_settings.md](file:///d:/prj_nestgameV2/02-rd/screens/profile_settings.md):** Đặc tả phần quản lý tài khoản, thay đổi avatar MinIO, và bảng gán phím tương tác.
*   **[favorites_history.md](file:///d:/prj_nestgameV2/02-rd/screens/favorites_history.md):** Đặc tả giao diện danh sách game yêu thích và lịch sử chơi.
*   **[admin_dashboard.md](file:///d:/prj_nestgameV2/02-rd/screens/admin_dashboard.md):** Đặc tả khu vực quản trị admin (bảng dữ liệu, ma trận phân quyền, audit logs).

### 5. `input/`
Thư mục này chứa các preset code mẫu UI hỗ trợ lập trình viên xây dựng giao diện nhanh hơn:
*   **[glass_cards.md](file:///d:/prj_nestgameV2/02-rd/input/glass_cards.md):** Mẫu code Tailwind cho thẻ lồng kính (glass container).
*   **[buttons.md](file:///d:/prj_nestgameV2/02-rd/input/buttons.md):** Mẫu code Tailwind cho các nút bấm Neon.
*   **[inputs.md](file:///d:/prj_nestgameV2/02-rd/input/inputs.md):** Mẫu code Tailwind cho ô nhập liệu với floating labels.
*   **[crt_effects.md](file:///d:/prj_nestgameV2/02-rd/input/crt_effects.md):** Mẫu code CSS hiệu ứng quét dòng CRT cổ điển.
