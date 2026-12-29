# BAB II. DRIVER ARSITEKTUR

Bab ini memuat langkah 1 ADD 3.0 [2]: meninjau masukan desain subsistem *Academic Management* SIAKAD UMI. Tujuan desain dan stakeholder mengacu pada BAB I. Seluruh ukuran respons adalah **target rancangan**, belum hasil pengukuran.

## 2.1 Kebutuhan fungsional utama

**Tabel 2.1. Use case utama**

| ID | Use case | Deskripsi | Alasan arsitektural |
|---|---|---|---|
| UC-01 | Mengajukan pergantian dosen | Admin akademik memilih kelas, dosen pengganti, dan alasan | Titik masuk tunggal perubahan data |
| UC-02 | Menyetujui atau menolak pergantian | Ketua jurusan meninjau pengajuan | Menuntut status pengajuan dan otorisasi berbasis peran |
| UC-03 | Menyinkronkan data dosen | Sistem menyebarkan perubahan ke jadwal, KRS, presensi, nilai, dan hak input nilai | Melibatkan banyak modul dan harus tahan gagal |
| UC-04 | Melihat data dosen terbaru | Mahasiswa dan dosen baru membuka SIAKAD | Memengaruhi strategi pembacaan data dan *cache* |
| UC-05 | Menelusuri riwayat pergantian | Ketua jurusan dan tim TI melihat jejak perubahan | Menuntut penyimpanan riwayat terpisah dari data berjalan |

## 2.2 Skenario atribut kualitas dan utility tree

Atribut mengacu pada ISO/IEC 25010 [3] dan skenario ditulis dalam enam bagian [4].

**Tabel 2.2. QA-01: *Functional suitability* (kebenaran fungsional)**

Sumber target/asumsi: kriteria keberhasilan BAB I.

| Aspek | Isian |
|---|---|
| Sumber | Ketua jurusan |
| Stimulus | Menyetujui pergantian dosen |
| Artefak | Data jadwal, KRS, presensi, nilai, dan hak input nilai |
| Lingkungan | Operasi normal |
| Respons | Semua modul memakai dosen baru |
| Ukuran respons | Sinkron ≤ 2 menit sejak disetujui; 0 data berbeda |

Metode pengujian: Setujui pergantian pada data uji, lalu bandingkan dosen di semua modul setelah 2 menit.

**Tabel 2.3. QA-02: *Performance efficiency* (perilaku waktu)**

Sumber target/asumsi: kriteria keberhasilan BAB I.

| Aspek | Isian |
|---|---|
| Sumber | Mahasiswa |
| Stimulus | Membuka ulang SIAKAD setelah sinkronisasi |
| Artefak | Tampilan jadwal dan KRS |
| Lingkungan | Halaman pernah dibuka sebelumnya |
| Respons | Dosen baru ditampilkan |
| Ukuran respons | Terlihat ≤ 1 menit setelah sinkron |

Metode pengujian: Ukur selang antara sinkron selesai dan tampilnya dosen baru, dengan *cache* aktif.

**Tabel 2.4. QA-03: *Security* (integritas)**

Sumber target/asumsi: kriteria keberhasilan BAB I.

| Aspek | Isian |
|---|---|
| Sumber | Pengguna tanpa hak ubah |
| Stimulus | Mencoba mengubah atau menyetujui dosen pengampu |
| Artefak | Fungsi pergantian dosen |
| Lingkungan | Operasi normal |
| Respons | Permintaan ditolak dan percobaan dicatat |
| Ukuran respons | 0 perubahan tanpa izin |

Metode pengujian: Uji setiap peran terhadap setiap operasi pergantian.

**Tabel 2.5. QA-04: *Security* (akuntabilitas)**

Sumber target/asumsi: kriteria keberhasilan BAB I.

| Aspek | Isian |
|---|---|
| Sumber | Admin akademik atau ketua jurusan |
| Stimulus | Mengajukan, menyetujui, atau menolak pergantian |
| Artefak | Log riwayat perubahan |
| Lingkungan | Operasi normal |
| Respons | Pelaku, waktu, dosen lama, dosen baru, alasan, dan status dicatat |
| Ukuran respons | 100% tindakan tercatat |

Metode pengujian: Cocokkan jumlah tindakan uji dengan jumlah dan isi entri log.

**Tabel 2.6. QA-05: *Reliability* (pemulihan)**

Sumber target/asumsi: asumsi kelompok untuk menjaga QA-01.

