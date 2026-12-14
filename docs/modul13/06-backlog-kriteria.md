# Backlog Praktik Individu dan Kriteria Penerimaan

## Backlog lima langkah untuk Modul 14

| Urutan | Langkah praktik Modul 14 | Bukti selesai |
|---|---|---|
| 1 | Validasi `cari` (≤100 karakter) dan `kategori_id` yang ada. | Input salah ditolak; input benar diterima. |
| 2 | `BukuController@index` memfilter data dengan Eloquent. | BK002 saja pada `cari=Laravel`. |
| 3 | Blade daftar menampilkan kontrol filter dan tetap membedakan peran. | Admin melihat aksi, pembaca tidak. |
| 4 | Uji CRUD admin, larangan pembaca, dan relasi kategori. | Matriks uji terisi dan issue ditutup. |
| 5 | Commit perubahan dan susun laporan. | Riwayat Git dan bukti browser asli. |

## Kriteria penerimaan

- **AC-1.** Diberikan akun pembaca serta data BK001 dan BK002; ketika `GET /buku?cari=Laravel`; maka hanya BK002 yang tampil dan tidak ada kolom Aksi.
- **AC-2.** Diberikan akun pembaca; ketika `GET /buku?kategori_id=<id Pemrograman>`; maka BK001 dan BK002 tampil dan tautan Tambah Buku tidak tampil.
- **AC-3.** Diberikan kata kunci lebih dari 100 karakter; ketika `GET /buku?cari=...`; maka permintaan ditolak dengan pesan validasi.
- **AC-4.** Diberikan `kategori_id` yang tidak ada; ketika filter dikirim; maka permintaan ditolak dengan pesan validasi.
- **AC-5.** Diberikan akun pembaca; ketika `GET /buku/create` diketik langsung; maka respons 403 dan form tidak terbuka.
- **AC-6.** Diberikan akun admin; ketika CRUD dengan data valid dikirim; maka perubahan tersimpan dan halaman daftar menampilkan status.
- **AC-7.** Diberikan akun Pembaca Uji; ketika tombol Keluar ditekan; maka sesi berakhir dan `/buku` mengalihkan ke `/login`.

## Rencana repository

Pertahankan branch utama `main` yang bekerja. Pada Modul 14 dibuat branch `praktik/filter-buku`; perubahan dibatasi pada index controller, view daftar, pengujian, dan dokumentasi.
