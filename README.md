# PRAKTIKUM 12 – INTEGRASI API DAN WEB DINAMIS

## Identitas
- **Nama:** Faiq Rayyan Ma'arif
- **NIM:** ................................
- **Kelas:** TI25 A1
- **Program Studi:** S1 Teknik Informatika
- **Universitas:** Universitas Pelita Bangsa
- **Mata Kuliah:** Pemrograman Web

## 1. Deskripsi Project

Project Praktikum 12 merupakan pengembangan dari project Praktikum 10 dan Praktikum 11. Pada praktikum ini dilakukan integrasi REST API menggunakan PHP dan JavaScript untuk membuat aplikasi web yang dinamis.

API digunakan untuk mengambil dan mengirim data artikel dalam format JSON. Proses komunikasi antara halaman web dan server dilakukan menggunakan Fetch API tanpa harus memuat ulang halaman.

## 2. Tujuan Praktikum

1. Memahami konsep REST API.
2. Memahami penggunaan format JSON.
3. Memahami HTTP Method seperti GET, POST, PUT, dan DELETE.
4. Menghubungkan JavaScript dengan API menggunakan Fetch.
5. Melakukan validasi data pada API.
6. Menerapkan autentikasi dan keamanan pada API.
7. Menampilkan data secara dinamis pada halaman web.

## 3. Teknologi yang Digunakan

- PHP
- MySQL
- HTML
- CSS
- JavaScript
- Fetch API
- JSON
- XAMPP
- phpMyAdmin
- Visual Studio Code
- Google Chrome Developer Tools

## 4. Struktur Project

```text
Lab12Web/
│
├── api/
│   └── artikel.php
│
├── assets/
│   └── js/
│       └── artikel-api.js
│
├── class/
├── config/
├── helpers/
├── module/
│   └── artikel/
│       └── api-demo.php
│
├── index.php
└── README.md
```

Struktur di atas menunjukkan bagian utama yang digunakan dalam pengembangan Praktikum 12. Folder dan file Praktikum 10–11 lainnya tetap dipertahankan.

## 5. Persiapan Project

1. Menginstal dan menjalankan XAMPP.
2. Mengaktifkan Apache dan MySQL.
3. Menempatkan folder project di dalam `htdocs`.
4. Menggunakan database `latihan_oop`.
5. Membuka project melalui browser.

Alamat project:

```text
http://localhost/Lab12Web/
```

## 6. Implementasi REST API

API artikel dibuat pada file:

```text
api/artikel.php
```

Endpoint tersebut digunakan untuk mengelola data artikel melalui HTTP Method.

| Method | Fungsi |
|---|---|
| GET | Mengambil data artikel |
| POST | Menambahkan artikel |
| PUT/PATCH | Memperbarui artikel |
| DELETE | Menghapus artikel |

Data yang dikirim dan diterima API menggunakan format JSON.

Alamat endpoint:

```text
http://localhost/Lab12Web/api/artikel.php
```

## 7. Implementasi Fetch API

File JavaScript yang digunakan:

```text
assets/js/artikel-api.js
```

Fetch API digunakan untuk menghubungkan halaman web dengan endpoint API.

Fungsinya meliputi:
- Mengambil data artikel.
- Menampilkan artikel pada halaman web.
- Mengirim data artikel melalui form.
- Memproses respons dari server.
- Menampilkan hasil tanpa memuat ulang halaman.

## 8. Halaman Demo API

Halaman demonstrasi API dapat dibuka melalui alamat:

```text
http://localhost/Lab12Web/index.php?page=artikel/api-demo
```

Halaman ini digunakan untuk mencoba proses pengambilan dan penambahan artikel menggunakan API.

Pengguna harus login untuk mengakses fitur yang memerlukan autentikasi.

## 9. Pengujian

Pengujian dilakukan untuk memastikan API dapat berjalan sesuai fungsinya.

| No. | Pengujian | Hasil |
|---|---|---|
| 1 | Mengakses endpoint GET | Berhasil |screenshot/Screenshot 2026-12-16 081300.png
| 2 | Menampilkan data artikel menggunakan Fetch | Berhasil |screenshot/Screenshot 2026-12-16 081117.png
| 3 | Menambahkan artikel melalui API | Berhasil |screenshot/Screenshot 2026-12-16 081537.png
| 4 | Memeriksa data artikel di database | Berhasil |screenshot/Screenshot 2026-12-16 081901.png
| 5 | Menguji validasi input kosong | Berhasil |screenshot/Screenshot 2026-12-16 081930.png
| 6 | Menguji HTTP Method yang tidak didukung | Berhasil, menghasilkan status 405 |screenshot/Screenshot 2026-12-16 082628.png
| 7 | Memeriksa proses request melalui Network | Berhasil |screenshot/Screenshot 2026-12-16 084401.png
| 8 | Menguji tampilan data HTML sebagai teks | Berhasil |screenshot/Screenshot 2026-12-16 084526.png

## 10. Database

Database yang digunakan bernama:

```text
latihan_oop
```

Tabel artikel digunakan untuk menyimpan data artikel yang ditambahkan melalui halaman demo API.

Pemeriksaan data dilakukan menggunakan phpMyAdmin.

Alamat phpMyAdmin:

```text
http://localhost/phpmyadmin/
```

## 11. Kesimpulan

Berdasarkan praktikum yang telah dilakukan, REST API dapat digunakan untuk menghubungkan aplikasi web dengan database melalui format JSON. Fetch API memungkinkan proses pengambilan dan pengiriman data tanpa memuat ulang halaman.

Melalui praktikum ini, mahasiswa dapat memahami penggunaan HTTP Method, validasi input, autentikasi, serta pengujian API menggunakan browser dan Developer Tools.

**Catatan:** Pengujian POST tanpa login belum dilakukan. Pengujian lainnya telah dilakukan sesuai hasil praktikum.