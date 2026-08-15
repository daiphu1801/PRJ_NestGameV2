# Kiến Trúc Frontend & Quy Chuẩn Bảo Mật (Frontend Architecture)

Tài liệu này đặc tả kiến trúc Next.js theo mô hình Feature-Sliced Design (FSD), cơ chế xử lý dữ liệu, khả năng chịu lỗi và các quy chuẩn bảo mật phía Client-side.

---

## 1. Công nghệ & Thư viện Frontend (Technology Stack)

1. **Framework chính:** Next.js 16 (App Router) kết hợp TypeScript. Tận dụng Server-Side Rendering (SSR) cho SEO và Static Site Generation (SSG).
2. **Styling & Hiệu ứng:**
   - **TailwindCSS:** Thư viện style chính.
   - **Framer Motion:** Xử lý các hoạt ảnh mượt mà cho menu, transitions và các thẻ game.
3. **Đa ngôn ngữ (i18n):**
   - **next-intl:** Thư viện i18n cho App Router. Chọn `next-intl` thay vì `react-i18next` vì nó hỗ trợ **Server Components** nguyên bản (dịch được ngay trong RSC, không buộc component thành client-side), tích hợp sẵn routing theo locale và hỗ trợ ICU MessageFormat cho pluralization.
4. **Quản lý Trạng thái (State Management):**
   - **TanStack Query (React Query):** Quản lý trạng thái từ máy chủ (caching, sync, optimistic updates).
   - **Zustand:** Quản lý trạng thái giao diện nội bộ (modal, settings, keybindings).
5. **Giả lập Emulator:**
   - Thư viện **Nostalgist** tải động các lõi Libretro (FCEUmm cho NES, Nestopia) thông qua WebAssembly (WASM).
   - _Dynamic Imports:_ Tải tài nguyên WASM bất đồng bộ khi chơi game để giảm dung lượng file bundle ban đầu.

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
├── views/                               # TẦNG 2: Bố cục UI hoàn chỉnh của các trang (View Compositions - ADR 010)
│   ├── home-discovery/                  # Một slice view cho MỖI màn trong 02-rd/screens/
│   ├── systems-browse/                  #   tên slice = slug của màn, đổi `_` thành `-`
│   ├── game-detail/                     #   màn CHI TIẾT game (mô tả, bình luận, nút Chơi ngay)
│   ├── game-playroom/                   #   màn CHƠI game (emulator, save slot, chat) — KHÁC game-detail
│   ├── profile-settings/
│   ├── favorites-history/
│   └── admin/                           #   8 màn admin, mỗi màn một slice con
│
├── widgets/                             # TẦNG 3: Tổ hợp UI lớn kết hợp từ nhiều Feature
│   ├── app-shell/ui/header.tsx          # Header dùng ở mọi màn người chơi
│   ├── admin-shell/ui/sidebar.tsx       # Sidebar + khối tình trạng hệ thống của khu vực admin
│   └── game-console/ui/save-slots.tsx   # Khung chơi game & modal save/load
│
├── features/                            # TẦNG 4: Logic nghiệp vụ mang lại hành động cho người dùng
│   ├── auth-by-oauth/                   # Tính năng đăng nhập Google OAuth
│   ├── manage-save-states/              # Tính năng Save/Load/Delete tiến trình
│   └── post-comment-rating/             # Tính năng bình luận & chấm điểm
│
├── entities/                            # TẦNG 5: Cấu trúc dữ liệu và UI thuần của thực thể (Business Entities)
│   ├── game/ui/game-card.tsx            # Component Card Game
│   ├── user/model/use-user-store.ts     # Zustand store lưu thông tin user hiện tại
│   └── system/ui/system-badge.tsx       # Nhãn hệ máy — màu lấy từ bản ghi hệ máy, KHÔNG map cứng
│
└── shared/                              # TẦNG 6: Tài nguyên, thư viện kỹ thuật và UI Core dùng chung
    ├── ui/                              # Button, Modal, Glass Card dùng chung
    ├── api/                             # Cấu hình Client API & Interceptors bảo mật
    └── config/env.ts                    # Các biến môi trường toàn cục
