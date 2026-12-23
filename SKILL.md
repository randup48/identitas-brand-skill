---
name: identitas-brand
description: Bikin dan rawat identitas visual app - logo & simbol organik beserta filosofinya, ikon app/favicon, palet warna dari referensi yang diukur, dan font yang punya rasa. Mode - logo, palet, font, lengkap. Pakai saat user minta bikin/ganti/generate logo, simbol, ikon app, favicon, pilih atau ganti palet warna, warna terasa generik atau "AI banget", pilih/ganti font, font terasa kaku/template, bertanya "filosofinya apa" atau "kenapa logonya begini", minta 3 opsi brand, atau app baru belum punya identitas. Memasang dan merapikannya di layar dikerjakan skill ui-polish.
argument-hint: "[logo|palet|font|lengkap] [app]"
---

# Identitas Brand

Menentukan **rupa** sebuah app: simbol, warna, dan huruf yang bisa dijelaskan alasannya dan terasa satu keluarga. Dipisah dari
[ui-polish](https://github.com/randup48/ui-polish-skill) karena pekerjaannya beda: di sini **memilih**, di sana **memakai**.

## Langkah 0
1. Baca `docs/design.md`, `docs/keputusan/`, token warna, dan logo yang sekarang. Keputusan yang tercatat tidak dibalik tanpa tanya.
2. Tulis satu kalimat: *app ini membantu [siapa] melakukan [apa]*. Tidak bisa → tanya user, atau jalankan **product-design** mode `fondasi` dulu.
3. Baca [palet-catatan.md](reference/palet-catatan.md): selera user dari keputusan sebelumnya.

## Aturan tetap
1. **Fungsi app dulu, baru asal-usul nama atau tempatnya.** Cerita kota atau arti kata hanya bumbu.
2. **Logo harmonis**: satu bentuk utuh, atau dua bagian yang satu adegan tanpa tumpang tindih. Tidak pernah terlihat seperti dua benda yang ditempel.
3. **Alasan ikut sejak tawaran pertama**: arti tiap bentuk, asal tiap warna, alasan tiap font. Belum bisa disebut → belum siap ditunjukkan.
4. **Tiga opsi yang beda ide**, satu ditandai sebagai saran beserta kekurangannya. User yang memilih.
5. **Referensi diukur, bukan diingat.** Warna diambil dari gambar atau sumber resmi; fakta tempat dan budaya dicek.
6. **Uji di ukuran sebenarnya**: 16px, terang dan gelap, di dalam tampilan app asli.
7. **Warna merek menandai, bukan mengecat bidang luas.** Sidebar dan header tetap netral berona.
8. **Lisensi font dan kemiripan merek dicek sebelum dipasang**, hasilnya dilaporkan apa adanya. Belum dicek → tulis belum dicek.
9. Tidak meniru logo atau karakter milik orang lain, termasuk versi yang "diubah sedikit".

## Mode

### logo
1. [filosofi-logo.md](reference/filosofi-logo.md): pilih jalur (glyph font atau simbol dari cerita), gali cerita, gambar tiga opsi, jalankan tes tabrak, gunting, dan salah baca.
2. Jalur glyph font → [logo-glyph.md](reference/logo-glyph.md) dan `scripts/ikon.py`.
3. Susun papan yang ditunjukkan menurut [papan.md](reference/papan.md).
4. User memilih → buat berkas akhir: SVG satu warna, favicon SVG + PNG, apple-touch-icon, ikon 192/512, versi latar terang dan gelap.

### palet
Ikuti [palet.md](reference/palet.md): tugas warna → referensi → ukur → tiga arah → `palet.py buat` → lihat halaman bandingnya → user memilih → catat di
`palet-catatan.md`. Turunannya (border, bayangan, mode gelap) ada di ui-polish `warna.md`.

### font
Ikuti [font.md](reference/font.md): baca rasa dari bentuk huruf → 2–3 arah → `font-spesimen.mjs` dengan teks asli app → foto → user memilih.

### lengkap
Urutannya **logo → palet → font**, satu keputusan tiap kali supaya user tidak memilih tiga hal sekaligus. App yang sudah punya font khas: mulai dari font, lalu
logo dari glyph-nya. Setelah semua dipilih:
1. Tawarkan menyimpannya di `docs/design.md`, dan alasannya sebagai catatan keputusan (**product-design** mode `keputusan`).
2. Pasang sebagai token. Cari sisa hex lama sampai kosong.
3. Lanjut ke **ui-polish** mode `audit`; `cek.mjs` memeriksa favicon, manifest, dan porsi warna.

## Alat
- **Ikon dari font**: `python scripts/ikon.py --font "gf:<Font>:<berat>[i]" --teks "<glyph>" --latar <aksen> --tinta <permukaan> --judul "<Nama>" --out <dir>`
  (`pip install fonttools pillow`). Hasil: berkas ikon per gaya, `banding.html`, dan catatan lisensi.
- **Palet**: `python scripts/palet.py ekstrak <gambar>` · `buat '<json>' --out <dir>` · `uji` (wajib lulus setelah script diubah). `ekstrak` butuh `pillow`.
- **Spesimen font**: `node scripts/font-spesimen.mjs <out.html> '<json>'`.
- **Kontras**: `node scripts/contrast.mjs "#teks" "#latar"`.
- Memotret halaman banding: `shot.mjs` milik ui-polish, atau browser apa pun. Hasil kerja di folder sementara, bukan di repo.

## Dasar keputusan
[dasar.md](reference/dasar.md) mencatat sumber tiap aturan, kekuatan buktinya (**A** standar · **B** riset · **C** panduan ahli · **D** pendapat), dan batasnya.
- Mengusulkan sesuatu yang mengubah hasil → sebut dasarnya dan tingkatnya. Tingkat D ditawarkan sebagai pilihan, tidak disebut aturan.
- Keputusan baru yang belum ada di sana → cari sumbernya dulu, termasuk yang membantah. Tidak ketemu → bilang terus terang bahwa itu pendapat.
- Jangan pernah mengarang sumber, angka, atau kutipan.

## Referensi
| File | Isi |
|---|---|
| [filosofi-logo.md](reference/filosofi-logo.md) | cerita → bentuk → filosofi, aturan harmonis, tes |
| [logo-glyph.md](reference/logo-glyph.md) | ikon dari glyph font, lisensi, cek kemiripan merek |
| [papan.md](reference/papan.md) | apa yang ditunjukkan ke user dan cek terakhirnya |
| [palet.md](reference/palet.md) · [palet-catatan.md](reference/palet-catatan.md) | memilih warna · riwayat keputusan |
| [font.md](reference/font.md) | memilih font, katalog rasa, sumber font |

Dua file berbeda pendapat soal bentuk logo → `filosofi-logo.md` yang berlaku.
Rujukan ke `tata-letak.md`, `warna.md`, `ekspresif.md`, `arah-desain.md`, `cek.mjs`, dan `shot.mjs` berarti file milik skill **ui-polish**.

## Selesai berarti
User sudah memilih, alasannya tercatat, berkas akhir lengkap, terbaca di 16px terang dan gelap, dan status lisensi serta kemiripan merek dilaporkan.
