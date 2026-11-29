# Frontend Nalar

Aplikasi Next.js (App Router) untuk Nalar. Dokumentasi lengkap proyek ada di [README utama](../README.md).

## Menjalankan

```powershell
npm install
npm run dev
```

Buka `http://localhost:3000`. Backend harus jalan di `http://localhost:4000`, atau isi `NEXT_PUBLIC_API_URL` dengan alamat API (berakhir dengan `/api/v1`).

## Perintah

| Perintah | Fungsi |
|---|---|
| `npm run dev` | Server pengembangan |
| `npm run build` | Build produksi |
| `npm test` | Menjalankan tes (Vitest + Testing Library) |
| `npm run lint` | Pemeriksaan gaya kode |
