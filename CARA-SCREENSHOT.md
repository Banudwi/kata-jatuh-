# Cara mengambil 3 screenshot ASLI Kata Jatuh (untuk folder screenshots/)

> PENTING: Jangan pakai screenshot contoh dari kit starter, jangan pakai gambar AI,
> jangan edit gambar. Screenshot harus foto layar asli dari game Kata Jatuh yang
> kamu mainkan sendiri di browser. Kalau tidak asli, entri bisa ditolak.

Folder `screenshots/` di repo ini sekarang masih KOSONG. Isi dengan 3 file ini,
diambil dari game yang sama (`game/index.html`):

| File | Isi screenshot |
|---|---|
| `1-start.jpg` | Layar awal game (judul Kata Jatuh + tombol mulai + cara main) |
| `2-play.jpg` | Tengah permainan (huruf jatuh, keranjang, skor, nyawa) |
| `3-end.jpg` | Layar akhir / game over (skor akhir, kata selesai) |

## Langkah di HP Android (Chrome)

1. Buka file `game/index.html` dari repo ini di Chrome HP
   (atau buka lewat GitHub Pages / file yang sudah diunduh — yang penting
   yang tampil adalah game Kata Jatuh yang sebenarnya, bukan gambar).
2. Untuk `1-start.jpg`: buka game, JANGAN tekan mulai dulu, screenshot layar awal.
3. Untuk `2-play.jpg`: tekan mulai, mainkan sebentar sampai ada huruf jatuh
   dan skor bertambah, screenshot saat sedang bermain.
4. Untuk `3-end.jpg`: mainkan sampai nyawa habis / waktu 60 detik habis,
   screenshot layar game over.
5. Simpan ketiga screenshot dengan nama persis `1-start.jpg`, `2-play.jpg`,
   `3-end.jpg` (huruf kecil, pakai .jpg).
6. Unggah ketiganya ke folder `screenshots/` di repo GitHub, bersama file lain
   dari paket ini. Masing-masing file harus di bawah 256 KiB
   (kalau terlalu besar, perkecil kualitas/ukuran gambarnya dulu, jangan
   mengedit isi gambarnya).

## Catatan teknis

- `shots.json` di repo ini masih berisi contoh starter (`?shot=start&seed=1`
  dan seterusnya). Game Kata Jatuh TIDAK membaca parameter `?shot=...`,
  jadi file itu hanya petunjuk, bukan sesuatu yang dijalankan game.
  Biarkan saja apa adanya.
- `main.ts` TIDAK bisa jalan tanpa screenshot: test lokal dengan folder
  `screenshots/` kosong gagal dengan pesan dossier menolak karena
  "screenshots/ holds no image". Jadi screenshot WAJIB diisi sebelum submit.
- Jangan masukkan file lain (misalnya file .md ini) ke dalam `screenshots/`.
  File ini hanya petunjuk dan TIDAK boleh diunggah ke GitHub.
