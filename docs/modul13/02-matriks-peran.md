# Matriks Kebutuhan dan Hak Akses

| Fitur | Admin | Pembaca | Kriteria penerimaan |
|---|---|---|---|
| Login/logout | Ya | Ya | Akun ber-hash; tombol Keluar mengakhiri sesi. |
| Daftar dan cari | Ya | Ya | `cari=Laravel` menghasilkan BK002. |
| Filter kategori | Ya | Ya | Kategori Pemrograman menampilkan BK001 dan BK002. |
| Tambah/ubah/hapus | Ya | Tidak | Pembaca mendapat 403 walaupun mengetik URL langsung. |

## Catatan hak akses

- `GET /buku` dapat diakses oleh admin dan pembaca yang sudah login.
- `GET /buku/create`, `POST /buku`, `PUT|PATCH /buku/{buku}`, dan `DELETE /buku/{buku}` tetap berada di dalam grup `can:kelola-buku`.
- Filter dan pencarian **tidak** mengubah hak akses. Tombol dan kolom aksi hanya tampil untuk admin melalui `@can('kelola-buku')`.
- Middleware tetap menjadi penjaga utama; penyembunyian tombol hanya pelengkap tampilan.
