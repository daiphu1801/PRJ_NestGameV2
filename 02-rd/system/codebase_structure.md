# Cấu Trúc Codebase & Thiết Kế Module (Codebase Structure)

Cấu trúc workspace và phân tầng Clean Architecture của backend.

> **Viết lại 2026-08-13 — cả ba mục đều lệch thực tế.** Bản cũ: §1 ghi tên workspace sai, có thư mục
> `.agent/` không tồn tại, thiếu 4 thư mục tài liệu, và đặt `docker-compose.yml` + `database/` ở root — trái
> `DEC-2026-0810-infra-in-coding-submodule`. §2 dùng bố cục `domain/repository` + `application/usecase` — đã
> bị thay bởi `DEC-2026-0810-ports-in-out-cqrs`. §3 gọi tên `SaveGameUseCase` không còn tồn tại.
>
> **SoT của cấu trúc là CODE** (`05-coding/backend/`). Khi hai bên lệch, code thắng — nhưng phải sửa tài
> liệu ngay để không trôi tiếp.

---

## 1. Workspace

```text
prj_nestgameV2/                     # Repo tài liệu (PRJ_NestGameV2)
├── .claude/                        # Cấu hình agent: skills, agents, commands, rules — NGOÀI git
├── .nexa/                          # SoT điều phối: control/, config.yaml — NGOÀI git
├── 01-legacy/NestGameNextLibrary/  # Mã nguồn v1 — đối chiếu, không phải đích
├── 02-rd/                          # Requirements: overview · req · system · screens · input
├── 03-bd/                          # Basic Design: architecture · database · security · storage · screens
├── 04-dd/                          # Detail Design: api · logic · validation · jobs · screens
├── 05-coding/                      # [SUBMODULE] PRJ_NestGameV2-coding — toàn bộ code + hạ tầng local
├── 06-plan/                        # Kế hoạch sống — NGOÀI git
├── 07-review/                      # Bản ghi review — NGOÀI git
├── 08-tdd/                         # Tiêu chí nghiệm thu AC-nn
├── 09-layoutBase/                  # Bộ layout gốc — nguồn token Liquidglass
└── CLAUDE.md                       # Hướng dẫn agent — NGOÀI git
```

`.claude` / `.nexa` / `06-plan` / `07-review` / `CLAUDE.md` nằm ngoài git **có chủ đích**, không phải sót —
`DEC-2026-0806-agent-config-not-tracked`.

### Submodule `05-coding`

```text
05-coding/                          # Repo riêng: PRJ_NestGameV2-coding
├── backend/                        # Maven multi-module, Spring Boot 4 + JDK 21
├── frontend/                       # Next.js 16, FSD
├── coding-packs/                   # Artifact điều phối của skill nexa
├── scripts/
├── .husky/                         # Cơ chế hook DUY NHẤT (DEC-2026-0806-githooks-husky-single)
├── .githooks/                      # Chỉ còn định nghĩa convention tên branch/commit
├── package.json                    # pnpm workspace
├── README.md
└── SETUP_GUIDE.md
```

**Hạ tầng local nằm trong `05-coding`, KHÔNG ở workspace root** (`DEC-2026-0810-infra-in-coding-submodule`):
`docker-compose.yml` (postgres:16 · redis:7 · minio + minio-init), `database/init/00-schemas.sql`,
`.env.example`. Lý do: repo cha là repo tài liệu; ai chỉ clone submodule sẽ không có gì để chạy, và schema
bị tách làm đôi giữa hai repo có lịch sử commit khác nhau thì không cách nào bảo đảm chúng cùng phiên bản.

**Trạng thái thực tế 2026-08-13: ba file hạ tầng đó CHƯA TỒN TẠI.** Chỉ có `frontend/.env.example`. Đây là
việc còn phải làm, xem §5.

**Sửa code thì commit trong `05-coding`; sửa tài liệu thì commit ở repo cha.** Hai repo khác nhau.

---

## 2. Backend — Maven multi-module

Năm module đang có (`05-coding/backend/pom.xml`):

| Module | Vai trò |
| :--- | :--- |
| `nestgame-common` | Kiểu dùng chung: `common/domain`, `common/exception`, `common/ports/out`, `common/security` |
| `nestgame-iam` | Bounded Context `iam` |
| `nestgame-catalog` | Bounded Context `catalog` |
| `nestgame-savestate` | Bounded Context `savestate` |
| `nestgame-bootstrap` | Module khởi chạy: `@SpringBootApplication`, gom cấu hình, chạy Modulith `verify()` |

**Hai Bounded Context chưa có module:** `interaction` và `tournament`. Có trong
`.nexa/domain-registry.json` và trong RD, nhưng chưa dựng — đúng nguyên tắc dựng đúng lúc, không phải sót.

