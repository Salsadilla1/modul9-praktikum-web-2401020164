# Alur MVC untuk Pencarian Buku

| Langkah | Komponen | Hasil |
|---|---|---|
| 1 | Pembaca memasukkan `cari=Laravel` pada `GET /buku` → `BukuController@index` | Query tervalidasi (maksimal 100 karakter). |
| 2 | Model `Buku` dengan relasi `Kategori` | Hanya BK002 yang ditemukan. |
| 3 | `resources/views/buku/index.blade.php` | Tabel satu baris tanpa kolom Aksi. |
| 4 | Pembaca mencoba `/buku/create` → `auth` lalu `can:kelola-buku` | 403 sebelum controller CRUD dijalankan. |

## Rencana parameter

- `cari` — pencarian judul, opsional, maksimal 100 karakter.
- `kategori_id` — filter kategori, opsional, harus ada di tabel `kategoris`.
- Keduanya dibaca dari query string `GET`, bukan dari POST, sehingga tidak mengubah data.

## Urutan perlindungan

`auth` → validasi input → `can:kelola-buku` untuk route tulis → controller → view. Perlindungan route tidak berubah dari Modul 12.
