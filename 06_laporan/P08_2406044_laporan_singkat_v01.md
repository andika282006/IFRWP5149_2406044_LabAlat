# LAPORAN PRAKTIKUM ADBO
## PERTEMUAN 8: CLASS DIAGRAM DESAIN

- **Nama:** Andika Rahman
- **NIM:** 2406044
- **Mata Kuliah:** Praktikum Analisis dan Desain Berorientasi Objek (ADBO)
- **Program Studi:** S1 Teknik Informatika (Semester 5)

---

### A. TUJUAN PRAKTIKUM

Praktikum P08 bertujuan menyusun class diagram desain dari skenario dan
sequence diagram sebelumnya, dengan atribut, method, visibility, relasi,
multiplisitas, package, dan responsibility yang konsisten dengan dokumen acuan.

### B. DASAR TEORI

Class diagram desain menggambarkan struktur class suatu sistem: data dan
perilaku tiap class, serta relasinya. Atribut ditulis private (`-`), method public
(`+`) dengan tipe kembali, dan setiap ujung relasi diberi multiplisitas. Association
menghubungkan class yang tetap bermakna mandiri; composition menunjukkan
bagian yang bergantung pada daur hidup keseluruhan.

### C. HASIL PRAKTIKUM

Diagram disusun mengacu pada skenario P05, sequence diagram P07, dan
Jobsheet P08. Artefak yang tersedia:

| Sistem | Ringkasan | Berkas hasil |
|---|---|---|
| LAB | Package `LabAlat` berisi Peralatan, Peminjaman, dan Pengembalian. Diagram memuat association Peminjaman–Peralatan dan composition Peminjaman–Pengembalian, beserta multiplisitas dan alasan keputusan. | [Draw.io v02](../04_model_analisis/P08/LAB/P08_2406044_LAB_class_v02.drawio) · [PNG v02](../04_model_analisis/P08/LAB/P08_2406044_LAB_class_v02.png) |
| SIA | Package `Akademik` berisi Mahasiswa dan Nilai Mata Kuliah. Association mencatat bahwa satu nilai milik satu mahasiswa dan seorang mahasiswa dapat memiliki banyak nilai. | [Draw.io](../04_model_analisis/P08/SIA/P08_2406044_SIA_class_v01.drawio) · [PNG](../04_model_analisis/P08/SIA/P08_2406044_SIA_class_v01.png) |

Diagram SIA mencantumkan enumeration `StatusPublikasi` dengan nilai Belum
Terpublikasi dan Terpublikasi. KHS tidak dimodelkan sebagai class, sedangkan
Kalender Akademik dicatat sebagai keputusan terbuka.

### D. ANALISIS

Class, atribut, dan method diturunkan dari skenario serta sequence diagram yang
relevan. Relasi LAB dibedakan berdasarkan kemandirian objek: Peralatan tetap
bermakna tanpa peminjaman, sedangkan Pengembalian merupakan bagian dari
Peminjaman. Pada SIA, setiap Nilai Mata Kuliah terkait dengan tepat satu
Mahasiswa, sementara seorang Mahasiswa dapat memiliki nol atau banyak nilai.
Tidak ditambahkan aggregation atau generalization class yang tidak didukung
oleh kebutuhan kasus.

### E. KESIMPULAN

Praktikum P08 menghasilkan class diagram desain untuk studi kasus LAB dan
tugas SIA. Diagram mencantumkan class, atribut, method, package, responsibility,
relasi, dan multiplisitas beserta alasan desain. Setiap diagram tersedia dalam
format Draw.io dan PNG.

### F. REFERENSI

1. Object Management Group. (2017). *OMG Unified Modeling Language (OMG UML), Version 2.5.1*.
2. Institut Teknologi Garut. (2026). *Jobsheet Praktikum Pertemuan 8: Class Diagram Desain*.
3. Institut Teknologi Garut. (2026). *Skenario P05 dan Sequence Diagram P07 LAB dan SIA*.
4. Institut Teknologi Garut. (2026). *State Machine Nilai Mata Kuliah Pertemuan 10*.
