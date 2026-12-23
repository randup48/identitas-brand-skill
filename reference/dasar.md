# Dasar keputusan

Dari mana aturan di skill ini berasal, seberapa kuat buktinya, dan di mana batasnya. Saat menjelaskan keputusan ke user, sebut tingkatnya:
"standar bilang", "riset menunjukkan", atau "ini pendapat saya".

| Tingkat | Artinya | Sikap |
|---|---|---|
| **A** | standar atau dokumentasi resmi alatnya | ikuti; menyimpang butuh alasan tertulis |
| **B** | riset atau pengujian pengguna yang diterbitkan | ikuti kalau konteksnya mirip |
| **C** | panduan ahli atau sistem desain besar | bawaan yang baik, boleh kalah oleh kebutuhan app |
| **D** | pendapat atau pengalaman, **tanpa sumber** | tawarkan sebagai pilihan, jangan disebut aturan |

Sumber lengkapnya ada di bagian *Sumber* tiap file. Semuanya dibaca saat skill dibuat (Desember 2026) dan **belum dibuka ulang** pada pemeriksaan 2026-12-23.

## Aturan yang punya dasar

| Aturan | Sumber | Tingkat | Batas / yang membantah |
|---|---|---|---|
| Hue berdekatan serasi; aksen boleh kontras hue dengan latar | [Schloss & Palmer 2011](https://pmc.ncbi.nlm.nih.gov/articles/PMC3037488) | B | 48 peserta, satu kampus AS, kotak warna, bukan antarmuka |
| Warna harus cocok dengan produknya, bukan "arti warna" | [Bottomley & Doyle 2006](https://edisciplinas.usp.br/mod/resource/view.php?id=1300246) | B |  |
| Warna bukan satu-satunya pembeda | [WCAG 1.4.1](https://w3.org/WAI/WCAG22/Understanding/use-of-color.html) | A |  |
| Skala warna di ruang yang mengikuti mata | [Stripe](https://stripe.com/blog/accessible-color-systems) · [Linear](https://linear.app/now/how-we-redesigned-the-linear-ui) | C |  |
| Logo yang menggambarkan produknya terkait kesan autentik | [ringkasan JMR 2019](https://creativebloq.com/news/descriptive-logo-study) | B | sumber kedua, bukan jurnalnya; keterkaitan, bukan jaminan |
| Sedikit elemen lebih mudah diingat | [IONOS](https://www.ionos.com/digitalguide/websites/web-design/what-does-a-good-logo-look-like-a-new-study.md) | C | ringkasan pihak ketiga |
| Ikon app sederhana | [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/app-icons) | A | berlaku untuk ikon di platform Apple |

## Tingkat D: belum punya sumber

- Aturan "harmonis, bukan tempelan" dan enam tesnya: **selera user**, bukan riset. Tetap wajib di app user.
- Porsi 60-30-10, latar pekat ≤ 15%, satu bidang < 8%, celah ≥ 6%: patokan kami.
- Katalog rasa di `font.md`: tafsiran; sebagian sumbernya blog, bukan riset.
- Daftar klise palet AI.

## Menambah atau mengubah aturan
1. Cari sumbernya dulu, termasuk yang **membantah**. Buka halamannya, jangan mengandalkan ingatan atau ringkasan orang.
2. Tulis barisnya di sini: aturan, sumber, tingkat, batas. Tidak ketemu → tingkat D, dan katakan begitu.
3. Sumber saling bertentangan → tulis keduanya, pilih bersama user.
4. Aturan yang terbukti salah **dihapus atau dikoreksi**, lalu dicatat di *Koreksi*.
