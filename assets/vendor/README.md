# Asset pihak ketiga

Semua aset di folder ini disajikan lokal (tanpa CDN). Versi yang dipakai:

| File | Paket | Versi | Lisensi | Sumber |
|---|---|---|---|---|
| `js/xlsx.full.min.js` | SheetJS Community Edition | 0.20.3 | Apache-2.0 | https://cdn.sheetjs.com/xlsx-0.20.3/ |
| `js/jspdf.umd.min.js` | jsPDF | 4.2.1 | MIT | https://www.npmjs.com/package/jspdf |
| `js/jspdf.plugin.autotable.min.js` | jspdf-autotable | 5.0.9 | MIT | https://www.npmjs.com/package/jspdf-autotable |
| `../css/tailwind.css` | Tailwind CSS (hasil build) | 3.4.17 | MIT | https://tailwindcss.com |
| `../img/logo.png` | Logo aplikasi | - | milik pemilik repo | - |

Tailwind tidak disajikan sebagai file JS/CDN, melainkan dikompilasi ke
`assets/css/tailwind.css` lewat `npm run build:css` (lihat README root).

Untuk memperbarui pustaka: unduh file baru, ganti nama sesuai tabel di atas,
perbarui versi di tabel ini, lalu uji ekspor PDF/Excel di kedua halaman.
