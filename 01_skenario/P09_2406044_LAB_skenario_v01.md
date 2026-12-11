# Skenario P09 LAB

## Tujuan dan sumber

Dokumen ini merangkum perilaku dan tanggung jawab perangkat lunak LAB yang
menjadi dasar component diagram P09. Dokumen ini bukan use case baru dan tidak
menambahkan class, method, aktor, atau aturan bisnis.

Sumber:

- [Skenario LAB P05](P05_2406044_LAB_skenario_v01.md)
- [Ringkasan skenario LAB P07](P07_2406044_LAB_skenario_v01.md)
- [Class dan package LAB P08](P08_2406044_LAB_skenario_v01.md)
- Jobsheet Praktikum Pertemuan 9, bagian B.4 dan C.2.

## Cakupan

| ID | Use case atau tanggung jawab | Hubungan dengan component diagram |
|---|---|---|
| LAB-UC03 | Ajukan Peminjaman | Menggunakan operasi `ajukan()` pada Layanan Peminjaman. |
| LAB-UC06 | Proses Keputusan Peminjaman | Menggunakan operasi `prosesKeputusan()` pada Layanan Peminjaman. |
| LAB-UC11 | Catat Pengembalian Peralatan | Menggunakan operasi `catatPengembalian()` pada Layanan Peminjaman. |
| LAB-UC08, LAB-UC09, LAB-UC10 | Tambah, ubah, dan hapus data peralatan | Ditelusurkan ke operasi `tambah()`, `ubah()`, dan `hapus()` pada Layanan Peralatan. |
| LAB-UC04, LAB-UC12 | Periksa ketersediaan dan kondisi peralatan | Ditelusurkan ke operasi `periksaKetersediaan()` dan `periksaKondisi()` pada Layanan Peralatan. |

## Ringkasan skenario

### LAB-UC03 Ajukan Peminjaman

Peminjam memilih peralatan. Sistem memeriksa ketersediaannya, kemudian
peminjam mengisi dan mengirim pengajuan. Jika pengajuan dapat dilanjutkan,
sistem mencatatnya dan menampilkan nomor pengajuan. Jika peralatan tidak
tersedia atau isian belum lengkap, sistem memberi informasi dan pengajuan
tidak diselesaikan sebagai pengajuan berhasil.

### LAB-UC06 Proses Keputusan Peminjaman

Petugas memilih pengajuan yang menunggu keputusan dan menetapkan keputusan.
Sistem memproses keputusan serta menampilkan konfirmasi. Jika pengajuan tidak
dapat diproses, sistem memberi informasi dan tidak mengubah statusnya.

### LAB-UC11 Catat Pengembalian Peralatan

Prasyaratnya, peminjaman berstatus `Dipinjam`. Petugas memilih peminjaman,
mengonfirmasi peralatan yang kembali, lalu sistem memeriksa kondisi peralatan.
Setelah Petugas menyimpan pencatatan, sistem mencatat tanggal dan kondisi
pengembalian serta menyelesaikan peminjaman. Jika status peminjaman bukan
`Dipinjam`, pencatatan baru tidak dilakukan.

## Penelusuran ke komponen dan interface

| Komponen | Isi atau sumber | Interface dan operasi |
|---|---|---|
| Antarmuka Peminjaman | Objek antarmuka `:Sistem Peminjaman` dari sequence diagram P07. | Membutuhkan Layanan Peminjaman: `ajukan()`, `prosesKeputusan()`, `catatPengembalian()`. |
| Pengelola Peminjaman | Class `Peminjaman` dan `Pengembalian` dalam package `LabAlat` dari P08. | Menyediakan Layanan Peminjaman; membutuhkan Layanan Peralatan. |
| Pengelola Peralatan | Class `Peralatan` dalam package `LabAlat` dari P08. | Menyediakan Layanan Peralatan: `tambah()`, `ubah()`, `hapus()`, `periksaKetersediaan()`, `periksaKondisi()`. |

Nama operasi di atas mengikuti method pada class P08 dan ketentuan jobsheet
P09. Pengelompokan `Peminjaman` dan `Pengembalian` menjadi satu komponen
mengikuti keterkaitan composition pada class diagram P08.

## Batasan

- Tidak ada komponen tambahan di luar Antarmuka Peminjaman, Pengelola
  Peminjaman, dan Pengelola Peralatan.
- Bukti Pengajuan dan Laporan Peminjaman adalah dokumen keluaran, bukan
  komponen perangkat lunak.
- Tidak menambahkan method untuk membaca, mencetak, atau memvalidasi data
  yang tidak tercantum pada class diagram P08.
- Jobsheet P09 menjadi acuan operasi interface; dokumen P07/P08 tetap menjadi
  sumber perilaku dan struktur, bukan diubah oleh dokumen ini.
