# 🎨 Kiến Trúc Frontend & Quy Chuẩn Bảo Mật (Frontend Architecture)

Tài liệu này đặc tả kiến trúc Next.js theo mô hình Feature-Sliced Design (FSD), cơ chế xử lý dữ liệu, khả năng chịu lỗi và các quy chuẩn bảo mật phía Client-side.

---

## 1. Công nghệ & Thư viện Frontend (Technology Stack)

1.  **Framework chính:** Next.js 16 (App Router) kết hợp TypeScript. Tận dụng Server-Side Rendering (SSR) cho SEO và Static Site Generation (SSG).
2.  **Styling & Hiệu ứng:** 
    *   **TailwindCSS:** Thư viện style chính.
    *   **Framer Motion:** Xử lý các hoạt ảnh mượt mà cho menu, transitions và các thẻ game.
3.  **Quản lý Trạng thái (State Management):**
    *   **TanStack Query (React Query):** Quản lý trạng thái từ máy chủ (caching, sync, optimistic updates).
    *   **Zustand:** Quản lý trạng thái giao diện nội bộ (modal, settings, keybindings).
4.  **Giả lập Emulator:**
    *   Thư viện **Nostalgist** tải động các lõi Libretro (FCEUmm cho NES, Nestopia) thông qua WebAssembly (WASM).
    *   *Dynamic Imports:* Tải tài nguyên WASM bất đồng bộ khi chơi game để giảm dung lượng file bundle ban đầu.

---

## 2. Cấu trúc Thư mục theo chuẩn FSD (Feature-Sliced Design)

FSD chia dự án thành các tầng (layers) độc lập từ trên xuống dưới:

```text
frontend/src/
│
├── app/                                 # TẦNG 1: Cấu hình ứng dụng toàn cục (Layouts, Styles, Providers)
│   ├── providers/                       # Context Providers (React Query, AuthProvider)
│   └── (routes)/                        # Định tuyến các trang Next.js (App Router)
│
├── pages/                               # TẦNG 2: Bố cục UI hoàn chỉnh của các trang (Page Compositions)
│   ├── home/ui/home-page.tsx            # Trang chủ
│   └── game-detail/ui/game-page.tsx     # Trang chơi game giả lập
│
├── widgets/                             # TẦNG 3: Tổ hợp UI lớn kết hợp từ nhiều Feature
│   ├── header/ui/header.tsx             # Widget thanh điều hướng nổi
│   └── game-console/ui/save-slots.tsx   # Widget khung chơi game & save slots
│
├── features/                            # TẦNG 4: Logic nghiệp vụ mang lại hành động cho người dùng
│   ├── auth-by-oauth/                   # Tính năng đăng nhập Google OAuth
│   ├── manage-save-states/              # Tính năng Save/Load/Delete tiến trình
│   └── post-comment-rating/             # Tính năng bình luận & chấm điểm
│
├── entities/                            # TẦNG 5: Cấu trúc dữ liệu và UI thuần của thực thể (Business Entities)
│   ├── game/ui/game-card.tsx            # Component Card Game
│   ├── user/model/use-user-store.ts     # Zustand store lưu thông tin user hiện tại
│   └── system/ui/system-badge.tsx       # Component nhãn hệ máy (NES, GBA, J2ME)
│
└── shared/                              # TẦNG 6: Tài nguyên, thư viện kỹ thuật và UI Core dùng chung
    ├── ui/                              # Button, Modal, Glass Card dùng chung
    ├── api/                             # Cấu hình Client API & Interceptors bảo mật
    └── config/env.ts                    # Các biến môi trường toàn cục
```

> [!IMPORTANT]
> **Quy tắc Vàng của FSD (Public API Rule):**
> 1. Chỉ được phép `import` từ thư mục A thông qua file `index.ts` nằm ở root của thư mục đó (Ví dụ: `import { GameCard } from '@/entities/game'`).
> 2. Các thư mục ở tầng cao hơn KHÔNG được phép import từ các thư mục ở tầng thấp hơn. Import theo đúng thứ tự: `app` -> `pages` -> `widgets` -> `features` -> `entities` -> `shared`.

---

## 3. Quy chuẩn Bảo mật Frontend

*   **Xác thực Double Token:**
    *   Access Token (JWT) được lưu hoàn toàn trong bộ nhớ RAM ứng dụng (Application State) để tránh bị mã độc XSS truy xuất lấy trộm.
    *   Refresh Token được lưu trong Secure, HTTP-Only Cookie từ server gửi về với thuộc tính `SameSite=Strict` để chống tấn công CSRF.
    *   Cấu hình **Axios Interceptors** lắng nghe mã lỗi `401 Unauthorized`. Khi Access Token hết hạn, client tự động gửi request lấy Access Token mới qua endpoint `/api/auth/refresh` bằng Cookie Refresh Token.
*   **Chống mã độc XSS phía Client:**
    *   Đối với các nội dung HTML (như phần mô tả game hoặc bình luận hiển thị dạng rich text), bắt buộc phải làm sạch thông qua thư viện **DOMPurify** ở Client-side trước khi hiển thị lên trình duyệt.
*   **Cấu hình Content Security Policy (CSP):**
    *   Định cấu hình CSP qua thẻ `<meta>` hoặc HTTP Header để hạn chế trình duyệt tải các script, image từ các nguồn không xác định:
        ```text
        default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; img-src 'self' data: https://res.cloudinary.com https://nestgame-avatars.s3.amazonaws.com; connect-src 'self' wss://nestgame.com/ws;
        ```

---

## 4. Kiến trúc Dữ liệu, Khả năng Chịu lỗi & Giám sát

*   **Quy định về Data Mapper (Anti-Corruption Layer - ACL):**
    *   Để ngăn chặn việc thay đổi cấu trúc dữ liệu từ API của Backend làm phá vỡ logic giao diện Frontend, toàn bộ dữ liệu phản hồi từ `shared/api` bắt buộc phải đi qua một lớp **Data Mapper** (nằm tại phân mục `model` hoặc `api` của mỗi entity/feature) trước khi nạp vào store.
    *   Mapper sẽ chuyển đổi DTO thành Domain Models chuẩn Frontend (ví dụ: chuyển định dạng ngày tháng từ ISO String sang đối tượng Date, kiểm tra các giá trị mặc định để tránh lỗi undefined).
*   **Quy định về Error và Suspense Boundaries (Widget-level Isolation):**
    *   Các widget chính như `<GameConsole />`, `<CommentBox />` phải được bọc trong React `ErrorBoundary` và `Suspense` riêng biệt. Khi một widget bị lỗi tải dữ liệu hoặc lỗi render, widget đó sẽ hiển thị giao diện fallback thân thiện trong khi các phần khác của trang vẫn hoạt động bình thường.
*   **Hệ thống giám sát lỗi Client-side (Sentry Observability):**
    *   Tích hợp **Sentry** ở client-side để tự động phát hiện và ghi lại các lỗi runtime chưa được xử lý (uncaught exceptions), lỗi bị bắt bởi các Error Boundaries, và lỗi gọi API (HTTP status ≥ 500).
    *   Cấu hình Sentry đính kèm thông tin ngữ cảnh ẩn danh (như loại trình duyệt, phiên bản OS, route hiện tại, và ID người dùng đã mã hóa) giúp đội ngũ phát triển dễ dàng tái hiện và vá lỗi từ xa.