**Spring Modulith chỉ dùng để `verify()` ranh giới module** (fail build khi có import chéo trái phép) —
`DEC-2026-0810-modulith-verify-only`. Event Publication Registry so với outbox tự viết là quyết định để
Phase 2.

---

## 3. Bố cục một Bounded Context

Theo `DEC-2026-0810-ports-in-out-cqrs`. Đây là cây thật của `nestgame-savestate`:

```text
nestgame-savestate/src/main/java/com/nestgame/savestate/
├── domain/                     # --- LÕI NGHIỆP VỤ, không phụ thuộc tầng nào ---
│   ├── model/                  # Aggregate, entity, value object (SaveState, SaveSlot)
│   ├── ports/out/              # Cổng RA của đường ghi: repository, hasher, lock
│   └── exception/              # Ngoại lệ nghiệp vụ (SlotLockedException)
│
├── application/                # --- CA SỬ DỤNG ---
│   ├── ports/in/               # Cổng VÀO: mỗi ca sử dụng một interface, một phương thức
│   ├── ports/out/              # Cổng RA của đường đọc, trả read model
│   ├── command/                # Handler làm ĐỔI trạng thái
│   ├── query/                  # Handler CHỈ đọc
│   └── dto/                    # Command / Query / Response
│
├── infrastructure/             # --- ADAPTER & CẤU HÌNH ---
│   ├── persistence/            # JPA @Entity + adapter hiện thực cổng ra
│   ├── storage/                # Adapter S3/MinIO
│   └── config/                 # Spring Bean, Redisson lock, S3 client
│
└── presentation/               # --- API ---
    ├── controller/             # REST controller
    └── mapper/                 # DTO <-> domain model
```

### Ba điều bản cũ ghi sai

| Bản cũ | Đúng | Vì sao |
| :--- | :--- | :--- |
| `domain/repository/` | Gộp vào `domain/ports/out/` | Repository **là** một cổng ra. Hai thư mục cho cùng một hướng phụ thuộc là chia vô nghĩa |
| `application/usecase/` | Thay bằng cặp `command/` + `query/` | Đường ghi cần bất biến nghiệp vụ và phải đi qua aggregate; đường đọc cần đúng hình dạng màn hình. `catalog` nặng đọc — ép qua aggregate là load thừa và sinh N+1 |
| Không có chỗ khai cổng vào | `application/ports/in/` | Cây cũ chỉ có nửa hướng-ra của ports-and-adapters, nên bề mặt của module chỉ đọc được bằng cách lục controller |

**Cổng vào KHÔNG đặt trong `domain`.** Chữ ký của nó nhận Command/Query, mà Command/Query thuộc tầng
application — đặt trong domain thì domain phải import ngược lên application, đúng thứ Dependency Rule cấm
(`02-rd/overview/overview.md` §1.B). Nên: **cổng ra ở domain, cổng vào ở application.**

**Đây là bố cục, chưa phải CQRS đầy đủ:** chung một database, chung một model lưu trữ, không event sourcing,
không projection dựng sẵn. Tách read store riêng sẽ là một quyết định khác.

---

## 4. Luồng xử lý dữ liệu

Ví dụ lưu save state:

```text
[HTTP POST]
      ↓
presentation/controller       SaveStateController — validate DTO đầu vào
      ↓                       (map DTO sang Command)
application/ports/in          SaveStateUseCase — hợp đồng cổng vào
      ↓
application/command           SaveStateCommandHandler — điều phối, mở transaction
      ├─→ domain/model        SaveState — bất biến nghiệp vụ: slot 1-5, quyền sở hữu
      ├─→ domain/ports/out    LockPort → infrastructure/config (Redisson)
      ├─→ domain/ports/out    StoragePort → infrastructure/storage (nén GZIP, đẩy lên MinIO)
      └─→ domain/ports/out    SaveStateRepository → infrastructure/persistence (ghi metadata Postgres)
```

Đường đọc đi lối khác, ngắn hơn:

```text
[HTTP GET]
      ↓
presentation/controller
      ↓
application/ports/in (query)  →  application/query  →  application/ports/out  →  infrastructure/persistence
```

Đường đọc **không** đi qua aggregate của domain, nhưng vẫn qua cổng có tên trong `application/ports/out` —
không phải controller gọi thẳng Spring Data.

---

## 5. Việc còn phải làm

| Việc | Ghi ở |
| :--- | :--- |
| Tạo `05-coding/docker-compose.yml`, `05-coding/database/init/00-schemas.sql`, `05-coding/.env.example` | `DEC-2026-0810-infra-in-coding-submodule` — quyết định đã chốt, file chưa có |
| Sửa `05-coding/SETUP_GUIDE.md` Phần 0.2 — vẫn ghi "tạo ở workspace root (không nằm trong 05-coding)", ngược hẳn quyết định | Sửa trong submodule, commit riêng |
| Dựng module `nestgame-interaction` và `nestgame-tournament` | Khi tới slice tương ứng |