| Aspek | Isian |
|---|---|
| Sumber | Kegagalan internal |
| Stimulus | Satu modul gagal menerima perubahan |
| Artefak | Proses sinkronisasi |
| Lingkungan | Modul tujuan tidak tersedia sementara |
| Respons | Kegagalan dideteksi dan pengiriman diulang |
| Ukuran respons | 0 perubahan hilang; sinkron ≤ 2 menit setelah modul pulih |

Metode pengujian: Matikan satu modul uji, setujui perubahan, hidupkan kembali, lalu ukur waktu pemulihan.

**Tabel 2.7. QA-06: *Maintainability* (kemudahan modifikasi)**

Sumber target/asumsi: asumsi kelompok dari concern tim TI.

| Aspek | Isian |
|---|---|
| Sumber | Tim pengelola TI |
| Stimulus | Menambah modul yang memakai data dosen pengampu |
| Artefak | Struktur subsistem |
| Lingkungan | Tahap pengembangan |
| Respons | Modul dihubungkan tanpa mengubah logika pergantian |
| Ukuran respons | 0 modul lama yang perlu diubah kodenya |

Metode pengujian: Telaah daftar berkas yang berubah saat menambah modul contoh.

### Utility tree

Notasi: (kepentingan bisnis, kesulitan teknis); H = tinggi, M = sedang, L = rendah.

```mermaid
flowchart LR
  U[Utility] --> F[Functional suitability]
  U --> P[Performance efficiency]
  U --> S[Security]
  U --> R[Reliability]
  U --> M[Maintainability]
  F --> F1[Konsistensi antarmodul] --> Q1["QA-01 (H,H)"]
  P --> P1[Kemutakhiran tampilan] --> Q2["QA-02 (H,M)"]
  S --> S1[Integritas] --> Q3["QA-03 (H,M)"]
  S --> S2[Akuntabilitas] --> Q4["QA-04 (H,L)"]
  R --> R1[Pemulihan] --> Q5["QA-05 (H,H)"]
  M --> M1[Modifikasi] --> Q6["QA-06 (M,M)"]
```

**Gambar 2.1. Utility tree subsistem Academic Management.**

**Tabel 2.8. Prioritas skenario**

| Atribut | Penyempurnaan | ID QA | Penting / sulit | Alasan |
|---|---|---|---|---|
| Functional suitability | Konsistensi | QA-01 | H / H | Inti masalah; melibatkan banyak modul |
| Reliability | Pemulihan | QA-05 | H / H | Kegagalan sinkronisasi memunculkan data berbeda |
| Security | Integritas | QA-03 | H / M | Berdampak pada hak input nilai |
| Performance efficiency | Kemutakhiran | QA-02 | H / M | Mengatasi keterlambatan informasi |
| Security | Akuntabilitas | QA-04 | H / L | Penting, mekanismenya relatif sederhana |
| Maintainability | Modifikasi | QA-06 | M / M | Untuk perawatan jangka panjang |

QA-01 dan QA-05 bernilai (H,H) sehingga menjadi ASR utama. Nilai merupakan penilaian kelompok.

## 2.3 Kendala

**Tabel 2.9. Kendala**

| ID | Kendala | Sumber | Dampak desain |
|---|---|---|---|
| CON-01 | SIAKAD UMI sudah beroperasi | Kondisi proyek | Penerapan harus bertahap |
| CON-02 | Akses pengguna melalui web | siakad.umi.ac.id [1] | Data terbaru tampil tanpa aplikasi tambahan |
| CON-03 | Mekanisme internal tidak dapat diamati | Kelompok hanya pengguna | Struktur saat ini diperlakukan sebagai asumsi |
| CON-04 | Pergantian wajib disetujui ketua jurusan | Ruang lingkup (BAB I) | Perlu status pengajuan |
| CON-05 | Tanpa notifikasi langsung, integrasi luar, dan migrasi historis | Ruang lingkup (BAB I) | Perubahan dilihat saat SIAKAD dibuka ulang |
| CON-06 | Tanpa implementasi kode dan pengujian sistem kampus | Ruang lingkup (BAB I) | Evaluasi berbasis analisis skenario |

## 2.4 Concern Arsitektural

Concern arsitektural merupakan hal-hal yang perlu diperhatikan dalam perancangan sistem karena dapat memengaruhi keputusan desain dan kualitas sistem. Berdasarkan permasalahan dan kebutuhan yang telah dijelaskan sebelumnya, terdapat beberapa concern arsitektural sebagai berikut.

**Tabel 2.10. Daftar Concern Arsitektural**

