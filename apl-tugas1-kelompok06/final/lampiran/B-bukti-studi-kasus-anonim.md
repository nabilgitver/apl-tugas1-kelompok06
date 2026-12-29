# Lampiran B. Bukti Studi Kasus dan Dokumentasi (Anonim)

Lampiran ini memuat bukti pendukung yang digunakan dalam identifikasi permasalahan pada subsistem Academic Management SIAKAD Universitas Muslim Indonesia (UMI). Studi kasus berfokus pada proses pergantian dosen pengampu menjelang perkuliahan perdana, khususnya keterlambatan penyebaran informasi perubahan kepada modul akademik dan mahasiswa.

Sumber informasi berasal dari pengalaman langsung anggota Kelompok III-6 serta dokumentasi kegiatan pengumpulan informasi. Identitas pribadi dalam dokumentasi disamarkan untuk menjaga privasi pihak yang terlibat.

## B.1 Identitas Studi Kasus

| Keterangan | Informasi |
|---|---|
| Objek studi kasus | SIAKAD Universitas Muslim Indonesia (UMI) |
| Alamat layanan | https://siakad.umi.ac.id |
| Subsistem | Academic Management |
| Fokus permasalahan | Pergantian dosen pengampu |
| Kelompok | III-6 |
| Mata kuliah terkait | Pemodelan dan Simulasi |
| Konteks pengamatan | Menjelang perkuliahan perdana |
| Sumber informasi | Pengalaman langsung anggota kelompok |
| Tahun dokumentasi | 2026 |

## B.2 Latar Belakang Permasalahan

Berdasarkan pengalaman langsung anggota Kelompok III-6, ditemukan permasalahan ketika dosen pengampu diganti dengan dosen lain menjelang perkuliahan perdana.

Perubahan dosen pengampu tidak selalu langsung tersebar ke seluruh informasi akademik yang berkaitan. Kondisi tersebut dapat menyebabkan mahasiswa masih memperoleh informasi dosen lama ketika memeriksa jadwal perkuliahan. Selain itu, informasi dosen pada jadwal, presensi, dan nilai berpotensi tidak sinkron.

Permasalahan utama yang diidentifikasi meliputi:

1. **Keterlambatan informasi kepada mahasiswa.** Mahasiswa baru mengetahui pergantian dosen ketika tiba di kelas perkuliahan perdana.
2. **Ketidaksinkronan data akademik.** Informasi dosen pada jadwal, presensi, dan nilai berpotensi menunjukkan data yang berbeda.
3. **Tidak adanya jejak perubahan yang memadai.** Informasi mengenai pihak yang melakukan perubahan dan waktu perubahan tidak mudah ditelusuri.

Temuan tersebut menjadi dasar penyusunan kebutuhan arsitektur untuk proses pergantian dosen pengampu.

## B.3 Dokumentasi Kegiatan Pengumpulan Informasi

**Bukti B-1. Dokumentasi Pengumpulan Informasi Studi Kasus**

Dokumentasi berikut merupakan foto kegiatan pengumpulan informasi yang digunakan sebagai bukti pendukung studi kasus.

[<img width="252" height="335" alt="Gambar1" src="https://github.com/user-attachments/assets/a3b72028-e789-4636-9ea6-2bc71c629968" />
]

Keterangan:

- Dokumentasi berkaitan dengan pengumpulan informasi untuk studi kasus Academic Management SIAKAD UMI.
- Foto digunakan sebagai bukti pendukung identifikasi permasalahan.
- Identitas pihak yang terlihat dalam foto tidak dicantumkan.
- Dokumentasi tidak digunakan untuk menyimpulkan pernyataan atau jabatan seseorang yang tidak diketahui.

## B.4 Ringkasan Temuan Studi Kasus

| No. | Temuan | Dampak terhadap Sistem |
|---|---|---|
| 1 | Pergantian dosen pengampu dapat terjadi menjelang perkuliahan perdana. | Sistem perlu mendukung proses perubahan dosen pengampu secara terkontrol. |
| 2 | Informasi perubahan tidak langsung diketahui mahasiswa. | Sistem perlu memastikan informasi dosen baru dapat dilihat ketika mahasiswa membuka kembali SIAKAD. |
| 3 | Informasi dosen pada jadwal, presensi, dan nilai berpotensi tidak sinkron. | Diperlukan satu sumber data dosen pengampu dan mekanisme penyebaran perubahan antarmodul. |
| 4 | Riwayat pihak yang melakukan perubahan tidak mudah ditelusuri. | Diperlukan audit trail yang mencatat pengguna, waktu, serta nilai perubahan. |
| 5 | Perubahan dosen membutuhkan pengendalian kewenangan. | Diperlukan RBAC dan persetujuan ketua jurusan sebelum perubahan diterapkan. |

## B.5 Keterkaitan Temuan dengan Rancangan Arsitektur

Berdasarkan temuan studi kasus, kebutuhan tersebut diterjemahkan ke dalam beberapa keputusan rancangan arsitektur.

| Temuan | Kebutuhan Arsitektur | Solusi Rancangan |
|---|---|---|
| Informasi dosen tidak langsung tersebar ke seluruh modul. | Penyebaran perubahan secara otomatis. | Pola Publish-Subscribe dengan event `DosenDiganti`. |
| Data dosen pada beberapa modul berpotensi berbeda. | Konsistensi sumber data. | Modul Pengampuan sebagai pemilik utama data dosen pengampu. |
| Mahasiswa tidak memperoleh informasi perubahan secara langsung. | Informasi terbaru dapat dilihat saat SIAKAD dibuka kembali. | Sinkronisasi data dan pembaruan tampilan mahasiswa. |
| Riwayat perubahan tidak mudah ditelusuri. | Pencatatan aktivitas perubahan. | Audit trail yang mencatat pengguna, waktu, dosen lama, dan dosen baru. |
| Perubahan membutuhkan kewenangan yang jelas. | Pembatasan hak akses dan persetujuan. | RBAC dan persetujuan ketua jurusan. |

## B.6 Batasan Bukti dan Validasi

Bukti pada lampiran ini bersumber dari pengalaman langsung anggota kelompok dan dokumentasi kegiatan pengumpulan informasi. Oleh karena itu, temuan yang disajikan digunakan sebagai dasar identifikasi masalah dan penyusunan rancangan arsitektur, bukan sebagai hasil pengukuran kinerja sistem.

Target sinkronisasi data maksimal 2 menit, tampilan dosen baru maksimal 1 menit setelah SIAKAD dibuka kembali, serta pencatatan 100% perubahan merupakan target rancangan yang masih memerlukan validasi melalui prototipe dan pengujian.

Selain itu, rancangan yang disusun belum mencakup notifikasi langsung kepada mahasiswa. Mahasiswa masih perlu membuka kembali SIAKAD untuk melihat informasi dosen pengampu terbaru.

Dengan demikian, lampiran ini menjadi dokumentasi pendukung bahwa rancangan arsitektur disusun berdasarkan permasalahan yang diidentifikasi melalui pengalaman langsung anggota kelompok dan dokumentasi studi kasus.
