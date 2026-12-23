# Employee Incentive Management — Versi 1.0

## Isi paket
- `index.html`: aplikasi kalkulator.
- `manifest.webmanifest`: konfigurasi instalasi PWA.
- `sw.js`: cache dasar agar aplikasi dapat dibuka offline setelah kunjungan pertama.

## Cara mencoba
1. Ekstrak ZIP.
2. Buka `index.html` di browser untuk uji lokal (sebagian fitur PWA memerlukan hosting HTTPS).
3. Untuk publikasi gratis, unggah seluruh isi folder ke repository GitHub dan aktifkan GitHub Pages dari branch `main`, folder `/root`.
4. Buka URL GitHub Pages di Android Chrome, lalu pilih menu browser > Tambahkan ke layar utama.

## Catatan penting
- Riwayat disimpan di localStorage browser/perangkat. Hapus data browser dapat menghapus riwayat.
- CSV tersedia untuk rincian dasar; PDF melalui menu Cetak browser.
- Versi ini belum memiliki sinkronisasi Google Sheets, login, cloud backup, atau pengelolaan multi-user.
- Mode manual menganggap semua Crew aktif penuh selama periode; gunakan mode individu untuk prorata.
- Kode karyawan harus unik dalam satu kalkulasi.
- Seluruh hasil harus diuji dengan data pembanding resmi sebelum digunakan untuk pembayaran aktual.
