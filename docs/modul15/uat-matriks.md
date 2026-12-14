# Matriks UAT — Pertemuan 15

Data awal: BK001 Dasar PHP, BK002 Belajar Laravel, kategori Pemrograman. Dua akun uji lokal: admin dan pembaca. Hasil di bawah berasal dari pengujian sendiri pada aplikasi yang berjalan dengan `php artisan serve`.

| ID | Input / peran | Diharapkan | Aktual | Bukti | Status |
|---|---|---|---|---|---|
| U01 | Pembaca, `GET /buku?cari=Laravel` | Hanya BK002, tanpa Aksi | 200, hanya BK002, tidak ada kolom Aksi/Tambah Buku | Tangkapan layar browser | Lulus |
| U02 | Admin, `POST /buku` BK003 Buku UAT | Baris baru muncul | 302, BK003 tampil, pesan "Buku ditambahkan." | Uji HTTP + tangkapan layar | Lulus |
| U03 | Admin, ubah lalu hapus BK003 | Perubahan lalu baris hilang | 302, judul berubah lalu BK003 hilang, daftar kembali BK001/BK002 | Uji HTTP | Lulus |
| U04 | Pembaca, `GET /buku/create` dan `POST /buku` | 403, data tetap | 403 pada keduanya, jumlah buku tetap | Tangkapan layar browser | Lulus |
| U05 | Admin, kode BK001 duplikat | Validasi menolak | 302 kembali ke form, pesan "The kode has already been taken." | Tangkapan layar browser | Lulus |
| U06 | Logout lalu `GET /buku` | Dialihkan ke login | Logout 302 ke `/login`; `/buku` 302 ke `/login` | Uji HTTP | Lulus |

## Uji keamanan manual tambahan

| Uji | Hasil aktual |
|---|---|
| `POST /login` tanpa token CSRF dari klien HTTP biasa | 419 Page Expired |
| `cari` lebih dari 100 karakter | 302, ditolak validasi |
| `kategori_id` tidak ada | 302, ditolak validasi |
| Judul mengandung `<b>` | Ditampilkan sebagai teks, bukan tag |
| `php artisan test --filter=AksesBukuTest` | 4 tes lulus |
| `php artisan test` | 6 tes lulus |
