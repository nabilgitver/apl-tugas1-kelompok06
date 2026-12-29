# BAB III. KEPUTUSAN DESAIN ARSITEKTUR

Bab ini menerapkan pendekatan *Attribute-Driven Design* (ADD) 3.0 [2] untuk merancang subsistem *Academic Management* pada SIAKAD Universitas Muslim Indonesia (UMI) [1]. Permasalahan dan ruang lingkup mengacu pada BAB I, sedangkan kebutuhan fungsional, skenario atribut kualitas, kendala, dan *concern* mengacu pada BAB II.

Rancangan ini secara khusus menangani proses pergantian dosen pengampu. Ruang lingkup tidak mencakup notifikasi langsung, integrasi dengan sistem eksternal, migrasi data historis, maupun implementasi kode program.

Keputusan arsitektur disusun sebagai rancangan perbaikan terhadap sistem yang sudah beroperasi (*brownfield architecture*), bukan sebagai klaim atas hasil pengukuran kinerja aktual.

## 3.1 Masukan dan Urutan Iterasi

Tujuan utama rancangan adalah memastikan bahwa pergantian dosen pengampu mendapatkan persetujuan ketua jurusan, disebarkan secara konsisten ke seluruh modul terkait, tercatat dalam riwayat perubahan, dan ditampilkan kepada pengguna.

Berdasarkan BAB I, target rancangan yang digunakan sebagai acuan adalah:

- Sinkronisasi perubahan dosen pengampu maksimal 2 menit.
- Dosen baru ditampilkan maksimal 1 menit setelah sinkronisasi.
- 100% tindakan perubahan tercatat dalam log audit.
- Tidak ada perubahan data tanpa izin atau persetujuan.

Berdasarkan BAB II, QA-01 dan QA-05 merupakan skenario dengan tingkat kepentingan dan risiko tertinggi (H,H), sehingga diprioritaskan pada iterasi awal. QA-03, QA-02, dan QA-04 diprioritaskan sebagai atribut kualitas tinggi, sedangkan QA-06 diprioritaskan pada tingkat sedang.

Kendala CON-01 dan CON-02 mengharuskan penerapan dilakukan secara bertahap karena SIAKAD merupakan sistem yang sudah beroperasi dan digunakan melalui antarmuka web.

| Iterasi | Fokus | Driver Utama | Langkah Desain | Hasil |
|---|---|---|---|---|
| 1 | Struktur keseluruhan dan kepemilikan data | QA-01, QA-05, QA-06, CRN-01, CON-01 | Memilih gaya arsitektur, menyusun modul, menetapkan sumber tunggal data | Modul Pengampuan dan batas tanggung jawab |
| 2 | Sinkronisasi dan kemutakhiran tampilan | QA-01, QA-02, QA-05, UC-03, UC-04, CRN-02, CRN-04 | Memilih mekanisme penyebaran, pembatalan cache, dan pemulihan | Transactional Outbox, pelanggan event, dan TTL |
| 3 | Otorisasi dan akuntabilitas | QA-03, QA-04, UC-01–UC-03, CRN-03, CON-04 | Menentukan status persetujuan, RBAC, dan jejak perubahan | Alur persetujuan, access control, dan log audit |
| 4 | Deployment dan penerapan bertahap | QA-05, UC-03, CON-01, CON-02, CON-05, CON-06 | Memetakan komponen dan tahap migrasi | Pemetaan IaaS/PaaS, pemantauan, dan rollout bertahap |

**Gambar 3.1. Peta Iterasi ADD**

```mermaid
flowchart TD
    A["Driver BAB I dan BAB II"] --> B["Iterasi 1<br/>Struktur dan Kepemilikan Data"]
    B --> C["Iterasi 2<br/>Sinkronisasi dan Cache"]
    C --> D["Iterasi 3<br/>Persetujuan dan Audit"]
    D --> E["Iterasi 4<br/>Deployment dan Penerapan"]

    B --> F["Verifikasi Elemen dan Konektor"]
    C --> F
    D --> F
    E --> F
```

Pada setiap iterasi digunakan tahapan ADD, yaitu meninjau tujuan rancangan, memilih elemen arsitektur, menentukan pola yang digunakan, mencatat keputusan arsitektur, serta memeriksa kesesuaian hasil rancangan terhadap skenario atribut kualitas dan kendala.

Berkas referensi BAB I dan BAB II digunakan sebagai dasar dalam menetapkan setiap keputusan arsitektur.

