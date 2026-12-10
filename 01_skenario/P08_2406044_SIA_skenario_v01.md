# Skenario P08 SIA

## Tujuan dan sumber

Berkas ini merangkum skenario SIA yang menjadi dasar class diagram desain
Pertemuan 8. Skenario use case P05 dan sequence diagram P07 tetap menjadi
acuan; berkas ini tidak mengubah atau menambah use case, aktor, maupun aturan
bisnis.

Sumber:

- [Skenario SIA P05](../04_model_analisis/P05/SIA/P05_2406044_SIA_skenario_v01.drawio)
- [Ringkasan skenario SIA P05](P05_2406044_SIA_skenario_v01.md)
- [Sequence diagram SIA P07](../04_model_analisis/P07/SIA/P07_2406044_SIA_sequence_v01.drawio)
- Jobsheet Praktikum Pertemuan 8, bagian C.3 (Tugas SIA) dan checklist C.4.
- State machine Nilai Mata Kuliah Pertemuan 10 untuk nilai `StatusPublikasi`.

## Cakupan skenario P08

| ID | Use case | Aktor | Perilaku yang menjadi dasar class |
|---|---|---|---|
| SIA-UC08 | Input Nilai Mata Kuliah | Dosen | Dosen mengisi nilai mahasiswa; sistem memeriksa nilai dan menyimpan nilai yang sah. |
| SIA-UC09 | Lihat KHS | Mahasiswa | Mahasiswa melihat KHS semester terpilih yang hanya memuat nilai yang telah dipublikasikan. |
| SIA-UC10 | Kelola Data Mahasiswa | Admin Akademik | Skenario umum untuk memilih proses pengelolaan data mahasiswa. |
| SIA-UC11 | Tambah Data Mahasiswa | Admin Akademik | Admin menambahkan dan menyimpan data mahasiswa baru. |
| SIA-UC12 | Ubah Data Mahasiswa | Admin Akademik | Admin memperbarui dan menyimpan perubahan data mahasiswa. |
| SIA-UC13 | Hapus Data Mahasiswa | Admin Akademik | Admin menghapus data mahasiswa yang dipilih. |

UC11, UC12, dan UC13 menggunakan perilaku umum UC10 sebagaimana dirujuk dalam
skenario P05. UC07 Lihat Kalender Akademik tidak menjadi cakupan class diagram
ini; Kalender Akademik tetap merupakan keputusan terbuka.

## Class dalam package `Akademik`

### Mahasiswa

Atribut:

- `dataMahasiswa: String` — representasi data mahasiswa. Rincian atribut
  mahasiswa tidak ditetapkan pada jobsheet P08, sehingga tidak dirinci lebih
  lanjut pada desain ini.

Method:

- `tambah(): void`
- `ubah(): void`
- `hapus(): void`

Responsibility: Menyimpan data mahasiswa serta menangani penambahan,
pengubahan, dan penghapusannya.

### Nilai Mata Kuliah

Atribut:

- `nilai: int`
- `statusPublikasi: StatusPublikasi`

Method:

- `inputNilai(nilai: int): void`
- `publikasikan(): void`

Responsibility: Menyimpan nilai mata kuliah beserta status publikasinya dan
menangani input serta publikasi nilai.

### Enumeration `StatusPublikasi`

- `Belum Terpublikasi`
- `Terpublikasi`

Nilai enumerasi mengikuti state machine Nilai Mata Kuliah Pertemuan 10.

## Relasi dan multiplisitas

| Relasi | Jenis | Ujung Mahasiswa | Ujung Nilai Mata Kuliah | Alasan |
|---|---|---:|---:|---|
| Nilai Mata Kuliah milik Mahasiswa | Association | `1` | `0..*` | Satu nilai adalah milik tepat satu mahasiswa. Satu mahasiswa dapat mempunyai nol atau banyak nilai dari mata kuliah yang diambilnya. |

## Batasan dan keputusan desain

- KHS bukan class; KHS adalah dokumen keluaran dari pembacaan data Mahasiswa
  dan Nilai Mata Kuliah.
- Kalender Akademik tidak dimodelkan sebagai class pada diagram ini dan tetap
  dicatat sebagai keputusan terbuka.
- Tidak menambahkan class untuk aktor, mata kuliah, semester, atau KHS karena
  tidak diwajibkan oleh cakupan tugas P08.
- Atribut ditulis private (`-`) dan method ditulis public (`+`); setiap method
  mencantumkan tipe kembali.

## Artefak P08 terkait

- [Class diagram SIA Draw.io](../04_model_analisis/P08/SIA/P08_2406044_SIA_class_v01.drawio)
- [Class diagram SIA PNG](../04_model_analisis/P08/SIA/P08_2406044_SIA_class_v01.png)
