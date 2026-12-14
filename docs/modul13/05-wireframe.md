# Wireframe Rencana (Modul 14)

**PERINGATAN:** ini adalah **rancangan tampilan**, bukan tangkapan layar aplikasi yang sudah dijalankan pada Pertemuan 13. Susunan label dan data di bawah akan menjadi acuan Blade Modul 14.

Versi visual dari rancangan ini:

![Wireframe rencana pembaca](gambar/wireframe-pembaca.png)

![Wireframe rencana admin](gambar/wireframe-admin.png)

## Tampilan pembaca — setelah `cari=Laravel`

```
Daftar Buku
Masuk sebagai Pembaca Uji (pembaca)
[Keluar]

Cari judul : [ Laravel        ]  Kategori : [ Semua v ]  [Cari]

Kode    Judul           Kategori
BK002   Belajar Laravel Pemrograman
```

Keterangan: satu baris (BK002), **tanpa** tautan Tambah Buku dan **tanpa** kolom Aksi.

## Tampilan admin — tanpa filter

```
Daftar Buku
Masuk sebagai Mahasiswa Praktikum (admin)
[Keluar]

Tambah Buku

Cari judul : [              ]  Kategori : [ Semua v ]  [Cari]

Kode    Judul           Kategori       Aksi
BK001   Dasar PHP        Pemrograman   Ubah Hapus
BK002   Belajar Laravel  Pemrograman   Ubah Hapus
BK010   <b>Uji</b>       Pemrograman   Ubah Hapus
```

Keterangan: admin tetap melihat tautan Tambah Buku dan kolom Aksi. Judul `<b>Uji</b>` ditampilkan sebagai teks karena Blade menggunakan `{{ }}`.

## Tampilan filter kategori

```
Kategori : [ Pemrograman v ]  [Cari]

Kode    Judul           Kategori
BK001   Dasar PHP        Pemrograman
BK002   Belajar Laravel  Pemrograman
BK010   <b>Uji</b>       Pemrograman
```

Keterangan: ketiga buku pada data contoh masuk kategori Pemrograman. Kriteria modul menyebut BK001 dan BK002; BK010 muncul karena merupakan data uji escaping dari Modul 12.
