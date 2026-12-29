# Lampiran A. Architecture Decision Record (ADR)

Lampiran ini memuat dokumentasi lengkap keputusan arsitektur yang digunakan dalam perancangan subsistem Academic Management pada SIAKAD Universitas Muslim Indonesia (UMI), khususnya proses pergantian dosen pengampu. Setiap ADR menjelaskan konteks permasalahan, alternatif yang dipertimbangkan, keputusan yang dipilih, konsekuensi, dan cara memastikan keputusan diterapkan.

---

## ADR-001: Satu Pemilik Data Dosen Pengampu

- **Status:** Diusulkan
- **Tanggal:** 27-12-2026
- **Pengambil keputusan:** Agim

### Context

Data dosen pengampu digunakan oleh beberapa modul akademik, seperti modul jadwal, KRS, presensi, nilai, dan hak input nilai. Apabila setiap modul menyimpan serta mengelola data dosen secara terpisah, terdapat kemungkinan informasi dosen pengampu tidak sama antarmodul.

Permasalahan tersebut berkaitan dengan QA-01 yang menargetkan konsistensi informasi dosen pengampu maksimal 2 menit setelah perubahan dan tidak terdapat perbedaan data antarmodul. Selain itu, CRN-01 mengharuskan adanya sumber kebenaran data dosen pengampu yang jelas.

Alternatif yang dipertimbangkan:

1. **Modul Pengampuan sebagai pemilik tunggal data.** Modul lain menggunakan referensi dosen pengampu dari Modul Pengampuan.
2. **Setiap modul memiliki salinan data sendiri.** Perubahan data dosen disebarkan melalui mekanisme sinkronisasi berkala ke seluruh modul.

Alternatif kedua tidak dipilih karena penyimpanan salinan data pada setiap modul dapat menimbulkan perbedaan informasi ketika proses sinkronisasi terlambat atau gagal.

### Decision

Kami akan menetapkan Modul Pengampuan sebagai satu-satunya pemilik utama data dosen pengampu (*Single Source of Truth*).

Modul akademik lain menggunakan identitas atau referensi kelas dan dosen yang dikelola oleh Modul Pengampuan. Perubahan dosen pengampu aktif dilakukan melalui proses pergantian dosen setelah memperoleh persetujuan ketua jurusan.

### Consequences

**Dampak positif:**

- Mengurangi kemungkinan perbedaan informasi dosen pengampu antarmodul.
- Memusatkan aturan perubahan dosen pada satu modul.
- Mempermudah penelusuran sumber data dosen pengampu.
- Memudahkan penambahan modul baru karena modul tersebut dapat menggunakan referensi dari sumber data yang sama.

**Dampak negatif dan trade-off:**

- Modul Pengampuan menjadi komponen penting yang memengaruhi ketersediaan informasi dosen pengampu.
- Gangguan pada Modul Pengampuan dapat menghambat proses perubahan data dosen.
- Modul lain tetap membutuhkan mekanisme integrasi agar memperoleh informasi perubahan terbaru.
- Penerapan pada sistem lama membutuhkan penyesuaian terhadap modul yang masih menyimpan salinan data dosen.

### Compliance

1. Menetapkan Modul Pengampuan sebagai pemilik utama data dosen pengampu.
2. Memastikan modul akademik lain tidak melakukan perubahan langsung terhadap data dosen pengampu aktif.
3. Menggunakan referensi atau identitas kelas dan dosen yang konsisten pada modul terkait.
4. Memeriksa kesesuaian data dosen setelah proses sinkronisasi.
5. Memantau ketersediaan Modul Pengampuan dan proses penyebaran event.

Verifikasi dilakukan melalui pemeriksaan rancangan integrasi dan pengujian konsistensi data antarmodul. Keberhasilan aktual masih memerlukan pengujian pada lingkungan sistem SIAKAD.

---

## ADR-002: Sinkronisasi Perubahan Berbasis Event

- **Status:** Diusulkan
- **Tanggal:** 27-12-2026
- **Pengambil keputusan:** Agim

