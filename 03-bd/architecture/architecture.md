# Tài liệu Thiết kế Cơ bản (Basic Design - BD)

## Dự án: NestGame v2 - Modular Monolith Architecture

Tài liệu **BD (Basic Design)** này đặc tả thiết kế kỹ thuật chi tiết cho mô hình **Modular Monolith** (Đơn khối phân mô-đun) của hệ thống **NestGame v2**. Nội dung bao gồm sơ đồ phân vùng logic, thiết kế cơ sở dữ liệu (PostgreSQL Schemas), đặc tả cơ chế giao tiếp bất đồng bộ qua Spring Application Events, thiết kế bảo mật Spring Security JWT tích hợp, và thiết lập cấu hình chạy Docker Compose ở local.

---

---

## 1. Sơ đồ Triển khai & Cấu trúc Phân vùng Logic (System Architecture)

Trong kiến trúc Modular Monolith, hệ thống chạy chung trên một máy chủ duy nhất dưới dạng một tiến trình Spring Boot đơn lẻ, nhưng được chia tách rõ ràng thành các module ở tầng mã nguồn.

```mermaid
flowchart TD
    %% Client Layer
    User([Người dùng / Trình duyệt]) -->|HTTPS: Cổng 443 / 80| Nginx[Nginx Reverse Proxy]

    subgraph Host [Máy chủ - Docker Host]
        Nginx -->|Port 3000| FE[Next.js Client Container]
        Nginx -->|Port 8080| Monolith[Spring Boot Monolith Application]

        subgraph MonolithModules [Phân vùng Modules Logic bên trong JVM]
            Monolith --> IAM[Module IAM]
            Monolith --> Catalog[Module Catalog]
            Monolith --> SaveState[Module Save State]
            Monolith --> Interaction[Module Interaction]
            Monolith --> Realtime[Module Realtime WebSocket]
            Monolith --> Tournament[Module Tournament]

            %% In-memory Event Communication
            IAM -->|Publish UserRegisteredEvent| SpringEvents{Spring ApplicationEventPublisher}
            Interaction -->|Publish GamePlayedEvent| SpringEvents

            SpringEvents -.->|Async Listen & Handle| Catalog
            SpringEvents -.->|Async Listen & Handle| Interaction
            SpringEvents -.->|Async Listen & Handle| Tournament
        end

        %% Backing Services (Chỉ truy cập nội bộ)
        IAM & Catalog & SaveState & Interaction & Tournament --> DB[(PostgreSQL: nestgame_db)]
        Catalog --> Redis_Cache[(Redis Cache)]
        SaveState --> S3[(MinIO / S3 Storage)]
        SaveState --> Redis_Lock[(Redis Distributed Lock)]
        Interaction --> Redis_Rank[(Redis Sorted Set)]
    end

    %% Styles
    classDef external fill:#f9f,stroke:#333,stroke-width:2px;
    classDef public fill:#bbf,stroke:#333,stroke-width:2px;
    classDef private fill:#dfd,stroke:#333,stroke-width:1px;

    class User external;
    class Nginx,FE,Monolith public;
    class IAM,Catalog,SaveState,Interaction,Realtime,Tournament,DB,S3,Redis_Cache,Redis_Lock,Redis_Rank,SpringEvents private;
```

---

---

## 3. Giao tiếp Bất đồng bộ qua Spring Application Events

Thay vì sử dụng Message Broker Kafka phức tạp, các Module con giao tiếp bất đồng bộ thông qua cơ chế sự kiện nội bộ của Spring Framework. Điều này giúp tối ưu hóa hiệu năng (chạy in-memory trong JVM) và giữ các module tách biệt.

```mermaid
sequenceDiagram
    autonumber
    participant PlayUsecase as PlayHistoryUseCase (Interaction Module)
    participant Publisher as ApplicationEventPublisher (JVM)
    participant Listener as GamePlayedListener (Catalog Module)
    participant DB as PostgreSQL (catalog.games)

    PlayUsecase->>PlayUsecase: Lưu Lịch sử chơi game vào interaction.play_history
    PlayUsecase->>Publisher: publishEvent(GamePlayedEvent)
    Note over PlayUsecase: Kết thúc Request nhanh chóng,<br/>trả kết quả về cho Client (HTTP 200)

    Note over Listener: Sự kiện được đẩy vào luồng ảo chạy bất đồng bộ (@Async)
    Publisher->>Listener: OnApplicationEvent(GamePlayedEvent)
    Listener->>DB: Tăng play_count của Game tương ứng
    Note over Listener: Cập nhật cache Redis cho Top Hot Games
```