## 3.2 Iterasi 1 — Struktur Keseluruhan dan Kepemilikan Data

### 3.2.1 Tujuan dan Stimulus

Iterasi pertama menangani QA-01 dan QA-05 sebagai *Architecturally Significant Requirements* (ASR) utama, QA-06 sebagai kebutuhan kemampuan modifikasi, serta CRN-01 yang berkaitan dengan penetapan sumber kebenaran data dosen.

Stimulus utama berasal dari proses persetujuan pergantian dosen pada UC-02.

Respons rancangan harus menghasilkan satu perubahan data yang sah dan dapat digunakan oleh modul jadwal, KRS, presensi, nilai, serta hak input nilai.

CON-01 mengharuskan rancangan dapat diterapkan secara bertahap karena SIAKAD sudah beroperasi.

Selain itu, CON-03 menyatakan bahwa mekanisme internal sistem yang sedang berjalan belum dapat diamati secara menyeluruh. Oleh karena itu, rancangan perlu menyediakan adaptor bagi modul lama yang masih menyimpan atau menampilkan salinan data dosen secara terpisah.

### 3.2.2 Elemen yang Ditetapkan

Elemen utama yang ditetapkan adalah **Modul Pengampuan** sebagai pemilik data dosen pengampu.

Modul ini bertanggung jawab untuk:

1. Mengelola pengajuan pergantian dosen.
2. Mengelola proses persetujuan pergantian dosen.
3. Menyimpan status dosen pengampu aktif untuk setiap kelas.
4. Mencatat riwayat perubahan dosen.
5. Menerbitkan informasi perubahan kepada modul lain.

Modul jadwal, KRS, presensi, dan nilai tetap bertanggung jawab terhadap proses operasional masing-masing, tetapi tidak menjadi pemilik utama data dosen pengampu.

Rancangan menggunakan pendekatan **Modular Layered Architecture** dengan pembagian lapisan sebagai berikut:

- **Presentation Layer:** Menerima permintaan dari admin akademik, ketua jurusan, dosen, dan mahasiswa.
- **Application Layer:** Mengatur alur use case dan proses penerapan aturan pergantian dosen.
- **Domain Layer:** Menjaga aturan bisnis terkait kelas, dosen pengampu, dan status pengajuan.
- **Data Layer:** Menyimpan data dosen pengampu aktif dan riwayat perubahan.
- **Integration Layer:** Menyebarkan perubahan data ke modul lain melalui mekanisme event.

Pemisahan tersebut bertujuan membatasi perubahan pada Modul Pengampuan serta memungkinkan modul lain terhubung tanpa harus mengubah seluruh logika pergantian dosen.

**ADR-001: Penetapan Satu Pemilik Data Dosen Pengampu**

Keputusan yang dipilih adalah menjadikan Modul Pengampuan sebagai sumber tunggal (*single source of truth*) untuk data dosen pengampu.

Alternatif yang dipertimbangkan adalah menyimpan salinan data dosen pada setiap modul dan melakukan sinkronisasi secara berkala.

Modul Pengampuan sebagai pemilik tunggal dipilih karena dapat mengurangi kemungkinan perbedaan data dan memusatkan aturan pergantian dosen pada satu modul.

Konsekuensinya, Modul Pengampuan menjadi komponen penting dalam sistem sehingga memerlukan mekanisme pemantauan dan pemulihan apabila terjadi gangguan.

**ADR-002: Sinkronisasi Perubahan Berbasis Event**

Setelah perubahan disetujui, Modul Pengampuan menyimpan perubahan data dan informasi event dalam satu transaksi basis data.

Alternatif sinkronisasi langsung ke seluruh modul tidak dipilih karena kegagalan pada salah satu modul dapat menghambat keseluruhan proses pergantian dosen.

Sebagai gantinya, rancangan menggunakan pola *Publish-Subscribe* agar setiap modul dapat menerima informasi perubahan melalui event tanpa harus bergantung secara langsung pada Modul Pengampuan.

### 3.2.3 Ringkasan Langkah 2–7

**Tabel 3.1. Langkah ADD iterasi 1**

| Langkah | Hasil |
|---|---|
| 2. Tujuan iterasi | Menetapkan struktur subsistem dan pemilik data dosen (QA-01, QA-05, QA-06, CRN-01, CON-01) |
| 3. Elemen yang disempurnakan | Subsistem *Academic Management* secara keseluruhan |
| 4. Konsep desain | *Modular Layered Architecture*, *Event-Driven*, satu pemilik data (Tabel 3.2) |
| 5. Instansiasi | Modul Pengampuan, lima lapisan, antarmuka event `InstructorChanged`, adaptor modul lama |
| 6. Sketsa dan keputusan | Pembagian lapisan pada 3.2.2, ADR-001, ADR-002 |
| 7. Analisis | Lihat 3.2.4 |