```

> [!IMPORTANT]
> **Quy tắc Vàng của FSD (Public API Rule):**
>
> 1. Chỉ được phép `import` từ thư mục A thông qua file `index.ts` nằm ở root của thư mục đó (Ví dụ: `import { GameCard } from '@/entities/game'`).
> 2. Các thư mục ở tầng cao hơn KHÔNG được phép import từ các thư mục ở tầng thấp hơn. Import theo đúng thứ tự: `app` -> `views` -> `widgets` -> `features` -> `entities` -> `shared`.

**Tên slice `views` khớp slug màn hình.** Mỗi màn trong `02-rd/screens/{user,admin,shared}/` có đúng một
slice `views`, tên giống slug, `_` đổi thành `-` theo convention thư mục của FSD. Nhờ vậy `grep` một tên là
ra cả chuỗi RD → BD → DD → code. Danh sách màn: `02-rd/screens/README.md` §2.

**Hai màn dễ nhầm tên, đừng gộp:** `game-detail` là màn *xem* game (mô tả, đánh giá, bình luận, nút "Chơi
ngay"); `game-playroom` là màn *chơi* game (ba engine, save slot, lobby chat). Bản cũ của tài liệu này gán
`views/game-detail` nhãn "trang chơi game giả lập" — gộp hai màn làm một là hỏng cả routing lẫn SEO, vì màn
xem là bề mặt index còn màn chơi thì không.

### 2.A. Tiêu chí tầng `shared`

Quy tắc Vàng ở trên gác **chiều import**, và ESLint `boundaries` thi hành nó thật. Nhưng chiều import
không trả lời được câu hỏi hay gặp hơn: **một component cụ thể thì được đặt ở đâu.** Không có gì ngăn
một component chỉ dùng cho đúng một màn bị ném vào `shared/ui`, rồi tầng đó phình dần thành nơi chứa
tạp. Mục này đặt tiêu chí cho việc đó.

> **Tiêu chí này thi hành bằng người và agent, KHÔNG bằng máy.** ESLint diễn đạt được "tầng nào import
> tầng nào", nhưng không diễn đạt được "component này có biết về domain hay không". Đừng trông chờ
> `pnpm lint` bắt lỗi đặt sai tầng.

#### A. Bọc thẻ thô thành primitive, hay dùng thẳng

Thẻ HTML thô mang **ý nghĩa Design System** (màu, viền, blur, trạng thái hover/disabled, accessibility)
phải được đóng gói thành primitive trong `shared/ui/`, không viết inline rải rác kèm chuỗi Tailwind
lặp lại.

KHÔNG NÊN — lặp lại chuỗi class ở từng trang:

```tsx
<button className="bg-purple-600 hover:bg-purple-700 text-white h-10 px-4 rounded-lg duration-150">
  Chơi ngay
</button>
```

NÊN — dùng primitive đã chuẩn hoá:

```tsx
import { Button, GlassCard } from '@/shared/ui';

<GlassCard blur="md">
  <Button variant="primary" size="md">Chơi ngay</Button>
