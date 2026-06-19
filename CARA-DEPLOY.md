# Panduan Deploy SOYAKU POS ke GitHub Pages

Cara ini gratis, tidak perlu akun tambahan — cukup pakai akun GitHub yang sudah Anda punya.

## Yang Dibutuhkan
- Akun GitHub (sudah punya ✅)
- File-file di folder `soyaku-deploy` ini

---

## LANGKAH 1 — Buat Repository Baru

1. Login ke **github.com**
2. Klik tombol hijau **"New"** (atau ikon **+** di pojok kanan atas → **New repository**)
3. Nama repo: **`soyaku-pos`** (huruf kecil semua, pakai tanda - bukan spasi)
4. Pilih **Public**
5. **JANGAN** centang "Add a README file"
6. Klik **Create repository**

---

## LANGKAH 2 — Upload Semua File

1. Di halaman repo yang baru (masih kosong), klik link **"uploading an existing file"**
2. Buka folder `soyaku-deploy` di komputer/HP Anda
3. **Drag & drop SEMUA isi folder** ke halaman GitHub:
   - `index.html`
   - `package.json`
   - `vite.config.js`
   - folder `src` (otomatis ikut isinya: `App.jsx`, `main.jsx`)
   - folder `.github` (otomatis ikut isinya: `workflows/deploy.yml`)

   PERHATIAN: Folder `.github` kadang tidak kelihatan di file manager HP karena nama diawali titik. Kalau pakai laptop/komputer, biasanya tetap terlihat dan ter-upload normal.

4. Scroll ke bawah, klik tombol hijau **Commit changes**

---

## LANGKAH 3 — Aktifkan GitHub Pages

1. Di halaman repo, klik tab **Settings** (ikon gear, paling kanan)
2. Di menu sebelah kiri, klik **Pages**
3. Di bagian **"Build and deployment"**, pada **Source** pilih: **GitHub Actions**
4. Selesai — tidak perlu klik save lagi, ini otomatis tersimpan

---

## LANGKAH 4 — Tunggu Proses Build

1. Klik tab **Actions** di repo (sebelah tab Settings)
2. Akan terlihat proses **"Deploy ke GitHub Pages"** sedang berjalan (ikon kuning berputar)
3. Tunggu 2-3 menit sampai berubah jadi **centang hijau**
4. Kalau merah (gagal), klik untuk lihat detail errornya, lalu kirim screenshot ke saya

---

## LANGKAH 5 — Buka Aplikasinya

1. Kembali ke **Settings → Pages**
2. Di bagian atas akan muncul tulisan hijau: **"Your site is live at..."**
3. Link-nya kira-kira: **https://USERNAME.github.io/soyaku-pos/**
   (USERNAME diganti dengan username GitHub Anda)
4. Buka link itu di Chrome HP — aplikasi SOYAKU POS akan terbuka!
5. Bisa **"Add to Home Screen"** di Chrome supaya seperti aplikasi asli

---

## Update Aplikasi di Kemudian Hari

Setiap kali ada perbaikan/fitur baru:
1. Upload ulang file `App.jsx` yang baru ke folder `src` di GitHub (timpa yang lama)
2. GitHub Actions akan **otomatis build & deploy ulang** — tidak perlu setting apa-apa lagi
3. Tunggu 2-3 menit, refresh halaman aplikasinya

---

## Catatan Penting

PENTING: Data masih tersimpan di memori browser (belum ada database permanen). Setiap refresh halaman, data balik ke kondisi awal. Ini sesuai yang sudah dijelaskan sebelumnya — butuh backend untuk penyimpanan permanen.

CATATAN: Kalau nanti sudah punya domain soyaku.id, bisa dihubungkan ke GitHub Pages juga lewat menu Settings → Pages → Custom domain.
