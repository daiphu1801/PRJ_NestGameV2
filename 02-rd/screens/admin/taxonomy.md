# Trang Danh Mục: Thể Loại & Hệ Máy (Admin Taxonomy)

Quản lý hai danh mục của kho game: **Thể loại (Categories)** và **Hệ máy (Systems)**.

> Tạo 2026-08-13. `req.md` mục A2 đòi CRUD Categories và Systems nhưng 6 tab của `admin_dashboard.md` cũ
> không có trang nào — đây là khoảng trống phát hiện khi rà RD trước BD. Yêu cầu chung của khu vực admin ở
> `admin_shell.md`; yêu cầu chung mọi màn ở `02-rd/screens/README.md` §3.

---

## 1. Vì sao hai danh mục chung một trang

Cả hai là danh mục phẳng của cùng một Bounded Context (`catalog`), CRUD giống nhau, đều cần bảng dịch, và
đều chỉ được dùng làm thuộc tính của game. Admin sửa chúng cùng lúc khi mở kho game ra chuẩn hoá.

Hai tab trong cùng một trang, không phải hai trang.

**Hệ máy là trang bắt buộc phải có**, không phải tiện dụng: hệ máy giờ là danh mục **động**
(`DEC-2026-0813-systems-dynamic-catalog`) — không có trang này thì không ai thêm được hệ máy mới, và cả
`user/systems_browse` cùng bộ lọc ở trang chủ không có dữ liệu để hiển thị.

---

## 2. Tab Hệ máy (Systems)

### 2.1 Mỗi hệ máy khai gì

Theo `req.md` mục B:

| Trường | Ghi chú |
| :--- | :--- |
| Slug | Định danh dùng trong URL `/systems/{slug}` — **không đổi được sau khi tạo** (xem §2.3) |
| Tên hiển thị | Theo từng ngôn ngữ, lưu ở `catalog.system_translations` — nhập được cả `vi` và `en` |
| Phần mở rộng ROM cho phép | Ví dụ `.nes`, `.gba`. Trang quản lý game dùng giá trị này để chặn upload sai loại (`games.md` §2) |
| Engine phát | `libretro` · `flash` · `j2me` (`DEC-2026-0813-three-play-engines`) |
| Màu nhận diện | Dùng cho badge hệ máy trên thẻ game — là **dữ liệu**, không phải bảng màu cứng trong code |
| Thứ tự hiển thị | Sắp xếp được, để admin đưa hệ máy chủ lực lên trước |

### 2.2 Hành động

**Thêm** · **sửa** · **xoá** · **đổi thứ tự**. Mọi mutation sinh Audit Log.

### 2.3 Ba ràng buộc bắt buộc

- **Không xoá được hệ máy đang có game.** Phải chặn kèm số game đang dùng, không phải xoá rồi để game
  thành mồ côi. Nếu muốn cho xoá thì phải quyết chính sách với những game đó — hiện chưa có, xem §4.
- **Slug không đổi được sau khi tạo.** Nó nằm trong URL `/systems/{slug}` đã được index và chia sẻ; đổi là
  làm chết mọi liên kết cũ. Muốn đổi tên thì sửa **tên hiển thị**, không sửa slug.
- **Thiếu bản dịch phải nhìn thấy được.** Hệ máy có `vi` mà chưa có `en` thì trang này phải chỉ ra, không
  im lặng fallback — người dùng `en` sẽ thấy tên tiếng Việt mà không ai biết.

### 2.4 Tập seed ban đầu

18 hệ máy (`req.md` mục B). Đây là **dữ liệu seed**, không phải danh sách cố định — trang này tồn tại chính
để danh sách đó thay đổi được.

---

## 3. Tab Thể loại (Categories)

- Mỗi thể loại khai: slug, tên hiển thị theo từng ngôn ngữ (`catalog.category_translations`), thứ tự.
- Hành động: **thêm** · **sửa** · **xoá** · **đổi thứ tự**. Sinh Audit Log.
- **Không xoá được thể loại đang có game** — cùng ràng buộc như §2.3.
- **Slug không đổi được sau khi tạo** nếu thể loại xuất hiện trong URL lọc.
- Thiếu bản dịch phải nhìn thấy được.

Một game thuộc **nhiều** thể loại (bộ lọc ở trang chủ là multi-select, `req.md` mục B) — nên xoá một thể
loại không làm game mất chỗ đứng, khác với hệ máy.

---

## 4. Ba mục treo — chốt 2026-08-13

| Mục | Chốt |
| :--- | :--- |
| Xoá danh mục đang có game | **Không xoá — chỉ "ngưng sử dụng"** (`DEC-2026-0813-taxonomy-deactivate-not-delete`). Xem §4.1 |
| Hệ máy có mô tả dài không | **Không.** Một dòng mô tả ngắn, **tối đa 200 ký tự**, dịch được như tên. Đủ cho tiêu đề trang `/systems/{slug}` (`user/systems_browse.md` §4); trang bách khoa về từng máy console không phải việc của sản phẩm này |
| Khai thêm gì cho engine `libretro` | Vẫn chốt khi viết BD — phụ thuộc cách EmulatorJS nạp core |

### 4.1 Ngưng sử dụng thay cho xoá

Mỗi danh mục có cờ **đang dùng / ngưng dùng**:

- Danh mục **ngưng dùng** biến khỏi bộ lọc phía người chơi và khỏi ô chọn khi tạo game mới.
- **Game cũ vẫn chạy bình thường** và vẫn hiện đúng badge/thể loại của nó — không có game nào thành mồ côi.
- **Xoá cứng chỉ mở khi không còn game nào dùng** danh mục đó.

Đây là lối thoát cho tình huống thật: một hệ máy thêm nhầm, hoặc một thể loại không dùng nữa, mà admin
không có cách nào dọn khỏi giao diện ngoài việc xoá — và xoá thì kéo theo game.
