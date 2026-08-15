# Màn Hình Trang Chủ & Khám Phá (Home & Discovery)

Màn hình Trang chủ là cổng vào chính của người dùng, được xây dựng theo bố cục Bento Grid lồng kính hiện đại để hiển thị nội dung phong phú và cho phép lọc tìm game tốc độ cao.

> **Cập nhật 2026-08-13.** Ba thay đổi: (1) bỏ tabs hệ máy trên header theo
> `DEC-2026-0813-systems-dynamic-catalog` — hệ máy là danh mục động 18 giá trị, không trình bày được bằng
> tabs; (2) bỏ giá trị token nền tối viết thẳng trong tài liệu theo `DEC-2026-0803-light-mode-primary` —
> token lấy ở `ui_ux_guidelines.md`; (3) yêu cầu chung (trạng thái, i18n, thiết bị, hiệu năng) chuyển về
> `02-rd/screens/README.md` §3, không chép lại ở đây.

---

## 1. Cấu trúc Bố cục (Layout Wireframe)

Giao diện trang chủ chia làm 3 cấu phần chính:
1. **Floating Header (Thanh điều hướng nổi):** đặc tả ở `02-rd/screens/shared/app_shell.md` — header dùng
   cho **mọi màn người chơi**, không riêng trang chủ, nên không đặc tả lại ở đây.
2. **Hero Carousel (Khu vực Nổi bật):**
    *   Khung kính lớn ở trên cùng chiếm 2/3 chiều rộng màn hình.
    *   Hiển thị ảnh nền mờ chất lượng cao của game hot, giới thiệu ngắn và nút "QUICK PLAY" nổi bật (token
        nút ở `ui_ux_guidelines.md` §3 — không dùng neon glow trên nền sáng).
    *   **Nguồn nội dung:** game được admin đánh dấu **Nổi bật** ở `admin/games.md` §2 — do người chọn, không
        phải tự lấy theo lượt chơi. Khối "Top game xu hướng" bên dưới đã làm việc theo số liệu rồi; để cả hai
        cùng tự động thì trang chủ hiện hai lần cùng một danh sách.
    *   **Số lượng: 3-5 game.** Ít hơn 3 thì không cần carousel (hiện một khối tĩnh); nhiều hơn 5 thì slide
        cuối không ai thấy.
    *   **Không autoplay.** Chuyển slide bằng nút và chấm chỉ mục, có nhãn cho trình đọc màn hình. Autoplay
        làm nội dung nhảy dưới tay người đang đọc, và vi phạm `prefers-reduced-motion` (`README.md` §3.4).
        Nếu về sau vẫn muốn autoplay thì phải kèm nút tạm dừng.
    *   **Khi chưa có game nào được đánh dấu Nổi bật:** ẩn hẳn khối, đẩy lưới game lên — **không** hiện khung
        rỗng và **không** tự lấy đại một game để lấp chỗ.
    *   Ảnh của slide đầu tiên là ứng viên LCP của trang (`req.md` NFR §A: LCP ≤ 2.5s) — nó phải được ưu tiên
        tải, các slide sau thì không.
3. **Bento Grid Modules (Các ô thông tin phụ):**
    *   *Khối 1 — Top game xu hướng:* xếp hạng game theo lượt chơi trong ngày/tuần, nguồn `leaderboard:trending_games` (`req.md` mục D). Công khai, khách cũng xem được.
    *   *Khối 2 — Top người chơi tuần:* 5 người chơi có **tổng thời lượng chơi 7 ngày gần nhất** cao nhất, nguồn `leaderboard:top_players:week` (`req.md` mục D). Công khai. **Không** tính lượt chơi thử của khách — lượt đó không ghi `play_history`.
    *   Hai khối là **hai thứ khác nhau, hai nguồn khác nhau**. Bản cũ của tài liệu này ghi "Top 5 người chơi ... lấy từ Redis ZSet" trong khi ZSet duy nhất `req.md` định nghĩa lúc đó là top **game** — chốt 2026-08-13 theo `DEC-2026-0813-home-two-leaderboards`: giữ cả hai, và thêm ZSet thứ hai vào `req.md`.
    *   Mỗi dòng xếp hạng là một thanh kính mỏng; số thứ hạng dùng font `Press Start 2P` theo `ui_ux_guidelines.md` §5. Bỏ hiệu ứng phát sáng neon của bản cũ (thuộc bộ nền tối).
    *   *Khối 3 — Lịch sử chơi gần đây:* 3 game đã chơi gần nhất của người dùng hiện tại, để tiếp tục nhanh. **Cần đăng nhập** — khách thì thay bằng lời mời đăng nhập ngay trong ô đó, không ẩn ô (ẩn đi thì Bento Grid bị khuyết một mảng).

---

## 2. Lưới Game & Bộ Lọc (Game Explorer Grid)

*  **Bộ lọc hệ máy (System Filter):**
    *   Danh sách hệ máy đọc **động** từ `catalog.systems` (`req.md` mục B), tên hiển thị lấy theo locale từ `catalog.system_translations` — không hardcode tên hệ máy trong màn.
    *   Hiển thị `TẤT CẢ` + một số hệ máy phổ biến nhất dạng chip, kèm lối vào **"Xem tất cả hệ máy"** dẫn sang `/systems`. Số chip hiển thị chốt khi viết BD (`systems_browse.md` §7).
    *   Chip được chọn nổi bật bằng viền + bóng mềm theo `ui_ux_guidelines.md` §1; chip không chọn giảm độ nổi. Bóng neon của bản cũ **không còn dùng** trên nền sáng.
    *   Chọn **đúng một** hệ máy thì điều hướng sang `/systems/{slug}` để URL mang được điều kiện lọc (lý do ở `systems_browse.md` §4). Lọc nhiều hệ máy cùng lúc thì ở lại trang chủ.
