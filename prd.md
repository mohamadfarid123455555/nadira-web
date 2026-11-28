# Product Requirements Document (PRD)

## 1. Informasi Produk
- **Nama produk:** Nadira Web
- **Jenis produk:** Halaman web statis sederhana
- **Bahasa antarmuka:** Bahasa Indonesia
- **Status:** Implementasi awal

## 2. Ringkasan
Nadira Web adalah halaman web sederhana yang menyambut pengunjung dan menyediakan tombol interaktif untuk menampilkan pesan sapaan. Implementasi saat ini ditujukan sebagai latihan alur kerja pengembangan menggunakan VS Code, Git, dan GitHub.

## 3. Tujuan
- Menampilkan halaman sambutan yang mudah dipahami.
- Mendemonstrasikan struktur dasar HTML, CSS, dan JavaScript.
- Memberikan interaksi sederhana melalui tombol sapaan.

## 4. Target Pengguna
Pengguna yang membuka halaman melalui peramban desktop maupun perangkat seluler, khususnya peserta latihan atau pengembang pemula yang mempelajari alur kerja web dasar.

## 5. Ruang Lingkup Fitur Saat Ini
### Halaman sambutan
- Menampilkan judul "Selamat Datang di Nadira Web love me".
- Menampilkan deskripsi "Latihan alur kerja VS Code, Git, dan GitHub.".
- Menampilkan tombol berlabel "Klik Aku".

### Interaksi tombol
- Ketika tombol diklik, halaman menampilkan dialog peramban dengan pesan: "Halo! Tombol di Nadira Web berhasil diklik."
- JavaScript hanya memasang event listener apabila elemen tombol ditemukan.

### Tampilan
- Konten ditempatkan di dalam panel putih dengan lebar maksimum 600 piksel.
- Halaman menggunakan latar belakang abu-abu muda, font Arial/sans-serif, dan tombol biru.
- HTML menyediakan pengaturan viewport untuk tampilan perangkat seluler.

## 6. Alur Pengguna
1. Pengguna membuka halaman Nadira Web.
2. Pengguna membaca judul dan deskripsi.
3. Pengguna memilih tombol **Klik Aku**.
4. Peramban menampilkan dialog sapaan.
5. Pengguna menutup dialog untuk kembali ke halaman.

## 7. Kriteria Penerimaan
- Halaman dapat dibuka sebagai halaman web statis.
- Judul, deskripsi, dan tombol tampil sesuai teks yang ditentukan.
- Klik pada tombol menampilkan dialog dengan pesan yang ditentukan.
- Tampilan dasar tetap terbaca pada layar desktop dan seluler.
- Jika elemen tombol tidak tersedia, skrip tidak mencoba memasang event listener pada elemen yang tidak ada.

## 8. Teknologi dan Struktur
- `index.html`: struktur halaman dan konten.
- `style.css`: gaya visual halaman.
- `script.js`: perilaku tombol sapaan.
- Tidak terlihat penggunaan framework, backend, atau pustaka eksternal pada implementasi saat ini.

## 9. Di Luar Cakupan Saat Ini
- Akun pengguna atau autentikasi.
- Backend, API, dan basis data.
- Penyimpanan preferensi atau data pengguna.
- Navigasi multi-halaman.
- Analitik atau pelacakan pengguna.

## 10. Catatan
Dokumen ini mendeskripsikan implementasi yang ada di repositori saat ini, bukan fitur tambahan yang belum dibuat. Nama folder `nadira` tidak ditemukan pada struktur yang diperiksa; berkas proyek yang ditemukan berada langsung di root `D:\nadira-web`.