**Tabel 3.2. Alternatif per driver iterasi 1**

| Driver | Alternatif dipilih | Alternatif ditolak | Alasan |
|---|---|---|---|
| QA-01, CRN-01 | Satu pemilik data | Salinan per modul dengan sinkronisasi berkala | Salinan membuka peluang data berbeda |
| QA-05 | Event tersimpan di *outbox* | Publikasi langsung setelah *commit* | Event dapat hilang bila proses gagal di antara keduanya |
| QA-06 | *Publish-Subscribe* | Panggilan langsung antarmodul | Modul baru akan mengubah logika pergantian |
| CON-01 | *Modular Layered* bertahap | *Microservices* | Kompleksitas dan biaya pengelolaan lebih tinggi |

### 3.2.4 Verifikasi Iterasi

ADR-001 dan ADR-002 menangani QA-01 dengan mengurangi kemungkinan perbedaan nama dosen antar modul serta menyediakan mekanisme penyebaran perubahan.

QA-05 mulai ditangani melalui pemisahan sumber perubahan dan penerapan pola *Transactional Outbox*.

Sementara itu, QA-06 ditangani melalui batas tanggung jawab Modul Pengampuan dan penggunaan format event yang konsisten sehingga modul baru dapat ditambahkan tanpa mengubah keseluruhan struktur sistem.

## 3.3 Iterasi 2 — Sinkronisasi, Cache, dan Pemulihan

### 3.3.1 Tujuan dan Stimulus

Iterasi kedua berfokus pada mekanisme sinkronisasi dan pemulihan ketika terjadi kegagalan pada salah satu modul tujuan.

Stimulus QA-01 berasal dari persetujuan pergantian dosen oleh ketua jurusan, sedangkan stimulus QA-05 berasal dari kegagalan sementara pada salah satu modul penerima perubahan.

QA-02 menjadi dasar dalam menentukan mekanisme agar mahasiswa memperoleh informasi dosen pengampu terbaru ketika membuka SIAKAD.

Ukuran keberhasilan rancangan yang digunakan adalah:

- Sinkronisasi selesai maksimal 2 menit setelah perubahan disimpan.
- Dosen baru ditampilkan maksimal 1 menit setelah sinkronisasi.
- Tidak ada perubahan data yang hilang.
- Modul yang mengalami keterlambatan dapat diperbarui kembali setelah pulih.

### 3.3.2 Mekanisme Sinkronisasi

Modul Pengampuan menyimpan perubahan data aktif dan mencatat event dalam tabel *Transactional Outbox* pada transaksi basis data yang sama.

Relay bertugas membaca data dari tabel outbox setiap 5 detik dan menerbitkannya ke *Event Bus*.

Setiap pelanggan (*event consumer*) memproses event secara idempoten sehingga pengiriman ulang event tidak menyebabkan pembaruan data secara berulang.

Urutan pemrosesan dirancang sebagai berikut:

1. Admin akademik mengajukan pergantian dosen melalui UC-01.
2. Ketua jurusan menyetujui pengajuan melalui UC-02.
3. Modul Pengampuan mengubah data dosen aktif serta menyimpan log audit dan event dalam satu transaksi.
4. Relay membaca dan menerbitkan event ke Event Bus.
5. Modul jadwal, KRS, presensi, nilai, dan hak input nilai menerima event dan memperbarui referensi dosen pengampu.
6. Setiap pelanggan mencatat hasil pemrosesan dan melakukan pengiriman ulang apabila terjadi kegagalan, dengan jeda percobaan ulang maksimal 30 detik.

**Gambar 3.2. Urutan Sinkronisasi Pergantian Dosen**

```mermaid
sequenceDiagram
    actor Admin as Admin Akademik
    actor Ketua as Ketua Jurusan
    participant MA as Modul Pengampuan
    participant DB as Database
    participant Relay as Event Relay
    participant EB as Event Bus
    participant Modul as Modul Jadwal, KRS, Presensi, Nilai

    Admin->>MA: Mengajukan pergantian dosen
    MA->>DB: Menyimpan pengajuan
    Ketua->>MA: Menyetujui pengajuan
    MA->>DB: Update dosen aktif
    MA->>DB: Simpan audit dan outbox
    DB-->>MA: Transaksi berhasil

    Relay->>DB: Membaca outbox
    DB-->>Relay: Event InstructorChanged
    Relay->>EB: Publish event

    EB->>Modul: Mengirim event perubahan
    Modul->>Modul: Memperbarui referensi dosen
    Modul-->>EB: Konfirmasi pemrosesan

    Note over Relay,Modul: Jika gagal, event dicoba kembali
```