*  **Thanh Tìm kiếm (Search Input):**
    *   Input lồng kính tích hợp icon tìm kiếm SVG.
    *   Sử dụng logic **Debounced Search** với thời gian trễ 300ms nhằm hạn chế request liên tục xuống cơ sở dữ liệu.
    *   Trạng thái focus theo token của `ui_ux_guidelines.md` §1 — viền sáng + bóng mềm, không dùng neon glow.
*  **Thẻ Game (Game Card Component):**
    *   Mỗi game hiển thị dạng card kính chứa ảnh bìa (Cover Art), tiêu đề game (font `Orbitron`), badge hệ máy.
    *   **Màu badge hệ máy là thuộc tính của bản ghi hệ máy** trong `catalog.systems`, không phải bảng màu cứng trong code — admin thêm hệ máy mới là có màu ngay, không cần sửa code.
    *   Thẻ game là thành phần **lặp lại nhiều lần** nên dùng kính cấp 2 (gradient đặc, **không** `backdrop-filter`) theo ngân sách hiệu năng ở `README.md` §3.4.
    *   **Hiệu ứng Hover:** Card phóng to nhẹ, viền chuyển sang màu nhận diện của hệ máy đó và nút bấm "PLAY NOW" xuất hiện dạng overlay mượt mà (≤ 200ms).
    *   Thẻ game dùng lại ở `systems_browse` và `favorites_history` — **một thiết kế, không biến thể theo màn**.

### 2.1 Sắp xếp và phân trang

Bổ sung 2026-08-13 (đợt 4). `req.md` mục B đòi sắp xếp và phân trang từ API nhưng màn này trước đây không
có chỗ nào dùng tới.

| Yêu cầu | Chốt |
| :--- | :--- |
| Tiêu chí sắp xếp | **Lượt chơi · Điểm đánh giá · Mới thêm** (`req.md` mục B). Mặc định: lượt chơi giảm dần |
| Khi đang có từ khoá tìm kiếm | Thêm lựa chọn **Liên quan nhất** và đặt làm mặc định — sắp theo lượt chơi lúc đang tìm là chôn kết quả khớp nhất xuống dưới |
| Phân trang | **Phân trang từ server**, có nút trang, **không** cuộn vô hạn |
| Số game mỗi trang | **24** — chia hết cho lưới 2/3/4/6 cột nên không để lại hàng cuối lệch |
| Trạng thái nằm trong URL | `q` (từ khoá) · `system` · `category` · `sort` · `page` đều là query param |

**Vì sao không cuộn vô hạn:** trang chủ là bề mặt SEO và là chỗ người dùng chia sẻ liên kết; cuộn vô hạn thì
không có URL cho trang 2, không quay lại được đúng chỗ vừa xem, và cuộn tới footer là bất khả thi. Cùng lý
do đã ghi ở `user/systems_browse.md` §4 (điều kiện lọc phải nằm trong URL).

Đổi bộ lọc hoặc cách sắp xếp thì **về trang 1** và giữ vị trí cuộn ở đầu lưới, không giữ số trang cũ.

### 2.2 Tìm kiếm không ra kết quả

`req.md` mục B có `pg_trgm` fuzzy search nhưng không nói màn hình làm gì khi trống. Chốt (đợt 4):

- **Không làm cơ chế "có phải bạn muốn tìm" riêng.** Trạng thái rỗng hiển thị thẳng **danh sách game gần
  đúng nhất** theo cùng chỉ số tương đồng trigram đang dùng để tìm — cùng một truy vấn, hạ ngưỡng tương
  đồng. Làm một từ điển gợi ý riêng là dựng thêm một hệ thống để giải quyết việc `pg_trgm` đã làm được.
- Nói rõ đây là **kết quả gần đúng**, không trộn lẫn với kết quả khớp thật.
- Kèm **nút xoá bộ lọc** khi trống là do bộ lọc chứ không phải do từ khoá — hai trạng thái rỗng khác nhau
  phải khác câu chữ (cùng luật với `user/systems_browse.md` §6).
- Gõ **dưới 2 ký tự** thì chưa tìm, hiện gợi ý nhập thêm — không gọi API và không hiện "không có kết quả".

Tìm kiếm không dấu phải ra kết quả có dấu (`req.md` mục B) — đây là yêu cầu nghiệp vụ, không phải chi tiết
kỹ thuật: người Việt gõ "pokemon" phải ra "Pokémon".

### 2.3 Khách chưa đăng nhập thấy gì

Toàn bộ trang chủ **công khai**: hero, lưới game, bộ lọc, tìm kiếm, hai khối xếp hạng. Chỉ hai chỗ khác:

- Khối "Lịch sử chơi gần đây" đổi thành lời mời đăng nhập **ngay trong ô** (§1) — không ẩn ô.
- Nút Yêu thích trên thẻ game vẫn hiện; bấm thì mời đăng nhập tại chỗ (`user/game_detail.md` §3), không đá
  ra khỏi trang.
