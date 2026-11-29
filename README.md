<div align="center">

<img src="frontend/public/logo-lengkap.png" alt="Logo Nalar" width="320" />

# Nalar

**Hubungkan Idemu. Temukan Pengetahuanmu.**
*Connect your ideas. Find your knowledge.*

Aplikasi web manajemen pengetahuan pribadi berbasis AI: tulis catatan, biarkan AI meringkas dan menemukan konsepnya, cari berdasarkan makna, lihat hubungan antarcatatan dalam knowledge graph, lalu tanyai catatanmu sendiri.

**[Coba aplikasinya](https://nalar-web-app.vercel.app)** · [Cek status API](https://nalar-api-seven.vercel.app/api/v1/health)

</div>

![Tampilan aplikasi Nalar](docs/screenshots/kolase-nalar.png)

> Aplikasi demo memakai paket gratis (Vercel, Neon, Gemini API). Respons pertama setelah lama tidak dipakai bisa lebih lambat, dan pemakaian AI dibatasi per akun. Jangan menyimpan catatan yang sensitif.

## Fitur

- **Akun dan keamanan**: daftar, masuk (JWT), ubah password. Data setiap pengguna terpisah.
- **Catatan**: buat, ubah, hapus, tag, pencarian kata, pengurutan, dan halaman per halaman.
- **Ringkasan dan konsep AI**: satu klik untuk ringkasan dan konsep kunci dari sebuah catatan.
- **Pencarian makna (semantic search)**: menemukan catatan berdasarkan maksud, bukan hanya kata yang sama. Kalau AI sedang tidak tersedia, otomatis beralih ke pencarian kata.
- **Knowledge graph**: catatan yang mirip atau berbagi konsep terhubung otomatis, bisa dijelajahi dan difokuskan.
- **Asisten AI**: menjawab pertanyaan dari catatanmu sendiri, lengkap dengan kartu sumber catatan dan riwayat percakapan. Kalau jawabannya tidak ada di catatan, asisten mengatakannya dengan jujur.
- **Gabung catatan**: 2 sampai 5 catatan digabung menjadi satu dengan bantuan AI, ada pratinjau sebelum disimpan.
- **Koreksi salah ketik**: pencarian dan pertanyaan dikoreksi memakai kamus dari catatanmu.
- **Dashboard**: ringkasan jumlah catatan, konsep, dan hubungan.
- **Nyaman dipakai**: mode gelap, tampilan HP (bilah bawah dan target sentuh yang cukup besar).

<table>
  <tr>
    <td><img src="docs/screenshots/dashboard.png" alt="Dashboard" /></td>
    <td><img src="docs/screenshots/graph.png" alt="Knowledge Graph" /></td>
  </tr>
  <tr>
    <td align="center">Dashboard</td>
    <td align="center">Knowledge Graph</td>
  </tr>
</table>

## Teknologi

| Bagian | Yang dipakai |
|---|---|
| Frontend | Next.js (App Router), React, TypeScript, Tailwind CSS v4, `react-force-graph-2d` |
| Backend | Express 5, TypeScript (ESM), REST di `/api/v1`, Zod untuk validasi |
| Database | PostgreSQL di Neon + `pgvector` (embedding 1536 dimensi, index HNSW) dan `pg_trgm` |
| ORM | Prisma 6 (query vektor memakai raw SQL) |
| Autentikasi | JWT + `bcryptjs` |
| AI | Gemini API lewat endpoint kompatibel OpenAI (ringkasan, konsep, embedding, asisten) |
| Tes | Vitest, Supertest (backend), Testing Library (frontend). AI dan jaringan di-mock |
| Hosting | Vercel (dua project: frontend dan backend) |

## Cara kerja singkat

```
Browser ──► Frontend (Next.js, Vercel)
                │  fetch + token JWT
                ▼
            Backend (Express, Vercel)  ──►  Gemini API (ringkasan, embedding, jawaban)
                │
                ▼
            Neon PostgreSQL + pgvector
```

1. Saat catatan disimpan, backend membuat embedding dan menghitung relasi (`similar` dan `concept`) tanpa memanggil AI tambahan.
2. Pencarian makna mengubah kalimat pencarian menjadi vektor, lalu mencari catatan terdekat milik pengguna itu saja.
3. Asisten mengambil catatan yang relevan, menyusun jawaban hanya dari isi catatan itu, dan menampilkan sumbernya.

## Struktur folder

```
Nalar-web-app/
├── backend/            API Express + Prisma
│   ├── src/            routes, services, middleware, lib
│   ├── prisma/         schema.prisma dan migrasi
│   ├── api/            pintu masuk fungsi Vercel
│   ├── scripts/        skrip bantu (tes keamanan, migrasi DB tes)
│   └── tests/          tes unit dan integrasi
├── frontend/           Aplikasi Next.js
│   ├── src/            app (halaman), components, lib
│   ├── public/         logo dan ikon
│   └── tests/          tes komponen, halaman, unit
└── docs/               dokumentasi (lihat daftar di bawah)
```

## Menjalankan di komputer sendiri

**Yang dibutuhkan:** Node.js 22 atau lebih baru, Git, akun [Neon](https://neon.tech) (gratis), dan API key Gemini (gratis, dari Google AI Studio).

### 1. Ambil kodenya

```powershell
git clone https://github.com/rehamidofficial-web/Nalar-web-app.git
cd Nalar-web-app
```

### 2. Siapkan backend

```powershell
cd backend
npm install
Copy-Item .env.example .env
```

Buka `backend/.env` lalu isi nilainya (jangan pernah di-commit atau dibagikan). Daftar variabel ada di tabel di bawah. Lalu buat tabel di database dan jalankan server:

```powershell
npx prisma migrate deploy
npm run dev
```

Backend jalan di `http://localhost:4000`. Cek `http://localhost:4000/api/v1/health`.

> Migrasi membuat ekstensi `vector` dan `pg_trgm`. Kalau Neon menolak karena izin, jalankan `CREATE EXTENSION vector;` sekali di editor SQL Neon, lalu ulangi migrasi.

### 3. Siapkan frontend

Di jendela PowerShell lain, dari folder utama:

```powershell
cd frontend
npm install
npm run dev
```

Buka `http://localhost:3000`. Frontend memakai `http://localhost:4000/api/v1` kalau `NEXT_PUBLIC_API_URL` tidak diisi.

### Variabel lingkungan

Hanya nama dan fungsi yang ditulis di sini. Nilainya diisi sendiri.

| Variabel | Di mana | Fungsi |
|---|---|---|
| `DATABASE_URL` | backend | Alamat database Neon |
| `JWT_SECRET` | backend | Kunci tanda tangan token. Di produksi minimal 32 karakter |
| `FRONTEND_URL` | backend | Alamat frontend yang boleh memanggil API (CORS) |
| `OPENAI_API_KEY` | backend | API key penyedia AI |
| `OPENAI_BASE_URL` | backend | Alamat API AI (untuk Gemini: endpoint kompatibel OpenAI) |
| `OPENAI_CHAT_MODEL` | backend | Model untuk ringkasan, konsep, dan asisten |
| `OPENAI_EMBEDDING_MODEL` | backend | Model embedding (1536 dimensi) |
| `PORT` | backend | Port lokal (bawaan 4000). Jangan diisi di Vercel |
| `RATE_LIMIT_*` | backend | Opsional: batas permintaan umum, login, AI, dan pencarian |
| `NEXT_PUBLIC_API_URL` | frontend | Alamat API, berakhir dengan `/api/v1` |

## Menjalankan tes

Tes backend memakai **database tes terpisah** (cabang Neon khusus tes). Jangan pernah mengarahkannya ke database utama. Langkah lengkapnya ada di [docs/TESTING.md](docs/TESTING.md).

```powershell
cd backend
npm run db:migrate:test
npm test
```

```powershell
cd frontend
npm test
```

Status terakhir: backend 19 file / 106 tes lulus, frontend 24 file / 147 tes lulus, `tsc` backend tanpa error.

## Ringkasan API

Semua rute di bawah `/api/v1`. Rute selain `register`, `login`, dan `health` butuh header `Authorization: Bearer <token>`.

| Kelompok | Rute |
|---|---|
| Auth | `POST /auth/register`, `POST /auth/login`, `POST /auth/logout`, `GET /auth/me`, `PATCH /auth/password` |
| Catatan | `GET /notes`, `GET /notes/tags`, `GET /notes/:id`, `POST /notes`, `PATCH /notes/:id`, `DELETE /notes/:id`, `POST /notes/merge` |
| AI | `POST /ai/summarize`, `POST /ai/extract-concepts`, `POST /ai/merge-preview`, `POST /ai/ask`, `GET /ai/conversations`, `GET /ai/conversations/:id`, `DELETE /ai/conversations/:id` |
| Pencarian | `GET /search` |
| Graph | `GET /graph`, `GET /graph/:noteId` |
| Dashboard | `GET /dashboard/stats`, `GET /dashboard/recent-notes` |
| Kesehatan | `GET /health`, `GET /health/db` |

Format respons: `{ "success": true, "message": "...", "data": ... }`, atau `{ "success": false, "message": "...", "errors": [{ "field": "...", "message": "..." }] }`.

## Deploy

Frontend dan backend di-deploy sebagai dua project Vercel dari repo yang sama. Langkah, pengaturan, dan pelajaran dari proses deploy ada di [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md).

## Keamanan dan kualitas

- Kata sandi di-hash dengan bcrypt. Respons tidak pernah memuat password atau hash.
- Setiap query data memakai `userId` dari token (bukan dari input), termasuk query vektor.
- Validasi input dengan Zod, header keamanan dengan Helmet, CORS hanya untuk alamat frontend.
- Pembatas laju untuk login, AI, penggabungan, dan pencarian.
- Pemeriksaan keamanan, bug, performa, dan tes terdokumentasi.

## Dokumentasi

| Dokumen | Isi |
|---|---|
| [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) | Cara deploy ke Vercel dan pemecahan masalah |
| [docs/TESTING.md](docs/TESTING.md) | Cara menjalankan dan menambah tes, daftar cek manual |
| [docs/SECURITY-REPORT.md](docs/SECURITY-REPORT.md) | Laporan pemeriksaan keamanan |
| [docs/PERFORMA.md](docs/PERFORMA.md) | Pengukuran dan perbaikan performa |
| [docs/BUG-LOG.md](docs/BUG-LOG.md) | Catatan bug dan penyelesaiannya |
| [docs/DEMO-SKENARIO.md](docs/DEMO-SKENARIO.md) | Skenario demo 3 sampai 5 menit |
| [docs/DEFINITION-OF-DONE.md](docs/DEFINITION-OF-DONE.md) | Daftar kriteria selesai MVP |

## Batasan yang diketahui

- Paket gratis: respons pertama bisa lambat, dan AI dibatasi per akun (60 panggilan AI per hari secara bawaan).
- Pembatas laju menyimpan hitungan di memori server, jadi bisa ter-reset kalau server dimulai ulang.
- Token lama tetap berlaku sampai kedaluwarsa walaupun password diganti (logout hanya menghapus token di browser).
- Belum ada: hapus akun dan ubah profil, grafik aktivitas belajar di dashboard, kategori di editor catatan.
- Ada temuan `npm audit` berisiko rendah yang ditunda dan dicatat di [docs/BUG-LOG.md](docs/BUG-LOG.md) (B-06).

## Pembuat

Dibuat oleh [rehamidofficial-web](https://github.com/rehamidofficial-web) sebagai proyek portofolio selama 30 hari (5 November sampai 4 Desember 2026).
