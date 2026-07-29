# 🖼️ 03-bd/screens — Thiết kế cơ bản theo màn hình

Thư mục này giữ **trục màn hình** của Basic Design. Các thư mục còn lại của `03-bd/`
(`architecture/`, `database/`, `security/`, `storage/`) giữ **trục Bounded Context**.

Hai trục, không trùng nhau. Xem §Luật phân chia bên dưới trước khi viết.

---

## Vì sao có hai trục

Backend chia theo Bounded Context (`iam`, `catalog`, `savestate`, `interaction`, `tournament`) — đó là
ranh giới nghiệp vụ.

Frontend thì không cắt theo được: **một màn hình thường chạm nhiều Bounded Context**. Màn
`game_playroom` cần ROM (`catalog`) + save slot (`savestate`) + chat và lịch sử (`interaction`).
Ép nó vào một BC là sai bản chất.

Nên: thiết kế backend theo BC, thiết kế màn hình theo màn.

---

## 🚧 Luật phân chia (đọc trước khi viết một chữ)

| Nội dung | Viết ở | KHÔNG viết ở |
| :--- | :--- | :--- |
| Bảng, cột, index, migration | `03-bd/database/` | ❌ screens |
| Cơ chế xác thực, RBAC, OWASP | `03-bd/security/` | ❌ screens |
| Giao tiếp giữa module, event, outbox | `03-bd/architecture/` | ❌ screens |
| Bucket, presigned URL, retention | `03-bd/storage/` | ❌ screens |
| Hợp đồng endpoint (request/response/lỗi) | `04-dd/api/<module>.md` | ❌ screens |
| Vùng layout, cây component, state của màn | **`03-bd/screens/`** | — |
| Màn này *tiêu thụ* endpoint nào | **`03-bd/screens/`** (chỉ liệt kê + link) | — |
| Điều hướng giữa các màn | **`03-bd/screens/`** | — |

**Luật cứng:** file trong `screens/` **không bao giờ định nghĩa lại hợp đồng API**. Nó chỉ ghi
`POST /auth/login` → trỏ tới `04-dd/api/iam.md §2`. Định nghĩa hai lần là bảo đảm sẽ lệch nhau.

Tương tự: **không có logic backend** trong `screens/`. Nếu đang viết về transaction, lock hay
event thì đã sai thư mục.

---

## Đặt tên file

Dùng **đúng slug** của file tương ứng trong `02-rd/screens/` — để `grep` một tên là ra cả chuỗi
RD → BD → DD → code:

| RD (đã có) | BD (thư mục này) | DD |
| :--- | :--- | :--- |
| `02-rd/screens/home_discovery.md` | `03-bd/screens/home_discovery.md` | `04-dd/screens/home_discovery.md` |
| `auth_modal.md` | `auth_modal.md` | `auth_modal.md` |
| `game_playroom.md` | `game_playroom.md` | `game_playroom.md` |
| `profile_settings.md` | `profile_settings.md` | `profile_settings.md` |
| `favorites_history.md` | `favorites_history.md` | `favorites_history.md` |
| `admin_dashboard.md` | `admin_dashboard.md` | `admin_dashboard.md` |

`02-rd/screens/ui_ux_guidelines.md` không phải màn hình — là quy chuẩn chung, không có bản BD/DD
tương ứng.

---

## Nội dung một file BD màn hình

```markdown
# BD màn hình — <Tên màn>

> Nguồn: 02-rd/screens/<file>.md · Bounded Context tiêu thụ: <danh sách> · Cập nhật: <YYYY-MM-DD>

## 1. Mục đích & phạm vi
[Màn này giải quyết việc gì. Cái gì KHÔNG thuộc màn này]

## 2. Vùng layout
[Chia màn thành các vùng có tên. Sơ đồ ASCII. Mỗi vùng 1 dòng mô tả]

## 3. Danh mục thành phần
| # | Thành phần | Loại | Vùng | Dữ liệu nguồn | Ghi chú |
[Liệt kê đủ control người dùng thấy được. Đây là danh mục để đối chiếu khi audit UI]

## 4. Trạng thái màn hình
| Trạng thái | Khi nào | Hiển thị gì |
[Ít nhất: đang tải · rỗng · lỗi · chưa đăng nhập (nếu có) · không có quyền (nếu có)]

## 5. API tiêu thụ
| Thao tác | Endpoint | Hợp đồng chi tiết |
| Tải danh sách game | `GET /games` | [04-dd/api/catalog.md §2](../../04-dd/api/catalog.md) |
[CHỈ liệt kê + link. Không chép request/response vào đây]

## 6. Điều hướng
| Từ đâu tới | Đi đâu | Điều kiện |

## 7. Quyền truy cập
[Công khai / cần đăng nhập / cần quyền FUNCTION:ACTION nào]

## 8. Chưa chốt
| Mục | Ai quyết |
[Xoá mục này nếu không còn gì treo]
```

---

## Khi nào viết

Theo nguyên tắc của `06-plan/DOC_FIX_PLAN.md`: **viết đúng lúc, không viết trước 3 tháng.**
Viết BD màn hình khi màn đó sắp được dựng — không phải viết cả 6 màn ngay.

Thư mục này để trống là **bình thường**, không phải thiếu sót.

Skill phụ trách: `bd-generation`. Trục màn hình đi vào đây; trục Bounded Context đi vào 4 thư mục kia.
