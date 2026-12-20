# ArusKas (bukukas)

Aplikasi pencatatan keuangan statis (satu halaman) dengan sinkronisasi ke
Google Sheets melalui Google Apps Script.

- `index.html` — versi dengan layar sandi per perangkat.
- `kaskita.html` — versi tanpa layar sandi.
- `assets/` — CSS hasil build, pustaka pihak ketiga, dan logo (semua lokal, tanpa CDN).

## Menjalankan

Buka `index.html` atau `kaskita.html` langsung di browser, atau sajikan folder
ini dengan web server statis apa pun (mis. `npx serve .`).

## Build CSS

Tailwind dikompilasi ke `assets/css/tailwind.css` dan hasilnya ikut di-commit,
jadi build hanya perlu dijalankan setelah mengubah class Tailwind di HTML.

```bash
npm install
npm run build:css
```

Konfigurasi ada di `tailwind.config.js` (`darkMode: 'class'` dan warna `brand`).

## Aset pihak ketiga

Lihat [assets/vendor/README.md](assets/vendor/README.md) untuk versi, lisensi,
dan sumber setiap pustaka.
