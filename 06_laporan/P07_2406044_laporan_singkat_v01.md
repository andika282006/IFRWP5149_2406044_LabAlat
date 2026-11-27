# LAPORAN PRAKTIKUM ADBO
## PERTEMUAN 7: SEQUENCE DIAGRAM

- **Nama:** Andika Rahman
- **NIM:** 2406044
- **Mata Kuliah:** Praktikum Analisis dan Desain Berorientasi Objek (ADBO)
- **Program Studi:** S1 Teknik Informatika (Semester 5)

---

### A. TUJUAN PRAKTIKUM

Praktikum Pertemuan 7 bertujuan agar mahasiswa mampu:

1. Mengubah skenario use case menjadi urutan interaksi aktor dan objek sistem.
2. Menentukan aktor, lifeline, pesan, dan balasan yang diperlukan.
3. Menggambarkan percabangan dan interaksi opsional menggunakan combined fragment yang sesuai.
4. Menjaga urutan pesan dan kondisi alternatif agar selaras dengan skenario sumber.
5. Memeriksa konsistensi diagram sebelum menyimpan sumber Draw.io dan ekspor PNG.

### B. DASAR TEORI

1. **Sequence Diagram**

   Sequence diagram merupakan diagram interaksi UML yang memperlihatkan pertukaran pesan antaraktor dan objek berdasarkan urutan waktu. Pesan dibaca dari atas ke bawah pada lifeline.

2. **Unsur Sequence Diagram**

   - **Aktor:** pihak di luar sistem yang berinteraksi dengan sistem.
   - **Lifeline:** aktor atau objek yang terlibat dalam interaksi.
   - **Pesan:** permintaan atau respons yang dikirim antar-lifeline.
   - **Activation:** rentang waktu ketika lifeline menjalankan suatu proses.
   - **Combined fragment:** bingkai untuk mengelompokkan alur bersyarat atau berulang.

3. **Combined Fragment**

   - `alt` menggambarkan pilihan alur berdasarkan guard; hanya satu operand yang dijalankan.
   - `opt` menggambarkan interaksi opsional berdasarkan kondisi.
   - `ref` merujuk ke interaksi atau use case lain yang dirinci pada diagram terpisah.

### C. HASIL PRAKTIKUM

Sequence diagram disusun dari skenario P05 dan diperiksa terhadap activity diagram P06. Artefak P07 yang dihasilkan:

| Sistem | Use case | Aktor | Berkas hasil |
|---|---|---|---|
| LAB | LAB-UC03 – Ajukan Peminjaman | Peminjam | [Draw.io](../04_model_analisis/P07/LAB/P07_2406044_LAB_sequence_peminjaman_v01.drawio) · [PNG](../04_model_analisis/P07/LAB/P07_2406044_LAB_sequence_peminjaman_v01.png) |
| LAB | LAB-UC11 – Catat Pengembalian Peralatan | Petugas Laboratorium | [Draw.io](../04_model_analisis/P07/LAB/P07_2406044_LAB_sequence_pengembalian_v01.drawio) · [PNG](../04_model_analisis/P07/LAB/P07_2406044_LAB_sequence_pengembalian_v01.png) |
| LAB | LAB-UC06 – Proses Keputusan Peminjaman | Petugas Laboratorium | [Draw.io](../04_model_analisis/P07/LAB/P07_2406044_LAB_sequence_keputusan_v01.drawio) · [PNG](../04_model_analisis/P07/LAB/P07_2406044_LAB_sequence_keputusan_v01.png) |
| SIA | SIA-UC07 – Lihat Kalender Akademik; SIA-UC08 – Input Nilai Mata Kuliah; SIA-UC09 – Lihat KHS | Civitas Akademika; Dosen; Mahasiswa | [Draw.io](../04_model_analisis/P07/SIA/P07_2406044_SIA_sequence_v01.drawio) · [PNG](../04_model_analisis/P07/SIA/P07_2406044_SIA_sequence_v01.png) |

Diagram LAB memodelkan percabangan pengajuan, pengembalian, serta keputusan peminjaman. Diagram SIA memuat ketiga sequence dalam satu kanvas, termasuk alternatif kalender belum tersedia, nilai tidak sah atau mata kuliah bukan diampu dosen, dan nilai KHS belum dipublikasikan.

### D. ANALISIS

Sequence diagram membantu memperjelas objek yang bekerja dan urutan pesan untuk mewujudkan skenario use case. Pada LAB, `ref` digunakan untuk interaksi Periksa Ketersediaan dan Periksa Kondisi Peralatan, sedangkan `alt` dan `opt` menggambarkan alternatif serta pencetakan bukti yang bersifat opsional. Pada SIA, guard membedakan alur normal dari kondisi alternatif sesuai skenario.

Urutan serta penamaan lifeline dan operasi pada SIA masih berupa draft yang diturunkan dari P05 dan P06. Bagian tersebut perlu dicocokkan kembali dengan diagram kelas kandidat atau arahan dosen.

### E. KESIMPULAN

Praktikum P07 menghasilkan sequence diagram untuk tiga use case LAB dan tiga use case SIA. Diagram menggambarkan interaksi aktor dan objek secara berurutan serta menggunakan combined fragment untuk menunjukkan kondisi alternatif, interaksi opsional, dan rujukan. Setiap artefak disimpan dalam format Draw.io dan PNG agar dapat diedit maupun ditinjau.

### F. REFERENSI

1. Object Management Group. (2017). *OMG Unified Modeling Language (OMG UML), Version 2.5.1*.
2. Institut Teknologi Garut. (2026). *Praktikum Pertemuan 8* [PDF], materi Sequence Diagram.
3. Institut Teknologi Garut. (2026). *Skenario Use Case P05 LAB dan SIA*.
4. Institut Teknologi Garut. (2026). *Activity Diagram P06 LAB dan SIA*.
