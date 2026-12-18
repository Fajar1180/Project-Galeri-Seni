# Galeri Seni Digital — Sistem Informasi Galeri Seni & Manajemen Pameran

Sistem informasi galeri seni digital berbasis Laravel yang menyediakan katalog karya seni virtual, profil seniman, jadwal pameran, lelang karya dengan simulasi bidding, artikel kritik seni, buku tamu, dan koleksi museum — dilengkapi panel administrasi dengan hak akses berbasis peran (RBAC).

Dikembangkan oleh Kelompok 4: Julia, Fajar, Caryksha, Fito, Kiara, Aal Maulana, Ilham.

## Fitur Utama

### Situs Publik
- **Katalog Karya Seni (Galeri Virtual)** — daftar & detail karya lengkap dengan medium, tahun, dimensi, dan harga.
- **Profil Seniman & Kurator** — bio, spesialisasi, dan galeri karya per seniman.
- **Jadwal Pameran** — pameran upcoming/ongoing dengan lokasi dan rentang waktu.
- **Lelang Karya (Bidding)** — pengguna login dapat memasang bid; harga terendah dan status lelang dikelola sistem.
- **Artikel Kritik & Ulasan Seni** — blog dengan kategori (artikel/review), slug, dan status publikasi.
- **Buku Tamu & Komentar** — pengunjung dapat meninggalkan komentar; admin dapat approve/reject/hapus.
- **Koleksi Museum / Arsip** — katalog arsip dengan nomor koleksi, bahan, dan asal.

### Panel Admin (`/admin`)
- Dashboard ringkasan data.
- CRUD lengkap: karya seni, seniman, pameran, lelang, artikel, koleksi museum.
- Moderasi komentar (approve/reject/destroy).
- Manajemen pengguna (khusus super-admin).
- Sidebar & akses modul dikontrol permission (`manage artworks`, `manage artists`, dst.) sehingga staff hanya melihat modul sesuai haknya.

### Autentikasi & Hak Akses
- Login, registrasi, reset password, verifikasi email.
- Role: `super-admin`, `staff-admin`, pengguna publik — via `spatie/laravel-permission`.
- Middleware `role` dan `permission` pada route admin; proteksi Blade `@can` di view.

## Teknologi

| Komponen | Teknologi |
| --- | --- |
| Framework | Laravel 10.x (PHP) |
| Hak Akses | spatie/laravel-permission |
| Database | MySQL / MariaDB |
| Frontend Publik | Bootstrap 5, Blade, Vite + Tailwind CSS |
| Frontend Admin | AdminLTE 3 (Bootstrap) |
| Build Assets | Vite, Tailwind CSS |

## Persyaratan

- PHP >= 8.1 dan extension: `pdo_mysql`
- Composer
- MySQL / MariaDB
- Node.js + npm (untuk build aset frontend)

## Cara Instalasi

```bash
# 1. Clone repository
git clone https://github.com/Fajar1180/Project-Galeri-Seni.git
cd Project-Galeri-Seni

# 2. Install dependensi PHP
composer install

# 3. Konfigurasi lingkungan
cp .env.example .env
php artisan key:generate
```

Edit `.env` sesuai MySQL Anda:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=galeri_seni
DB_USERNAME=root
DB_PASSWORD=
```

```bash
# 4. Buat database, lalu migrasi + seed
php artisan migrate
php artisan db:seed --class=RolePermissionSeeder
php artisan db:seed --class=SampleDataSeeder

# 5. Symlink storage untuk file upload
php artisan storage:link

# 6. Build aset frontend
npm install
npm run build

# 7. Jalankan
php artisan serve
```

Buka `http://127.0.0.1:8000`.

## Akun Demo (hasil seeder)

| Role | Email | Password |
| --- | --- | --- |
| Super Admin | `admin@gallery.com` | `password123` |
| Staff Admin | `staff@gallery.com` | `password123` |
| Pengguna | `user@example.com` | `password123` |

> Ganti akun dan password ini di produksi sebelum deploy.

## 🚀 Cara Menjalankan (Live Demo)

1. **Clone repository**
   ```bash
   git clone https://github.com/Fajar1180/Project-Galeri-Seni.git
   cd Project-Galeri-Seni
   ```
2. **Install dependensi PHP**
   ```bash
   composer install
   ```
3. **Konfigurasi lingkungan**
   ```bash
   cp .env.example .env
   ```
   Edit `.env` sesuai database MySQL Anda (`DB_CONNECTION=mysql`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`).
4. **Generate API key aplikasi**
   ```bash
   php artisan key:generate
   ```
5. **Migrasi + seed data contoh**
   ```bash
   php artisan migrate --seed
   ```
6. **Build aset frontend**
   ```bash
   npm install
   npm run build
   ```
7. **Jalankan aplikasi**
   ```bash
   php artisan serve
   ```
8. **Buka di browser** — `http://127.0.0.1:8000`

## 📸 Tampilan Aplikasi

Berikut tampilan aplikasi hasil live demo:

![Beranda aplikasi](docs/img/01-home.png)
*Halaman beranda — sambutan & navigasi modul galeri.*

![Katalog karya seni](docs/img/02-gallery.png)
*Katalog karya seni (galeri virtual).*

![Jadwal pameran](docs/img/03-exhibitions.png)
*Jadwal pameran (modul pameran).*

![Halaman login](docs/img/04-login.png)
*Halaman login untuk pengguna & admin.*

![Dashboard admin](docs/img/05-admin-dashboard.png)
*Dashboard panel admin (login sebagai super-admin).*

## Struktur Project (ringkas)

```
app/
  Http/
    Controllers/
      Admin/      # CRUD + moderasi (dashboard, artworks, artists, exhibitions, auctions, articles, comments, collections, users)
      Auth/       # Login, registrasi, reset password
      Public/     # Halaman publik (galeri, seniman, pameran, lelang, artikel, buku tamu, museum)
      User/       # Dashboard pengguna
    Middleware/   # CheckRole, CheckAdminRole, dll.
  Models/         # User, Artwork, Artist, Exhibition, Auction, Bid, Article, Comment, Collection
routes/
  web.php         # Route publik, auth, admin (diproteksi role + permission)
  auth.php        # Route autentikasi
database/
  migrations/     # Schema: users (+role), artworks, artists, exhibitions, auctions, articles, comments, collections, permission
  seeders/        # RolePermissionSeeder, SampleDataSeeder
resources/views/
  public/  admin/  user/  auth/  layouts/
storage/app/public # File upload (diakses via symlink public/storage)
scripts/           # Helper verifikasi DB & data (standalone, tanpa bootstrap Laravel)
```

## Catatan

- Gambar fallback seeder (`artworks/default.svg`, `collections/default.svg`) diharapkan tersedia di `storage/app/public`; sesuaikan bila menggunakan gambar lain.
- Untuk menyesuaikan permission staff, edit `database/seeders/RolePermissionSeeder.php` lalu jalankan ulang seeder (atau kelola lewat Tinker).
- Helper `scripts/check_db.php` & `scripts/verify_test_data.php` dapat dijalankan langsung dengan `php scripts/...` untuk memeriksa konektivitas DB tanpa memulai aplikasi.
