# Cara Deploy Nalar ke Vercel

Frontend dan backend di-deploy sebagai **dua project Vercel** dari satu repo GitHub. Database tetap di Neon.

| Bagian | Project Vercel | Root Directory | Alamat contoh |
|---|---|---|---|
| Backend (API) | `nalar-api` | `backend` | `https://nalar-api-seven.vercel.app` |
| Frontend | `nalar-web-app` | `frontend` | `https://nalar-web-app.vercel.app` |

Urutan yang benar: **backend dulu**, baru frontend, lalu sambungkan keduanya lewat `FRONTEND_URL`.

## 1. Backend

### Cara kerjanya
Vercel menjalankan backend sebagai satu fungsi. File yang terlibat:

| File | Fungsi |
|---|---|
| `backend/src/vercel.ts` | Pintu masuk khusus Vercel: mengekspor aplikasi Express (tanpa `listen`) |
| `backend/package.json` (skrip `postinstall`) | Menjalankan `prisma generate`, lalu merakit `src/vercel.ts` menjadi `dist/vercel.mjs` dengan `esbuild` |
| `backend/api/index.mjs` | Fungsi Vercel yang meneruskan semua permintaan ke `dist/vercel.mjs` |
| `backend/vercel.json` | Mengarahkan semua alamat ke fungsi itu, menyertakan `dist/` dan klien Prisma, batas waktu 60 detik |

Kalau kode backend berubah, tidak ada langkah tambahan. Rakitan dibuat otomatis oleh `postinstall` setiap deploy.

### Langkah
1. Vercel > **Add New** > **Project** > pilih repo > pada baris **backend** klik **Import single project**.
2. Root Directory `backend`, nama project `nalar-api`.
3. Isi Environment Variables (nilai dari `backend/.env`, jangan dibagikan):
   `DATABASE_URL`, `JWT_SECRET`, `OPENAI_API_KEY`, `OPENAI_BASE_URL`, `OPENAI_CHAT_MODEL`, `OPENAI_EMBEDDING_MODEL`, `FRONTEND_URL`.
   Jangan isi `PORT`. `FRONTEND_URL` boleh diisi sementara, diganti setelah frontend jadi.
4. Di **Settings > Build and Deployment**, Framework Preset diisi **Other**.
5. Deploy. Cek `https://<alamat-backend>/api/v1/health` (harus `{"status":"ok","app":"Nalar"}`) dan `/api/v1/health/db` (harus `"database":"terhubung"`).

> Database produksi sama dengan database yang dipakai saat pengembangan, dan migrasinya sudah terpasang. Untuk database baru, jalankan `npx prisma migrate deploy` sekali dari komputer sendiri dengan `DATABASE_URL` yang sesuai. Jangan pernah menjalankan tes backend ke database ini.

## 2. Frontend

1. **Add New** > **Project** > pada baris **frontend** klik **Import single project**.
2. Root Directory `frontend`, preset **Next.js**, nama project `nalar-web-app`.
3. Environment Variable: `NEXT_PUBLIC_API_URL` = `https://<alamat-backend>/api/v1`
4. Deploy.

`NEXT_PUBLIC_*` dibaca saat build, jadi kalau nilainya diubah, project harus di-**Redeploy**.

## 3. Menyambungkan

Di project backend, ubah `FRONTEND_URL` menjadi alamat frontend: dengan `https://`, **tanpa garis miring di akhir**. Lalu **Redeploy** (perubahan variabel baru berlaku setelah deploy ulang). Tanpa ini, backend menolak permintaan dari browser (CORS) dan login gagal.

## 4. Uji setelah deploy

- [ ] `/api/v1/health` dan `/api/v1/health/db` di alamat backend
- [ ] Halaman login terbuka di alamat frontend
- [ ] Daftar akun baru, lalu masuk
- [ ] Buat, ubah, dan hapus catatan
- [ ] Ringkasan dan konsep AI
- [ ] Pencarian makna, graph, dan asisten
- [ ] Ubah password (password lama salah tidak membuat pengguna keluar)

## Pemecahan masalah (dari pengalaman deploy pertama)

| Gejala | Penyebab | Perbaikan |
|---|---|---|
| Build gagal: `Could not find a declaration file for module 'express'` | Paket pengembangan (`devDependencies`, termasuk `@types/*`) tidak ikut terpasang pada percobaan pertama | Pastikan `devDependencies` terpasang saat build. Dengan rakitan `esbuild` lewat `postinstall` (cara sekarang), pemeriksaan tipe Vercel tidak dipakai lagi |
| Build gagal dengan error TypeScript yang berbeda dari komputer sendiri | Pemeriksaan tipe Vercel memakai aturan modul yang berbeda | Jangan biarkan Vercel mengompilasi TypeScript. Rakit sendiri dengan `esbuild` (cara yang dipakai sekarang) |
| `500 FUNCTION_INVOCATION_FAILED`, log: `ERR_MODULE_NOT_FOUND ... dist/vercel.mjs` | Rakitan tidak dibuat atau tidak ikut dibawa ke fungsi | Pastikan `postinstall` ada di `package.json`, dan `vercel.json` memuat `includeFiles` untuk `dist/**` |
| Perintah di kolom Install Command (Settings atau `vercel.json`) tidak dijalankan, log hanya `Installing dependencies...` | Vercel memakai pemasangan standar untuk project tanpa framework | Pakai skrip `postinstall` di `package.json`, bukan Install Command |
| Login atau fetch gagal di browser ("Failed to fetch") | `FRONTEND_URL` salah atau belum di-redeploy | Samakan persis dengan alamat frontend, tanpa `/` di akhir, lalu Redeploy backend |
| Frontend memanggil `localhost:4000` | `NEXT_PUBLIC_API_URL` belum diisi saat build | Isi variabelnya, lalu Redeploy frontend |
| Halaman `404 DEPLOYMENT_NOT_FOUND` | Alamat salah atau memakai alamat contoh | Pakai alamat di bagian **Domains** project |

## Catatan

- Paket gratis Vercel: fungsi bisa "dingin" dan lambat di permintaan pertama. Batas waktu fungsi di `vercel.json` diatur 60 detik.
- Pembatas laju memakai memori, jadi hitungannya bisa ter-reset antar instans fungsi. Untuk skala lebih besar, pindahkan ke penyimpanan bersama (misalnya Redis).
- Rahasia hanya diisi di pengaturan Vercel dan file `.env` lokal. Jangan masukkan ke Git.
