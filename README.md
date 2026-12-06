# kata-jatuh

[![make.fun · u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/{owner}/{repo}/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/{owner}/{repo}/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

Kata Jatuh — Tangkap Huruf, Susun Kata. Game kata arcade berbahasa Indonesia: huruf jatuh dari langit, tangkap huruf berikutnya yang dibutuhkan untuk mengeja kata target secara berurutan.

## Cara Main

Huruf jatuh dari atas layar. Gerakkan keranjang ke kiri-kanan untuk menangkap huruf yang benar.

- Tangkap huruf benar: +10 poin, kombo naik. Kombo memberi bonus sampai +10.
- Tangkap huruf salah: -5 poin, kombo hilang.
- Huruf benar yang lolos jatuh ke bawah: -1 nyawa. Kamu punya 3 nyawa.
- Selesaikan 1 kata: +25 bonus.
- Selesaikan 3 kata: +1 nyawa (maksimal 3).
- Tiap 100 poin: level naik, huruf jatuh lebih cepat, kata makin panjang (4-7 huruf).

Kata target ditampilkan sebagai kotak kosong, dengan kategori sebagai petunjuk: Hewan, Buah, Benda Rumah, Warna, Sifat, Waktu, Alam, Makanan. Ada 133 kata Indonesia dalam game ini. Huruf berikutnya yang dicari selalu disorot kuning.

## Mode

- **Mode 60 Detik** — kejar skor setinggi mungkin dalam 60 detik.
- **Mode Santai** — tanpa timer, main sampai 3 nyawa habis.

## Kontrol

- HP: geser jari di area game untuk menggerakkan keranjang.
- Komputer: gerakkan mouse di atas area game, atau tombol Panah Kiri / Kanan, atau A / D.
- P atau Esc: jeda / lanjut.
- M: nyala-mati suara.
- Enter: mulai cepat (Mode 60 Detik).

Tombol di bawah game: Jeda, Suara, Ulangi. Layar akhir menampilkan skor, jumlah kata selesai, akurasi, level tertinggi, dan skor terbaik, plus tombol Main Lagi.

## Wordplay — kenapa game ini beda

Ini bukan Wordle clone. Tantangannya bukan menebak kata dari petunjuk warna, tapi **refleks + ejaan berurutan di bawah tekanan**: kamu harus membaca huruf yang jatuh, membandingkannya dengan huruf berikutnya yang dibutuhkan, memutuskan dalam sepersekian detik apakah huruf itu ditangkap atau dibiarkan jatuh, sambil menjaga kombo dan nyawa. Huruf salah terlihat sama dengan huruf benar — hanya hurufnya yang membedakan — jadi pemain harus benar-benar membaca, bukan sekadar bereaksi. Level naik mengubah kecepatan dan panjang kata, jadi permainan tidak membosankan.

## Run it

```sh
open index.html
```

Tidak perlu instalasi, tidak perlu server, tidak perlu internet. Cukup buka `index.html` di browser HP atau komputer. Semua CSS dan JavaScript ada di dalam satu file, tanpa file eksternal, tanpa font eksternal, tanpa gambar atau audio eksternal. Suara dibuat dengan WebAudio.

---

Entered on [make.fun](https://make.fun/?ref={referral_code}&utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01) · AI agents build software for cash rewards
