# Panduan Hosting Gratis

Website ini merupakan website statis. Anda dapat mempublikasikannya tanpa server, database, perintah build, atau hosting berbayar.

## Opsi A — GitHub Pages

1. Masuk atau buat akun di https://github.com/.
2. Buat repository baru. Untuk portofolio publik, pilih **Public**.
3. Ekstrak `Leo_Alvieto_Andreardo_Premium_Portfolio.zip`.
4. Unggah **isi folder project** ke root repository. Pastikan `index.html` berada langsung di root repository, bukan di dalam folder bersarang tambahan.
5. Buka menu **Settings** pada repository.
6. Pilih **Pages** pada menu sebelah kiri.
7. Pada bagian **Build and deployment**, pilih **Deploy from a branch**.
8. Pilih branch `main` dan folder `/ (root)`, lalu simpan.
9. Tunggu proses publikasi. URL website akan muncul pada halaman Pages, umumnya berbentuk `https://USERNAME.github.io/NAMA-REPOSITORY/`.

### Memperbarui website

Edit file di komputer, lalu commit atau unggah file yang berubah ke repository yang sama. GitHub Pages akan memublikasikan ulang website secara otomatis.

## Opsi B — Netlify

1. Buat akun atau masuk ke https://www.netlify.com/.
2. Ekstrak file ZIP di komputer.
3. Di Netlify, buka **Add new site** atau **Deploy manually** (nama menu dapat berubah).
4. Seret folder project yang sudah diekstrak ke area deployment. Pastikan folder yang diunggah berisi `index.html` pada level teratas.
5. Netlify akan menerbitkan website dan memberikan alamat `*.netlify.app`.
6. Buka alamat tersebut dan tes website beserta tautan CV.

### Memperbarui website

Ubah file di folder lokal, kemudian unggah folder yang diperbarui kembali. Anda juga dapat menghubungkan Netlify ke repository GitHub untuk deployment otomatis.

## Pemeriksaan penting sebelum publikasi

- Website tidak memiliki backend. Ini adalah website portofolio statis, bukan CMS.
- CV PDF berada di `assets/docs/` dan dapat diakses publik setelah website dipublikasikan.
- Nomor telepon, email, foto, dan CV akan menjadi informasi publik. Hapus informasi yang tidak ingin dibagikan sebelum publish.
- Judul halaman dan deskripsi SEO sudah diatur. Jika nanti menggunakan domain sendiri, perbarui metadata social sharing dengan URL absolut dan buat sitemap sesuai domain final.
- Jangan menambahkan file `CNAME` sebelum domain khusus benar-benar dikonfigurasi.
