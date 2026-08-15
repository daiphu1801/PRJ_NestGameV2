# Màn Duyệt Theo Hệ Máy (Systems Browse)

Đặc tả **yêu cầu** cho hai route duyệt game theo hệ máy: danh mục hệ máy và danh sách game của một hệ máy.

> Tạo 2026-08-13 theo `DEC-2026-0813-systems-dynamic-catalog`. Yêu cầu chung (trạng thái, i18n, thiết bị,
> hiệu năng) ở `02-rd/screens/README.md` §3 — không chép lại ở đây.

---

## 1. Vì sao có màn này

Hệ máy là danh mục **động** trong `catalog.systems`, seed 18 giá trị (`req.md` mục B). Ba lý do màn này
tồn tại thay vì nhồi hết vào trang chủ:

1. **18 hệ máy không trình bày được bằng tabs trên header.** Bản cũ của `home_discovery.md` giả định 3 hệ
   máy nên làm tabs — không còn đúng.
2. **SEO.** Mỗi hệ máy cần URL riêng để search engine index được, đi cùng yêu cầu locale-trong-URL
   (`req.md` mục G, phần SEO). Bộ lọc client-side không sinh URL.
3. **Trang chủ giữ vai trò khám phá**, không phải trình bày danh mục. Nhồi cả hai vào một màn thì cái nào
   cũng làm nửa vời.

## 2. Hai route

| Route | Nội dung |
| :--- | :--- |
| `/systems` | Danh mục hệ máy — mỗi hệ máy một thẻ, kèm số game hiện có |
| `/systems/{slug}` | Danh sách game của một hệ máy, có lọc thể loại + sắp xếp + phân trang |

`{slug}` là slug của bản ghi trong `catalog.systems`. Slug không tồn tại hoặc hệ máy chưa có game nào
publish → xem §6.

---

## 3. Trang danh mục hệ máy (`/systems`)

Cần hiển thị, cho mỗi hệ máy:

- **Tên hệ máy** — lấy từ `catalog.system_translations` theo locale đang xem, không hardcode.
- **Số game đang publish** của hệ máy đó. Số này phải đếm sau khi loại game đã soft-delete
  (`DEC-2026-0805-game-soft-delete-retention`) — không đếm game người dùng không mở được.
- **Màu nhận diện** của hệ máy (thuộc tính của bản ghi hệ máy, không phải bảng màu hardcode trong code).
- **Nhãn engine** khi engine không phải `libretro`: hệ máy `flash` và `j2me` chạy engine riêng và có giới
  hạn khác (Flash không lưu được tiến trình, `req.md` mục B). Người dùng cần biết trước khi bấm vào.

**Hệ máy chưa có game nào** vẫn hiển thị, ở trạng thái vô hiệu hoá kèm nhãn "chưa có game". Ẩn đi thì
admin vừa thêm hệ máy mới sẽ tưởng thao tác thất bại.

**Thứ tự hiển thị** phải là thuộc tính sắp xếp được của bản ghi hệ máy, không phải thứ tự chèn vào DB —
admin cần đưa hệ máy chủ lực lên trước.

---

## 4. Trang danh sách theo hệ máy (`/systems/{slug}`)

Cần:

- **Tiêu đề** là tên hệ máy theo locale, kèm số game và một dòng mô tả ngắn của hệ máy.
- **Danh sách game phân trang từ server** (`req.md` mục B), không tải hết rồi lọc ở client.
- **Lọc theo thể loại** trong phạm vi hệ máy này.
- **Sắp xếp** theo: điểm đánh giá, lượt chơi, ngày thêm mới (`req.md` mục B). Mặc định: lượt chơi giảm dần.
- **Thẻ game** giống thẻ ở trang chủ — dùng lại, không thiết kế biến thể mới.
- **Liên kết ngược** về `/systems`.

**Điều kiện lọc phải nằm trong URL** (query param cho thể loại / sắp xếp / trang). Người dùng chia sẻ hoặc
tải lại trang phải thấy đúng cái họ đang xem. Đây là lý do màn này tồn tại — dùng state client thì mất
chính cái giá trị đó.

---

## 5. Điều hướng

| Từ đâu | Đi đâu | Điều kiện |
| :--- | :--- | :--- |
| Header của mọi màn | `/systems` | Luôn có |
| Bộ lọc hệ máy ở `home_discovery` | `/systems/{slug}` | Khi người dùng chọn đúng một hệ máy |
| Thẻ hệ máy ở `/systems` | `/systems/{slug}` | Hệ máy có ít nhất 1 game publish |
| Badge hệ máy trên thẻ game | `/systems/{slug}` | Luôn có |
| Thẻ game | `game_detail` | Luôn có |

Quyền truy cập: **công khai**, không cần đăng nhập. Đây là bề mặt SEO chính của hệ thống.

---

## 6. Trạng thái riêng của màn này

Ngoài các trạng thái chung ở `README.md` §3.1:

| Trạng thái | Khi nào | Hiển thị gì |
| :--- | :--- | :--- |
| Slug không tồn tại | `/systems/xyz` với `xyz` không có trong `catalog.systems` | Trang 404 (`error_pages.md`), **không** chuyển hướng im lặng về `/systems` |
| Hệ máy không còn game nào | Hệ máy có bản ghi nhưng 0 game publish | Trạng thái rỗng tại chỗ, giữ tiêu đề hệ máy, kèm liên kết về `/systems` |
| Lọc không ra kết quả | Còn game nhưng bộ lọc thể loại loại hết | Trạng thái rỗng **kèm nút xoá bộ lọc** — phân biệt với "hệ máy không có game" |

Hai trạng thái rỗng cuối phải khác nhau về mặt câu chữ. Gộp làm một thì người dùng không biết là do bộ lọc
của mình hay do kho game trống.

---

## 7. Mục treo — chốt 2026-08-13

| Mục | Chốt |
| :--- | :--- |
| Hệ máy có trang mô tả riêng không | **Không.** Chỉ **một dòng mô tả ngắn tối đa 200 ký tự**, dịch được như tên hệ máy (`admin/taxonomy.md` §4). Dòng này dùng ở tiêu đề `/systems/{slug}` và thẻ ở `/systems` |
| Số hệ máy hiện ở bộ lọc trang chủ | Vẫn chốt khi viết BD `home_discovery` — thuần bố cục |

Hệ máy **ngưng sử dụng** (`DEC-2026-0813-taxonomy-deactivate-not-delete`) **không hiện** ở `/systems`; truy
cập thẳng `/systems/{slug}` của hệ máy đó trả **404**, không phải trang rỗng — với người dùng thì nó không
còn tồn tại.