Persetujuan ketua jurusan menjadi pemicu perubahan data aktif, pencatatan jejak audit, dan penyebaran informasi kepada seluruh modul terkait.

### 3.3.3 Strategi Cache

**ADR-003: Pembatalan Cache dengan TTL 30 Detik**

Tampilan jadwal dan KRS menggunakan cache untuk mengurangi beban akses langsung ke basis data.

Namun, setiap event `InstructorChanged` akan membatalkan entri cache pada kelas yang mengalami pergantian dosen.

Sebagai mekanisme pengaman, waktu hidup cache (*Time To Live* atau TTL) ditetapkan maksimal 30 detik.

Alternatif tanpa cache tidak dipilih karena berpotensi meningkatkan beban basis data ketika banyak mahasiswa mengakses jadwal secara bersamaan.

Sementara itu, penggunaan cache tanpa mekanisme pembatalan juga tidak dipilih karena informasi dosen lama berpotensi tetap ditampilkan melebihi target waktu yang ditentukan.

Dengan TTL maksimal 30 detik, tampilan yang menggunakan mekanisme cache tersebut memiliki batas kedaluwarsa 30 detik. Target QA-02, yaitu tampilan dosen baru maksimal 1 menit setelah sinkronisasi, dapat dipenuhi secara rancangan apabila pembatalan cache dan mekanisme pembaruan berjalan sesuai desain.

### 3.3.4 Pemulihan Kegagalan

Untuk menangani QA-05, event yang gagal diproses akan dikirim ulang melalui mekanisme *retry*.

Setiap pelanggan menggunakan ID event sebagai kunci identifikasi agar pemrosesan dapat dilakukan secara idempoten.

Apabila suatu modul masih belum tersedia, event tetap dipertahankan dalam antrean untuk diproses kembali setelah modul tersebut pulih.

Umur event yang belum berhasil diproses juga dipantau untuk mengetahui adanya keterlambatan sinkronisasi.

Penerapan bertahap menggunakan adaptor pada modul lama sehingga modul tersebut dapat diarahkan untuk membaca referensi dari Modul Pengampuan tanpa harus menghentikan keseluruhan operasi SIAKAD.

### 3.3.5 Ringkasan Langkah 2–7

**Tabel 3.3. Langkah ADD iterasi 2**

| Langkah | Hasil |
|---|---|
| 2. Tujuan iterasi | Menyebarkan perubahan, menjaga tampilan mutakhir, dan memulihkan kegagalan (QA-01, QA-02, QA-05, UC-03, UC-04, CRN-02, CRN-04) |
| 3. Elemen yang disempurnakan | Modul Pengampuan, *Integration Layer*, dan *cache* |
| 4. Konsep desain | *Transactional Outbox*, konsumen idempoten, *retry*, pembatalan *cache* dengan TTL (Tabel 3.4) |
| 5. Instansiasi | Event Relay (membaca tiap 5 detik), Event Bus, pelanggan per modul, TTL 30 detik, jeda ulang maksimal 30 detik |
| 6. Sketsa dan keputusan | Gambar 3.2, ADR-002, ADR-003 |
| 7. Analisis | Memadai secara rancangan, belum diuji (BAB V) |

**Tabel 3.4. Alternatif per driver iterasi 2**

| Driver | Alternatif dipilih | Alternatif ditolak | Alasan |
|---|---|---|---|
| QA-01 | Penyebaran asinkron melalui event | Pembaruan sinkron semua modul dalam satu proses | Satu modul gagal menghambat seluruh pergantian |
| QA-05, CRN-02 | *Retry* otomatis dan konsumen idempoten | Perbaikan manual oleh operator | Target pemulihan 2 menit sulit dipenuhi |
| QA-02, CRN-04 | Pembatalan *cache* dan TTL 30 detik | TTL saja atau tanpa *cache* | TTL saja menunggu kedaluwarsa; tanpa *cache* menambah beban basis data |

## 3.4 Iterasi 3 — Persetujuan, Keamanan, dan Audit

### 3.4.1 Tujuan dan Stimulus