### Context

Setelah pergantian dosen pengampu disetujui, informasi dosen baru perlu disebarkan ke modul akademik terkait, seperti modul jadwal, KRS, presensi, nilai, dan hak input nilai.

Jika Modul Pengampuan memperbarui seluruh modul secara langsung dalam satu proses, kegagalan pada salah satu modul dapat menghambat proses perubahan secara keseluruhan. Selain itu, perubahan data dapat berhasil disimpan tetapi informasi event gagal dikirim apabila terjadi gangguan setelah transaksi basis data selesai.

Permasalahan ini berkaitan dengan QA-05 yang menargetkan tidak adanya perubahan yang hilang dan pemulihan sinkronisasi maksimal 2 menit. QA-06 juga mengharuskan penambahan modul baru tanpa perlu mengubah keseluruhan logika pergantian dosen.

Alternatif yang dipertimbangkan:

1. **Sinkronisasi langsung antarmodul.** Modul Pengampuan memanggil setiap modul tujuan untuk memperbarui data dosen pengampu setelah persetujuan.
2. **Sinkronisasi berbasis event.** Modul Pengampuan menyimpan event dalam *Transactional Outbox*, kemudian Event Relay menerbitkannya ke Event Bus menggunakan pola *Publish-Subscribe*.

Alternatif pertama tidak dipilih karena menimbulkan ketergantungan langsung antarmodul. Kegagalan satu modul juga dapat memengaruhi proses komunikasi dengan modul lainnya.

### Decision

Kami akan menggunakan mekanisme sinkronisasi berbasis event dengan pola *Publish-Subscribe* dan dukungan *Transactional Outbox*.

Ketika pergantian dosen disetujui, sistem akan memperbarui data dosen pengampu aktif dan menyimpan event `InstructorChanged` ke dalam tabel *Transactional Outbox* pada transaksi basis data yang sama.

Event Relay bertugas membaca event yang belum diterbitkan setiap 5 detik, kemudian mengirimkannya ke Event Bus. Modul akademik yang berlangganan event tersebut akan menerima dan memproses perubahan sesuai tanggung jawab masing-masing.

Setiap modul pelanggan menggunakan identitas event (`eventId`) untuk memastikan pemrosesan bersifat idempoten. Jika terjadi kegagalan sementara, sistem melakukan pengiriman ulang dengan jeda percobaan maksimal 30 detik.

### Consequences

**Dampak positif:**

- Mengurangi ketergantungan langsung antara Modul Pengampuan dan modul akademik lainnya.
- Perubahan data dan pencatatan event disimpan dalam satu transaksi sehingga mengurangi risiko event hilang setelah perubahan berhasil disimpan.
- Modul yang mengalami kegagalan dapat memproses event kembali setelah pulih.
- Modul baru dapat ditambahkan sebagai pelanggan event tanpa mengubah keseluruhan logika pergantian dosen.
- Pemrosesan event secara idempoten mengurangi risiko perubahan diterapkan berulang kali.

**Dampak negatif dan trade-off:**

- Sistem membutuhkan komponen tambahan berupa tabel Outbox, Event Relay, dan Event Bus.
- Informasi pada modul pelanggan tidak selalu berubah secara bersamaan karena sinkronisasi dilakukan secara asinkron.
- Event Relay dan proses pengiriman ulang perlu dipantau agar keterlambatan dapat diketahui.
- Setiap modul pelanggan harus menerapkan mekanisme idempotensi dan penanganan kegagalan.
- Perubahan format event perlu dikelola agar tidak merusak kompatibilitas modul yang sudah berlangganan.

### Compliance

1. Menyimpan perubahan data dosen aktif dan event `InstructorChanged` dalam satu transaksi basis data.
2. Memastikan Event Relay membaca Outbox setiap 5 detik.
3. Memastikan event diterbitkan melalui Event Bus kepada modul yang berlangganan.
4. Memastikan setiap modul pelanggan memeriksa `eventId` agar pemrosesan bersifat idempoten.
5. Menerapkan pengiriman ulang dengan jeda percobaan maksimal 30 detik ketika terjadi kegagalan sementara.
6. Memantau umur event yang belum berhasil diproses dan status pemrosesan setiap modul pelanggan.

