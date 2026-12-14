# Catatan Perbaikan — Pertemuan 15

## Issue 1 — Tes bawaan gagal pada route akar

- **Langkah reproduksi:** jalankan `php artisan test` pada proyek Modul 14.
- **Hasil diharapkan:** seluruh tes lulus.
- **Hasil aktual:** `ExampleTest::test_the_application_returns_a_successful_response` menerima 404 karena mengetes `GET /`, sedangkan aplikasi tidak memiliki route akar dan mulai dari `/login`.
- **Penyebab:** tes bawaan kerangka Laravel tidak disesuaikan dengan rute aplikasi praktikum.
- **Perubahan:** tes diubah untuk memeriksa `GET /login` menghasilkan 200.
- **Uji ulang:** `php artisan test` → 6 tes lulus; `php artisan test --filter=AksesBukuTest` → 4 tes lulus.

## Issue 2 — Akses pembaca ke route tulis

- **Langkah reproduksi:** masuk sebagai pembaca lalu ketik `http://127.0.0.1:8000/buku/create`.
- **Diharapkan:** form tidak terbuka.
- **Aktual setelah perbaikan Modul 12–14:** 403 This action is unauthorized.
- **Perubahan:** route tulis berada dalam grup `can:kelola-buku`, tampilan memakai `@can`.
- **Uji ulang:** U04 pada `uat-matriks.md` lulus.

## Issue 3 — Lingkungan MySQL saat persiapan

- **Gejala:** MariaDB gagal start karena metadata replikasi dan tabel sistem rusak.
- **Perbaikan:** datadir baru dibuat, lalu `php artisan migrate --seed` dan pembuatan akun uji dijalankan ulang. Kode aplikasi tidak diubah.
- **Uji ulang:** seluruh UAT dan tes otomatis berjalan normal.
