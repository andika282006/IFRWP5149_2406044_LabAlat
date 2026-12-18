# Skenario Deployment P10 SIA

## Tujuan dan sumber

Dokumen ini mencatat keputusan penempatan komponen SIA P09 pada lingkungan
implementasi P10. Deployment diagram mempertahankan komponen P09 dan
menambahkan node, artifact, relasi deployment, serta jalur komunikasi.

Sumber:

- [Component diagram SIA P09](../04_model_analisis/P09/SIA/P09_2406044_SIA_component_v01.drawio)
- [Skenario component SIA P09](P09_2406044_SIA_skenario_v01.md)
- [Class dan package SIA P08](P08_2406044_SIA_skenario_v01.md)
- Jobsheet Praktikum Pertemuan 10, bagian C.3.

## Pemetaan komponen ke artifact dan node

| Komponen P09 | Artifact P10 | Node penampung | Alasan penempatan |
|---|---|---|---|
| Antarmuka Hasil Studi | Artifact Antarmuka Hasil Studi | Perangkat Pengguna (`<<device>>`) | Komponen antarmuka adalah titik masuk pemakai pada sequence P07, sehingga artifact ditempatkan pada perangkat pemakai. |
| Pengelola Nilai | Artifact Layanan Nilai | Lingkungan Eksekusi Aplikasi di dalam Server Aplikasi | Artifact menyediakan layanan pengelolaan nilai dan ditempatkan pada node penyedia layanan. |
| Pengelola Mahasiswa | Artifact Layanan Mahasiswa | Lingkungan Eksekusi Aplikasi di dalam Server Aplikasi | Artifact menyediakan layanan pengelolaan mahasiswa dan berbagi node penyedia pada keputusan desain ini. |

Setiap artifact memanifestasikan tepat satu komponen P09 melalui relasi
`<<manifest>>` dan ditempatkan pada node dengan relasi `<<deploy>>`. Nama
artifact, nama node, dan penempatan adalah keputusan desain; dokumen sumber
tidak menetapkan nama server, format berkas, atau produk implementasi.

## Node dan jalur komunikasi

Deployment diagram menggunakan Perangkat Pengguna sebagai node pemakai dan
Server Aplikasi sebagai node penyedia layanan. Lingkungan Eksekusi Aplikasi
berada di dalam Server Aplikasi dan memuat Artifact Layanan Nilai serta
Artifact Layanan Mahasiswa.

Satu jalur komunikasi generik menghubungkan Perangkat Pengguna dengan Server
Aplikasi. Jalur tersebut mewakili dependency Antarmuka Hasil Studi kepada
Pengelola Nilai dan Pengelola Mahasiswa pada P09; kedua penyedia layanan
ditempatkan pada node yang sama. Protokol tidak ditetapkan.

## Batasan

- Tidak menggambar node atau artifact basis data karena penyimpanan persisten
  tidak ditetapkan dokumen dan tidak diperlukan untuk memenuhi tugas.
- KHS adalah dokumen keluaran, bukan artifact implementasi.
- Kalender Akademik tetap keputusan terbuka dan tidak digambar sebagai node
  atau artifact.
- Komponen dan interface tidak didefinisikan ulang; sumbernya tetap diagram P09.