Verifikasi dilakukan melalui pengujian skenario perubahan dosen, kegagalan modul pelanggan, pengiriman ulang event, dan penambahan pelanggan baru. Target QA-05 dan QA-06 masih perlu dibuktikan melalui pengujian pada lingkungan sistem.

---

## ADR-003: Pembatalan Cache dengan TTL 30 Detik

- **Status:** Diusulkan
- **Tanggal:** 27-12-2026
- **Pengambil keputusan:** Agim

### Context

Modul jadwal dan KRS menggunakan cache untuk mengurangi beban akses langsung ke basis data. Namun, setelah terjadi pergantian dosen pengampu, informasi dosen pada cache berpotensi masih menampilkan data lama.

Permasalahan tersebut berkaitan dengan QA-02 yang menargetkan informasi dosen baru ditampilkan maksimal 1 menit setelah sinkronisasi. CRN-04 juga mengharuskan adanya mekanisme untuk menangani cache yang menampilkan data usang.

Alternatif yang dipertimbangkan:

1. **Menggunakan cache tanpa pembatalan.** Data hanya diperbarui ketika masa berlaku cache berakhir.
2. **Tidak menggunakan cache.** Setiap permintaan membaca langsung dari basis data.
3. **Menggunakan pembatalan cache dan TTL maksimal 30 detik.** Event perubahan dosen membatalkan entri cache terkait, sedangkan TTL menjadi batas kedaluwarsa tambahan.

Alternatif pertama tidak dipilih karena informasi lama dapat tetap ditampilkan sampai cache kedaluwarsa. Alternatif kedua tidak dipilih karena dapat meningkatkan beban basis data ketika banyak mahasiswa mengakses jadwal secara bersamaan.

### Decision

Kami akan menggunakan mekanisme pembatalan cache berdasarkan event `InstructorChanged` dengan *Time To Live* (TTL) maksimal 30 detik.

Ketika event pergantian dosen diterima, entri cache pada kelas yang mengalami perubahan dibatalkan agar permintaan berikutnya memperoleh informasi terbaru. TTL maksimal 30 detik digunakan sebagai mekanisme pengaman apabila pembatalan cache tidak berjalan sesuai harapan.

### Consequences

**Dampak positif:**

- Mengurangi kemungkinan informasi dosen lama tetap ditampilkan setelah pergantian.
- Membantu memenuhi target kemutakhiran informasi pada QA-02.
- Tetap mengurangi beban akses langsung ke basis data.
- Memberikan batas kedaluwarsa tambahan apabila mekanisme pembatalan cache mengalami kegagalan.

**Dampak negatif dan trade-off:**

- Pembatalan cache harus diterapkan pada seluruh lapisan cache yang digunakan.
- Pembatalan cache dapat meningkatkan permintaan ke basis data sesaat setelah perubahan.
- Sistem membutuhkan pemantauan agar TTL dan mekanisme pembatalan berjalan sesuai rancangan.
- Konsistensi tampilan tetap bergantung pada keberhasilan penyebaran event dan pembaruan cache.

### Compliance

1. Menetapkan TTL maksimal 30 detik untuk cache informasi dosen pengampu.
2. Memastikan event `InstructorChanged` memicu pembatalan cache pada kelas terkait.
3. Memeriksa bahwa lapisan cache yang digunakan mengikuti kebijakan TTL.
4. Menguji tampilan jadwal dan KRS setelah pergantian dosen.
5. Mengukur waktu sampai informasi dosen baru tampil setelah sinkronisasi.

Keputusan ini dinilai memadai secara rancangan untuk mendukung QA-02. Pemenuhan target waktu aktual masih perlu dibuktikan melalui pengujian.

---

## ADR-004: Persetujuan Ketua Jurusan dan RBAC pada Sisi Server

