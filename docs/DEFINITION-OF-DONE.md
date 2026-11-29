# Definition of Done (MVP Nalar)

Dokumen ini mencatat apakah setiap kriteria selesai MVP sudah terpenuhi, beserta buktinya.
Tanda `[x]` berarti sudah ada bukti. Tanda `[ ]` berarti masih menunggu uji langsung di aplikasi yang sudah online.

**Alamat uji:** frontend `https://nalar-web-app.vercel.app`, backend `https://nalar-api-seven.vercel.app`.

## Kriteria

| # | Kriteria | Status | Bukti |
|---|---|---|---|
| 1 | Register dan login | [x] | Tes `auth.test.ts`; login di aplikasi online berhasil |
| 2 | Neon terhubung | [x] | `/api/v1/health/db` membalas `"database":"terhubung"` di alamat online |
| 3 | CRUD catatan | [x] | Tes `notes.test.ts`; daftar dan dashboard menampilkan catatan di aplikasi online |
| 4 | Data antar pengguna terpisah | [x] | Tes `isolasi.test.ts` dan bagian C di `SECURITY-REPORT.md` |
| 5 | AI Summary | [ ] | Tes `ai.test.ts` (AI di-mock). Menunggu uji langsung di aplikasi online |
| 6 | Concept Extraction | [ ] | Tes `ai.test.ts`. Dashboard online menampilkan "5 konsep ditemukan". Menunggu uji ekstraksi baru |
| 7 | Embedding tersimpan di pgvector | [x] | Tes `embedding.test.ts`; graph online menampilkan kemiripan antarcatatan (misal 58–65%) |
| 8 | Semantic Search | [ ] | Tes `search.test.ts`. Menunggu uji langsung di aplikasi online |
| 9 | Knowledge Graph | [x] | Tes `graph-dashboard.test.ts`; graph online menampilkan 31 catatan dan 8 hubungan |
| 10 | AI Assistant berbasis catatan | [ ] | Tes `assistant.test.ts`. Menunggu uji langsung di aplikasi online |
| 11 | Dashboard benar | [x] | Tes dashboard; dashboard online menampilkan statistik dan catatan terbaru |
| 12 | Validasi dan error handling | [x] | Tes `error-rate-limit.test.ts` dan `security.test.ts` (Task 5.2) |
| 13 | Responsive | [ ] | Perbaikan Task 5.6 (`BUG-LOG.md` B-14 sampai B-18). Menunggu pemeriksaan visual di mode HP |
| 14 | Security testing | [x] | `SECURITY-REPORT.md`; ubah password lulus pemeriksaan (B9) |
| 15 | Ter-deploy | [x] | Frontend dan backend online di Vercel (lihat `DEPLOYMENT.md`) |
| 16 | Dokumentasi GitHub | [x] | `README.md` dan folder `docs/` |

## Hasil tes otomatis (terakhir dijalankan 25 November 2026)

- Backend: 19 file, 106 tes lulus; `npx tsc --noEmit` tanpa error.
- Frontend: 24 file, 147 tes lulus.

## Uji langsung di aplikasi online (centang setelah dicoba)

Lakukan di `https://nalar-web-app.vercel.app` dengan akun baru atau akun uji.

- [ ] Buat catatan baru (judul dan isi cukup panjang)
- [ ] Tekan ringkasan AI dan konsep kunci; hasilnya muncul dan tersimpan
- [ ] Cari dengan kalimat makna di halaman Pencarian; hasil relevan muncul
- [ ] Buka Knowledge Graph; catatan baru ikut terhubung (tunggu sebentar bila belum muncul)
- [ ] Tanya Asisten AI; jawaban memuat kartu sumber
- [ ] Ubah password di Pengaturan; password lama salah tidak membuat keluar akun; login dengan password baru berhasil
- [ ] Buka aplikasi di HP (atau mode HP browser); bilah bawah dan tombol terbaca
- [ ] Mode gelap berfungsi

## Rilis

Setelah semua kotak di atas dicentang, tandai rilis:

```powershell
git tag -a v1.0 -m "Nalar MVP v1.0"
git push origin v1.0
```
