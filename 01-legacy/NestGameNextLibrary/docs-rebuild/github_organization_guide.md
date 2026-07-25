# 🐙 Hướng dẫn Tổ chức GitHub & Triển khai Git Submodules (NestGame v2)

Tài liệu này hướng dẫn chi tiết cách cấu hình, khởi tạo và vận hành cấu trúc Git phân rã. Trong mô hình này, các tài liệu thiết kế (**RD, BD, DD**) được tổ chức chi tiết thành các thư mục chuyên biệt trực thuộc **Repository cha `PRJ_NestGameV2`**, chỉ có **`coding-space`** và **`legacy_sot`** được cấu hình dưới dạng **Git Submodules**.

---

## 📐 1. Sơ đồ cấu trúc Repository

Hệ thống được tổ chức chi tiết tại Local như sau:

```text
PRJ_NestGameV2/ (Repo cha trên GitHub - Chứa docs chi tiết và cấu hình chung)
├── .git/
├── .gitmodules
├── docker-compose.infra.yml    # Khởi chạy PostgreSQL, Redis, MinIO local
├── README.md
│
├── 01-rd/                      # Thư mục Requirement Definition (Đặc tả yêu cầu)
│   ├── req/                    # Đặc tả yêu cầu chức năng & phi chức năng chi tiết
│   ├── screens/                # Thiết kế giao diện (UI Mockups) & luồng màn hình
│   ├── overview/               # Tổng quan dự án và bối cảnh nghiệp vụ
│   ├── system/                 # Đặc tả phạm vi hệ thống & kiến trúc nghiệp vụ
│   └── input/                  # Tài liệu thô và tài nguyên đầu vào
│
├── 02-bd/                      # Thư mục Basic Design (Thiết kế cơ bản)
│   ├── database/               # Thiết kế Schemas, bảng, indexes & quan hệ thực thể (ERD)
│   ├── architecture/           # Sơ đồ khối logic, luồng Event giao tiếp giữa các modules
│   ├── security/               # Thiết kế luồng Auth (Double Token), CORS, CSRF, Rate Limiting
│   └── storage/                # Cấu hình lưu trữ tệp tin (S3 Bucket & Key structure)
│
├── 03-dd/                      # Thư mục Detail Design (Thiết kế chi tiết)
│   ├── api/                    # Đặc tả chi tiết Request/Response payload, DTOs, Error Codes
│   ├── logic/                  # Thuật toán xử lý phức tạp, State Machine (lưu game)
│   ├── jobs/                   # Thiết kế Cronjob, background workers (Outbox poller)
│   └── validation/             # Quy tắc validate dữ liệu đầu vào & bộ lọc Jsoup Sanitizer
│
│   ─── Dưới đây là các Git Submodules ───
├── coding-space/               --> Git Submodule (Repo: nestgame-coding-space)
│   ├── backend/                # Spring Boot Monolith
│   ├── frontend/               # Next.js Web App
│   └── j2me-emulator/          # Trình giả lập J2ME
│
└── legacy_sot/                 --> Git Submodule (Repo: nestgame-legacy-sot)
    └── [mã nguồn dự án cũ]
```

---

## 🛠️ 2. Các bước khởi tạo & Cấu hình

### Bước 1: Tạo các Repository trên GitHub
Tạo 3 repository riêng biệt trên GitHub:
1. `PRJ_NestGameV2` (Repo cha)
2. `nestgame-coding-space` (Repo chứa mã nguồn mới)
3. `nestgame-legacy-sot` (Repo chứa mã nguồn cũ)

---

### Bước 2: Thiết lập cấu trúc tại Local

Chạy các lệnh sau trên Terminal của bạn:

```bash
# 1. Clone repo cha về máy
git clone https://github.com/your-username/PRJ_NestGameV2.git
cd PRJ_NestGameV2

# 2. Tạo cấu trúc thư mục tài liệu chi tiết trực tiếp trong repo cha
mkdir -p 01-rd/req 01-rd/screens 01-rd/overview 01-rd/system 01-rd/input
mkdir -p 02-bd/database 02-bd/architecture 02-bd/security 02-bd/storage
mkdir -p 03-dd/api 03-dd/logic 03-dd/jobs 03-dd/validation

# 3. Thêm submodule coding-space
git submodule add https://github.com/your-username/nestgame-coding-space.git coding-space

# 4. Thêm submodule legacy_sot
git submodule add https://github.com/your-username/nestgame-legacy-sot.git legacy_sot

# 5. Commit và đẩy toàn bộ cấu trúc lên GitHub
git add .
git commit -m "infrastructure: structure detailed docs folders and add submodules"
git push origin main
```

---

## 🔄 3. Quy trình làm việc hàng ngày (Daily Workflow)

### A. Đồng bộ dự án về máy mới
```bash
git clone --recursive https://github.com/your-username/PRJ_NestGameV2.git
```

### B. Cập nhật Tài liệu (RD, BD, DD)
Vì tài liệu nằm trực tiếp ở Repo cha, bạn commit và push trực tiếp lên repo cha:
```bash
# Ví dụ: Sửa đổi cấu trúc database
git add 02-bd/database/
git commit -m "docs(database): update index design for catalog games"
git push origin main
```

### C. Cập nhật Mã nguồn (`coding-space` hoặc `legacy_sot`)
Khi lập trình ở thư mục submodule:
```bash
# 1. Di chuyển vào submodule
cd coding-space
git checkout main

# 2. Code, commit và push ở repo con
git add .
git commit -m "feat(backend): implement game history api"
git push origin main

# 3. Quay lại repo cha để cập nhật con trỏ commit của submodule
cd ..
git add coding-space
git commit -m "code: update coding-space reference"
git push origin main
```

---

## 💡 4. Cấu hình tự động hóa nhánh cho Submodule

Chạy các lệnh sau tại repo cha để cấu hình submodule luôn theo dõi nhánh `main` khi đồng bộ:

```bash
git config -f .gitmodules submodule.coding-space.branch main
git config -f .gitmodules submodule.legacy_sot.branch main
```

Khi muốn đồng bộ nhanh toàn bộ code mới nhất của cả repo cha lẫn các submodule con:
```bash
git pull && git submodule update --remote --merge
```
