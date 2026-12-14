# Catatan Konsultasi dan Revisi Rancangan

Tanggal: 14 Desember 2026.

## Status jujur

Catatan ini dibuat sebagai **simulasi konsultasi mandiri** berdasarkan telaah terhadap Modul 13 dan rancangan yang dibuat. Rancangan ini **belum** dikonsultasikan langsung kepada dosen; bila dosen memberikan masukan, revisi berikutnya harus dicatat lagi di berkas ini.

## Masukan yang ditelaah

- Rancangan awal hanya mencantumkan pencarian judul melalui `cari`.
- Satu kriteria penerimaan hanya menyatakan "pencarian berjalan" tanpa batas panjang input.
- Wireframe awal menampilkan tombol Cari tanpa menyebut bahwa filter kategori juga tersedia.

## Revisi yang dapat ditelusuri

| Versi | Sebelum | Sesudah | Alasan |
|---|---|---|---|
| v1 → v2 | Hanya parameter `cari` | Menambah `kategori_id` dan kontrol pilihan kategori | Modul 13 mensyaratkan filter kategori untuk admin dan pembaca. |
| v1 → v2 | Kriteria pencarian tanpa batas | AC-3 membatasi `cari` maksimal 100 karakter | Backlog butir 1 menargetkan validasi panjang. |
| v1 → v2 | Wireframe tidak menyebut judul `<b>Uji</b>` | Wireframe menambah contoh escaping dari data Modul 12 | Menjaga konsistensi dengan bukti Modul 12. |

## Tindak lanjut

Rancangan v2 ini yang dipakai sebagai acuan Modul 14. Setiap perubahan pada branch `praktik/filter-buku` harus dapat dipetakan kembali ke AC-1 sampai AC-7 di atas.
