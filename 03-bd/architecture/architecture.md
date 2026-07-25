# 📘 Tài liệu Thiết kế Cơ bản (Basic Design - BD)

## Dự án: NestGame v2 - Modular Monolith Architecture

Tài liệu **BD (Basic Design)** này đặc tả thiết kế kỹ thuật chi tiết cho mô hình **Modular Monolith** (Đơn khối phân mô-đun) của hệ thống **NestGame v2**. Nội dung bao gồm sơ đồ phân vùng logic, thiết kế cơ sở dữ liệu (PostgreSQL Schemas), đặc tả cơ chế giao tiếp bất đồng bộ qua Spring Application Events, thiết kế bảo mật Spring Security JWT tích hợp, và thiết lập cấu hình chạy Docker Compose ở local.

---

---

## 🌐 1. Sơ đồ Triển khai & Cấu trúc Phân vùng Logic (System Architecture)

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

## 🔄 3. Giao tiếp Bất đồng bộ qua Spring Application Events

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
> **Cấu hình Virtual Threads (Spring Boot 3.2+):** Để kích hoạt việc sử dụng Virtual Threads (luồng ảo) cho các tác vụ bất đồng bộ `@Async` và toàn bộ request HTTP nhằm tối ưu tài nguyên, ta thêm cấu hình sau vào `application.properties`:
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