Iterasi ketiga berfokus pada UC-01 sampai UC-03, QA-03, dan QA-04.

Pengguna yang tidak memiliki hak akses untuk mengubah atau menyetujui pergantian dosen harus ditolak oleh sistem.

Admin akademik memiliki hak untuk mengajukan pergantian dosen, sedangkan ketua jurusan memiliki hak untuk menyetujui atau menolak pengajuan.

Tim TI SIAKAD tidak secara otomatis memiliki kewenangan untuk menyetujui pergantian dosen.

CON-04 mewajibkan setiap pengajuan mendapatkan persetujuan ketua jurusan.

Selain itu, CRN-03 memastikan bahwa pergantian dosen tidak mengubah riwayat presensi dan nilai yang sudah tercatat sebelumnya.

### 3.4.2 RBAC dan Status Pengajuan

**ADR-004: Persetujuan Ketua Jurusan dan RBAC pada Sisi Server**

Rancangan menerapkan *Role-Based Access Control* (RBAC) untuk membatasi hak akses berdasarkan peran pengguna.

Pemeriksaan hak akses dilakukan pada lapisan aplikasi atau sisi server, bukan hanya melalui pembatasan tampilan pada antarmuka pengguna.

Matriks hak akses yang dirancang adalah sebagai berikut:

| Peran | Mengajukan | Menyetujui | Menolak | Melihat Riwayat |
|---|---|---|---|---|
| Admin akademik | Ya | Tidak | Tidak | Ya |
| Ketua jurusan | Tidak | Ya | Ya | Ya |
| Dosen lama / dosen baru | Tidak | Tidak | Tidak | Ya, sesuai data relevan |
| Mahasiswa | Tidak | Tidak | Tidak | Hanya dosen aktif |
| Tim TI SIAKAD | Tidak | Tidak | Tidak | Ya, untuk kebutuhan operasional |

Setiap pengajuan pergantian dosen menggunakan alur status:

`Draf → Menunggu Persetujuan → Disetujui / Ditolak`

Status **Disetujui** menjadi satu-satunya status yang dapat memicu perubahan data dosen aktif dan penerbitan event sinkronisasi.

Pada saat persetujuan dilakukan, sistem memeriksa apakah pengajuan masih berstatus menunggu persetujuan dan apakah kelas belum memiliki perubahan lain yang sedang diproses.

CRN-05 ditangani dengan menerapkan kendali konkurensi pada status pengajuan dan identitas kelas untuk mencegah perubahan yang saling bertentangan.

### 3.4.3 Audit dan Jejak Historis

**ADR-005: Log Audit Append-Only dalam Transaksi Persetujuan**

Setiap tindakan yang berkaitan dengan pergantian dosen dicatat dalam log audit.

Informasi yang disimpan meliputi:

- Identitas pengguna yang melakukan tindakan.
- Waktu terjadinya tindakan.
- Identitas dosen lama.
- Identitas dosen baru.
- Alasan pergantian dosen.
- Status pengajuan.
- ID pengajuan.

Log audit dirancang menggunakan pendekatan *append-only*, yaitu data hanya dapat ditambahkan dan tidak dapat diperbarui atau dihapus melalui aplikasi.

Penyimpanan log audit dipisahkan dari data dosen pengampu aktif agar riwayat perubahan dapat ditelusuri tanpa mengubah status dosen yang sedang berjalan.

Catatan akademik lama, seperti presensi dan nilai, tetap mempertahankan hubungan dengan dosen yang mengampu pada waktu catatan tersebut dibuat.

Perubahan data aktif dan pencatatan log audit ditempatkan dalam satu transaksi agar keduanya tetap konsisten.

Akses langsung ke basis data juga dibatasi untuk mengurangi kemungkinan mekanisme kontrol aplikasi dilewati.


### 3.4.4 Alternatif Desain yang Dipertimbangkan

Pada iterasi ketiga, terdapat tiga kebutuhan utama yang perlu ditangani, yaitu pembatasan hak akses, pengendalian proses persetujuan, dan pencatatan riwayat perubahan.

Alternatif desain yang dipertimbangkan adalah sebagai berikut.

**Tabel 3.6. Alternatif Desain Iterasi 3**

