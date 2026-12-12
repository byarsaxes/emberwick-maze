# EMBERWICK — Labirin Bayangan

[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/byarsaxes/emberwick-maze/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/byarsaxes/emberwick-maze/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)

Game labirin 3D third-person di browser desktop. Pip si rubah kecil harus
mencari jalan keluar dari labirin bata krem berkoridor lebar: gerbang utara
terkunci, jadi ambil dulu 2 kunci emas + 1 ember key di jalan buntu, dan
hindari 4 Minotaur penjaga (utara, selatan, barat, timur) yang berpatroli
dan mengejar bila Pip salah jalan ke wilayah mereka. Tertangkap berarti
kembali ke gerbang masuk dengan penalti +10 detik. Denah 15×15 persis dari
gambar referensi, tanpa penanda rute — pemain benar-benar mencari jalan,
hanya segitiga hijau di atas gerbang keluar sebagai penanda tujuan.

## Cara main

Buka `game/index.html` di Chrome desktop (tanpa network, semua aset lokal).

- **WASD / tombol panah** — bergerak (kamera gaya GTA mengikuti belokan
  Pip dan selalu kembali ke belakangnya saat maju)
- **Seret mouse** — orbit kamera sementara
- **Shift** — lari (lebih cepat dari kejaran Minotaur)
- **P / Esc** — jeda, **R** — mulai ulang

Timer, langkah (Steps), kunci, dan minimap yang terisi saat dijelajahi
(titik oranye Pip, titik merah Minotaur, tanda hijau gerbang keluar)
tampil di HUD.

## Build / serah terima

Node 22, tanpa dependensi:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Lisensi MIT. Three.js (MIT) vendored di `game/vendor/`.
