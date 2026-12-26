# BAB II. DRIVER ARSITEKTUR

Bab ini menetapkan driver arsitektur yang menjadi masukan *Attribute-Driven Design* (ADD) 3.0 [2] untuk subsistem *Academic Management* SIAKAD UMI (Universitas Muslim Indonesia). Driver terdiri atas tujuan desain, kebutuhan fungsional utama, atribut kualitas, batasan, dan *architectural concerns*. Semua angka adalah **target rancangan**, belum hasil pengukuran.

## 2.1 Tujuan desain

Subsistem *Academic Management* mengelola kelas dan dosen pengampu, jadwal kuliah, Kartu Rencana Studi (KRS), dan nilai. Masalah yang ditangani adalah pergantian dosen pengampu menjelang kuliah perdana yang lambat tersebar, sehingga:

1. Mahasiswa terlambat mengetahui pergantian.
2. Nama dosen di jadwal, presensi, dan nilai berbeda.
3. Tidak ada jejak siapa yang mengganti dan kapan.

Tujuan desain adalah agar pergantian dosen pengampu tersebar secara konsisten, tercatat, hanya dapat dilakukan pihak berwenang, dan terlihat oleh mahasiswa saat membuka SIAKAD. Proyek ini bersifat perancangan ulang (*brownfield*) pada tingkat arsitektur.

| Stakeholder | Concern utama |
|---|---|
| Mahasiswa | Data dosen benar dan cepat diketahui |
| Dosen pengampu lama | Hak akses dicabut tepat waktu dan perubahan tercatat jelas |
| Dosen pengampu baru | Segera mendapat akses kelas dan daftar mahasiswa |
| Admin akademik | Cukup sekali input dan data konsisten |
| Ketua jurusan | Keputusan penggantian dapat diaudit |
| Tim pengelola TI SIAKAD | Sistem mudah dirawat dan masalah mudah dilacak |

*Tabel 2.1. Stakeholder dan concern.*

## 2.2 Kebutuhan fungsional utama

| ID | Use case | Aktor | Deskripsi singkat |
|---|---|---|---|
| UC-1 | Mengajukan pergantian dosen pengampu | Admin akademik | Memilih kelas, dosen pengganti, dan alasan, lalu mengirim pengajuan |
| UC-2 | Menyetujui atau menolak pergantian | Ketua jurusan | Meninjau pengajuan; perubahan berlaku hanya setelah disetujui |
| UC-3 | Menyinkronkan data dosen pengampu | Sistem | Menyebarkan perubahan ke jadwal, KRS, presensi, nilai, dan hak input nilai |
| UC-4 | Melihat data dosen terbaru | Mahasiswa, dosen baru | Melihat dosen pengampu yang berlaku; dosen baru juga melihat kelas dan daftar mahasiswa |
| UC-5 | Menelusuri riwayat pergantian | Ketua jurusan, tim TI | Melihat pelaku, waktu, dosen lama, dosen baru, dan alasan |

*Tabel 2.2. Kebutuhan fungsional utama.*

## 2.3 Skenario atribut kualitas

| Bagian | QA-1 Konsistensi data | QA-2 Kemutakhiran tampilan | QA-3 Keamanan |
|---|---|---|---|
| Sumber stimulus | Ketua jurusan | Mahasiswa | Pengguna tanpa hak ubah |
| Stimulus | Menyetujui pergantian dosen | Membuka ulang SIAKAD setelah sinkronisasi | Mencoba mengubah atau menyetujui dosen pengampu |
| Artefak | Data jadwal, KRS, presensi, nilai, dan hak input nilai | Tampilan jadwal dan KRS | Fungsi pergantian dosen |
| Lingkungan | Operasi normal | Halaman pernah dibuka sebelumnya | Operasi normal |
| Respons | Semua modul memakai dosen baru; hak input nilai dipindahkan | Dosen pengampu baru ditampilkan | Permintaan ditolak dan percobaan dicatat |
| Ukuran respons | Sinkron ≤ 2 menit sejak disetujui; 0 data berbeda | Terlihat ≤ 1 menit setelah sinkron | 0 perubahan tanpa izin |

*Tabel 2.3. Skenario konsistensi, kemutakhiran, dan keamanan.*

| Bagian | QA-4 Auditabilitas | QA-5 Keandalan sinkronisasi | QA-6 Kemudahan modifikasi |
|---|---|---|---|
| Sumber stimulus | Admin akademik atau ketua jurusan | Kegagalan internal | Tim pengelola TI |
| Stimulus | Mengajukan, menyetujui, atau menolak pergantian | Satu modul gagal menerima perubahan | Menambah modul yang memakai data dosen pengampu |
| Artefak | Catatan riwayat perubahan | Proses sinkronisasi | Struktur subsistem |
| Lingkungan | Operasi normal | Modul tujuan tidak tersedia sementara | Tahap pengembangan |
| Respons | Pelaku, waktu, dosen lama, dosen baru, alasan, dan status dicatat | Kegagalan dideteksi, pengiriman diulang, modul belum sinkron ditandai | Modul dihubungkan tanpa mengubah logika pergantian dosen |
| Ukuran respons | 100% tercatat | 0 perubahan hilang; sinkron ≤ 2 menit setelah modul pulih | 0 perubahan kode pada modul lain yang sudah ada |