</GlassCard>
```

Cách viết một primitive: mở rộng `ComponentPropsWithoutRef<'tag'>` để giữ nguyên toàn bộ prop gốc
(`onClick`, `disabled`, `type`, `children`...), thêm các biến thể của riêng mình, và luôn nhận
`className` cuối cùng qua `cn()` để nơi gọi ghi đè được. Xem `shared/ui/button.tsx` và
`shared/ui/glass-card.tsx` làm mẫu — biến thể tra bằng object hằng (`VARIANT`, `SIZE`, `BLUR_CLASS`),
không nội suy chuỗi class.

Ranh giới ngược lại — **thẻ thô vẫn dùng thẳng** khi nó chỉ làm bố cục cục bộ: container flex/grid,
khoảng cách, `section`/`span` mang ngữ nghĩa. Những thứ này thuộc về widget/feature đang viết, đừng
kéo lên `shared`.

| Loại | Dùng gì | Ví dụ |
| :--- | :--- | :--- |
| Phần tử chuẩn hoá theo Design System | Primitive trong `shared/ui` | `Button`, `GlassCard`, `Skeleton` |
| Bố cục cục bộ của một widget/feature | Thẻ thô tại chỗ | `<div className="flex flex-col gap-4">` |

Tính đến 2026-08-09, `shared/ui/` có **4 primitive**: `button.tsx`, `glass-card.tsx`, `skeleton.tsx`,
`locale-switcher.tsx`. `Input`, `Modal`, `Badge` là **dự kiến, chưa tồn tại** — cần thì tạo theo tiêu
chí mục B, đừng giả định đã có.

#### B. Bọc rồi thì đặt tầng nào

Tiêu chí duy nhất: **component có biết về domain không.**

| Component | Tầng | Vì sao |
| :--- | :--- | :--- |
| Chỉ nhận `children` + prop trình bày (`variant`, `size`, `blur`), không biết `Game`/`User` là gì | `shared/ui` | Thay toàn bộ nghiệp vụ đi nó vẫn dùng được |
| Nhận kiểu dữ liệu nghiệp vụ (`Game`, `User`, `SaveState`) | `entities/<domain>/ui` | Nó chỉ có nghĩa trong domain đó |
| Gắn với một hành động của người dùng | `features/<action>/ui` | Vòng đời theo tính năng, không theo thực thể |

**"Dùng ở nhiều nơi" KHÔNG phải tiêu chí.** `GameCard` xuất hiện ở trang chủ, thư viện và mục yêu
thích, nhưng nó nhận `Game` nên vẫn thuộc `entities/game/ui` — đúng như cây thư mục §2 và ví dụ
`import { GameCard } from '@/entities/game'` ở Quy tắc Vàng. Số nơi dùng nói lên mức tái sử dụng, còn
tầng nói lên **mức phụ thuộc vào nghiệp vụ**; đó là hai chuyện khác nhau.

Phép thử nhanh khi phân vân: *xoá sạch nghiệp vụ NestGame, chỉ giữ khung Next.js — component này còn
biên dịch và còn ý nghĩa không?* Còn thì `shared`, không còn thì `entities` hoặc `features`.

#### C. Thăng và giáng tầng

Tầng không cố định vĩnh viễn, nhưng đổi tầng là **thay đổi có chủ ý**, không phải hệ quả phụ của một
commit tính năng.

- **Thăng lên `shared`** — chỉ khi component đã **hết** phụ thuộc nghiệp vụ. Trường hợp thường gặp:
  một component ở `features/` khi tổng quát hoá thì tách làm hai, phần trình bày lên `shared/ui`, phần
  biết dữ liệu ở lại. Đừng nâng nguyên khối chỉ vì slice thứ hai cần dùng.
- **Giáng khỏi `shared`** — khi phát hiện một thứ trong `shared` thật ra chỉ một nơi dùng **và** biết
  về nghiệp vụ. Chuyển xuống đúng `entities`/`features`.
- Mọi lần đổi tầng đều đổi đường import của mọi nơi gọi. Chạy `impact` trước khi đụng — một primitive
  ở `shared/ui` là chỗ có bán kính ảnh hưởng rộng nhất và khó thấy nhất
  (`.nexa/control/decision-registry.md → DEC-2026-0801-gitnexus-hard-gate`).
- Nếu primitive thiếu thứ mà feature cần: **mở rộng primitive**, hoặc để lại
  `// FIXME(shared-component): <lý do>` rồi nêu ra. Không âm thầm tự dựng bản sao cạnh nó.

#### D. Hai luật vận hành của bề mặt kính

Áp cho mọi phần tử dùng `backdrop-filter`, kể cả khi không qua `GlassCard`:

1. **Bắt buộc có class `glass-surface`.** `globals.css` dựa vào class này để tắt `backdrop-filter` khi
   người dùng bật `prefers-reduced-motion` hoặc trình duyệt không hỗ trợ. Thiếu nó là mất đường thoát.
2. **Không quá khoảng 8 phần tử `backdrop-filter` trên một màn.** Thẻ nhỏ lặp lại nhiều thì dùng
   gradient đặc thay vì kính mờ — đây là ngưỡng hiệu năng, không phải sở thích.

> **Lưu ý về token trong ví dụ.** `shared/ui/glass-card.tsx` hiện dùng `bg-white/5 border-white/10` —
> đó là bộ token **nền tối**. `DEC-2026-0803-light-mode-primary` đã đảo trục thành **light là chính,
> dark là phụ**, nhưng `05-coding/frontend/src/app/globals.css` chưa cập nhật theo. Các đoạn mã ở mục
> này trích theo code hiện tại; khi `globals.css` được đảo sang light thì cập nhật lại ví dụ, đừng lấy
> chúng làm căn cứ giữ token cũ.

---

## 3. Quy chuẩn Bảo mật Frontend

- **Xác thực Double Token:**
  - Access Token (JWT) được lưu hoàn toàn trong bộ nhớ RAM ứng dụng (Application State) để tránh bị mã độc XSS truy xuất lấy trộm.
  - Refresh Token được lưu trong Secure, HTTP-Only Cookie từ server gửi về với thuộc tính `SameSite=Strict` để chống tấn công CSRF.
  - Cấu hình **Axios Interceptors** lắng nghe mã lỗi `401 Unauthorized`. Khi Access Token hết hạn, client tự động gửi request lấy Access Token mới qua endpoint `/api/auth/refresh` bằng Cookie Refresh Token.
