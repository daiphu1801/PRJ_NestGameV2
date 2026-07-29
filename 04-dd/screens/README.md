# 🧩 04-dd/screens — Thiết kế chi tiết theo màn hình

Thư mục này giữ **trục màn hình** của Detail Design. `api/`, `logic/`, `validation/`, `jobs/` giữ
**trục Bounded Context** (backend).

Đây là tài liệu mà người dựng frontend đọc để code. Nó nối `03-bd/screens/<màn>.md` với slice FSD thật
trong `05-coding/frontend/src/`.

---

## 🚧 Luật phân chia

| Nội dung | Viết ở | KHÔNG viết ở |
| :--- | :--- | :--- |
| Hợp đồng endpoint: request/response/error code/status | `04-dd/api/<module>.md` | ❌ screens |
| Logic nghiệp vụ backend, transaction, lock, event | `04-dd/logic/<module>.md` | ❌ screens |
| Validate phía server | `04-dd/validation/<module>.md` | ❌ screens |
| Job định kỳ, bất đồng bộ | `04-dd/jobs/<module>.md` | ❌ screens |
| Bản đồ slice FSD của màn | **`04-dd/screens/`** | — |
| Props/event của từng component | **`04-dd/screens/`** | — |
| Validate phía client (zod schema của form) | **`04-dd/screens/`** — nhưng **rule phải khớp** `validation/` | — |
| Trạng thái loading/empty/error cụ thể | **`04-dd/screens/`** | — |
| i18n key của màn | **`04-dd/screens/`** | — |

**Luật cứng 1:** không định nghĩa lại hợp đồng API. Trỏ tới `04-dd/api/<module>.md §x`.

**Luật cứng 2:** zod schema phía client **phải khớp** rule trong `04-dd/validation/<module>.md`.
Lệch nhau thì FE cho qua, BE mới chặn — người dùng nhận lỗi ở bước sau, rất khó hiểu.
Nếu buộc phải lệch, ghi rõ lệch chỗ nào và vì sao.

---

## Đặt tên file

Cùng slug với `02-rd/screens/` và `03-bd/screens/` — `grep home_discovery` phải ra cả 3 tầng lẫn code.

---

## Nội dung một file DD màn hình

```markdown
# DD màn hình — <Tên màn>

> Nguồn: 03-bd/screens/<file>.md · 02-rd/screens/<file>.md
> Route: /<path> · Cập nhật: <YYYY-MM-DD>

## 1. Bản đồ slice FSD
| Tầng | Slice | Chứa gì |
| :--- | :--- | :--- |
| `views` | `login` | Composition của màn |
| `features` | `auth-by-credentials` | Form + mutation đăng nhập |
| `entities` | `user` | Domain type + mapper + query |
| `shared/ui` | (tái dùng) `Button`, `GlassCard` | — |

Route file: `app/[locale]/login/page.tsx`
[Quy ước đặt tên slice: features = động từ-đối tượng. Xem
05-coding/frontend/src/features/README.md]

## 2. Component
### 2.1 `<TênComponent>`
| Mục | Giá trị |
| Tầng/slice | features/auth-by-credentials |
| Server/Client | 'use client' — vì có event handler |
| Props | `{ ... }` |
| Event phát ra | `onSuccess`, ... |
| Tái dùng từ shared/ui | `Button`, ... |

## 3. Validate phía client
| Trường | Rule zod | Thông báo (i18n key) | Khớp `validation/<module>.md` |
| email | `z.string().email()` | `features.login.errors.email` | ✅ §2.1 |

## 4. Trạng thái
| Trạng thái | Điều kiện | UI |
| Đang tải | `isPending` | `Skeleton` / nút disabled |
| Rỗng | `data.length === 0` | Thông điệp + CTA |
| Lỗi | `isApiError(error)` | `role="alert"` + `getErrorMessage(error)` |

## 5. API tiêu thụ
| Thao tác | Endpoint | Hook | Hợp đồng |
| Đăng nhập | `POST /auth/login` | `useLogin()` | [api/iam.md §2](../api/iam.md) |

## 6. i18n key
| Key | vi | en |
| `views.login.title` | Đăng nhập | Sign in |
[Phải có ở CẢ messages/vi.json VÀ messages/en.json]

## 7. Accessibility
[Thẻ semantic, aria cần thiết, thứ tự tab, focus sau khi submit, thông báo lỗi cho screen reader]

## 8. Test viewpoint
| ID | Loại | Nội dung |
[Normal / Abnormal / Boundary — nguồn để testcase-generation sinh test]

## 9. Chưa chốt
```

---

## Quan hệ với Prototype

RD quy định quy trình **RD → BD → Prototype → DD** ([02-rd/overview/overview.md:4](../../02-rd/overview/overview.md)).
Nghĩa là với màn hình, **DD viết SAU prototype là đúng thứ tự** — prototype phơi ra những chi tiết
ngồi bàn giấy không thấy (state thật cần những gì, luồng lỗi nào hay xảy ra).

Luồng thực tế:
```
03-bd/screens/<màn>.md  →  prototype (vibecode-pipeline + nextjs-fsd-expert)
                        →  04-dd/screens/<màn>.md  viết TỪ hành vi prototype thật
                        →  08-tdd/<module>.md      tiêu chí nghiệm thu
                        →  thay mock bằng API thật + test
```

Nợ prototype (màn đã dựng nhưng chưa có DD) theo dõi ở `06-plan/PROTOTYPE_DEBT.md`.

---

## Khi nào viết

**Đúng lúc, không viết trước.** Viết DD màn hình khi prototype của màn đó đã được chấp nhận, hoặc
khi màn đó vào thi công thật. Thư mục trống là bình thường.

Skill phụ trách: `dd-generation` (trục màn hình) · `nextjs-fsd-expert` (đọc file này để sinh slice).
