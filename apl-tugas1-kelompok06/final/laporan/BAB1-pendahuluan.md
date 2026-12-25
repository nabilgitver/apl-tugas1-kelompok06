# BAB I. PENDAHULUAN

## 1.1 Latar belakang

SIAKAD UMI (siakad.umi.ac.id) [1] adalah sistem informasi akademik Universitas Muslim Indonesia yang melayani mahasiswa, dosen, admin akademik, ketua jurusan, dan staf. Subsistem *Academic Management* mengelola kelas dan dosen pengampu, jadwal kuliah, Kartu Rencana Studi (KRS), dan nilai. Subsistem ini dipilih karena ketiga datanya saling bergantung pada satu informasi, yaitu siapa dosen pengampu sebuah kelas.

**Masalah utama.** Di detik-detik kuliah perdana, dosen pengampu diganti dosen lain, perubahan lambat tersebar ke seluruh data, dan mahasiswa tidak mendapatkan notifikasi. Dampaknya ada tiga:

1. **Terlambat tahu.** Mahasiswa baru mengetahui pergantian saat tiba di kelas kuliah perdana.
2. **Data tidak sinkron.** Nama dosen di jadwal, presensi, dan nilai berbeda.
3. **Tanpa jejak.** Tidak jelas siapa yang mengganti dan kapan penggantian dilakukan.

**Proses saat ini.** Berdasarkan pengalaman anggota kelompok sebagai pengguna, pergantian dosen pengampu dilakukan oleh pihak akademik pada data kelas. Namun tampilan jadwal, presensi, dan nilai tidak ikut berubah serentak, dan mahasiswa tidak menerima pemberitahuan. Kami hanya pengguna SIAKAD sehingga mekanisme internalnya tidak dapat diamati. Dugaan bahwa data dosen disimpan atau ditampilkan terpisah di tiap modul adalah **asumsi** yang diuji pada BAB III sampai BAB V.

**Bukti riil.**

| Kode | Sumber | Metode | Waktu | Temuan (fakta) |
|---|---|---|---|---|
| B-1 | Pengalaman langsung anggota kelompok pada mata kuliah Pemodelan dan Simulasi (wajib, semester 7) | Pengamatan sebagai pengguna SIAKAD | **[ISI: periode kejadian]** | Dosen diganti di detik-detik kuliah perdana; mahasiswa baru tahu saat tiba di kelas; nama dosen di jadwal, presensi, dan nilai berbeda; tidak ada keterangan siapa dan kapan penggantian dilakukan |
| B-2 | Wawancara anggota kelompok dengan **[ISI: peran narasumber]** | Wawancara langsung | **[ISI: tanggal wawancara]** | Dokumentasi wawancara (foto) pada Lampiran B |

*Tabel 1.1. Bukti masalah utama.*



## 1.2 Tujuan desain

Tujuan proyek ini adalah merancang arsitektur subsistem *Academic Management* SIAKAD UMI dengan metode *Attribute-Driven Design* (ADD) 3.0 [2] agar pergantian dosen pengampu menyebar ke seluruh data secara konsisten, tercatat, hanya dapat dilakukan pihak berwenang, dan terlihat oleh mahasiswa saat mereka membuka SIAKAD.

| Aspek | Keterangan |
|---|---|
| Jenis proyek | Perancangan ulang (*brownfield*). SIAKAD UMI sudah beroperasi, sehingga rancangan ini mengusulkan perbaikan struktur pada subsistem yang ada, bukan sistem baru dari nol. |
| Kedalaman | Rancangan tingkat arsitektur: 4+1 *views*, pola, pemetaan *deployment* dan cloud, serta evaluasi. Implementasi kode tidak termasuk. |
| Metode | ADD 3.0 dengan 3–4 iterasi, evaluasi ATAM/SAAM yang disederhanakan, dan ADR untuk keputusan besar. |

**Kriteria keberhasilan.** Angka berikut adalah **target rancangan**, belum hasil pengukuran:

- Data dosen pengampu sinkron di semua modul dalam ≤ 2 menit setelah perubahan disimpan, dan 0 data berbeda setelah sinkron.
- Dosen baru terlihat ≤ 1 menit setelah sinkron saat mahasiswa membuka ulang SIAKAD.
- 100% perubahan dosen pengampu tercatat (siapa, kapan, dosen lama, dosen baru, alasan), dan 0 perubahan tanpa izin.
- Semua driver prioritas tinggi terlacak ke iterasi, keputusan, diagram, dan hasil evaluasi.




## 1.3 Ruang lingkup dan stakeholder

**Termasuk dalam lingkup:**

- Sinkronisasi data dosen pengampu ke jadwal, KRS, presensi, nilai, dan hak input nilai.
- Pencatatan setiap perubahan dosen pengampu beserta alasannya.
- Pembatasan hak ubah dosen pengampu hanya untuk pihak berwenang, dengan persetujuan ketua jurusan.
- Tampilan data dosen terbaru bagi mahasiswa saat membuka ulang SIAKAD.

**Tidak termasuk dalam lingkup:**

- Notifikasi langsung kepada mahasiswa (surel atau aplikasi). Rancangan ini hanya memastikan dosen baru terlihat saat SIAKAD dibuka ulang. Notifikasi menjadi tindak lanjut pada BAB VI.
- Integrasi dengan sistem di luar SIAKAD dan migrasi data historis.
- Implementasi kode dan pengujian keamanan terhadap sistem kampus.

**Pemetaan stakeholder.** T berarti tinggi dan R berarti rendah. Penilaian power dan interest adalah **penilaian kelompok** berdasarkan peran masing-masing, bukan hasil survei.

| Stakeholder | Peran | Power | Interest | Concern | Alasan penempatan | Strategi |
|---|---|---|---|---|---|---|
| Mahasiswa | Pengguna akhir | R | T | Data dosen benar dan cepat diketahui | Terdampak langsung, tetapi tidak memutuskan penggantian dosen | Informasikan |
| Dosen pengampu lama | Pengguna | R | T | Hak akses dicabut tepat waktu, perubahan tercatat jelas | Terdampak langsung, tidak mengatur sistem | Informasikan |
| Dosen pengampu baru | Pengguna | R | T | Segera mendapat akses kelas dan daftar mahasiswa | Perlu akses segera untuk mengajar dan menilai | Informasikan |
| Admin akademik | Operator | T | T | Cukup sekali input dan data konsisten | Mengeksekusi perubahan dan menanggung kesalahan data | Kelola ketat |
| Ketua jurusan | Pemberi persetujuan | T | T | Keputusan penggantian dapat diaudit | Menentukan sah atau tidaknya penggantian dosen | Kelola ketat |
| Tim pengelola TI SIAKAD | Pengembang dan pengelola | T | T | Perubahan dan perawatan mudah, masalah mudah dilacak | Menentukan implementasi dan menanggung perawatan jangka panjang | Kelola ketat |

*Tabel 1.2. Stakeholder, power/interest, dan concern.*