### Cấu trúc mã nguồn Event mẫu (Java):

```java
// 1. Định nghĩa Sự kiện Miền (Domain Event)
public record GamePlayedEvent(
    UUID eventId,
    UUID userId,
    UUID gameId,
    int durationSeconds,
    LocalDateTime timestamp
) {}

// 2. Class Lắng nghe Sự kiện ở Module Catalog (Asynchronous Listener)
@Component
public class GamePlayedListener {

    private final GameRepository gameRepository;
    private final RedisTemplate<String, Object> redisTemplate;

    public GamePlayedListener(GameRepository gameRepository, RedisTemplate<String, Object> redisTemplate) {
        this.gameRepository = gameRepository;
        this.redisTemplate = redisTemplate;
    }

    @Async // Chạy bất đồng bộ trên Virtual Thread
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT) // Chỉ chạy sau khi DB gốc đã Commit thành công
    public void handleGamePlayedEvent(GamePlayedEvent event) {
        // Tăng lượt chơi trong PostgreSQL
        gameRepository.incrementPlayCount(event.gameId());

        // Đồng thời cập nhật Redis Leaderboard
        redisTemplate.opsForZSet().incrementScore("leaderboard:games", event.gameId().toString(), 1);
    }
}
```

> [!TIP]
> **Cấu hình Virtual Threads (Spring Boot 4.0, JDK 21):** Để kích hoạt việc sử dụng Virtual Threads (luồng ảo) cho các tác vụ bất đồng bộ `@Async` và toàn bộ request HTTP nhằm tối ưu tài nguyên, ta thêm cấu hình sau vào `application.properties`:
> ```properties
> spring.threads.virtual.enabled=true
> ```

---

### A. Đảm bảo tính tin cậy của Sự kiện qua Transactional Outbox Pattern

Để phòng ngừa rủi ro mất mát dữ liệu sự kiện khi hệ thống bị crash hoặc gặp sự cố ngay sau khi Transaction gốc của DB đã commit (khiến Event Listener không nhận được sự kiện), hệ thống áp dụng thiết kế **Transactional Outbox Pattern**:

1. **Bảng lưu trữ sự kiện (`outbox_events`):** Mỗi Module phát ra sự kiện sẽ sở hữu một bảng Outbox riêng trong schema của mình để đảm bảo tính độc lập và khả năng tách thành microservices độc lập.
   Ví dụ, trong schema `interaction`:
   ```sql
   CREATE TABLE interaction.outbox_events (
       id UUID PRIMARY KEY,
       event_type VARCHAR(100) NOT NULL,    -- Ví dụ: 'GamePlayedEvent'
       payload TEXT NOT NULL,               -- Dữ liệu sự kiện được tuần tự hóa dạng JSON
       status VARCHAR(20) DEFAULT 'PENDING',-- PENDING, PROCESSED, FAILED
       retry_count INT DEFAULT 0,
       created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
       processed_at TIMESTAMP WITH TIME ZONE
   );
   ```

2. **Quy trình thực thi bền vững:**
   * **Ghi đồng thời (Transactional Write):** Khi `PlayHistoryUseCase` thực hiện ghi nhận lịch sử chơi vào bảng `play_history`, nó đồng thời ghi một bản ghi sự kiện `GamePlayedEvent` vào bảng `interaction.outbox_events` **trong cùng một Transaction**. Điều này đảm bảo tính toàn vẹn dữ liệu thông qua cơ chế ACID của PostgreSQL.
   * **Quét và phát sự kiện (Outbox Poller):** Một luồng quét (Spring Scheduler chạy ngầm mỗi 1-2 giây) sẽ đọc các dòng sự kiện có trạng thái `PENDING` trong bảng `outbox_events`.
   * **Cam kết & Thử lại (Retry Guarantee):** Luồng quét phát sự kiện vào `ApplicationEventPublisher`. Nếu module nhận (Catalog) xử lý thành công, status của sự kiện được chuyển sang `PROCESSED`. Nếu xảy ra lỗi (Database timeout, Redis sập, v.v.), hệ thống sẽ tăng `retry_count` và tiếp tục thử lại ở chu kỳ tiếp theo (tối đa 5 lần) trước khi chuyển trạng thái thành `FAILED` để quản trị viên giám sát.