- **Chống mã độc XSS phía Client:**
  - Đối với các nội dung HTML (như phần mô tả game hoặc bình luận hiển thị dạng rich text), bắt buộc phải làm sạch thông qua thư viện **DOMPurify** ở Client-side trước khi hiển thị lên trình duyệt.
- **Cấu hình Content Security Policy (CSP):**
  - Định cấu hình CSP qua thẻ `<meta>` hoặc HTTP Header để hạn chế trình duyệt tải các script, image từ các nguồn không xác định:
    ```text
    default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; img-src 'self' data: https://res.cloudinary.com https://nestgame-avatars.s3.amazonaws.com; connect-src 'self' wss://nestgame.com/ws;
    ```

---

## 4. Kiến trúc Dữ liệu, Khả năng Chịu lỗi & Giám sát

- **Quy định về Data Mapper (Anti-Corruption Layer - ACL):**
  - Để ngăn chặn việc thay đổi cấu trúc dữ liệu từ API của Backend làm phá vỡ logic giao diện Frontend, toàn bộ dữ liệu phản hồi từ `shared/api` bắt buộc phải đi qua một lớp **Data Mapper** (nằm tại phân mục `model` hoặc `api` của mỗi entity/feature) trước khi nạp vào store.
  - Mapper sẽ chuyển đổi DTO thành Domain Models chuẩn Frontend (ví dụ: chuyển định dạng ngày tháng từ ISO String sang đối tượng Date, kiểm tra các giá trị mặc định để tránh lỗi undefined).
- **Quy định về Error và Suspense Boundaries (Widget-level Isolation):**
  - Các widget chính như `<GameConsole />`, `<CommentBox />` phải được bọc trong React `ErrorBoundary` và `Suspense` riêng biệt. Khi một widget bị lỗi tải dữ liệu hoặc lỗi render, widget đó sẽ hiển thị giao diện fallback thân thiện trong khi các phần khác của trang vẫn hoạt động bình thường.
- **Hệ thống giám sát lỗi Client-side (Sentry Observability):**
  - Tích hợp **Sentry** ở client-side để tự động phát hiện và ghi lại các lỗi runtime chưa được xử lý (uncaught exceptions), lỗi bị bắt bởi các Error Boundaries, và lỗi gọi API (HTTP status ≥ 500).
  - Cấu hình Sentry đính kèm thông tin ngữ cảnh ẩn danh (như loại trình duyệt, phiên bản OS, route hiện tại, và ID người dùng đã mã hóa) giúp đội ngũ phát triển dễ dàng tái hiện và vá lỗi từ xa.

---

## 5. Triển khai Đa ngôn ngữ (i18n Implementation)

Yêu cầu chức năng đã đặc tả ở `02-rd/req/req.md` mục **G**. Phần này đặc tả cách hiện thực hóa trên Next.js App Router.

### A. Chiến lược Routing theo Locale

Sử dụng cấu hình `localePrefix: 'as-needed'` của `next-intl`:

| URL                          | Locale | Ghi chú                                                             |
| :--------------------------- | :----- | :------------------------------------------------------------------ |
| `nestgame.me/games/mario`    | `vi`   | Locale mặc định **không có** prefix — URL sạch cho người dùng chính |
| `nestgame.me/en/games/mario` | `en`   | Locale phụ có prefix                                                |

Cấu trúc thư mục route bắt buộc phải bọc trong segment động `[locale]`:

```text
src/app/
├── [locale]/                        # Mọi route đều nằm trong đây
│   ├── layout.tsx                   # Set <html lang={locale}>, bọc NextIntlClientProvider
│   ├── page.tsx                     # Trang chủ
│   ├── games/[slug]/page.tsx
│   └── settings/page.tsx
├── api/                             # Route handlers — KHÔNG bọc trong [locale]
└── sitemap.ts                       # Sinh sitemap cho cả 2 locale
```

`middleware.ts` ở root xử lý phát hiện và chuyển hướng locale theo thứ tự ưu tiên: **URL path → cookie `NEXT_LOCALE` → header `Accept-Language` → mặc định `vi`**.

