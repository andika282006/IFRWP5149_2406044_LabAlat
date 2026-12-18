# Metadata Artefak P09

## Artefak LAB

ID artefak        : LAB-P09-COMPONENT  
Judul             : Component Diagram Sistem Peminjaman dan Pengembalian Peralatan Laboratorium  
Pertemuan         : 09  
Sumber skenario   : P09_2406044_LAB_skenario_v01.md; P07_2406044_LAB_skenario_v01.md; P08_2406044_LAB_skenario_v01.md  
Jenis/status      : Component Diagram / LAB  
Kakas             : draw.io  
Pembuat           : Andika Rahman-2406044  
Versi dan tanggal : v01, 11-12-2026  
Asumsi/pertanyaan : Peminjaman dan Pengembalian dikelompokkan dalam Pengelola Peminjaman karena relasi composition pada class diagram P08; Peralatan dikelola terpisah.  
Pemeriksaan       : Tiga komponen ditelusurkan ke objek antarmuka P07 dan class/package P08. Operasi Layanan Peminjaman dan Layanan Peralatan mengikuti method sumber. Assembly connector, port, serta dependency dari pemakai ke penyedia diperiksa; dokumen keluaran tidak dimodelkan sebagai komponen.  
Artefak           : [Draw.io](../04_model_analisis/P09/LAB/P09_2406044_LAB_component_v01.drawio); [PNG](../04_model_analisis/P09/LAB/P09_2406044_LAB_component_v01.png)  
Riwayat revisi    : v01 dibuat 11-12-2026.  

## Artefak SIA

ID artefak        : SIA-P09-COMPONENT  
Judul             : Component Diagram Sistem Informasi Akademik  
Pertemuan         : 09  
Sumber skenario   : P09_2406044_SIA_skenario_v01.md; P07_2406044_SIA_skenario_v01.md; P08_2406044_SIA_skenario_v01.md  
Jenis/status      : Component Diagram / SIA  
Kakas             : draw.io  
Pembuat           : Andika Rahman-2406044  
Versi dan tanggal : v01, 11-12-2026  
Asumsi/pertanyaan : Mahasiswa dan Nilai Mata Kuliah dipisah menjadi Pengelola Mahasiswa dan Pengelola Nilai karena tanggung jawab class berbeda. Antarmuka Hasil Studi membutuhkan kedua layanan tersebut.  
Pemeriksaan       : Komponen dan operasi ditelusurkan ke sequence P07 serta class/package P08. Nama dan operasi interface diperiksa, termasuk parameter `inputNilai(nilai: int)`. Assembly connector, arah dependency, dan port pada Pengelola Nilai diperiksa. KHS dan Kalender Akademik tidak dimodelkan sebagai komponen.  
Artefak           : [Draw.io](../04_model_analisis/P09/SIA/P09_2406044_SIA_component_v01.drawio); [PNG](../04_model_analisis/P09/SIA/P09_2406044_SIA_component_v01.png)  
Riwayat revisi    : v01 dibuat 11-12-2026.  

