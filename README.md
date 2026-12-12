# EMBERWICK — Labirin Bayangan

Game labirin 3D third-person di browser desktop. Pip si rubah kecil harus
keluar dari labirin bata krem: ikuti garis putih (jalan yang benar untuk
menang, 88 langkah), ambil 2 kunci emas + 1 ember key di jalan buntu,
lalu keluar lewat gerbang utara. Denah 15×15 persis dari gambar referensi.

## Cara main

Buka `game/index.html` di Chrome desktop (tanpa network, semua aset lokal).

- **WASD / tombol panah** — bergerak
- **Seret mouse** — putar kamera
- **Shift** — lari
- **P / Esc** — jeda, **R** — mulai ulang

Timer, langkah (Steps), kunci, dan minimap yang terisi saat dijelajahi
tampil di HUD. Tanda segitiga hijau melayang menunjuk belokan berikutnya.

## Build / serah terima

Node 22, tanpa dependensi:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Lisensi MIT. Three.js (MIT) vendored di `game/vendor/`.
