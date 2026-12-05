# Pembaca Buku

Aplikasi web untuk membaca PDF dan memecahnya ke dalam sub bab. Bisa dipasang di HP Android seperti aplikasi biasa (PWA) dan tetap jalan tanpa internet setelah pertama kali dibuka.

## Fitur
- Library buku dengan sampul, progres, tanggal terakhir dibuka, dan halaman terakhir
- Deteksi sub bab otomatis (dari daftar isi PDF atau judul "Bab", "Chapter", "1.1 ...") dan bisa diedit
- Cari kata di dalam buku beserta nomor halamannya
- Target membaca harian, alarm membaca, dan pengingat istirahat mata
- Tema otomatis, terang, atau gelap

## Cara upload ke GitHub dan menjadikannya aplikasi
1. Buat repositori baru di https://github.com/new (pilih **Public**), misalnya bernama `pembaca-buku`.
2. Di halaman repositori, klik **Add file > Upload files**, lalu seret **seluruh isi folder ini** (`index.html`, `manifest.webmanifest`, `sw.js`, folder `lib` dan `icons`, serta `README.md`) dan klik **Commit changes**. `index.html` harus berada di akar repositori.
3. Buka **Settings > Pages**. Pada *Build and deployment*, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Tunggu 1 sampai 2 menit, lalu buka `https://USERNAME.github.io/pembaca-buku/` (ganti `USERNAME` dengan nama akun GitHub Anda).
5. Di Chrome Android, buka tautan itu, ketuk menu titik tiga, lalu pilih **Instal aplikasi** atau **Tambahkan ke layar utama**. Ikon "Pembaca Buku" akan muncul di layar utama.

## Catatan
- Buku dan pengaturan disimpan di browser pada perangkat masing-masing, tidak di GitHub.
- Alarm dan pengingat hanya berbunyi saat aplikasi sedang terbuka.
- Setelah mengubah file aplikasi, naikkan angka versi `V` di `sw.js` (misalnya `v2`) agar pembaruan sampai ke HP.
- Ingin file APK? Masukkan alamat GitHub Pages Anda ke https://www.pwabuilder.com lalu pilih paket Android.
- Pustaka PDF memakai pdf.js (Apache License 2.0), lisensinya ada di `lib/LICENSE-pdfjs.txt`.