- **Status:** Diusulkan
- **Tanggal:** 27-12-2026
- **Pengambil keputusan:** Agim

### Context

Proses pergantian dosen pengampu membutuhkan pembatasan hak akses agar perubahan hanya dilakukan oleh pihak yang berwenang. Admin akademik bertugas mengajukan perubahan, sedangkan ketua jurusan memiliki kewenangan untuk menyetujui atau menolak pengajuan.

Pembatasan akses hanya melalui antarmuka pengguna tidak cukup karena permintaan yang tidak berwenang masih berpotensi dikirim langsung ke layanan aplikasi. Permasalahan ini berkaitan dengan QA-03 dan CON-04.

Alternatif yang dipertimbangkan:

1. **Pembatasan akses melalui antarmuka pengguna saja.** Menu dan tombol ditampilkan sesuai peran pengguna.
2. **Penerapan RBAC pada sisi server.** Sistem memeriksa hak akses berdasarkan peran pada setiap operasi yang membutuhkan kewenangan.

Alternatif pertama tidak dipilih karena penyembunyian menu tidak menjamin bahwa operasi di sisi server terlindungi dari permintaan tanpa izin.

### Decision

Kami akan menerapkan *Role-Based Access Control* (RBAC) dengan pemeriksaan hak akses pada lapisan aplikasi atau sisi server.

Admin akademik hanya dapat mengajukan pergantian dosen. Ketua jurusan dapat menyetujui atau menolak pengajuan. Dosen lama, dosen baru, dan mahasiswa tidak memiliki kewenangan untuk mengubah atau menyetujui pergantian dosen.

Alur status pengajuan yang digunakan adalah:

`Draf → Menunggu Persetujuan → Disetujui / Ditolak`

Status Disetujui menjadi satu-satunya status yang dapat memicu perubahan data dosen pengampu aktif dan penerbitan event sinkronisasi.

Sebelum persetujuan diproses, sistem memeriksa kembali status pengajuan dan memastikan tidak terdapat perubahan lain yang sedang diproses pada kelas yang sama.

### Consequences

**Dampak positif:**

- Mencegah perubahan dosen pengampu oleh pengguna yang tidak memiliki kewenangan.
- Memastikan setiap pergantian dosen memperoleh persetujuan ketua jurusan.
- Memisahkan kewenangan pengajuan dan persetujuan.
- Mengurangi risiko perubahan bersamaan pada kelas yang sama.
- Menjaga agar perubahan dosen aktif hanya dilakukan setelah pengajuan disetujui.

**Dampak negatif dan trade-off:**

- Proses pergantian dosen membutuhkan waktu tambahan karena harus menunggu persetujuan.
- Kesalahan pengaturan peran dapat menyebabkan pengguna memperoleh atau kehilangan hak akses yang tidak sesuai.
- Ketidakhadiran ketua jurusan dapat memperlambat proses persetujuan.
- Sistem membutuhkan pengelolaan status dan pemeriksaan konkurensi.

### Compliance

1. Memeriksa peran pengguna pada sisi server untuk setiap operasi pengajuan, persetujuan, dan penolakan.
2. Menerapkan matriks hak akses sesuai peran pengguna.
3. Memastikan hanya ketua jurusan yang dapat menyetujui atau menolak pengajuan.
4. Memastikan perubahan dosen aktif hanya dilakukan pada status Disetujui.
5. Memeriksa status pengajuan dan identitas kelas sebelum persetujuan diproses.
6. Menguji akses menggunakan seluruh peran yang telah ditetapkan.

Verifikasi dilakukan melalui pengujian matriks hak akses dan alur persetujuan. Target QA-03 masih perlu dibuktikan melalui pengujian pada lingkungan sistem.

---

## ADR-005: Log Audit Append-Only dalam Transaksi Persetujuan

- **Status:** Diusulkan
- **Tanggal:** 27-12-2026
- **Pengambil keputusan:** Agim

### Context

