# Flipbook PDF

Aplikasi statis: buka PDF dengan efek membalik halaman seperti buku.
Teknologi: pdf.js + StPageFlip (via CDN), tanpa build step.

## Deploy ke Vercel

**Lewat GitHub**
1. Upload folder ini ke repositori GitHub.
2. Di vercel.com pilih *Add New → Project*, impor repositori.
3. Framework Preset: *Other*. Biarkan Build Command dan Output Directory kosong. Klik *Deploy*.

**Lewat CLI**
```
npm i -g vercel
cd pdf-flipbook
vercel --prod
```

## Opsi
- Muat PDF dari URL: `https://app-kamu.vercel.app/?pdf=https://situs.com/buku.pdf` (server PDF harus mengizinkan CORS).
- Batas halaman ada di `MAX_PAGES`, kualitas render di `TARGET_HEIGHT` dalam `index.html`.
