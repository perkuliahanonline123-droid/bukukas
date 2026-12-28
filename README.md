# ArusKas (bukukas)

Aplikasi pencatatan keuangan statis (satu halaman) dengan sinkronisasi ke
Google Sheets melalui Google Apps Script.

- `index.html` — versi dengan layar sandi per perangkat (URL `/`).
- `kaskita/index.html` — versi tanpa layar sandi (URL `/kaskita/`); `kaskita.html` hanya redirect lama ke `/kaskita/`.
- `assets/` — CSS hasil build, pustaka pihak ketiga, dan logo (semua lokal, tanpa CDN).

## Menjalankan

Sajikan folder ini dengan web server statis apa pun (mis. `npx serve .`), lalu
buka `/` atau `/kaskita/`. (`vercel.json` memakai `trailingSlash: true` seperti staiis.)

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
