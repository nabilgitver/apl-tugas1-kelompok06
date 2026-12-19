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