---

### B. Audit Log — ghi bất đồng bộ qua Outbox

Quyết định: `.nexa/control/decision-registry.md → DEC-2026-0803-audit-outbox-async`.
Yêu cầu nghiệp vụ: `02-rd/screens/admin_dashboard.md` §4.

Mọi hành động admin (khoá tài khoản, đổi vai trò, xoá game, xoá bình luận, đổi ma trận quyền) sinh một
bản ghi Audit Log. Bản ghi này đi **qua Outbox**, không ghi đồng bộ vào bảng audit.

#### B.1 Bản ghi audit không thể mất, chỉ có thể chậm

Use case nghiệp vụ ghi **hai** thứ trong **cùng một transaction**: (1) thay đổi nghiệp vụ, và (2) một
dòng `AdminActionEvent` vào `iam.outbox_events`. Vì cùng transaction, ACID của PostgreSQL bảo đảm không
tồn tại trạng thái "hành động đã xảy ra nhưng ý định ghi audit biến mất". Relay có thể chậm, có thể chết
và khởi động lại, nhưng dòng outbox vẫn nằm đó.

Đây là lý do **không cần** ghi audit đồng bộ, và cũng là lý do **không cần** chặn hành động admin khi
relay gặp sự cố (xem B.4).

#### B.2 Vị trí dữ liệu

| Thành phần | Vị trí | Lý do |
| :--- | :--- | :--- |
| `iam.outbox_events` | schema `iam` | Theo đúng quy tắc §3.A: mỗi module sở hữu bảng outbox riêng trong schema của mình. Hành động admin thuộc `iam` vì nó gắn với danh tính và quyền |
| `iam.audit_logs` | schema `iam` | Bảng đích. Đọc bởi tab Nhật ký và bởi mục "Hoạt động admin gần đây" |

Trường tối thiểu của `iam.audit_logs`: thời điểm, `admin_id`, tên admin tại thời điểm ghi (denormalize —
audit phải đọc được cả khi tài khoản admin đã bị xoá), loại hành động, loại và định danh đối tượng chịu
tác động, địa chỉ IP, và `outbox_event_id` để truy vết ngược.

Cấu trúc bảng và index cụ thể: `03-bd/database/`. Ở đây chỉ chốt **bảng nằm ở đâu và vì sao**.

#### B.3 Partition theo thời gian, quyết ngay từ đầu

`iam.audit_logs` chỉ tăng, không bao giờ sửa, và luôn được truy vấn theo khoảng thời gian — đúng hình
dạng cho partition theo tháng (`PARTITION BY RANGE (created_at)`).

Chốt ngay từ thiết kế, **không** để thêm sau: chuyển một bảng đã lớn sang dạng partition đắt hơn nhiều
lần so với tạo đúng từ đầu. B2.2 của `06-plan/DOC_FIX_PLAN.md` cũng đặt Partitioning là mục tiêu học của
Phase 2.

#### B.4 Chống ghi trùng và chính sách khi tồn đọng

**Idempotency.** Relay có thể phát lại cùng một dòng outbox (crash sau khi ghi audit, trước khi đánh
`PROCESSED`). Nên `iam.audit_logs` có ràng buộc unique trên `outbox_event_id`, và relay ghi theo kiểu
bỏ qua nếu đã tồn tại. Không dựa vào việc "relay chắc chắn chỉ chạy một lần".

**Khi hàng đợi tồn đọng — cảnh báo, KHÔNG chặn.** Hành động admin vẫn thực hiện bình thường. Lý do: tính
toàn vẹn đã do B.1 bảo đảm, nên chặn thêm không mua được gì; trong khi để một relay chết làm dừng cả
chức năng quản trị là đổi sự cố nhỏ thành sự cố lớn.

