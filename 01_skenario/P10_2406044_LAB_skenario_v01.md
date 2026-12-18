# Skenario Deployment P10 LAB

## Tujuan dan sumber

Dokumen ini mencatat keputusan penempatan komponen LAB P09 pada lingkungan
implementasi P10. Deployment diagram tidak mengubah komponen atau interface
P09; diagram menambahkan node, artifact, relasi deployment, dan jalur komunikasi.

Sumber:

- [Component diagram LAB P09](../04_model_analisis/P09/LAB/P09_2406044_LAB_component_v01.drawio)
- [Skenario component LAB P09](P09_2406044_LAB_skenario_v01.md)
- [Class dan package LAB P08](P08_2406044_LAB_skenario_v01.md)
- Jobsheet Praktikum Pertemuan 10, bagian B.3 dan C.2.

## Pemetaan komponen ke artifact dan node

| Komponen P09 | Artifact P10 | Node penampung | Alasan penempatan |
|---|---|---|---|
| Antarmuka Peminjaman | Artifact Antarmuka Peminjaman | Perangkat Pengguna (`<<device>>`) | Antarmuka merupakan titik masuk pemakai, sehingga artifact-nya ditempatkan pada perangkat pengguna. Nama node dan penempatan adalah keputusan desain. |
| Pengelola Peminjaman | Artifact Layanan Peminjaman | Lingkungan Eksekusi Aplikasi di dalam Server Aplikasi | Komponen menyediakan Layanan Peminjaman untuk antarmuka, sehingga artifact ditempatkan pada node penyedia layanan. |
| Pengelola Peralatan | Artifact Layanan Peralatan | Lingkungan Eksekusi Aplikasi di dalam Server Aplikasi | Komponen menyediakan Layanan Peralatan bagi Pengelola Peminjaman. Kedua artifact layanan ditempatkan pada server aplikasi yang sama sebagai keputusan desain contoh. |

Setiap artifact komponen dihubungkan ke komponen P09 yang diwujudkannya
dengan `<<manifest>>` dan ke node penampung dengan `<<deploy>>`. Satu artifact
memanifestasikan satu komponen.

## Node dan jalur komunikasi

Diagram menggunakan Perangkat Pengguna, Server Aplikasi, dan Server Basis Data.
Nama node serta topologi merupakan keputusan desain, bukan infrastruktur yang
ditetapkan skenario. Lingkungan Eksekusi Aplikasi ditempatkan di dalam Server
Aplikasi dan menaungi kedua artifact layanan.

Jalur komunikasi generik menghubungkan Perangkat Pengguna dengan Server
Aplikasi sesuai dependency Antarmuka Peminjaman ke Pengelola Peminjaman.
Jalur Server Aplikasi ke Server Basis Data hanya muncul karena node basis data
digambar sebagai contoh keputusan desain. Label tidak menetapkan protokol.

## Artifact basis data opsional

Artifact Basis Data LabAlat dan Server Basis Data merupakan contoh keputusan
desain tambahan. Jobsheet dan dokumen sumber tidak menetapkan penyimpanan
persisten; artifact basis data tidak memanifestasikan komponen P09 dan node
basis data tidak wajib ada pada diagram.

## Batasan

- Komponen dan interface tetap mengikuti component diagram LAB P09; tidak ada
  komponen, fungsi, atau protokol baru.
- Nama artifact tidak memakai ekstensi berkas atau nama produk implementasi.
- Bukti Pengajuan dan Laporan Peminjaman adalah dokumen keluaran, bukan
  artifact komponen pada deployment diagram.