*Tabel 2.4. Skenario auditabilitas, keandalan, dan kemudahan modifikasi.*

## 2.4 Batasan (*constraints*)

| ID | Batasan | Pengaruh terhadap rancangan |
|---|---|---|
| CON-1 | SIAKAD UMI sudah beroperasi | Perbaikan harus dapat diterapkan bertahap |
| CON-2 | SIAKAD diakses melalui web (siakad.umi.ac.id) | Data terbaru tampil tanpa aplikasi tambahan |
| CON-3 | Mekanisme internal SIAKAD tidak dapat diamati kelompok | Struktur sistem saat ini diperlakukan sebagai asumsi |
| CON-4 | Pergantian dosen wajib disetujui ketua jurusan (aturan rancangan) | Diperlukan status pengajuan sebelum data berlaku |
| CON-5 | Notifikasi langsung, integrasi luar, dan migrasi data historis di luar lingkup | Perubahan dilihat saat SIAKAD dibuka ulang |
| CON-6 | Tanpa implementasi kode atau pengujian terhadap sistem kampus | Target dinilai lewat analisis skenario |

*Tabel 2.5. Batasan rancangan.*

## 2.5 *Architectural concerns*

| ID | Concern | Pertanyaan yang harus dijawab |
|---|---|---|
| CRN-1 | Sumber kebenaran data | Modul mana pemilik data dosen pengampu, dan bagaimana modul lain membacanya? |
| CRN-2 | Kegagalan sebagian | Apa yang terjadi jika hanya sebagian modul diperbarui? |
| CRN-3 | Jejak data lama | Bagaimana presensi dan nilai yang diisi dosen lama tetap tercatat atas namanya? |
| CRN-4 | Data usang di tampilan | Bagaimana mencegah *cache* menampilkan dosen lama? |
| CRN-5 | Perubahan bersamaan | Bagaimana menangani dua pengajuan untuk kelas yang sama? |
| CRN-6 | Penerapan bertahap | Bagaimana perbaikan diterapkan tanpa mengganggu layanan akademik? |

*Tabel 2.6. Architectural concerns.*

CRN-1 berangkat dari asumsi bahwa data dosen disimpan atau ditampilkan terpisah di tiap modul. Asumsi ini perlu diuji pada tahap perancangan.

## 2.6 Prioritas driver

T = tinggi, S = sedang, R = rendah. Nilai merupakan penilaian kelompok, bukan hasil survei.

| Prioritas | Skenario | Kepentingan bisnis | Kesulitan teknis | Alasan |
|---|---|---|---|---|
| 1 | QA-1 Konsistensi | T | T | Inti masalah dan melibatkan banyak modul |
| 2 | QA-5 Keandalan | T | T | Kegagalan sinkronisasi memunculkan data berbeda |
| 3 | QA-3 Keamanan | T | S | Perubahan tanpa izin memengaruhi hak input nilai |
| 4 | QA-2 Kemutakhiran | T | S | Mengatasi keterlambatan informasi |
| 5 | QA-4 Auditabilitas | T | R | Mengatasi ketiadaan jejak dengan mekanisme sederhana |
| 6 | QA-6 Kemudahan modifikasi | S | S | Mendukung perawatan jangka panjang |

*Tabel 2.7. Prioritas skenario atribut kualitas.*

## 2.7 Keterlacakan dan rencana iterasi

| Masalah | Use case | Atribut kualitas | Concern |
|---|---|---|---|
| Terlambat tahu | UC-4 | QA-2 | CRN-4 |
| Data tidak sinkron | UC-3 | QA-1, QA-5 | CRN-1, CRN-2, CRN-3 |
| Tanpa jejak dan kendali | UC-1, UC-2, UC-5 | QA-3, QA-4 | CRN-5 |

*Tabel 2.8. Keterlacakan masalah ke driver.*

| Iterasi | Tujuan | Driver yang ditangani |
|---|---|---|
| 1 | Menetapkan struktur subsistem dan kepemilikan data | UC-3, QA-1, QA-6, CON-1, CON-3, CRN-1, CRN-6 |
| 2 | Merancang sinkronisasi andal dan tampilan mutakhir | UC-3, UC-4, QA-1, QA-2, QA-5, CON-2, CON-5, CRN-2, CRN-4 |
| 3 | Merancang persetujuan, otorisasi, dan pencatatan | UC-1, UC-2, UC-5, QA-3, QA-4, CON-4, CRN-3, CRN-5 |

*Tabel 2.9. Rencana iterasi ADD 3.0.*

CON-6 berlaku pada seluruh iterasi.

## Referensi

[2] H. Cervantes dan R. Kazman, *Designing Software Architectures: A Practical Approach*. Boston: Addison-Wesley, 2016.
