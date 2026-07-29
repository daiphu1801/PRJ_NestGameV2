## 🗄️ 2. Thiết kế Cơ sở Dữ liệu (PostgreSQL Schemas Separation)

Để chuẩn bị sẵn sàng cho việc phân tách thành Microservices sau này, cơ sở dữ liệu PostgreSQL (`nestgame_db`) sẽ được chia làm 5 **Schemas** độc lập đại diện cho các Bounded Contexts. Không tạo khóa ngoại (Foreign Key) chéo giữa các Schemas khác nhau.

```sql
-- Tạo các Schema độc lập
CREATE SCHEMA IF NOT EXISTS iam;
CREATE SCHEMA IF NOT EXISTS catalog;
CREATE SCHEMA IF NOT EXISTS savestate;
CREATE SCHEMA IF NOT EXISTS interaction;
CREATE SCHEMA IF NOT EXISTS tournament;
```

### A. Schema Định danh (`iam`)

Quản lý thông tin tài khoản, phân quyền của người dùng.

```sql
-- Bảng Người dùng
CREATE TABLE iam.users (
    id UUID PRIMARY KEY,
    email VARCHAR(150) UNIQUE NOT NULL,
    username VARCHAR(50) UNIQUE NOT NULL,
    password_hash VARCHAR(100),          -- Cho phép NULL nếu chỉ dùng đăng nhập MXH
    display_name VARCHAR(50) NOT NULL,
    avatar_url VARCHAR(255),
    bio TEXT,
    keybinding_config TEXT,              -- Lưu JSON cấu hình phím điều khiển
    preferred_locale VARCHAR(5) DEFAULT 'vi', -- 'vi' | 'en' — dùng để chọn template email (i18n nhóm 4)
    status VARCHAR(20) DEFAULT 'ACTIVE', -- ACTIVE, BANNED, PENDING
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Bảng Liên kết Tài khoản Mạng xã hội / OAuth2 (Google, Facebook, Github, Yahoo, ...)
CREATE TABLE iam.user_social_accounts (
    id UUID PRIMARY KEY,
    user_id UUID REFERENCES iam.users(id) ON DELETE CASCADE,
    provider VARCHAR(20) NOT NULL,       -- GOOGLE, FACEBOOK, GITHUB, YAHOO...
    provider_user_id VARCHAR(100) NOT NULL, -- ID người dùng từ bên thứ ba
    email VARCHAR(150),                  -- Email từ bên thứ ba (nếu có)
    email_verified BOOLEAN DEFAULT FALSE,-- Provider có xác thực email này chưa (Google: email_verified)
    linked_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP, -- Thời điểm liên kết, phục vụ audit
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT unique_provider_user UNIQUE (provider, provider_user_id)
);

-- Bảng Vai trò (Roles)
CREATE TABLE iam.roles (
    id SERIAL PRIMARY KEY,
    name VARCHAR(20) UNIQUE NOT NULL -- ROLE_USER, ROLE_ADMIN
);

-- Bảng Chức năng / Tài nguyên (Functions)
CREATE TABLE iam.functions (
    id SERIAL PRIMARY KEY,
    name VARCHAR(50) UNIQUE NOT NULL,    -- e.g., 'CATALOG_GAME', 'TOURNAMENT', 'SAVE_STATE', 'COMMENT'
    description VARCHAR(150)
);

-- Bảng Hành động (Actions)
CREATE TABLE iam.actions (
    id SERIAL PRIMARY KEY,
    name VARCHAR(20) UNIQUE NOT NULL,     -- e.g., 'CREATE', 'READ', 'UPDATE', 'DELETE'
    description VARCHAR(150)
);

-- Bảng phân quyền chi tiết (Role - Function - Action)
CREATE TABLE iam.role_function_actions (
    role_id INT REFERENCES iam.roles(id) ON DELETE CASCADE,
    function_id INT REFERENCES iam.functions(id) ON DELETE CASCADE,
    action_id INT REFERENCES iam.actions(id) ON DELETE CASCADE,
    PRIMARY KEY (role_id, function_id, action_id)
);

-- Bảng liên kết User - Role
CREATE TABLE iam.user_roles (
    user_id UUID REFERENCES iam.users(id) ON DELETE CASCADE,
    role_id INT REFERENCES iam.roles(id) ON DELETE CASCADE,
    PRIMARY KEY (user_id, role_id)
);

-- Bảng Refresh Token (để revoke session / đăng xuất từ xa)
CREATE TABLE iam.refresh_tokens (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL,
    token_hash VARCHAR(100) UNIQUE NOT NULL,
    device_info VARCHAR(200),
    expires_at TIMESTAMP WITH TIME ZONE NOT NULL,
    revoked BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Bảng Nhật ký hoạt động Admin (Audit Log)
CREATE TABLE iam.admin_activity_logs (
    id BIGSERIAL PRIMARY KEY,
    admin_user_id UUID NOT NULL,
    action VARCHAR(30) NOT NULL,         -- CREATE, UPDATE, DELETE, BAN
    target_type VARCHAR(30) NOT NULL,    -- USER, GAME, CATEGORY, COMMENT
    target_id VARCHAR(50),
    details TEXT,
    ip_address VARCHAR(45),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

### B. Schema Danh mục Game (`catalog`)

Quản lý thông tin trò chơi, tệp ROM và đồng bộ lượt chơi.

```sql
-- Bảng Hệ máy (Systems)
CREATE TABLE catalog.systems (
    id SERIAL PRIMARY KEY,
    name VARCHAR(50) NOT NULL,           -- e.g., 'Nintendo Entertainment System'
    code VARCHAR(20) UNIQUE NOT NULL,    -- e.g., 'NES', 'GBA', 'SNES'
    description TEXT
);

