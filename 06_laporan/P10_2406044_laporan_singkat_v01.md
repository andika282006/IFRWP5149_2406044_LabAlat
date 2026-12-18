# LAPORAN PRAKTIKUM ADBO
## PERTEMUAN 10: DEPLOYMENT DIAGRAM

- **Nama:** Andika Rahman
- **NIM:** 2406044
- **Mata Kuliah:** Praktikum Analisis dan Desain Berorientasi Objek (ADBO)
- **Program Studi:** S1 Teknik Informatika (Semester 5)

---

### A. TUJUAN PRAKTIKUM

Praktikum P10 bertujuan menempatkan komponen P09 pada node implementasi,
menentukan artifact yang mewujudkan setiap komponen, menggambarkan relasi
`<<manifest>>` dan `<<deploy>>`, serta menunjukkan communication path antar
node tanpa mengarang infrastruktur atau protokol yang tidak ditetapkan sumber.

### B. DASAR TEORI

Deployment diagram menggambarkan node sebagai sumber daya komputasi, artifact
sebagai hasil implementasi yang ditempatkan pada node, manifestation dari
artifact ke komponen, deployment relation dari artifact ke node penampung, dan
communication path antar node. Komponen P09 menjadi acuan dan tidak
didefinisikan ulang.

### C. HASIL PRAKTIKUM

Dua deployment diagram dibuat dalam format Draw.io dan diekspor ke PNG:

| Sistem | Ringkasan | Berkas hasil |
|---|---|---|
| LAB | Artifact Antarmuka Peminjaman ditempatkan pada Perangkat Pengguna. Artifact Layanan Peminjaman dan Layanan Peralatan ditempatkan pada Lingkungan Eksekusi Aplikasi di Server Aplikasi. Server Basis Data dan artifact basis data disertakan sebagai contoh keputusan desain opsional. | [Draw.io](../04_model_analisis/P10/LAB/P10_2406044_LAB_deployment_v01.drawio) · [PNG](../04_model_analisis/P10/LAB/P10_2406044_LAB_deployment_v01.png) |
| SIA | Artifact Antarmuka Hasil Studi ditempatkan pada Perangkat Pengguna. Artifact Layanan Nilai dan Layanan Mahasiswa ditempatkan pada Lingkungan Eksekusi Aplikasi di Server Aplikasi. | [Draw.io](../04_model_analisis/P10/SIA/P10_2406044_SIA_deployment_v01.drawio) · [PNG](../04_model_analisis/P10/SIA/P10_2406044_SIA_deployment_v01.png) |

Setiap artifact komponen dihubungkan ke satu komponen P09 dengan
`<<manifest>>` dan ke node penampung dengan `<<deploy>>`. Jalur komunikasi
mengikuti dependency P09 dan menggunakan label generik.

### D. ANALISIS

Deployment LAB memisahkan titik masuk pemakai dari node penyedia layanan.
Artifact antarmuka berada pada Perangkat Pengguna, sedangkan dua artifact
layanan berada pada Server Aplikasi. Node dan artifact basis data ditandai
sebagai contoh desain karena sumber tidak menetapkan penyimpanan persisten.

Deployment SIA menempatkan artifact antarmuka pada perangkat pengguna dan
kedua artifact pengelola pada node penyedia yang sama. Karena itu satu
communication path generik menghubungkan node pemakai dengan node penyedia.
Nama node, nama artifact, dan penempatannya merupakan keputusan desain;
protokol tidak diasumsikan. KHS bukan artifact, sedangkan Kalender Akademik
tetap keputusan terbuka.

### E. KESIMPULAN

Praktikum P10 menghasilkan deployment diagram LAB dan SIA beserta ekspor PNG.
Keduanya menempatkan artifact yang diturunkan dari komponen P09 dan
memperlihatkan manifestation, deployment relation, serta communication path.
Alasan dan batasan keputusan desain dirangkum dalam [skenario LAB](../01_skenario/P10_2406044_LAB_skenario_v01.md),
[skenario SIA](../01_skenario/P10_2406044_SIA_skenario_v01.md), dan
[metadata artefak P10](../02_template/P10_2406044_metadata_artefak_v01.md).

### F. REFERENSI

1. Object Management Group. (2017). *OMG Unified Modeling Language (OMG UML), Version 2.5.1*.
2. Institut Teknologi Garut. (2026). *Jobsheet Praktikum Pertemuan 10: Deployment Diagram*.
3. Institut Teknologi Garut. (2026). *Jobsheet Praktikum Pertemuan 9: Component Diagram*.
4. Institut Teknologi Garut. (2026). *Jobsheet Praktikum Pertemuan 8: Class Diagram Desain*.
