# Lab11Web_PHP.
# Lab10Web

Aplikasi PHP sederhana untuk mengelola artikel dengan autentikasi pengguna dan akses khusus admin. Folder awal tidak berisi kode Praktikum 10, sehingga aplikasi ini dibuat sebagai implementasi baru dengan struktur dan alur CRUD yang diminta.

## Persyaratan

- PHP 8.0+ dengan ekstensi PDO MySQL
- MySQL atau MariaDB
- Apache dengan `mod_rewrite` jika ingin memakai route URL tanpa `index.php`

## Menjalankan aplikasi

1. Buat database dan tabel dengan menjalankan `schema.sql` di MySQL.
2. Sesuaikan `DB_HOST`, `DB_NAME`, `DB_USER`, dan `DB_PASS` pada `config.php`.
3. Letakkan folder di document root Apache, lalu buka aplikasi melalui browser.
4. Daftarkan akun melalui halaman registrasi. Registrasi publik selalu menetapkan role `user`.
5. Untuk menetapkan admin pertama, jalankan perintah SQL berikut setelah registrasi:

   ```sql
   UPDATE users SET role = 'admin' WHERE email = 'email-admin@example.com';
   ```

Tanpa Apache rewrite, route tetap dapat dibuka dengan query string, contohnya `index.php?route=auth/login`.

Di Windows dengan XAMPP, nyalakan Apache dan MySQL, lalu klik dua kali `Buka Website.bat` untuk membuka aplikasi di browser.

## Struktur

```text
Lab10Web/
├── .htaccess
├── config.php
├── index.php
├── schema.sql
├── assets/
│   └── style.css
├── class/
│   ├── Database.php
│   ├── Form.php
│   └── Auth.php
├── module/
│   ├── artikel/
│   │   ├── index.php
│   │   ├── tambah.php
│   │   ├── ubah.php
│   │   └── hapus.php
│   ├── auth/
│   │   ├── register.php
│   │   ├── login.php
│   │   └── logout.php
│   └── dashboard/
│       ├── index.php
│       └── pengelolaan.php
└── template/
    ├── header.php
    ├── sidebar.php
    └── footer.php
```

## Skema database

### `users`

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | `INT UNSIGNED` | Primary key, auto increment |
| `nama` | `VARCHAR(100)` | Nama pengguna |
| `email` | `VARCHAR(190)` | Email unik untuk login |
| `password` | `VARCHAR(255)` | Hash kata sandi dari `password_hash()` |
| `role` | `ENUM('admin','user')` | Role, default `user` |
| `created_at` | `TIMESTAMP` | Waktu pembuatan akun |

### `artikel`

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | `INT UNSIGNED` | Primary key, auto increment |
| `judul` | `VARCHAR(200)` | Judul artikel |
| `isi` | `TEXT` | Isi artikel |
| `created_at` | `TIMESTAMP` | Waktu pembuatan |
| `updated_at` | `TIMESTAMP` | Waktu perubahan terakhir |

## Daftar route

| Route | Akses | Keterangan |
|---|---|---|
| `artikel` | Publik | Daftar dan baca artikel |
| `artikel/tambah` | Login | Membuat artikel |
| `artikel/ubah&id={id}` | Login | Mengubah artikel |
| `artikel/hapus` | Login, POST + CSRF | Menghapus artikel |
| `auth/register` | Tamu | Registrasi sebagai role `user` |
| `auth/login` | Tamu | Login |
| `auth/logout` | Login, POST + CSRF | Logout |
| `dashboard` | Login | Profil dari data session: nama, email, role |
| `dashboard/pengelolaan` | Admin | Route pengelolaan pengguna |

Form tambah/ubah/hapus memerlukan login, semua query memakai prepared statement, dan operasi perubahan data dilindungi token CSRF.

<img width="905" height="794" alt="codingan 1" src="https://github.com/user-attachments/assets/7c8871c3-e557-46d8-a3d6-b40bd3e50157" />
<img width="1444" height="805" alt="gambar hasil 2" src="https://github.com/user-attachments/assets/c5aff09c-5e36-47b3-a77a-fcb488e55884" />