-- Bảng Thể loại
CREATE TABLE catalog.categories (
    id SERIAL PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    display_name VARCHAR(100) NOT NULL,
    slug VARCHAR(60) UNIQUE NOT NULL,
    icon_url VARCHAR(255),
    description TEXT
);

-- Bảng Trò chơi (Game Aggregate Root)
CREATE TABLE catalog.games (
    id UUID PRIMARY KEY,
    title VARCHAR(150) NOT NULL,
    slug VARCHAR(160) UNIQUE NOT NULL,
    description TEXT,
    rom_s3_key VARCHAR(255) NOT NULL,
    system_id INT REFERENCES catalog.systems(id), -- Tham chiếu đến bảng Hệ máy
    thumbnail_url VARCHAR(255),
    is_featured BOOLEAN DEFAULT FALSE,
    play_count INT DEFAULT 0,
    average_rating DECIMAL(3,2) DEFAULT 0.0,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Bảng liên kết Game - Category
CREATE TABLE catalog.game_categories (
    game_id UUID REFERENCES catalog.games(id) ON DELETE CASCADE,
    category_id INT REFERENCES catalog.categories(id) ON DELETE CASCADE,
    PRIMARY KEY (game_id, category_id)
);

-- ===== Bảng dịch dữ liệu danh mục (i18n nhóm 3) =====
-- Cột `display_name` / `description` ở 2 bảng gốc bên trên được coi là bản GỐC (locale mặc định 'vi').
-- Các bản dịch bổ sung lưu ở 2 bảng dưới đây.

CREATE TABLE catalog.category_translations (
    category_id INT REFERENCES catalog.categories(id) ON DELETE CASCADE,
    locale VARCHAR(5) NOT NULL,          -- 'vi', 'en'
    display_name VARCHAR(100) NOT NULL,
    description TEXT,
    PRIMARY KEY (category_id, locale)
);

CREATE TABLE catalog.system_translations (
    system_id INT REFERENCES catalog.systems(id) ON DELETE CASCADE,
    locale VARCHAR(5) NOT NULL,
    name VARCHAR(50) NOT NULL,
    description TEXT,
    PRIMARY KEY (system_id, locale)
);
```

> [!IMPORTANT]
> **Quy tắc đọc dữ liệu đa ngôn ngữ:**
> 1. Backend đọc locale từ header `Accept-Language` của request, `LEFT JOIN` bảng dịch tương ứng và **fallback về bản gốc** nếu thiếu bản dịch cho locale đó — thiếu bản dịch phải hiển thị tiếng Việt, không được hiển thị rỗng.
> 2. Hai bảng này rất nhỏ và gần như không đổi → **cache toàn bộ vào Redis** theo key `cache:categories:{locale}` / `cache:systems:{locale}`, invalidate khi Admin sửa. Không JOIN lại ở mỗi request.
> 3. **Không** đặt bản dịch của danh mục vào file JSON của Frontend: Admin có quyền thêm thể loại mới qua UI, nếu bản dịch nằm ở Frontend thì mỗi lần thêm thể loại phải deploy lại Frontend.
> 4. Bảng `catalog.games` **không** có bảng dịch — tên game là danh từ riêng, mô tả game chưa đa ngôn ngữ ở Phase 1–2 (quyết định có chủ đích, xem RD mục G). Khi cần, thêm `catalog.game_translations` theo đúng mẫu này.

### C. Schema Lưu Tiến trình (`savestate`)

Quản lý các slot lưu game. Chỉ lưu khóa S3 và thông tin slot, dữ liệu nhị phân nằm hoàn toàn trên S3.

```sql
CREATE TABLE savestate.save_states (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL,
    game_id UUID NOT NULL,
    slot_index INT NOT NULL CHECK (slot_index BETWEEN 1 AND 5),
    state_s3_key VARCHAR(255) NOT NULL,
    thumbnail_s3_key VARCHAR(255),
    status VARCHAR(20) DEFAULT 'PENDING', -- PENDING (đang upload), COMPLETED (thành công), FAILED (lỗi)
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT unique_user_game_slot UNIQUE (user_id, game_id, slot_index)
);
```

### D. Schema Tương tác (`interaction`)

Quản lý đánh giá, bình luận và lịch sử chơi.

```sql
-- Bảng Bình luận (đã sanitize XSS)
CREATE TABLE interaction.comments (
    id BIGSERIAL PRIMARY KEY,
    user_id UUID NOT NULL,               -- Liên kết lỏng
    user_display_name VARCHAR(50),       -- Cache hiển thị
    game_id UUID NOT NULL,               -- Liên kết lỏng
    content TEXT NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Bảng Đánh giá
CREATE TABLE interaction.ratings (
    user_id UUID NOT NULL,
    game_id UUID NOT NULL,
    score INT CHECK (score BETWEEN 1 AND 5),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (user_id, game_id)
);

-- Bảng Lịch sử chơi game (Partitioned theo thời gian)
CREATE TABLE interaction.play_history (
    id BIGSERIAL,
    user_id UUID NOT NULL,
    game_id UUID NOT NULL,
    played_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    duration_seconds INT DEFAULT 0,
    PRIMARY KEY (id, played_at)
) PARTITION BY RANGE (played_at);

> [!IMPORTANT]
> **Tự động quản lý Phân vùng (Partition Automation):**
> Vì PostgreSQL không tự động sinh các bảng phân vùng con khi hết tháng/năm, nếu không được tạo sẵn hệ thống sẽ bị lỗi `INSERT` crash khi chuyển sang tháng mới. Hệ thống áp dụng 2 giải pháp phòng thủ:
> 1. **Spring Scheduler:** Viết Cronjob định kỳ chạy vào ngày 28 hàng tháng, quét thời gian hiện tại và tự động thực thi script tạo trước bảng phân vùng của tháng kế tiếp (ví dụ: `CREATE TABLE IF NOT EXISTS interaction.play_history_y2026m08 PARTITION OF interaction.play_history FOR VALUES FROM ('2026-08-01') TO ('2026-09-01')`).
> 2. **pg_partman Extension:** Đối với hạ tầng Docker chạy thực tế, tích hợp extension `pg_partman` để hệ quản trị cơ sở dữ liệu tự động kiểm soát chu kỳ sống và phân rã các bảng phân vùng con.

-- Bảng Game yêu thích
CREATE TABLE interaction.favorites (
    user_id UUID NOT NULL,
    game_id UUID NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (user_id, game_id)
);
```

### E. Schema Giải đấu & Đối kháng (`tournament`)

Quản lý thông tin đăng ký giải đấu và chia cặp đấu đối kháng.

```sql
-- Bảng Giải đấu
CREATE TABLE tournament.tournaments (
    id UUID PRIMARY KEY,
    title VARCHAR(150) NOT NULL,
    description TEXT,
    game_id UUID NOT NULL,               -- Game ROM được chọn thi đấu (liên kết lỏng)
    tournament_type VARCHAR(30) NOT NULL,-- SPEEDRUN, HIGH_SCORE, REALTIME_VERSUS
    status VARCHAR(20) DEFAULT 'DRAFT',  -- DRAFT, REGISTRATION, ACTIVE, COMPLETED, CANCELLED
    max_participants INT DEFAULT 64,
    start_at TIMESTAMP WITH TIME ZONE,
    end_at TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Bảng Người tham gia (Bảng xếp hạng giải đấu)
CREATE TABLE tournament.participants (
    id BIGSERIAL PRIMARY KEY,
    tournament_id UUID REFERENCES tournament.tournaments(id) ON DELETE CASCADE,
    user_id UUID NOT NULL,               -- Liên kết lỏng sang iam.users
    user_display_name VARCHAR(50),       -- Lưu đệm tên người dùng hiển thị
    best_score INT DEFAULT 0,            -- Điểm số tốt nhất đạt được (cho HIGH_SCORE)
    best_time_ms BIGINT DEFAULT 99999999,-- Thời gian chạy nhanh nhất (cho SPEEDRUN)
    status VARCHAR(20) DEFAULT 'ACTIVE', -- ACTIVE, ELIMINATED
    joined_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Bảng Cặp đấu đối kháng (Tournament Bracket Matches)
CREATE TABLE tournament.matches (
    id UUID PRIMARY KEY,
    tournament_id UUID REFERENCES tournament.tournaments(id) ON DELETE CASCADE,
    player1_id UUID NOT NULL,            -- Liên kết lỏng người chơi 1
    player2_id UUID NOT NULL,            -- Liên kết lỏng người chơi 2
    round_number INT NOT NULL,           -- Vòng đấu (Vòng 1, Vòng 2, Tứ kết, Bán kết, Chung kết)
    match_order INT NOT NULL,            -- Thứ tự trận trong vòng (để vẽ sơ đồ nhánh đấu)
    player1_result_url VARCHAR(255),    -- File save state/replay của Player 1 dùng để verify chống hack
    player2_result_url VARCHAR(255),    -- File save state/replay của Player 2 dùng để verify chống hack
    winner_id UUID,                      -- ID người thắng cuộc (NULL nếu chưa có kết quả)
    status VARCHAR(20) DEFAULT 'SCHEDULED', -- SCHEDULED, PLAYING, COMPLETED, DISPUTED
    scheduled_at TIMESTAMP WITH TIME ZONE,
    completed_at TIMESTAMP WITH TIME ZONE
);
```

### F. Database Indexes (Tối ưu truy vấn)

```sql
-- iam
CREATE INDEX idx_users_email ON iam.users(email);
CREATE INDEX idx_users_username ON iam.users(username);
CREATE INDEX idx_user_social_user ON iam.user_social_accounts(user_id);
CREATE INDEX idx_user_social_provider ON iam.user_social_accounts(provider, provider_user_id);
CREATE INDEX idx_role_function_actions ON iam.role_function_actions(role_id, function_id, action_id);
CREATE INDEX idx_refresh_tokens_user ON iam.refresh_tokens(user_id);
CREATE INDEX idx_admin_logs_created ON iam.admin_activity_logs(created_at DESC);

-- catalog
CREATE INDEX idx_games_slug ON catalog.games(slug);
CREATE INDEX idx_games_system ON catalog.games(system_id);
CREATE INDEX idx_games_play_count ON catalog.games(play_count DESC);
CREATE INDEX idx_games_featured ON catalog.games(is_featured) WHERE is_featured = TRUE;
CREATE INDEX idx_categories_slug ON catalog.categories(slug);

-- savestate
CREATE INDEX idx_save_states_user_game ON savestate.save_states(user_id, game_id);

-- interaction
CREATE INDEX idx_comments_game ON interaction.comments(game_id);
CREATE INDEX idx_comments_created ON interaction.comments(created_at DESC);
CREATE INDEX idx_play_history_user ON interaction.play_history(user_id);
CREATE INDEX idx_favorites_user ON interaction.favorites(user_id);

-- tournament
CREATE INDEX idx_participants_tournament ON tournament.participants(tournament_id);
CREATE INDEX idx_matches_tournament ON tournament.matches(tournament_id);
```

### G. Sơ đồ Quan hệ Thực thể (Entity Relationship Diagram)

Dưới đây là sơ đồ ERD tổng quan thể hiện quan hệ giữa các bảng trong từng schema và mối liên kết lỏng (loose coupling) giữa các schema khác nhau:

```mermaid
erDiagram
    %% === SCHEMA IAM ===
    iam_users ||--o{ iam_user_social_accounts : "liên kết MXH"
    iam_users ||--o{ iam_user_roles : "gán vai trò"
    iam_users ||--o{ iam_refresh_tokens : "quản lý phiên"
    iam_roles ||--o{ iam_user_roles : "thuộc về"
    iam_roles ||--o{ iam_role_function_actions : "được cấp quyền"
    iam_functions ||--o{ iam_role_function_actions : "áp dụng cho"
    iam_actions ||--o{ iam_role_function_actions : "hành động"

    iam_users {
        UUID id PK
        VARCHAR email UK
        VARCHAR username UK
        VARCHAR password_hash
        VARCHAR display_name
        VARCHAR status
    }
    iam_roles {
        SERIAL id PK
        VARCHAR name UK
    }
    iam_functions {
        SERIAL id PK
        VARCHAR name UK
    }
    iam_actions {
        SERIAL id PK
        VARCHAR name UK
    }
    iam_role_function_actions {
        INT role_id FK
        INT function_id FK
        INT action_id FK
    }
    iam_user_social_accounts {
        UUID id PK
        UUID user_id FK
        VARCHAR provider
        VARCHAR provider_user_id
    }
    iam_user_roles {
        UUID user_id FK
        INT role_id FK
    }
    iam_refresh_tokens {
        UUID id PK
        UUID user_id FK
        VARCHAR token_hash UK
        BOOLEAN revoked
    }

    %% === SCHEMA CATALOG ===
    catalog_systems ||--o{ catalog_games : "thuộc hệ máy"
    catalog_games ||--o{ catalog_game_categories : "phân loại"
    catalog_categories ||--o{ catalog_game_categories : "chứa game"

    catalog_systems {
        SERIAL id PK
        VARCHAR name
        VARCHAR code UK
    }
    catalog_games {
        UUID id PK
        VARCHAR title
        VARCHAR slug UK
        INT system_id FK
        VARCHAR rom_s3_key
        BOOLEAN is_featured
        INT play_count
    }
    catalog_categories {
        SERIAL id PK
        VARCHAR name
        VARCHAR slug UK
    }

    %% === SCHEMA SAVESTATE (liên kết lỏng) ===
    savestate_save_states {
        UUID id PK
        UUID user_id "liên kết lỏng"
        UUID game_id "liên kết lỏng"
        INT slot_index
        VARCHAR state_s3_key
    }

    %% === SCHEMA INTERACTION (liên kết lỏng) ===
    interaction_comments {
        BIGSERIAL id PK
        UUID user_id "liên kết lỏng"
        UUID game_id "liên kết lỏng"
        TEXT content
    }
    interaction_ratings {
        UUID user_id PK "liên kết lỏng"
        UUID game_id PK "liên kết lỏng"
        INT score
    }
    interaction_play_history {
        BIGSERIAL id PK
        UUID user_id "liên kết lỏng"
        UUID game_id "liên kết lỏng"
        INT duration_seconds
    }
    interaction_favorites {
        UUID user_id PK "liên kết lỏng"
        UUID game_id PK "liên kết lỏng"
    }

    %% === SCHEMA TOURNAMENT (liên kết lỏng) ===
    tournament_tournaments ||--o{ tournament_participants : "tham gia"
    tournament_tournaments ||--o{ tournament_matches : "gồm trận đấu"

    tournament_tournaments {
        UUID id PK
        VARCHAR title
        UUID game_id "liên kết lỏng"
        VARCHAR status
    }
    tournament_participants {
        BIGSERIAL id PK
        UUID tournament_id FK
        UUID user_id "liên kết lỏng"
    }
    tournament_matches {
        UUID id PK
        UUID tournament_id FK
        UUID player1_id "liên kết lỏng"
        UUID player2_id "liên kết lỏng"
        UUID winner_id
    }
```

> [!NOTE]
> Các bảng thuộc schema `savestate`, `interaction`, `tournament` sử dụng **liên kết lỏng (Loose Coupling)** với `iam.users` và `catalog.games` — chỉ lưu `UUID` tham chiếu mà không tạo Foreign Key chéo schema. Điều này cho phép tách module thành microservice độc lập trong tương lai mà không cần thay đổi cấu trúc database.

### H. Chiến lược Caching Redis (Key Patterns & TTL)

Redis được sử dụng cho 4 mục đích chính trong hệ thống, mỗi loại có cấu trúc key và thời gian sống (TTL) riêng biệt:

| Mục đích | Cấu trúc Key | Kiểu dữ liệu Redis | TTL | Mô tả |
| :--- | :--- | :--- | :--- | :--- |
| Cache danh sách Game | `cache:games:page:{page}:size:{size}` | `STRING (JSON)` | 10 phút | Cache kết quả phân trang danh sách game |
| Cache chi tiết Game | `cache:game:{gameId}` | `STRING (JSON)` | 30 phút | Cache thông tin chi tiết 1 game |
| Cache Game nổi bật | `cache:games:featured` | `STRING (JSON)` | 15 phút | Danh sách game nổi bật hiển thị trên trang chủ |
| Bảng xếp hạng lượt chơi | `leaderboard:games` | `SORTED SET` | Không hết hạn | Score = tổng lượt chơi, dùng `ZREVRANGE` để lấy Top N |
| Mã OTP xác thực | `otp:forgot-password:{email}` | `STRING` | 5 phút | Mã OTP 6 chữ số, tự hủy sau 5 phút |
| Đếm thử OTP | `otp:attempts:{email}` | `STRING (counter)` | 5 phút | Giới hạn tối đa 3 lần thử, reset khi hết TTL |
| Khóa phân tán Save State | `lock:save-state:user:{userId}:game:{gameId}:slot:{slot}` | `STRING (Redisson Lock)` | 30 giây | Chặn ghi đè đồng thời từ nhiều thiết bị |
| Trạng thái Online | `presence:user:{userId}` | `STRING` | 60 giây | Heartbeat cập nhật mỗi 30 giây, hết hạn = offline |
| Rate Limiting | `rate-limit:{ip}:{endpoint}` | `STRING (Bucket4j)` | Tùy endpoint | Token Bucket cho từng IP |

> [!IMPORTANT]
> **Chiến lược xóa Cache (Cache Invalidation):** Khi Admin thêm/sửa/xóa game hoặc khi có sự kiện `GamePlayedEvent`, hệ thống sẽ xóa các key cache liên quan bằng pattern `cache:games:*` và `cache:game:{gameId}` để đảm bảo dữ liệu hiển thị luôn nhất quán.

### I. Chiến lược Lưu trữ S3/MinIO (Bucket & Object Key Structure)

Hệ thống sử dụng MinIO (tương thích AWS S3 API) để lưu trữ các file nhị phân. Cấu trúc bucket và key được thiết kế như sau:

| Bucket | Mục đích | Cấu trúc Object Key | Ví dụ |
| :--- | :--- | :--- | :--- |
| `nestgame-roms` | Lưu file ROM game | `roms/{systemCode}/{gameId}.{ext}` | `roms/NES/550e8400-e29b.nes` |
| `nestgame-avatars` | Lưu ảnh đại diện người dùng | `avatars/{userId}.{ext}` | `avatars/7c9e6679-7425.webp` |
| `nestgame-savestates` | Lưu file Save State nhị phân (đã nén GZIP) | `savestates/{userId}/{gameId}/slot-{index}.gz` | `savestates/7c9e6679/550e8400/slot-3.gz` |
| `nestgame-thumbnails` | Lưu ảnh thumbnail game và screenshot Save State | `thumbnails/games/{gameId}.webp` hoặc `thumbnails/savestates/{saveId}.png` | `thumbnails/games/550e8400.webp` |

**Cơ chế bảo mật truy cập file ROM & Tải dữ liệu gián tiếp:**
* File ROM **không được phép** truy cập công khai (Public Access bị tắt hoàn toàn).
* **Luồng Tải ROM (Download):** Khi người dùng đã xác thực bấm "Play Game", Backend sinh ra một **Presigned GET URL** có thời hạn ngắn (10 phút) và trả về cho Frontend. Frontend dùng URL này để tải ROM trực tiếp từ S3/MinIO mà không đi qua Backend, giúp giảm tải băng thông cho máy chủ.
* **Luồng Lưu tiến trình (Upload Save State - Chống nghẽn băng thông Backend):** Thay vì gửi file nhị phân lớn từ Frontend qua Backend rồi mới đẩy lên S3 (gây quá tải cổng mạng của Backend khi có hàng ngàn người chơi cùng lưu game), hệ thống áp dụng luồng tải lên gián tiếp:
  1. Frontend gọi API `POST /api/v1/save-states/request-upload` (chỉ gửi thông tin metadata: `gameId`, `slotIndex`).
  2. Backend kiểm tra quyền hạn, tạo bản ghi trong bảng `savestate.save_states` với trạng thái `PENDING`. Sau đó, gọi S3/MinIO để tạo một **Presigned PUT URL** có thời hạn 5 phút và trả về cho Frontend.
  3. Frontend sử dụng Web Worker để nén dữ liệu Save State (GZIP) rồi thực hiện tải lên trực tiếp bằng phương thức `PUT` đến **Presigned PUT URL** được cung cấp.
  4. Sau khi tải lên thành công, Frontend gọi API xác nhận `POST /api/v1/save-states/confirm-upload` (hoặc MinIO gửi Webhook ngược lại Backend) để chuyển trạng thái bản ghi từ `PENDING` sang `COMPLETED`.


---