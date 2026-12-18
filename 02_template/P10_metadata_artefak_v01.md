# Metadata Artefak P10

## Artefak LAB

ID artefak        : LAB-P10-DEPLOYMENT  
Judul             : Deployment Diagram Sistem Peminjaman dan Pengembalian Peralatan Laboratorium  
Pertemuan         : 10  
Sumber skenario   : P10_2406044_LAB_skenario_v01.md; P09_2406044_LAB_skenario_v01.md  
Jenis/status      : Deployment Diagram / LAB  
Kakas             : draw.io  
Pembuat           : Andika Rahman-2406044  
Versi dan tanggal : v01, 18-12-2026  
Asumsi/pertanyaan : Perangkat Pengguna, Server Aplikasi, dan Server Basis Data adalah nama/topologi keputusan desain. Node dan artifact basis data merupakan contoh opsional karena penyimpanan persisten tidak ditetapkan dokumen.  
Pemeriksaan       : Tiga artifact komponen masing-masing memanifestasikan komponen P09 dan ditempatkan dengan relasi deployment. Artifact basis data ditandai keputusan desain dan tidak memanifestasikan komponen. Jalur komunikasi berlabel generik tanpa protokol karangan.  
Artefak           : [Draw.io](../04_model_analisis/P10/LAB/P10_2406044_LAB_deployment_v01.drawio); [PNG](../04_model_analisis/P10/LAB/P10_2406044_LAB_deployment_v01.png)  
Riwayat revisi    : v01 dibuat 18-12-2026.  

## Artefak SIA

ID artefak        : SIA-P10-DEPLOYMENT  
Judul             : Deployment Diagram Sistem Informasi Akademik  
Pertemuan         : 10  
Sumber skenario   : P10_2406044_SIA_skenario_v01.md; P09_2406044_SIA_skenario_v01.md  
Jenis/status      : Deployment Diagram / SIA  
Kakas             : draw.io  
Pembuat           : Andika Rahman-2406044  
Versi dan tanggal : v01, 18-12-2026  
Asumsi/pertanyaan : Perangkat Pengguna dan Server Aplikasi beserta penempatannya adalah keputusan desain. Kedua artifact layanan ditempatkan pada Lingkungan Eksekusi Aplikasi di Server Aplikasi.  
Pemeriksaan       : Artifact Antarmuka Hasil Studi, Layanan Nilai, dan Layanan Mahasiswa masing-masing memanifestasikan satu komponen P09 dan memiliki relasi deployment ke node penampung. Jalur komunikasi generik mengikuti dependency P09. KHS dan Kalender Akademik tidak digambar sebagai artifact atau node.  
Artefak           : [Draw.io](../04_model_analisis/P10/SIA/P10_2406044_SIA_deployment_v01.drawio); [PNG](../04_model_analisis/P10/SIA/P10_2406044_SIA_deployment_v01.png)  
Riwayat revisi    : v01 dibuat 18-12-2026.  

## Dokumentasi pendukung

- [Skenario deployment LAB P10](../01_skenario/P10_2406044_LAB_skenario_v01.md)
- [Skenario deployment SIA P10](../01_skenario/P10_2406044_SIA_skenario_v01.md)
