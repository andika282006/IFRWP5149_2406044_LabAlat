# Skenario P09 SIA

## Tujuan dan sumber

Dokumen ini merangkum perilaku SIA yang menjadi dasar component diagram P09.
Skenario ditelusurkan ke use case, class, package, dan objek antarmuka pada
pertemuan sebelumnya. Dokumen ini tidak menambahkan use case, class, method,
aktor, atribut, atau aturan bisnis.

Sumber:

- [Skenario SIA P05](P05_2406044_SIA_skenario_v01.md)
- [Ringkasan skenario SIA P07](P07_2406044_SIA_skenario_v01.md)
- [Class dan package SIA P08](P08_2406044_SIA_skenario_v01.md)
- Jobsheet Praktikum Pertemuan 9, bagian C.3.

## Cakupan

| ID | Use case | Aktor | Perilaku yang menjadi dasar |
|---|---|---|---|
| SIA-UC08 | Input Nilai Mata Kuliah | Dosen | Dosen menginput nilai mahasiswa; nilai yang sah disimpan. |
| SIA-UC09 | Lihat KHS | Mahasiswa | Mahasiswa melihat hasil studi dengan nilai yang telah dipublikasikan. |
| SIA-UC10 | Kelola Data Mahasiswa | Admin Akademik | Skenario umum untuk pengelolaan data mahasiswa. |
| SIA-UC11 | Tambah Data Mahasiswa | Admin Akademik | Menambahkan data mahasiswa. |
| SIA-UC12 | Ubah Data Mahasiswa | Admin Akademik | Mengubah data mahasiswa. |
| SIA-UC13 | Hapus Data Mahasiswa | Admin Akademik | Menghapus data mahasiswa yang dipilih. |

UC11, UC12, dan UC13 menggunakan perilaku umum UC10 sebagaimana dirujuk pada
skenario P05.

## Ringkasan skenario

### SIA-UC08 Input Nilai Mata Kuliah

Dosen membuka fungsi input nilai untuk mata kuliah yang diampu, memilih mata
kuliah, lalu mengisi nilai mahasiswa. Sistem memeriksa nilai dan menyimpan
nilai yang sah. Jika Dosen bukan pengampu atau nilai di luar rentang yang sah,
proses ditolak dan nilai tidak disimpan. Class `Nilai Mata Kuliah` menyediakan
operasi `inputNilai(nilai: int)` dan `publikasikan()` sesuai class diagram P08
dan ketentuan P09.

### SIA-UC09 Lihat KHS

Mahasiswa memilih semester yang ingin dilihat. Sistem menampilkan KHS dengan
nilai yang telah dipublikasikan; jika belum ada nilai yang dipublikasikan,
sistem memberi informasi bahwa nilai belum tersedia. KHS merupakan dokumen
keluaran, bukan komponen perangkat lunak.

### SIA-UC10 sampai SIA-UC13 Kelola Data Mahasiswa

Admin Akademik menggunakan skenario umum pengelolaan data untuk memilih
penambahan, perubahan, atau penghapusan data mahasiswa. Operasi class
`Mahasiswa` yang diturunkan ke interface adalah `tambah()`, `ubah()`, dan
`hapus()`. Rincian atribut mahasiswa tidak ditambahkan karena tidak ditetapkan
pada dokumen sumber P08.

## Penelusuran ke komponen dan interface

| Sumber/komponen | Isi atau interface yang ditelusurkan |
|---|---|
| Antarmuka Hasil Studi | Objek antarmuka `:Sistem Hasil Studi` dari sequence diagram P07. |
| Pengelola untuk class `Mahasiswa` | Package `Akademik` P08; operasi `tambah()`, `ubah()`, dan `hapus()`. |
| Pengelola untuk class `Nilai Mata Kuliah` | Package `Akademik` P08; operasi `inputNilai(nilai: int)` dan `publikasikan()`. |

Pengelompokan class ke komponen dan nama interface merupakan keputusan desain
P09. Alasan pengelompokan serta nama interface dicatat pada logbook. Nama dan
operasi pada pasangan provided/required interface harus konsisten; operasi
harus sama persis dengan method sumber.

## Batasan

- `:Sistem Hasil Studi` adalah sumber komponen antarmuka; komponen pengelola
  diturunkan dari class `Mahasiswa` dan `Nilai Mata Kuliah` dalam package
  `Akademik`.
- KHS tidak digambar sebagai komponen karena merupakan dokumen keluaran.
- Kalender Akademik tetap keputusan terbuka dan tidak digambar sebagai
  komponen.
- Tidak menambahkan class untuk KHS, Kalender Akademik, mata kuliah, semester,
  atau aktor; tidak pula mengarang rincian atribut Mahasiswa.
- Tidak menambahkan operasi interface selain `tambah()`, `ubah()`, `hapus()`,
  `inputNilai(nilai: int)`, dan `publikasikan()`.
