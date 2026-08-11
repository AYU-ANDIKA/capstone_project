# FindIT — Sistem Lost & Found Kampus Berbasis Web

> 🚧 Project sedang dibangun bertahap (Phase 2 dari 10). Dokumentasi lengkap akan ditambahkan di Phase 24.

## Status Saat Ini (Phase 2)

- [x] Project structure (backend + frontend)
- [x] Express app skeleton dengan security middleware dasar (helmet, cors)
- [x] Centralized error handler dasar
- [x] Docker + Docker Compose (backend + postgres)
- [x] Environment variable configuration
- [x] Prisma schema lengkap: User, RefreshToken, Category, Report, ReportImage, Claim, Notification
- [x] Initial migration (`prisma/migrations/20260811000000_init`)
- [x] Seed data (kategori, user demo tiap role, contoh laporan & klaim)

## Tech Stack

- **Backend:** Node.js, Express.js, Prisma ORM, PostgreSQL, JWT, bcrypt, Multer, Zod
- **Frontend:** HTML, CSS, Vanilla JavaScript (Fetch API)
- **Infra:** Docker, Docker Compose

## Menjalankan Phase 1 (cek koneksi dasar)

### Opsi A — Local (tanpa Docker)

Prasyarat: Node.js 18+, PostgreSQL berjalan secara lokal.

```bash
cd backend
cp .env.example .env
# edit .env, sesuaikan DATABASE_URL dengan Postgres lokal Anda
npm install
npx prisma generate
npx prisma migrate dev --name init
npm run dev
```

Buka `http://localhost:5000/api/health` → harus mengembalikan:

```json
{ "success": true, "message": "FindIT API is running", "data": { "env": "development", "timestamp": "..." } }
```

### Opsi B — Docker Compose

Prasyarat: Docker & Docker Compose terinstall.

```bash
cp .env.example .env
# edit .env, isi JWT_SECRET dan JWT_REFRESH_SECRET dengan string acak
docker compose up --build
```

Backend akan berjalan di `http://localhost:5000`, Postgres di `localhost:5432`.

Cek: `http://localhost:5000/api/health`

## Struktur Project

```
backend/
├── src/
│   ├── config/         # env loader, prisma client
│   ├── controllers/     # (Phase 3+)
│   ├── middlewares/     # error handler, auth (Phase 3+)
│   ├── routes/           # API routes
│   ├── services/          # (Phase 5+)
│   ├── validators/        # (Phase 4+)
│   ├── utils/              # ApiError, ApiResponse, asyncHandler
│   ├── app.js
│   └── server.js
├── prisma/
│   ├── schema.prisma      # full schema (User, Report, Claim, dst) — Phase 2
│   ├── seed.js            # data dummy: kategori, user tiap role, laporan, klaim
│   └── migrations/
├── uploads/
├── Dockerfile
└── package.json

frontend/                  # (Phase 8+)
docker-compose.yml
```

## Roadmap Phase

1. ✅ Project setup, Express, Prisma, Postgres, Docker
2. ✅ Database schema, migration, seed
3. Authentication (JWT, bcrypt, middleware)
4. Report API (CRUD, validation, search, filter)
5. File upload & storage abstraction
6. Smart Matching algorithm
7. Claim system & notifications
8. Frontend (HTML/CSS/vanilla JS)
9. Security hardening & error handling
10. Docker finalization & full documentation

---
*README ini akan diperluas menjadi dokumentasi lengkap (API docs, ERD, auth flow, dll) di Phase 24.*
