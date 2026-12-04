# Skenario P08 LAB

## Tujuan dan sumber

Berkas ini mencatat sumber analisis yang digunakan untuk menyusun class diagram
desain LAB Pertemuan 8. Isi P08 diturunkan dari kebutuhan, tabel skenario,
candidate class, dan sequence diagram Pertemuan 5-7. Berkas ini tidak mengubah
atau menambahkan use case, kebutuhan, aktor, maupun aturan bisnis baru.

Sumber utama:

- P05: tabel skenario LAB-UC03, LAB-UC06, dan LAB-UC11.
- P07: sequence diagram Ajukan Peminjaman, Proses Keputusan Peminjaman,
  dan Catat Pengembalian Peralatan.
- P08: jobsheet class diagram desain.

## Class LAB

Class diagram LAB mengikuti Gambar 8.2 jobsheet sebagai desain final:

- Tiga class: Peralatan, Peminjaman, dan Pengembalian.
- Package: LabAlat.
- Relasi: Association dari Peminjaman ke Peralatan dan Composition dari Peminjaman ke Pengembalian.

### Peralatan

Atribut:

- `ketersediaan: boolean`
- `kondisi: KondisiPeralatan`
- `keadaan: boolean`

Method:

- `tambah(): void`
- `ubah(): void`
- `hapus(): void`
- `periksaKetersediaan(): boolean`
- `periksaKondisi(): KondisiPeralatan`

Responsibility:

Mengelola data dan kondisi peralatan serta memeriksa ketersediaannya.

### Peminjaman

Atribut:

- `nomorPengajuan: String`
- `status: StatusPeminjaman`

Method:

- `ajukan(): void`
- `prosesKeputusan(): void`

Aturan pengembalian:

Pengembalian hanya dapat dicatat bila status peminjaman `Dipinjam` dan status
peminjaman kemudian berubah menjadi `Selesai`.

Responsibility:

Mengelola pengajuan peminjaman dan keputusan persetujuannya.

### Pengembalian

Atribut:

- `tanggalKembali: Date`
- `kondisiSaatKembali: KondisiPeralatan`

Method:

- `catatPengembalian(): void`

Responsibility:

Mencatat tanggal dan kondisi peralatan saat pengembalian.

## Enumeration

### KondisiPeralatan

- Baik
- Rusak Ringan
- Rusak Berat

### StatusPeminjaman

- Menunggu Keputusan
- Ditolak
- Dipinjam
- Selesai

## Relasi dan multiplicity

| Relasi | Jenis | Multiplicity | Alasan |
|---|---|---|---|
| Peminjaman ke Peralatan | Association | Peminjaman `1`, Peralatan `0..*` | Satu peminjaman menggunakan satu peralatan yang dipilih. Satu peralatan dapat dipinjam pada banyak pengajuan sepanjang waktu. |
| Peminjaman ke Pengembalian | Composition | Peminjaman `1`, Pengembalian `0..1` | Pengembalian merupakan kejadian atas satu peminjaman dan tidak bermakna tanpa peminjaman yang dikembalikannya. Pengembalian mengakhiri peminjaman menjadi Selesai. |

## Larangan dan keputusan desain

- Tidak ada aggregation pada kasus LAB karena tidak ada hubungan
  keseluruhan-bagian yang longgar.
- Tidak ada generalization class dari generalization aktor atau generalization
  use case Pertemuan 4.
- Bukti Pengajuan dan Laporan Peminjaman tidak dibuat sebagai class.
- Ketiga class ditempatkan dalam package `LabAlat`.

## Artefak P08 terkait

- [Class diagram LAB Draw.io](../04_model_analisis/P08/LAB/P08_2406044_LAB_class_v01.drawio)
- [Class diagram LAB PNG](../04_model_analisis/P08/LAB/P08_2406044_LAB_class_v01.png)
- [Logbook P08](../00_administrasi/P08_2406044_logbook_v01.md)
- [Metadata P08](../02_template/P08_metadata_artefak_v01.md)
