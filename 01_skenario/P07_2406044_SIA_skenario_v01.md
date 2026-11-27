# Skenario P07 SIA

## Tujuan dan sumber

Berkas ini merangkum skenario SIA yang menjadi dasar sequence diagram P07.
Skenario diturunkan dari P05 SIA dan dicek terhadap Activity Diagram P06.
Tidak menambah aktor, use case, kebutuhan, atau aturan baru.

Sumber:

- [Skenario rinci P05 SIA](../04_model_analisis/P05/SIA/P05_2406044_SIA_skenario_v01.drawio)
- [Activity Diagram P06 SIA](../04_model_analisis/P06/SIA/P06_2406044_SIA_usecase_v01.drawio)

Use case yang menjadi cakupan P07 SIA:

| ID | Use case | Aktor |
|---|---|---|
| SIA-UC07 | Lihat Kalender Akademik | Civitas Akademika |
| SIA-UC08 | Input Nilai Mata Kuliah | Dosen |
| SIA-UC09 | Lihat KHS | Mahasiswa |

## SIA-UC07 Lihat Kalender Akademik

**Alur normal**

| Langkah | Kegiatan aktor | Respon sistem |
|---|---|---|
| 1 | Civitas Akademika membuka fungsi Lihat Kalender Akademik. | |
| 2 | | Sistem menampilkan informasi kalender akademik institusi. |
| 3 | Civitas Akademika memilih periode kalender akademik yang ingin dilihat. | |
| 4 | | Sistem menampilkan agenda kalender akademik pada periode yang dipilih. |

**Alternatif**

| Langkah | Kondisi/kegiatan | Respon sistem |
|---|---|---|
| 5–6 | Civitas Akademika memilih periode yang kalender akademiknya belum tersedia (alternatif langkah 3). | Sistem memberi informasi bahwa kalender akademik pada periode tersebut belum tersedia. |

**Akhir:** Kalender akademik berhasil ditampilkan atau sistem memberi tahu
bahwa kalender periode yang dipilih belum tersedia. Aktor use case tetap
Civitas Akademika (berlaku bagi Mahasiswa dan Dosen).

## SIA-UC08 Input Nilai Mata Kuliah

**Prasyarat:** Dosen merupakan pengampu mata kuliah yang dipilih.

**Alur normal**

| Langkah | Kegiatan aktor | Respon sistem |
|---|---|---|
| 1 | Dosen membuka fungsi Input Nilai Mata Kuliah. | |
| 2 | | Sistem menampilkan daftar mata kuliah yang diampu Dosen tersebut. |
| 3 | Dosen memilih mata kuliah yang akan diinput nilainya. | |
| 4 | | Sistem menampilkan daftar mahasiswa dan formulir input nilai. |
| 5 | Dosen mengisi nilai mahasiswa pada formulir. | |
| 6 | | Sistem memeriksa apakah nilai berada dalam rentang yang sah. |
| 7 | Dosen menyimpan nilai yang telah diinput. | |
| 8 | | Sistem menyimpan nilai yang sah dan menampilkan konfirmasi bahwa nilai berhasil dicatat. |

**Alternatif**

| Langkah | Kondisi/kegiatan | Respon sistem |
|---|---|---|
| 9–10 | Dosen mencoba input nilai untuk mata kuliah yang bukan diampunya (alternatif langkah 2). | Sistem menolak akses input nilai tersebut. |
| 11–12 | Dosen memasukkan nilai di luar rentang yang sah (alternatif langkah 6). | Sistem menolak nilai dan menampilkan pesan bahwa nilai di luar rentang yang sah. |

**Akhir:** Nilai yang sah berhasil disimpan; jika Dosen bukan pengampu atau
nilai di luar rentang, proses ditolak dan nilai tidak disimpan.
Use case direalisasikan oleh collaboration **SIA-CO01**.

## SIA-UC09 Lihat KHS

**Alur normal**

| Langkah | Kegiatan aktor | Respon sistem |
|---|---|---|
| 1 | Mahasiswa membuka fungsi Lihat KHS. | |
| 2 | | Sistem menampilkan daftar semester yang tersedia untuk Mahasiswa. |
| 3 | Mahasiswa memilih semester yang ingin dilihat. | |
| 4 | | Sistem menampilkan KHS semester terpilih yang memuat nilai mata kuliah yang sudah dipublikasikan. |

**Alternatif**

| Langkah | Kondisi/kegiatan | Respon sistem |
|---|---|---|
| 5–6 | Mahasiswa memilih semester yang belum memiliki nilai dipublikasikan (alternatif langkah 3). | Sistem menginformasikan bahwa belum ada nilai yang dipublikasikan untuk semester tersebut. |

**Akhir:** KHS ditampilkan dengan nilai terpublikasi atau sistem memberi
informasi bahwa nilai belum tersedia. Use case direalisasikan oleh
collaboration **SIA-CO02**.