> [!WARNING]
> `middleware.ts` sẽ đảm nhiệm **hai việc** cùng lúc: chuyển hướng locale (next-intl) và sinh CSP nonce (mục 3). Phải viết chúng hợp nhất trong một middleware duy nhất theo đúng thứ tự — Next.js chỉ cho phép một file `middleware.ts`. Đây là điểm dễ vỡ nếu triển khai hai tính năng này ở hai thời điểm khác nhau mà không để ý.

### B. Vị trí file dịch trong kiến trúc FSD

```text
frontend/
├── messages/                        # Ngoài src/ — file dịch không thuộc tầng FSD nào
│   ├── vi.json
│   └── en.json
└── src/
    ├── i18n/
    │   ├── routing.ts               # Khai báo locales, defaultLocale, localePrefix
    │   └── request.ts               # getRequestConfig — nạp message theo locale
    └── shared/
        ├── i18n/                    # Public API i18n cho toàn bộ tầng trên
        │   └── index.ts             # re-export useTranslations, Link, redirect, getPathname...
        └── ui/
            └── locale-switcher.tsx  # Component đổi ngôn ngữ
```

Tổ chức message theo **namespace trùng tên slice FSD** để tra cứu dễ và tránh xung đột key:

```json
{
  "common": { "play": "Chơi ngay", "save": "Lưu", "cancel": "Hủy" },
  "errors": {
    "EMAIL_ALREADY_REGISTERED": "Email này đã được đăng ký...",
    "SAVE_SLOT_LOCKED": "..."
  },
  "entities": {
    "game": {
      "playCount": "{count, plural, =0 {chưa có lượt chơi} other {# lượt chơi}}"
    }
  },
  "features": { "authByCredentials": { "submit": "Đăng nhập" } },
  "widgets": { "header": { "library": "Thư viện" } },
  "views": { "home": { "title": "Khám phá game" } }
}
```

> **Quy tắc bắt buộc:** mọi slice ở tầng `entities` trở lên **chỉ** được import i18n qua `@/shared/i18n`, không import trực tiếp từ `next-intl`. Nhờ vậy nếu sau này đổi thư viện i18n, chỉ phải sửa một file.

### C. Ánh xạ ErrorCode → thông báo đã dịch

Đây là mắt nối giữa quy ước API của Backend và i18n của Frontend. Backend chỉ trả mã lỗi (xem `04-dd/api/api.md`), Frontend chịu trách nhiệm dịch:

```ts
// shared/api/error-message.ts
export function useErrorMessage() {
  const t = useTranslations("errors");
  return (error: ApiError): string =>
    // Nếu chưa có bản dịch cho code này → fallback về thông báo lỗi chung,
    // TUYỆT ĐỐI không hiển thị error.message thô từ Backend cho người dùng.
    t.has(error.code) ? t(error.code) : t("UNKNOWN");
}
```

Kèm test tự động (Vitest) đối chiếu: **mọi giá trị trong enum `ErrorCode` của Backend đều phải có key tương ứng trong cả `vi.json` và `en.json`**. Thiếu bản dịch = test đỏ, không phải phát hiện bởi người dùng.

### D. Yêu cầu SEO & Accessibility

- `generateMetadata()` của mỗi route phải sinh `alternates.languages` cho đủ 2 locale (thẻ `hreflang`) và `alternates.canonical`.
- `sitemap.ts` phải liệt kê **cả hai** phiên bản URL của mỗi trang.
- `<html lang={locale}>` set động trong `[locale]/layout.tsx`.
- Component `LocaleSwitcher` phải giữ nguyên đường dẫn hiện tại khi đổi ngôn ngữ (dùng `usePathname` của next-intl, không dùng của `next/navigation` — bản của next-intl đã tự loại bỏ locale prefix).

### E. Ba lỗi thường gặp cần phòng ngừa

1. **Hardcode chuỗi tiếng Việt trong component.** Bật ESLint rule chặn literal tiếng Việt trong JSX (hoặc rà soát bằng regex ký tự có dấu trong CI). Không có cơ chế chặn tự động, i18n sẽ rò rỉ dần.
2. **Nối chuỗi thủ công thay vì dùng ICU.** `"Có " + count + " bình luận"` sẽ sai ngữ pháp khi dịch sang ngôn ngữ có quy tắc số nhiều phức tạp. Luôn dùng `{count, plural, ...}`.
3. **Dịch dữ liệu động ở client.** Tên thể loại/hệ máy đến từ database (nhóm 3), phải để Backend trả về bản dịch theo `Accept-Language`, **không** hardcode map trong file JSON của FE — nếu không, admin thêm thể loại mới sẽ phải deploy lại Frontend.
