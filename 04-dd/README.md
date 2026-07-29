# 🔧 04-dd: Thiết Kế Chi Tiết (Detail Design)

Tài liệu để **viết code**. Đây là tầng cuối trước khi thi công: mọi thứ ở đây phải cụ thể tới mức
một người chưa dự họp cũng code được.

> ⚠️ Trạng thái hiện tại: **còn mỏng**. `07-review/DOC_REVIEW.md` xếp "DD gần như trống" vào lỗ hổng
> lớn nhất của bộ tài liệu. Được viết dần theo từng module (batch B3 của `06-plan/DOC_FIX_PLAN.md`),
> **không viết đủ hết rồi mới code**.

---

## Hai trục tài liệu

| Trục | Thư mục | Đơn vị | Ai đọc |
| :--- | :--- | :--- | :--- |
| **Bounded Context** (backend) | `api/` · `logic/` · `validation/` · `jobs/` | 1 module = `iam`, `catalog`, `savestate`, `interaction`, `tournament` | Người viết backend |
| **Màn hình** (frontend) | `screens/` | 1 màn = `home_discovery`, `auth_modal`, … | Người dựng frontend |

Vì sao hai trục: backend cắt theo ranh giới nghiệp vụ; nhưng **một màn hình thường chạm nhiều
Bounded Context** (playroom cần `catalog` + `savestate` + `interaction`), nên không cắt màn theo BC được.

---

## Danh mục

### `api/`
- **[api.md](api/api.md)** — **danh mục endpoint toàn hệ thống** (method · path · xác thực · mô tả),
  nhóm theo module, kèm quy ước i18n và quy ước error code. Đây là **index**, không phải chi tiết.
- `api/<module>.md` — chi tiết từng endpoint của một module: request schema, response schema,
  error code, status, idempotency, luồng xử lý, truy cập dữ liệu, test viewpoint.
  *Chưa có file nào — viết khi module vào thi công.*

### `logic/`
- **[logic.md](logic/logic.md)** — logic nghiệp vụ: thuật toán nén save state, quản lý online/offline
  bằng Redis, đồng bộ Netplay.
- `logic/<module>.md` — khối logic per module: trigger → tiền điều kiện → bước xử lý → hậu điều kiện
  → event phát ra.

### `validation/`
- **[validation.md](validation/validation.md)** — Jsoup sanitizer chống XSS, validate DTO ở
  Controller, CORS, CSP.
- `validation/<module>.md` — validate mức trường: trường · rule · error code · tầng nào enforce.

### `jobs/`
- **[jobs.md](jobs/jobs.md)** — job định kỳ và bất đồng bộ.
- `jobs/<module>.md` — trigger · tần suất · idempotency · xử lý khi thất bại.

### `screens/`
- **[screens/README.md](screens/README.md)** — hợp đồng nội dung + luật phân chia.
- `screens/<màn>.md` — bản đồ slice FSD, props/event từng component, validate client, trạng thái
  loading/empty/error, i18n key, a11y, test viewpoint.
  *Chưa có file nào — viết sau khi prototype của màn được chấp nhận.*

---

## Luật cứng để không sinh drift

1. **Hợp đồng API định nghĩa đúng MỘT chỗ**: `api/<module>.md`. `screens/` chỉ liệt kê + link.
2. **Không có logic backend trong `screens/`**. Transaction, lock, event → `logic/`.
3. **zod schema client trong `screens/` phải khớp rule trong `validation/<module>.md`.** Lệch nhau thì
   FE cho qua, BE mới chặn — người dùng nhận lỗi ở bước sau. Buộc phải lệch thì ghi rõ vì sao.
4. **Cùng slug xuyên tầng**: `home_discovery.md` phải xuất hiện ở `02-rd/screens/`,
   `03-bd/screens/`, `04-dd/screens/`. `grep home_discovery` là ra cả chuỗi.
5. **Không bịa citation.** Nói "theo BD" phải trỏ được file:dòng.

---

## Vị trí trong quy trình

RD quy định: **RD → BD → Prototype → DD** ([02-rd/overview/overview.md:4](../02-rd/overview/overview.md)).

Với **backend**: DD viết trước khi code module.
Với **màn hình**: DD viết **sau prototype** — đúng thứ tự RD đặt ra, vì prototype phơi ra chi tiết
ngồi bàn giấy không thấy được.

Đi kèm mỗi DD là tiêu chí nghiệm thu ở `08-tdd/<module>.md`, viết **cùng một lượt** với DD.

Skill phụ trách: `dd-generation` (viết DD) · `tdd-generation` (viết tiêu chí nghiệm thu) ·
`testcase-generation` (sinh test từ DD + tiêu chí).
