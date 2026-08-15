# 02-rd: Đặc Tả Yêu Cầu Nghiệp Vụ (Requirements Document)

Thư mục này chứa toàn bộ các tài liệu đặc tả nghiệp vụ, yêu cầu hệ thống và thiết kế trải nghiệm người dùng (UX/UI) cho dự án **NestGame v2**.

---

## Danh mục và Vai trò của từng thư mục/tệp tin

### 1. `overview/`
*  **[overview.md](file:///d:/prj_nestgameV2/02-rd/overview/overview.md):**
    *   *Vai trò:* Giới thiệu tổng quan về tầm nhìn dự án, kiến trúc Domain-Driven Design (DDD), phân định ranh giới (Bounded Contexts) và bản đồ ngữ cảnh (Context Map).
    *   *Mục đích:* Giúp thành viên mới nắm bắt nhanh mục tiêu nghiệp vụ chính.
*  **[glossary.md](file:///d:/prj_nestgameV2/02-rd/overview/glossary.md):** Bảng thuật ngữ (Ubiquitous Language) — tên tiếng Việt, tên trong code, và **cách gọi sai cần tránh**. Có mục "năm cặp dễ nhầm". Tra ở đây trước khi đặt tên bất kỳ thứ gì.

### 2. `req/`
*  **[req.md](file:///d:/prj_nestgameV2/02-rd/req/req.md):**
    *   *Vai trò:* Chứa danh sách chi tiết các yêu cầu chức năng (PRD), ma trận phân quyền (RBAC) và yêu cầu phi chức năng (NFR) bao gồm cả tiêu chuẩn tương phản Liquidglass.
    *   *Mục đích:* Là nguồn đối chiếu khi viết test cases và nghiệm thu chức năng.
*  **[scope.md](file:///d:/prj_nestgameV2/02-rd/req/scope.md):** Phạm vi Phase 1 — **làm gì** (§2), **hoãn gì** (§3), **bỏ hẳn gì** (§4), và điều kiện coi là xong (§5).
*  **[user_stories.md](file:///d:/prj_nestgameV2/02-rd/req/user_stories.md):** 39 User Story cho Phase 1 kèm tiêu chí chấp nhận dạng Cho / Khi / Thì. Bộ tiêu chí nghiệm thu chi tiết `AC-nn` nằm ở `08-tdd/`, viết cùng lúc với DD từng module.

### 3. `system/`
Thư mục này đặc tả hạ tầng môi trường và cấu hình hệ thống:
*  **[environment.md](file:///d:/prj_nestgameV2/02-rd/system/environment.md):** Thiết lập JDK, Node.js, Docker, cùng với rule cho QA Tooling (Checkstyle, Spotless, JaCoCo, ESLint).
*  **[codebase_structure.md](file:///d:/prj_nestgameV2/02-rd/system/codebase_structure.md):** Cấu trúc Monorepo và sơ đồ phân tầng Clean Architecture chi tiết của các module Backend.
*  **[frontend_architecture.md](file:///d:/prj_nestgameV2/02-rd/system/frontend_architecture.md):** Cấu trúc FSD của Next.js, cơ chế Double Token bảo mật, Data Mapper, Error Boundaries và Sentry.
*  **[tailwind_config.md](file:///d:/prj_nestgameV2/02-rd/system/tailwind_config.md):** Cấu hình Tailwind CSS Extended Tokens và nạp các fonts cho giao diện Liquidglass.

### 4. `screens/`
Trục màn hình của RD, **chia theo actor** (2026-08-13). Đọc `README.md` của thư mục đó trước — nó giữ tập
màn và yêu cầu chung cho mọi màn:
*  **[screens/README.md](file:///d:/prj_nestgameV2/02-rd/screens/README.md):** Tập màn (§2), yêu cầu chung cho MỌI màn (§3 — trạng thái tối thiểu, i18n, thiết bị, hiệu năng), và độ sâu RD so với BD (§4).
*  **[ui_ux_guidelines.md](file:///d:/prj_nestgameV2/02-rd/screens/ui_ux_guidelines.md):** Nguyên tắc chung về màu sắc, lớp kính, font chữ và nút bấm phong cách Liquidglass. Không phải màn hình.
*  **[shared/](file:///d:/prj_nestgameV2/02-rd/screens/shared/) (2 file):** `app_shell` (header, điều hướng, đổi ngôn ngữ) và `error_pages` (401/403/404/500 + mất mạng).
*  **[user/](file:///d:/prj_nestgameV2/02-rd/screens/user/) (7 file):** `home_discovery` · `systems_browse` · `game_detail` · `auth_modal` · `game_playroom` · `profile_settings` · `favorites_history`.
*  **[admin/](file:///d:/prj_nestgameV2/02-rd/screens/admin/) (8 file):** `admin_shell` (kiểm soát truy cập, ràng buộc chung) · `overview` · `users` · `games` · `taxonomy` (thể loại + hệ máy) · `moderation` (bình luận + đánh giá) · `permissions` · `audit_logs`.

### 5. `input/`
Preset code mẫu UI (viết lại toàn bộ 2026-08-13 theo nền sáng — `DEC-2026-0803-light-mode-primary`). Đọc
`README.md` của thư mục đó trước:
*  **[input/README.md](file:///d:/prj_nestgameV2/02-rd/input/README.md):** Quy tắc dùng preset — giá trị lấy từ `09-layoutBase`, không hex thô, ngân sách `backdrop-filter`.
*  **[glass_cards.md](file:///d:/prj_nestgameV2/02-rd/input/glass_cards.md):** Hai cấp kính và khi nào dùng cấp nào.
*  **[buttons.md](file:///d:/prj_nestgameV2/02-rd/input/buttons.md):** Nút chính, nút phá huỷ, nút tròn, nút mềm trong bảng.
*  **[inputs.md](file:///d:/prj_nestgameV2/02-rd/input/inputs.md):** Ô tìm kiếm, ô nhãn nổi, trạng thái lỗi, ô mật khẩu.
*  **[switches.md](file:///d:/prj_nestgameV2/02-rd/input/switches.md):** Công tắc bật/tắt — ma trận phân quyền, cột "Nổi bật".
*  **[tables.md](file:///d:/prj_nestgameV2/02-rd/input/tables.md):** Bảng kính, hover dòng, cuộn ngang trong khung riêng.
*  **[tags.md](file:///d:/prj_nestgameV2/02-rd/input/tags.md):** Tag 4 tông và các nhóm tag đang dùng.
*  **[crt_effects.md](file:///d:/prj_nestgameV2/02-rd/input/crt_effects.md):** Hiệu ứng quét dòng CRT cổ điển.
