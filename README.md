# Aplikasi Formulir & Nilai UKT Tapak Suci PIMDA 156 Batam

## Isi paket
- `index.html`: aplikasi siap dipublikasikan sebagai situs statis GitHub Pages.
- `.nojekyll`: membantu GitHub Pages menyajikan file statis.

## Cara menerbitkan dengan GitHub Pages
1. Masuk ke https://github.com dan buat akun / masuk.
2. Klik **New repository**.
3. Beri nama repositori, misalnya `ukt-tapak-suci-pimda156`.
4. Pilih **Public** jika link harus dapat dibuka oleh semua pelatih tanpa login.
5. Upload `index.html` dan `.nojekyll` dari paket ini ke halaman utama repositori (root), lalu klik **Commit changes**.
6. Buka **Settings → Pages**.
7. Pada **Build and deployment**, pilih **Deploy from a branch**.
8. Pilih branch **main**, folder **/(root)**, lalu **Save**.
9. Tunggu proses publikasi. GitHub akan menampilkan alamat situs di bagian Pages. Bagikan alamat itu ke grup WhatsApp pelatih.

## Cara berbagi data saat ini
Versi ini masih memakai penyimpanan browser (`localStorage`), bukan database online bersama.
- Setiap pelatih mengisi data di perangkatnya sendiri.
- Pelatih klik **Backup / Kirim JSON**, lalu mengirim file JSON ke panitia.
- Panitia membuka aplikasi pada perangkat panitia, lalu memakai **Gabung Data JSON** untuk menggabungkan file yang diterima.
- Jangan mengandalkan link cabang sebagai pembatas keamanan; parameter cabang hanya membantu memilih cabang di formulir.

## Penting sebelum digunakan
- Data peserta contoh yang memuat nama dan nomor HP telah dikosongkan dari paket publik untuk mencegah data pribadi ikut terbit di internet.
- Aplikasi ini belum memiliki login, hak akses pelatih/panitia, maupun sinkronisasi otomatis antarperangkat.
- Untuk kerja bersama secara langsung, aplikasi perlu dihubungkan ke database online (misalnya Supabase) dan diberi aturan akses per pengguna/cabang.
- Jangan memasukkan atau mempublikasikan data pribadi peserta sebelum pengaturan keamanan dan akses database disiapkan.

## Catatan
GitHub Pages hanya meng-host file situs statis. GitHub Pages tidak menyimpan data formulir yang diinput pengguna.