| Driver | Alternatif yang Dipilih | Alternatif yang Tidak Dipilih | Alasan |
|---|---|---|---|
| QA-03: Keamanan hak akses | RBAC dengan pemeriksaan pada sisi server | Pembatasan akses hanya melalui antarmuka pengguna | Pemeriksaan sisi server lebih tepat untuk mencegah pengguna mengakses fungsi tanpa kewenangan. |
| CON-04: Persetujuan perubahan | Pengajuan oleh admin akademik dan persetujuan ketua jurusan | Admin akademik langsung mengubah dosen tanpa persetujuan | Setiap pergantian dosen harus memperoleh persetujuan ketua jurusan. |
| CRN-03: Riwayat akademik | Mempertahankan riwayat dosen lama pada catatan presensi dan nilai | Mengubah seluruh riwayat mengikuti dosen baru | Perubahan dosen aktif tidak boleh mengubah catatan akademik yang sudah tersimpan. |
| QA-04: Pencatatan perubahan | Log audit dengan pendekatan append-only | Log yang dapat diperbarui atau dihapus melalui aplikasi | Riwayat perubahan perlu dipertahankan agar dapat ditelusuri. |
| CRN-05: Pengajuan bersamaan | Pemeriksaan status pengajuan dan kendali konkurensi berdasarkan kelas | Membiarkan beberapa pengajuan diproses tanpa pemeriksaan | Mencegah dua perubahan dosen pada kelas yang sama saling bertentangan. |

### 3.4.5 Langkah Desain ADD Iterasi 3

Tahapan desain pada iterasi ketiga dilakukan sebagai berikut.

| Langkah ADD | Hasil Desain |
|---|---|
| 2. Menetapkan tujuan iterasi | Memastikan pergantian dosen hanya dilakukan oleh pengguna berwenang, memperoleh persetujuan ketua jurusan, dan tercatat dalam log audit. |
| 3. Memilih elemen arsitektur | Modul Pengampuan, komponen otorisasi, pengelola status pengajuan, database, dan log audit. |
| 4. Menentukan konsep desain | RBAC, persetujuan ketua jurusan, kendali konkurensi, dan log audit append-only. |
| 5. Melakukan instansiasi | Admin akademik mengajukan perubahan, ketua jurusan menyetujui atau menolak, kemudian sistem menyimpan perubahan dan catatan audit. |
| 6. Membuat sketsa dan mencatat keputusan | Menggunakan matriks hak akses, alur status pengajuan, serta keputusan ADR-004 dan ADR-005. |
| 7. Melakukan analisis | Rancangan mendukung pembatasan hak akses dan pencatatan perubahan. Pengujian aktual masih diperlukan untuk memastikan target kualitas tercapai. |

### 3.4.6 Hasil Iterasi 3

Hasil iterasi ketiga adalah rancangan mekanisme keamanan dan akuntabilitas pada proses pergantian dosen pengampu. Admin akademik hanya dapat mengajukan perubahan, sedangkan keputusan persetujuan atau penolakan dilakukan oleh ketua jurusan.

Setiap tindakan dicatat dalam log audit agar riwayat pergantian dosen dapat ditelusuri. Catatan presensi dan nilai yang telah dibuat sebelumnya tetap mempertahankan riwayat dosen yang terkait.

**Tabel 3.7. Ketercapaian Target Iterasi 3**

| Kebutuhan | Target | Mekanisme Rancangan |
|---|---|---|
| QA-03: Keamanan | 0 perubahan tanpa izin | RBAC dan persetujuan ketua jurusan |
| QA-04: Audit | 100% perubahan tercatat | Log audit append-only |
| CON-04: Persetujuan | Setiap pengajuan memperoleh persetujuan | Alur status pengajuan |
| CRN-03: Riwayat akademik | Riwayat lama tetap terjaga | Pemisahan data dosen aktif dan catatan historis |
| CRN-05: Pengajuan bersamaan | Tidak ada perubahan yang saling bertentangan | Pemeriksaan status dan kendali konkurensi |

Dengan demikian, iterasi ketiga menghasilkan rancangan pengendalian akses, proses persetujuan, dan pencatatan riwayat perubahan. Hasil tersebut menjadi dasar bagi pemetaan komponen pada iterasi keempat.

## 3.5 Iterasi 4 — Deployment, Cloud, dan Penerapan Bertahap

### 3.5.1 Tujuan dan Stimulus

Iterasi keempat berfokus pada pemetaan rancangan ke lingkungan web SIAKAD serta penanganan CON-01, CON-02, QA-05, dan CON-06.

Pemetaan dilakukan agar pengguna tetap mengakses SIAKAD melalui web dan perubahan arsitektur dapat diterapkan secara bertahap tanpa mengganggu periode operasional, khususnya periode KRS.

### 3.5.2 Pemetaan Komponen

