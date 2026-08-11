# Phase 2 — Cara Pasang & Menjalankan

## 1. Salin file ke project Anda

Salin isi folder `backend/prisma/` di zip ini **menimpa** folder `backend/prisma/`
yang sudah ada dari Phase 1 (schema placeholder `HealthCheck` akan digantikan
skema penuh).

## 2. Tambahkan config `seed` di `backend/package.json`

Tambahkan blok berikut di level root object `package.json` (sejajar dengan
`"scripts"`, `"dependencies"`, dst):

```json
"prisma": {
  "seed": "node prisma/seed.js"
}
```

Ini membuat `npx prisma db seed` (dan auto-seed setelah `migrate dev` pertama
kali) menjalankan `prisma/seed.js`.

## 3. Jalankan migration + seed

Karena sandbox saya tidak bisa mengakses `binaries.prisma.sh` (di luar allowlist
jaringan saya — sama seperti kendala di Phase 1), saya **tidak bisa** menjalankan
`prisma generate` / `prisma migrate dev` di sini untuk memverifikasi langsung ke
Postgres. File `migration.sql` di `prisma/migrations/20260811000000_init/` sudah
saya tulis tangan agar identik dengan `schema.prisma` (nama tabel, kolom, index,
foreign key semua sudah dicocokkan manual), tapi **jalankan salah satu opsi di
bawah di komputer Anda** untuk memastikan:

**Opsi A — biarkan Prisma generate migration-nya sendiri (disarankan):**
```bash
cd backend
# hapus folder migrations bawaan zip ini dulu jika Anda ingin Prisma generate ulang dari nol
npx prisma generate
npx prisma migrate dev --name init
# ini otomatis apply migration + jalankan seed
```

**Opsi B — pakai migration.sql yang sudah saya siapkan:**
```bash
cd backend
npx prisma generate
npx prisma migrate deploy   # apply migration.sql yang sudah ada di zip
npx prisma db seed
```

**Docker Compose:**
```bash
docker compose up --build
# lalu di container/local, jalankan migrate & seed seperti di atas
# (atau tambahkan langkah ini ke Dockerfile/entrypoint di phase finalisasi nanti)
```

## 4. Verifikasi

```bash
npx prisma studio
```
Anda akan melihat tabel: `users`, `refresh_tokens`, `categories`, `reports`,
`report_images`, `claims`, `notifications` — terisi data dummy dari seed
(2 kategori sample, 4 user, 2 laporan, 1 klaim).

## 5. Login demo dari seed

| Role       | Email                | Password        |
|------------|-----------------------|------------------|
| Admin      | admin@findit.test     | Admin123!        |
| Petugas    | petugas@findit.test   | Petugas123!      |
| Mahasiswa  | ayu@student.test      | Mahasiswa123!    |
| Mahasiswa  | diva@student.test     | Mahasiswa123!    |

## Ringkasan skema (Phase 2)

- **User** — role `MAHASISWA` / `PETUGAS` / `ADMIN`, field `nim` unik untuk mahasiswa.
- **RefreshToken** — token (hashed) per sesi/device, mendukung multi-device login & revoke (dipakai Phase 3).
- **Category** — kategori barang (Elektronik, Dokumen, dst).
- **Report** — laporan `LOST`/`FOUND`, status `OPEN → MATCHED → CLAIMED/CLOSED`.
- **ReportImage** — 1-ke-banyak foto per laporan (siap untuk local & Cloudinary di Phase 5).
- **Claim** — klaim atas laporan FOUND, status `PENDING/APPROVED/REJECTED`, dicatat siapa yang me-review.
- **Notification** — notifikasi per user (klaim masuk, klaim disetujui/ditolak, dst — dipakai Phase 7).

`MatchSuggestion` (tabel untuk Smart Matching) **sengaja belum dibuat** di Phase 2
ini — akan ditambahkan sebagai migration baru di **Phase 6** sesuai roadmap, supaya
tidak mendahului scope.

Siap lanjut ke **Phase 3 (Authentication: JWT, bcrypt, middleware)**?