Biểu hiện ra ngoài:

| Tình huống | Hệ thống làm gì |
| :--- | :--- |
| Dòng outbox `PENDING` chưa relay xong | Tab Nhật ký hiện nhãn "đang ghi" cho bản ghi đó (`03-bd/screens/admin_dashboard.md` #30a) |
| Độ trễ của dòng `PENDING` cũ nhất vượt ngưỡng | Log WARN + hiển thị ở hai chỗ (xem B.5). Hành động admin **không** bị chặn |
| Dòng chuyển `FAILED` sau 5 lần thử | Log ERROR — dấu hiệu lỗi lập trình hoặc dữ liệu bẩn, không phải quá tải |

#### B.5 Ngưỡng và kênh cảnh báo

Chốt 2026-08-05 (`DEC-2026-0803-audit-outbox-async`).

| Mức | Điều kiện |
| :--- | :--- |
| **WARN** | Dòng `PENDING` cũ nhất kẹt quá **5 phút**, HOẶC tổng số dòng `PENDING` cùng lúc vượt **500** |
| **ERROR** | Bất kỳ event chuyển sang `FAILED` |

Hai điều kiện WARN là **OR**, không phải AND, và đó là chỗ dễ làm sai:

- **Điều kiện độ trễ thuần là bắt buộc.** Nếu chỉ đếm số lượng thì 499 event kẹt 3 tiếng ở giờ thấp điểm
  sẽ không báo gì — đúng tình huống cần báo nhất.
- **Điều kiện đếm giữ lại** để bắt trường hợp relay còn chạy nhưng không theo kịp lưu lượng.

**Không dùng điều kiện "retry thất bại quá 5 lần".** §3.A chốt event chuyển `FAILED` ngay **tại** lần thứ
5, nên "quá 5 lần" là trạng thái không tồn tại và điều kiện đó sẽ không bao giờ kích hoạt. Mốc đúng là
**chuyển sang `FAILED`**.

**Mức log:** WARN cho tồn đọng (thường tự hết), ERROR chỉ cho `FAILED`. Đặt ERROR cho tồn đọng sẽ gây
alert fatigue rồi không ai đọc log nữa.

Hai kênh hiển thị, cả hai trong Admin Dashboard:

| Kênh | Chi tiết |
| :--- | :--- |
| **Sidebar, khối "Tình trạng hệ thống"** | Chỉ số Outbox nhúng vào đây — **luôn hiển thị ở mọi tab**. Tồn đọng ảnh hưởng audit trail của mọi hành động, nên cảnh báo không được nằm ở chỗ admin có thể không bao giờ mở |
| **Banner trong tab Nhật ký** | Chi tiết hơn: liệt kê event lỗi hoặc kẹt. Lớp chuyên sâu thứ hai |

Giữ `AlertNotificationService` dạng **interface ngỏ** để Phase 2 cắm Email/Slack/Telegram. Phase 1 không
thi công phần gửi — dự án chưa có hạ tầng monitoring nào (`03-bd/` không nhắc Prometheus, Grafana hay
Sentry), nên hai kênh trong UI ở trên là kênh duy nhất người thật nhìn thấy.

#### B.6 Audit cho luồng xoá game

`DEC-2026-0805-game-soft-delete-retention` đưa thêm hai event vào outbox `catalog`:

| Event | Khi nào | Bên nhận làm gì |
| :--- | :--- | :--- |
| `GameSoftDeletedEvent` | Admin soft-delete một game | Dọn **ROM và thumbnail** trên S3 ngay. **Không** đụng save state |
| `SaveStatePurgeEvent` | Job retention phát, 30 ngày sau soft-delete | Dọn file save state trên S3 |

Tên là `GameSoftDeletedEvent`, **không** phải `GameDeletedEvent`: `event_type` là hợp đồng trong bảng
outbox, listener sau này đọc "Deleted" sẽ xử lý như xoá thật, và đổi tên về sau phải migrate dữ liệu.

Chi tiết job retention: `04-dd/jobs/jobs.md` §2.

---