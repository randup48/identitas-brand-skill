# Logo dari glyph font identitas
Font identitas netral (Inter, Roboto, font sistem) atau nama/asal app punya cerita kuat → pakai jalur **simbol dari cerita** di
[filosofi-logo.md](filosofi-logo.md). Di jalur mana pun, tiap opsi disertai filosofinya. Selain itu:

Setiap kali membuat app baru, mengganti arah desain, atau menyentuh favicon/ikon app/logo: **ikon dibuat dari glyph font identitas app**
lewat `scripts/ikon.py`, bukan ikon set UI dan bukan digambar ulang dengan path asal-asalan. User memilih cara ini (2026-12-19): hasilnya
terasa satu keluarga dengan wordmark ("organik"), bukan tempelan.
1. **Pilih glyph**: karakter paling khas dari wordmark/nama di font display app — tanda baca berkarakter ("&", "!", "?"), huruf awal dengan
   bentuk unik (Q, R, g, a satu tingkat), atau dua huruf yang bersahabat ("Lc"). Hindari huruf yang di font itu terlihat seperti font sistem.
2. **Jalankan** (warna dari token: `--latar` = aksen, `--tinta` = kertas/permukaan terang):
   ```bash
   python scripts/ikon.py --font "gf:<Font display>:<berat>[i]" --teks "&" --latar "<aksen>" --tinta "<permukaan>" \
     --judul "<Nama App>" --out <scratchpad>/ikon        # --gaya polos,stempel,terbalik[,bingkai] · --skala/--geser koreksi optik
   ```
   Gaya: **polos** (glyph terang di kotak aksen; paling jelas di 16px) · **stempel** (glyph di lingkaran/piring) · **terbalik** (glyph aksen
   di kotak terang berbingkai) · **bingkai** (kartu/label/lembar menu; detailnya hilang di 16px). Gaya ditambah di `GAYA` bila konsep
   app butuh bentuk lain (mis. tiket, stiker), tetap dengan glyph font yang sama.
3. **Foto `banding.html`** dengan `shot.mjs` (1440px), salin ke Desktop + buka (`start`), dan tanya user pilih yang mana (AskUserQuestion).
   Cek sendiri dulu di foto: terbaca di tab 16px terang & gelap, glyph tidak terpotong, tengahnya pas secara optik (koreksi `--geser`).
4. **Pasang** isi folder gaya terpilih: `favicon.svg` + `favicon-32.png` (`<link rel="icon">` SVG lalu PNG), `apple-touch-icon.png`,
   `icon-192/512.png` di manifest (bila PWA), `simbol.svg` (warna `currentColor`) untuk simbol polos di dalam app; `theme-color` = aksen.
   Lalu `cek.mjs` → `identitas` harus bersih.

## Lisensi & kemiripan

**Berlaku untuk semua jalur logo (wajib sebelum memasang; laporkan hasilnya ke user apa adanya):**
- **Lisensi font** — `ikon.py` membaca tabel `name` font dan menulis `lisensi-dan-kemiripan.txt`. SIL OFL (semua Google Fonts) dan ITF FFL
  (Fontshare) mengizinkan logo; logo yang dibuat milik pembuatnya. Lisensi lain/"tidak dikenali" → baca dulu, jangan dipasang diam-diam.
- **Monogram terkenal** — `ikon.py` memperingatkan huruf + warna yang mirip ikon merek besar (f biru, P merah, N merah, G hijau, S oranye…).
  Daftar itu hanya jaring pengaman; peringatan = ganti glyph atau warna.
- **Merek terdaftar** — script tidak bisa memastikan ini. Lewat Claude in Chrome (atau minta user bila ekstensi tidak tersambung):
  1. WIPO Global Brand Database https://branddb.wipo.int → cari dengan gambar, unggah `icon-512.png`, strategi *Shape* dan *Concept*;
     perhatikan hasil di kelas Nice yang sama dengan app (9/42 software, plus kelas bidangnya, mis. 43 kafe/restoran).
  2. PDKI https://pdki-indonesia.dgip.go.id → Merek: cari **nama app** dan logo serupa. Untuk merek, nama biasanya lebih berisiko daripada ikon.
  3. Reverse image (Google Lens / TinEye) untuk logo yang dipakai tapi tidak terdaftar.
  Mirip jelas di kelas yang sama → ganti glyph/gaya. Glyph tunggal dari font umum daya bedanya lemah, jadi jarang bermasalah tapi juga
  sulit didaftarkan sendiri; untuk app komersial yang mau didaftarkan mereknya, sarankan konsultan KI (ini bukan nasihat hukum).
Pengecualian: app yang meniru/melayani platform lain dan user memilih "rasa platform aslinya" → ikuti logika ikon platform itu, tetap
bukan ikon set UI.
