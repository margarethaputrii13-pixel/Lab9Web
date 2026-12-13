# Lab9Web — Praktikum Pemrograman Web (PHP Modular)

nama:margaretha futri irwan

nim:312510337

kelas:1253c

## Tujuan Project
Membangun aplikasi web berbasis PHP dengan arsitektur modular yang memisahkan tata letak bersama (`header` dan `footer`), kumpulan fungsi bantuan (`helpers/functions.php`), sistem routing berbasis whitelist (`index.php`), aturan URL rewrite (`.htaccess`), serta integrasi fitur CRUD.

## Kebutuhan Perangkat
- Sistem operasi macOS / Windows / Linux
- XAMPP (Apache & PHP)
- Code editor (VS Code)
- Web browser (Opera / Chrome / Safari)

## Cara Menjalankan Aplikasi
1. Letakkan folder project (`lab9_project`) ke dalam direktori `htdocs` pada XAMPP.
2. Jalankan layanan **Apache** (dan **MySQL** apabila menggunakan fitur CRUD berbasis database) melalui XAMPP.
3. Buka browser dan akses melalui `http://localhost/lab9_project/` atau `http://localhost/lab9_project/index.php?page=dashboard`.

## Struktur Direktori
- `assets/` — aset statis seperti file CSS (`style.css`) dan JavaScript
- `config/` — konfigurasi aplikasi dan koneksi database (`database.php`)
- `helpers/` — pustaka fungsi bantuan (`functions.php`, seperti escaping output, format rupiah, dan manipulasi teks)
- `modules/` — modul fitur aplikasi (`auth/` dan `user/` untuk operasi CRUD seperti `list.php`, `add.php`, `edit.php`, `delete.php`)
- `views/` — template bersama (`header.php`, `footer.php`) serta tampilan halaman (`dashboard.php`, `about.php`, `kontak.php`, `404.php`)
- `index.php` — front controller / router utama aplikasi
- `.htaccess` — konfigurasi URL rewrite

## Daftar Rute
- `dashboard` — halaman utama / beranda
- `about` — halaman profil / tentang aplikasi
- `kontak` — halaman kontak
- `user/list` — menampilkan daftar data user
- `user/add` — menambah data user baru
- `user/edit` — mengubah data user yang sudah ada
- Rute tidak terdaftar — menampilkan halaman `404.php`

## Langkah Praktikum
1. Menyiapkan struktur folder modular dan template bersama (`header.php` dan `footer.php`) untuk beberapa halaman.
2. Membuat fungsi-fungsi bantuan pada `helpers/functions.php` dan menerapkannya pada halaman aplikasi.
3. Mengimplementasikan router terpusat berbasis whitelist di `index.php` lengkap dengan penanganan halaman `404` serta konfigurasi `.htaccess`.
4. Menyesuaikan modul CRUD agar terhubung dengan konfigurasi database terpusat, menggunakan template bersama, dan bernavigasi melalui routing.
5. Melakukan pengujian seluruh fitur di browser, mendokumentasikan hasilnya, serta mengunggah project ke repository `Lab9Web`.

## Dokumentasi Screenshot

### 1. Struktur Direktori
<img width="1250" height="736" alt="1" src="https://github.com/user-attachments/assets/0ddca02b-4222-471a-9635-085d13b1e634" />

### 2. Template Multi-Halaman
<img width="1269" height="674" alt="2a" src="https://github.com/user-attachments/assets/1e33f2f4-edf3-489c-9299-2eff3b6eb33b" />

<img width="1461" height="524" alt="2b" src="https://github.com/user-attachments/assets/4ad63caf-3097-4d31-ae00-bc1ca0c6f963" />


### 3. Library Function
<img width="1288" height="716" alt="3a" src="https://github.com/user-attachments/assets/cd54eb6a-ee57-42f6-a39e-22e44d3e83eb" />

<img width="1459" height="525" alt="3b" src="https://github.com/user-attachments/assets/8f07cb70-0c26-4ca4-ad65-1bfbe8ae1f04" />


### 4. Routing & Halaman 404
<img width="1217" height="727" alt="4a" src="https://github.com/user-attachments/assets/ce0c37ba-e2c0-45e4-af30-9ce829789594" />

<img width="1449" height="501" alt="4b" src="https://github.com/user-attachments/assets/b3e39f7d-9c35-42f6-890f-44fba472d027" />

<img width="1459" height="493" alt="5a" src="https://github.com/user-attachments/assets/b693e170-4a0a-415e-b34f-604836bce11b" />


### 5. Pengujian CRUD
<img width="1460" height="508" alt="Tangkapan Layar 2026-12-14 pukul 00 39 29" src="https://github.com/user-attachments/assets/ce167d6a-0d8a-46df-b592-62ae8d4662b1" />

<img width="1456" height="533" alt="5b" src="https://github.com/user-attachments/assets/4c3231a5-52d8-4eed-933d-6945762758a1" />

## Kendala dan Cara Mengatasinya
- **HTTP Error 500 saat mengakses halaman:** terjadi akibat deklarasi fungsi yang terduplikasi serta pemanggilan `header.php`/`footer.php` di dalam file view maupun rute yang belum terdaftar. Diatasi dengan merapikan fungsi di `helpers/functions.php`, menghapus `require` template ganda di dalam view, dan mendaftarkan rute di `index.php`.
- **Kesalahan pemanggilan fungsi pada view:** muncul indikator error ketika fungsi yang dipanggil belum tersedia di `helpers/functions.php` atau belum tersimpan. Diatasi dengan melengkapi definisi fungsi di `helpers/functions.php` dan menyimpan perubahan (`Cmd + S`).