Modul Pengampuan, modul lama, event relay, cache, dan log audit dipetakan ke dalam satu lingkungan deployment awal untuk mempertahankan kemudahan pengelolaan sistem *brownfield*.

Konfigurasi infrastruktur yang disarankan meliputi:

1. Layanan aplikasi web menggunakan IaaS atau PaaS yang sudah digunakan oleh SIAKAD.
2. Basis data relasional untuk menyimpan data dosen aktif, outbox, dan log audit.
3. Cache terkelola atau cache internal dengan TTL.
4. Broker pesan atau layanan antrean sebagai Event Bus.
5. Sistem pemantauan untuk mengawasi umur outbox, kegagalan pelanggan, dan waktu sinkronisasi.

Pemilihan IaaS atau PaaS harus disesuaikan dengan kapasitas infrastruktur dan kebijakan tim TI SIAKAD.

Pengujian keamanan sistem kampus secara menyeluruh dan integrasi dengan sistem eksternal tidak termasuk dalam ruang lingkup rancangan ini.

**Gambar 3.3. Pemetaan Deployment Bertahap**

```mermaid
flowchart TB
    U["Pengguna SIAKAD<br/>Admin, Ketua Jurusan, Dosen, Mahasiswa"]

    subgraph APP["Application Layer - Web SIAKAD"]
        UI["Antarmuka Web"]
        MA["Modul Pengampuan"]
        MJ["Modul Jadwal"]
        MK["Modul KRS"]
        MP["Modul Presensi"]
        MN["Modul Nilai"]
        HR["Hak Input Nilai"]
    end

    subgraph INT["Integration Layer"]
        OUT["Transactional Outbox"]
        REL["Event Relay"]
        BUS["Event Bus"]
        CACHE["Cache"]
    end

    subgraph DATA["Data Layer"]
        DB[("Database Relasional")]
        AUD[("Log Audit")]
    end

    U --> UI
    UI --> MA

    MA --> DB
    MA --> OUT
    MA --> AUD

    OUT --> REL
    REL --> BUS

    BUS --> MJ
    BUS --> MK
    BUS --> MP
    BUS --> MN
    BUS --> HR

    MJ --> CACHE
    MK --> CACHE
    CACHE --> DB
```

### 3.5.3 Strategi Penerapan

Penerapan dimulai dengan menjadikan Modul Pengampuan sebagai sumber data aktif, kemudian dilanjutkan dengan pemasangan adaptor pada modul lama yang masih menyimpan salinan data dosen.

Modul lama tidak harus diubah secara bersamaan selama masih dapat menerima event atau membaca API dari Modul Pengampuan.

Tahapan penerapan yang dirancang adalah:

1. Mengaktifkan penyimpanan data dan audit pengajuan pada lingkungan pengujian.
2. Menggunakan Modul Pengampuan sebagai sumber data untuk satu kelas atau satu jurusan terlebih dahulu.
3. Mengaktifkan relay dan memantau umur event serta kegagalan pelanggan.
4. Menghubungkan modul jadwal, KRS, presensi, nilai, dan hak input nilai.
5. Memperluas penerapan setelah konsistensi data dan target waktu memenuhi hasil pengujian rancangan.

Strategi tersebut bertujuan mengurangi gangguan terhadap operasional SIAKAD.

Namun, selama masa transisi masih terdapat kemungkinan modul lama menyimpan salinan data dosen. Oleh karena itu, adaptor harus dipantau agar salinan data lama tidak kembali menjadi sumber kebenaran utama.

## 3.6 Matriks Pelacakan Keputusan

**Tabel 3.5. Pelacakan Driver, Iterasi, dan Keputusan Arsitektur**

