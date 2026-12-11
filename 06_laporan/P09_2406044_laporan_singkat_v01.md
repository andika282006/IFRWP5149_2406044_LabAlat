# LAPORAN PRAKTIKUM ADBO
## PERTEMUAN 9: COMPONENT DIAGRAM

- **Nama:** Andika Rahman
- **NIM:** 2406044
- **Mata Kuliah:** Praktikum Analisis dan Desain Berorientasi Objek (ADBO)
- **Program Studi:** S1 Teknik Informatika (Semester 5)

---

### A. TUJUAN PRAKTIKUM

Praktikum P09 bertujuan menurunkan komponen perangkat lunak dari class dan
package P08 serta objek antarmuka sequence P07. Diagram menunjukkan
komponen, provided dan required interface, assembly connector, port, serta
dependency tanpa menambahkan fungsi baru.

### B. DASAR TEORI

Component diagram menggambarkan bagian-bagian perangkat lunak, layanan yang
disediakan atau dibutuhkan melalui interface, dan dependency antarbagian.
Provided interface menyatakan layanan yang disediakan komponen; required
interface menyatakan layanan yang dibutuhkan. Assembly connector memasangkan
keduanya, sedangkan dependency menunjukkan arah ketergantungan dari pemakai
ke penyedia.

### C. HASIL PRAKTIKUM

Dua component diagram dibuat dan diekspor ke Draw.io serta PNG:

| Sistem | Ringkasan | Berkas hasil |
|---|---|---|
| LAB | Tiga komponen: Antarmuka Peminjaman, Pengelola Peminjaman, dan Pengelola Peralatan. Interface Layanan Peminjaman dan Layanan Peralatan menghubungkan operasi antarkomponen. | [Draw.io](../04_model_analisis/P09/LAB/P09_2406044_LAB_component_v01.drawio) · [PNG](../04_model_analisis/P09/LAB/P09_2406044_LAB_component_v01.png) |
| SIA | Antarmuka Hasil Studi membutuhkan Layanan Nilai dan Layanan Mahasiswa yang disediakan oleh Pengelola Nilai dan Pengelola Mahasiswa. | [Draw.io](../04_model_analisis/P09/SIA/P09_2406044_SIA_component_v01.drawio) · [PNG](../04_model_analisis/P09/SIA/P09_2406044_SIA_component_v01.png) |

LAB mengelompokkan class Peminjaman dan Pengembalian karena keduanya terikat
composition; Peralatan berada pada komponen tersendiri. SIA memisahkan class
Mahasiswa dan Nilai Mata Kuliah berdasarkan tanggung jawab masing-masing.
Operasi interface mengikuti method P08, termasuk `inputNilai(nilai: int)`.
Diagram mencantumkan assembly connector, dependency dari komponen pemakai
ke penyedia, dan port. Bukti Pengajuan, Laporan Peminjaman, KHS, dan Kalender
Akademik tidak dimodelkan sebagai komponen.

### D. ANALISIS

Pembagian komponen menjelaskan batas tanggung jawab yang tidak terlihat bila
class diagram hanya disalin apa adanya. Pada LAB, Antarmuka Peminjaman
membutuhkan layanan dari Pengelola Peminjaman, yang selanjutnya membutuhkan
layanan Pengelola Peralatan. Pada SIA, Antarmuka Hasil Studi bergantung pada
layanan pengelolaan nilai dan mahasiswa. Operasi pada interface ditelusurkan
kembali ke class P08 dan tidak diperluas dengan fungsi baru.

### E. KESIMPULAN

Praktikum P09 menghasilkan component diagram LAB dan SIA dalam format Draw.io
dan PNG. Kedua diagram memetakan interface dan dependency antarkomponen
berdasarkan sumber P07/P08 dan ketentuan jobsheet. Alasan keputusan desain
serta pemeriksaan dicatat dalam [logbook P09](../00_administrasi/P09_2406044_logbook_v01.md).

### F. REFERENSI

1. Object Management Group. (2017). *OMG Unified Modeling Language (OMG UML), Version 2.5.1*.
2. Institut Teknologi Garut. (2026). *Jobsheet Praktikum Pertemuan 9: Component Diagram*.
3. Institut Teknologi Garut. (2026). *Jobsheet Praktikum Pertemuan 7: Sequence Diagram*.
4. Institut Teknologi Garut. (2026). *Jobsheet Praktikum Pertemuan 8: Class Diagram Desain*.