Pergantian dosen pengampu perlu memiliki riwayat aktivitas yang dapat ditelusuri. Tanpa pencatatan yang memadai, sistem akan kesulitan mengetahui siapa yang mengajukan, menyetujui, atau menolak perubahan serta kapan tindakan tersebut dilakukan.

Selain itu, perubahan dosen aktif tidak boleh menghilangkan riwayat presensi dan nilai yang telah tercatat sebelumnya. Permasalahan ini berkaitan dengan QA-04 dan CRN-03.

Alternatif yang dipertimbangkan:

1. **Menggunakan log yang dapat diperbarui atau dihapus melalui aplikasi.** Catatan aktivitas disimpan sebagai bagian dari data operasional.
2. **Menggunakan log audit append-only.** Catatan hanya dapat ditambahkan dan tidak dapat diperbarui atau dihapus melalui aplikasi.

Alternatif pertama tidak dipilih karena perubahan atau penghapusan catatan dapat mengurangi keandalan riwayat aktivitas.

### Decision

Kami akan menggunakan log audit dengan pendekatan *append-only*. Setiap tindakan yang berkaitan dengan pergantian dosen dicatat sebagai entri baru dan tidak dapat diperbarui atau dihapus melalui aplikasi.

Informasi yang dicatat meliputi:

- Identitas pengguna yang melakukan tindakan.
- Waktu terjadinya tindakan.
- Identitas dosen lama.
- Identitas dosen baru.
- Alasan pergantian dosen.
- Status pengajuan.
- ID pengajuan.

Penyimpanan log audit dipisahkan dari data dosen pengampu aktif. Pada proses persetujuan, perubahan data dosen dan pencatatan audit dirancang berada dalam transaksi basis data yang sama agar perubahan tidak dianggap berhasil apabila pencatatan audit gagal.

Riwayat presensi dan nilai yang telah tersimpan tetap mempertahankan hubungan dengan dosen yang mengampu pada waktu catatan tersebut dibuat.

### Consequences

**Dampak positif:**

- Menyediakan riwayat pergantian dosen yang dapat ditelusuri.
- Mendukung akuntabilitas tindakan pengguna.
- Mengurangi risiko perubahan atau penghapusan riwayat melalui aplikasi.
- Mempertahankan keterkaitan catatan akademik lama dengan dosen sebelumnya.
- Membantu proses pemeriksaan ketika terjadi masalah pada pergantian dosen.

**Dampak negatif dan trade-off:**

- Membutuhkan ruang penyimpanan tambahan untuk mempertahankan riwayat aktivitas.
- Pencatatan audit menambah pekerjaan pada proses transaksi.
- Akses langsung ke basis data tetap perlu dibatasi karena pendekatan append-only pada aplikasi tidak otomatis mencegah perubahan melalui akses administratif di luar aplikasi.
- Kebijakan penyimpanan dan pengelolaan log perlu ditetapkan.

### Compliance

1. Memastikan setiap tindakan pergantian dosen menghasilkan entri audit.
2. Memastikan entri audit hanya dapat ditambahkan melalui aplikasi dan tidak dapat diperbarui atau dihapus melalui fungsi aplikasi biasa.
3. Menyimpan perubahan data dosen dan catatan audit dalam transaksi persetujuan yang sama.
4. Membatasi akses langsung ke basis data hanya kepada pihak yang berwenang.
5. Memeriksa kelengkapan informasi audit berdasarkan ID pengajuan.
6. Menguji kegagalan pencatatan audit untuk memastikan transaksi perubahan tidak dinyatakan berhasil tanpa catatan audit.

Verifikasi dilakukan melalui pemeriksaan rancangan transaksi, matriks akses, dan pengujian pencatatan aktivitas. Target QA-04 masih perlu dibuktikan melalui pengujian pada lingkungan sistem.

---

**Catatan status seluruh ADR:** Kelima ADR di atas merupakan keputusan pada tingkat rancangan arsitektur dan berstatus Diusulkan. Keputusan tersebut belum menjadi klaim bahwa implementasi atau pengukuran kinerja aktual telah dilakukan.