| ID | Concern | Jenis | Dampak terhadap Rancangan |
|---|---|---|---|
| CRN-01 | Sumber kebenaran data dosen pengampu | Internal | Perlu ditetapkan satu pemilik data agar informasi dosen pada jadwal, KRS, presensi, dan nilai tidak berbeda. |
| CRN-02 | Penanganan kegagalan sinkronisasi sebagian | Umum | Sistem perlu mendeteksi modul yang gagal menerima perubahan, menyimpan status pemrosesan, dan melakukan pengiriman ulang. |
| CRN-03 | Riwayat presensi dan nilai dosen lama | Internal | Pergantian dosen tidak boleh menghilangkan riwayat akademik yang telah tercatat atas dosen sebelumnya. |
| CRN-04 | Cache menampilkan data dosen yang usang | Internal | Diperlukan mekanisme pembatalan cache dan batas waktu penyimpanan agar informasi terbaru dapat ditampilkan. |
| CRN-05 | Pengajuan pergantian dosen secara bersamaan | Internal | Sistem perlu mengendalikan pengajuan yang bersamaan pada kelas yang sama agar tidak terjadi perubahan atau persetujuan yang saling bertentangan. |
| CRN-06 | Penerapan pada SIAKAD yang sudah beroperasi | Internal | Perubahan arsitektur harus dilakukan secara bertahap dan tidak mengganggu kegiatan akademik, khususnya periode KRS. |
| CRN-07 | Pencatatan dan pemantauan aktivitas | Umum | Sistem perlu mencatat tindakan perubahan dan kegagalan pemrosesan agar masalah dapat ditelusuri oleh pihak berwenang. |
| CRN-08 | Batas tanggung jawab antarmodul | Umum | Setiap modul perlu memiliki tanggung jawab yang jelas agar perubahan pada proses pergantian dosen tidak menimbulkan ketergantungan berlebihan. |

Concern tersebut menjadi pertimbangan dalam proses perancangan arsitektur pada BAB III. CRN-01 dan CRN-02 berkaitan dengan pengelolaan data dan mekanisme sinkronisasi. CRN-03, CRN-05, dan CRN-07 berkaitan dengan pengelolaan riwayat, persetujuan perubahan, serta pencatatan aktivitas. Sementara itu, CRN-04, CRN-06, dan CRN-08 berkaitan dengan pengelolaan cache, penerapan sistem secara bertahap, dan pembagian tanggung jawab antarmodul.

Daftar concern ini digunakan sebagai dasar dalam menentukan keputusan desain agar proses pergantian dosen pengampu dapat berjalan dengan baik tanpa mengganggu proses akademik lainnya.

## 2.5 Daftar driver terpilih

**Tabel 2.11. Daftar driver**

| ID | Jenis | Ringkasan | Prioritas | Status |
|---|---|---|---|---|
| QA-01 | Atribut kualitas | Konsistensi data | Utama | Belum ditangani |
| QA-05 | Atribut kualitas | Pemulihan sinkronisasi | Utama | Belum ditangani |
| QA-03 | Atribut kualitas | Integritas perubahan | Tinggi | Belum ditangani |
| QA-02 | Atribut kualitas | Kemutakhiran tampilan | Tinggi | Belum ditangani |
| QA-04 | Atribut kualitas | Akuntabilitas | Tinggi | Belum ditangani |
| QA-06 | Atribut kualitas | Kemudahan modifikasi | Sedang | Belum ditangani |
| UC-01–UC-03 | Fungsional | Pengajuan, persetujuan, sinkronisasi | Tinggi | Belum ditangani |
| UC-04, UC-05 | Fungsional | Tampilan terbaru dan riwayat | Sedang | Belum ditangani |
| CON-01–CON-06 | Kendala | Batas rancangan | Wajib | Belum ditangani |
| CRN-01, CRN-02 | Concern | Kepemilikan data dan kegagalan | Tinggi | Belum ditangani |

## Referensi

[1] Universitas Muslim Indonesia, "SIAKAD UMI." [Online]. Available: https://siakad.umi.ac.id

[2] H. Cervantes and R. Kazman, *Designing Software Architectures: A Practical Approach*. Boston, MA, USA: Addison-Wesley, 2016.

[3] *Systems and software engineering — SQuaRE — Product quality model*, ISO/IEC 25010:2023.

[4] L. Bass, P. Clements, and R. Kazman, *Software Architecture in Practice*, 4th ed. Boston, MA, USA: Addison-Wesley, 2021.
