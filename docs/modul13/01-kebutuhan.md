# Lembar Kebutuhan — Katalog Buku Laboratorium

Pertemuan 13, 14 Desember 2026. Dokumen ini adalah **rancangan**, bukan hasil aplikasi yang sudah dijalankan pada minggu ini. Keadaan awal adalah aplikasi Modul 12 yang sudah memiliki login, dua peran, data buku, dan kategori.

## Aktor dan masalah

| Pengguna | Masalah | Kebutuhan terukur |
|---|---|---|
| Petugas laboratorium (admin) | Daftar buku sulit ditelusuri ketika jumlah buku bertambah. | Dapat mencari berdasarkan judul dan menyaring berdasarkan kategori, tetap dapat menambah, mengubah, dan menghapus buku. |
| Mahasiswa (pembaca) | Tidak cepat menemukan buku yang dibutuhkan. | Dapat mencari dan menyaring daftar tanpa memiliki akses fungsi tulis. |

## Pernyataan kebutuhan

- **K-1.** Sistem menyediakan login dan logout untuk kedua peran; kata sandi disimpan sebagai hash dan logout mengakhiri sesi.
- **K-2.** Halaman daftar dapat menerima parameter `cari` untuk pencarian judul dan parameter `kategori_id` untuk filter kategori.
- **K-3.** Pencarian `cari=Laravel` pada data contoh hanya menampilkan BK002.
- **K-4.** Filter kategori `Pemrograman` menampilkan BK001 dan BK002.
- **K-5.** Fungsi tambah, ubah, dan hapus hanya tersedia untuk admin; pembaca tetap mendapat 403 walaupun mengetik URL secara langsung.
- **K-6.** Semua masukan divalidasi, termasuk panjang kata kunci maksimal 100 karakter dan kategori yang benar-benar ada.

## Batasan

- Satu aplikasi dan satu repository individu, dilanjutkan dari Modul 12.
- Menggunakan HTML dan kontrol browser biasa tanpa CSS.
- Tidak menambah fitur peminjaman atau tabel di luar tiga tabel yang sudah ada.
- Modul 13 belum menambah kode fitur baru; yang dihasilkan adalah rancangan untuk Modul 14.
