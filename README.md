# INFINITY COMPUTER & GAME — PS4 HEN Host

Kerangka situs statis untuk GitHub Pages dengan cache offline (Service Worker).

## Isi
- `index.html` — tampilan host dan pemilih firmware 5.05–14.02
- `sw.js` — cache halaman/aset setelah kunjungan online
- `manifest.webmanifest` — metadata aplikasi
- `payloads.json` — daftar payload lokal
- `payloads/` — tempat file payload Anda

## Aktifkan GitHub Pages
1. Buka **Settings → Pages**.
2. Pada **Build and deployment**, pilih **Deploy from a branch**.
3. Pilih branch `main` dan folder `/ (root)`, lalu Save.
4. Buka URL Pages saat online, tunggu cache aktif, lalu uji kembali offline.

## Tambahkan payload
Salin payload yang Anda miliki dan memang cocok dengan firmware konsol ke folder `payloads/`. Ubah nama/path di `payloads.json` agar sesuai. File payload HEN/exploit tidak disertakan.

## Catatan
- Service Worker memerlukan HTTPS atau localhost; GitHub Pages menyediakan HTTPS.
- Cache ini menyimpan aset yang diminta/dimuat. Kunjungan online pertama diperlukan.
- Pemilih firmware pada versi ini hanya label UI; tidak mendeteksi firmware atau memilih exploit otomatis.
- Jangan gunakan payload lintas firmware. Pastikan sumber dan kompatibilitas sebelum digunakan.
