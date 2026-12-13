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
<img width="1470" height="956" alt="1" src="https://github.com/user-attachments/assets/06176eab-177b-4357-9334-a9fb6b1f2dc2" />


### 2. Template Multi-Halaman
<img width="1470" height="956" alt="2a" src="https://github.com/user-attachments/assets/9bd0f8e4-36d7-4ae3-bed9-8d5f068ac93b" />

<img width="1470" height="956" alt="2b" src="https://github.com/user-attachments/assets/3740f991-2f18-41f4-a07c-6613b6c10479" />

### 3. Library Function
<img width="1470" height="956" alt="3a" src="https://github.com/user-attachments/assets/7c687307-59eb-4fbc-87f7-6b184cb8628c" />

<img width="1470" height="956" alt="3b" src="https://github.com/user-attachments/assets/da2bbaf9-4d88-43a9-87d0-054d065f5032" />


### 4. Routing & Halaman 404
<img width="1470" height="956" alt="4b" src="https://github.com/user-attachments/assets/9f0b9a90-a067-4b8c-99a0-641435125446" />

<img width="1470" height="956" alt="4a" src="https://github.com/user-attachments/assets/f45406c2-c033-497e-b40c-e790f4c80adf" />


### 5. Pengujian CRUD
<img width="1470" height="956" alt="5a" src="https://github.com/user-attachments/assets/900dbfc5-aaf0-4278-bc41-7a5d58a0ca5b" />

<img width="1470" height="956" alt="5b" src="https://github.com/user-attachments/assets/8bf8ab6e-4d65-4582-b16d-481c7e096e1f" />


## Kendala dan Cara Mengatasinya
- **HTTP Error 500 saat mengakses halaman:** terjadi akibat deklarasi fungsi yang terduplikasi serta pemanggilan `header.php`/`footer.php` di dalam file view maupun rute yang belum terdaftar. Diatasi dengan merapikan fungsi di `helpers/functions.php`, menghapus `require` template ganda di dalam view, dan mendaftarkan rute di `index.php`.
- **Kesalahan pemanggilan fungsi pada view:** muncul indikator error ketika fungsi yang dipanggil belum tersedia di `helpers/functions.php` atau belum tersimpan. Diatasi dengan melengkapi definisi fungsi di `helpers/functions.php` dan menyimpan perubahan (`Cmd + S`).
