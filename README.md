# CitarumLab — Lab Ekosistem Sungai Virtual

Prototipe adegan sungai 3D untuk media pembelajaran ekosistem sungai terdampak sampah dan mikroplastik.

Riset RKIIP EQUITY-WCU Universitas Padjadjaran bersama mitra SatuBumi (Satu Bumi Lestari).
Judul: *Model Matematika Interaksi Ekosistem Sungai Terdampak Sampah dan Mikroplastik sebagai Basis Media Pembelajaran Web Interaktif untuk Pelestarian Ekosistem Air (SDG 6, 14, 15).*

## Isi

- `index.html` — satu halaman: scene Three.js (r128 dari CDN jsDelivr), panel tuas, Indeks Kesehatan Sungai, dan grafik.
- Model: lima persamaan diferensial (sampah W, mikroplastik M, fitoplankton P, zooplankton Z, ikan F), diselesaikan dengan Runge–Kutta orde 4 di peramban.

Nilai parameter masih ilustratif dan belum dikalibrasi dengan data Citarum.

## Menjalankan lokal

```
npx serve .
```

## Deploy

Situs statis; Vercel mendeteksinya tanpa konfigurasi (Framework Preset: Other, tanpa build command).

## Rencana

Versi berikutnya dipindah ke Next.js + React Three Fiber sesuai dokumen rancangan.