| Driver | Masukan BAB I/II | Iterasi | Keputusan | Mekanisme Rancangan | Verifikasi |
|---|---|---|---|---|---|
| QA-01 | Konsistensi maksimal 2 menit, tidak ada data berbeda | 1–2 | ADR-001, ADR-002 | Sumber tunggal dan outbox | Membandingkan data dosen pada seluruh modul |
| QA-05 | Tidak ada perubahan hilang, pemulihan maksimal 2 menit | 1–2, 4 | ADR-002 | Relay, retry, dan konsumen idempoten | Mematikan satu pelanggan kemudian memulihkannya |
| QA-03 | Tidak ada perubahan tanpa izin | 3 | ADR-004 | RBAC dan persetujuan ketua jurusan | Menguji matriks hak akses |
| QA-04 | 100% tindakan tercatat | 3 | ADR-005 | Log append-only dalam transaksi | Mencocokkan tindakan pengujian dengan entri audit |
| QA-02 | Dosen baru terlihat maksimal 1 menit | 2 | ADR-003 | Pembatalan cache dan TTL 30 detik | Mengukur waktu tampilan setelah sinkronisasi |
| QA-06 | Modul lama tidak perlu diubah secara keseluruhan | 1–2 | ADR-001, ADR-002 | Batas modul dan Publish-Subscribe | Meninjau proses penambahan pelanggan |
| UC-01–UC-03 | Pengajuan, persetujuan, dan sinkronisasi | 1–3 | ADR-002, ADR-004, ADR-005 | Alur status, event, dan audit | Pengujian use case end-to-end |
| UC-04–UC-05 | Tampilan terbaru dan riwayat | 2–3 | ADR-003, ADR-005 | Cache dan penyimpanan riwayat | Membuka tampilan dan menelusuri riwayat |
| CON-01 | SIAKAD sudah beroperasi | 1, 4 | ADR-001 dan penerapan bertahap | Adaptor dan rollout bertahap | Pengujian pada subset kelas atau jurusan |
| CON-02 | Akses pengguna melalui web | 2, 4 | ADR-003 | Cache dan tampilan web | Pengujian halaman jadwal dan KRS |
| CON-04 | Persetujuan ketua jurusan | 3 | ADR-004 | Status Menunggu Persetujuan dan Disetujui | Pengujian alur persetujuan |
| CRN-01 | Sumber kebenaran data dosen | 1 | ADR-001 | Modul Pengampuan | Inventarisasi pemilik dan salinan data |
| CRN-02 | Penanganan kegagalan sebagian | 2 | ADR-002 | Outbox, retry, dan pelanggan idempoten | Pengujian kegagalan modul tujuan |

## 3.7 Ringkasan Keputusan dan Trade-Off

Keputusan arsitektur yang dihasilkan melalui empat iterasi ADD berfokus pada peningkatan konsistensi data, keamanan perubahan, akuntabilitas, dan kemampuan pemulihan sistem.

Keputusan utama yang ditetapkan meliputi:

1. **Modular Layered Architecture:** Membagi sistem ke dalam lapisan dengan tanggung jawab yang jelas.
2. **Single Source of Truth:** Menjadikan Modul Pengampuan sebagai pemilik utama data dosen pengampu.
3. **Transactional Outbox dan Publish-Subscribe:** Menyebarkan perubahan secara konsisten ke modul lain.
4. **Cache Invalidation dan TTL 30 Detik:** Menjaga kemutakhiran informasi dosen pada tampilan pengguna.
5. **RBAC dan Persetujuan Ketua Jurusan:** Membatasi perubahan berdasarkan kewenangan pengguna.
6. **Append-Only Audit Log:** Menyimpan seluruh riwayat tindakan pergantian dosen.
7. **Deployment Bertahap:** Mengurangi risiko gangguan terhadap sistem SIAKAD yang sudah beroperasi.

Setiap keputusan memiliki konsekuensi atau *trade-off*.

Penggunaan Modul Pengampuan sebagai sumber tunggal meningkatkan konsistensi data, tetapi juga meningkatkan ketergantungan terhadap modul tersebut.

Penerapan Event Bus dan Transactional Outbox meningkatkan kemampuan pemulihan ketika terjadi kegagalan, tetapi menambah komponen yang harus dikelola dan dipantau.

Penggunaan cache dapat mengurangi beban basis data, tetapi membutuhkan mekanisme pembatalan cache agar informasi yang ditampilkan tetap terbaru.

Sementara itu, penerapan RBAC dan log audit meningkatkan keamanan serta akuntabilitas, tetapi memerlukan pengelolaan hak akses dan penyimpanan riwayat yang konsisten.

Seluruh keputusan tersebut masih merupakan rancangan arsitektur dan belum menjadi bukti kinerja aktual. Pembuktian keberhasilan memerlukan prototipe atau akses terhadap arsitektur SIAKAD yang saat ini belum tersedia.

Hasil verifikasi selanjutnya akan dibandingkan dengan skenario kualitas pada BAB II dan dilaporkan pada BAB V.

## Referensi

[1] Universitas Muslim Indonesia, "SIAKAD UMI." [Online]. Available: https://siakad.umi.ac.id

[2] H. Cervantes and R. Kazman, *Designing Software Architectures: A Practical Approach*. Boston, MA, USA: Addison-Wesley, 2016.
