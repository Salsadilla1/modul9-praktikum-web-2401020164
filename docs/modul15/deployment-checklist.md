# Checklist Deployment Aman — Pertemuan 15

Status jujur: **belum dideploy ke hosting/staging**. Aplikasi didemonstrasikan pada lingkungan lokal dengan `php artisan serve --port=8000`. Tidak ada server development yang dipakai sebagai layanan produksi.

| Tahap | Tindakan / pemeriksaan | Status lokal |
|---|---|---|
| Sebelum unggah | Commit kode, backup database, catat versi PHP/Composer dan dependensi | Commit `59ed847` dan commit Pertemuan 15 sudah dibuat |
| Konfigurasi | `APP_ENV=production`, `APP_DEBUG=false`, `APP_URL` sesuai lokasi, `.env` privat | Belum diterapkan karena tidak ada hosting; `.env` tidak disertakan repo |
| Server | Document root ke `public`; `storage` dan `bootstrap/cache` dapat ditulis | Lokal memakai `public/index.php` melalui `artisan serve` |
| Rilis | `composer install --no-dev --optimize-autoloader`; migrasi setelah backup; `php artisan optimize` | Tidak dijalankan pada produksi; lokal memakai dependency lengkap |
| Verifikasi | Buka `/login` dan `/buku`; uji admin/pembaca, filter, logout | Lulus (lihat `uat-matriks.md`) |

Versi lokal: PHP 8.5.10, Composer 2.10.3, Laravel 13.40.0, MariaDB 10.4.32.

Laravel Boost terpasang sebagai dependency development untuk bantuan pengembangan dan tidak termasuk rilis produksi (`--no-dev`).

Perintah yang **tidak** dijalankan pada basis data bersama: `php artisan migrate --force` tanpa backup dan persetujuan. APP_KEY produksi tidak dibuat ulang.
