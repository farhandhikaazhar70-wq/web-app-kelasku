# Kelasku – Absensi Guru

Web app absensi kelas satu berkas (`index.html`), tanpa build dan tanpa server.

## Cara hosting
1. Ekstrak ZIP ini.
2. Unggah folder ke hosting statis, misalnya Netlify Drop (app.netlify.com/drop), GitHub Pages, atau Cloudflare Pages.
3. Buka alamatnya di HP atau laptop. Bisa juga langsung klik dua kali `index.html` untuk mencoba.

## Catatan
- Data siswa tersimpan di browser perangkat (localStorage, kunci `kelasku-v1`), tidak dikirim ke server mana pun.
- Backup rutin lewat Kelasku > Kelas > Pengaturan > Backup JSON, lalu Pulihkan di perangkat lain.
- Font memakai Google Fonts; tanpa internet tampilan tetap jalan dengan font bawaan sistem.
- Untuk coba cepat, pakai tombol "Coba data contoh" (data fiktif).
