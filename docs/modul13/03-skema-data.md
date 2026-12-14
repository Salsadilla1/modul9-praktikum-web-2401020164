# Skema Tiga Tabel

| Entitas | Atribut pokok | Relasi / aturan |
|---|---|---|
| `users` | `id`, `name`, `email`, `password`, `role` | `email` unik; `role` bernilai `admin` atau `pembaca`. |
| `kategoris` | `id`, `nama` | `nama` unik; satu kategori memiliki banyak buku. |
| `bukus` | `id`, `kode`, `judul`, `kategori_id` | `kode` unik; `kategori_id` adalah foreign key ke `kategoris.id`. |

## Integritas data

- `bukus.kategori_id` tidak boleh menunjuk ke kategori yang tidak ada.
- `bukus.kode` unik, termasuk saat proses ubah data (kode sendiri dikecualikan dari pengecekan unik).
- `users.role` dibatasi dua nilai sehingga Gate `kelola-buku` dapat di evaluasi secara konsisten.
- Tidak ada tabel baru yang direncanakan pada Modul 14; filter memakai kolom yang sudah ada.
