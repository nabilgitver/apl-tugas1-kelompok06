# BAB IV. DESAIN, DIAGRAM, DAN VIEWS

## 4.1 Ikhtisar Struktur dan Views

Rancangan didokumentasikan dengan pemetaan 4+1 *views*. Nama elemen, antarmuka, dan status dijaga sama pada seluruh diagram. Notasi mengikuti UML 2.5.1.

**Tabel 4.1.1. Pemetaan 4+1 views**

| View | Diagram | Fokus | Driver utama |
|---|---|---|---|
| Scenario (+1) | Use case | Aktor, batas sistem, dan fungsi utama | UC-01 sampai UC-06 |
| Logical | Class | Kelas, atribut, operasi, dan relasi | QA-01, QA-04, QA-06, CRN-01 |
| Process | Sequence | Urutan interaksi pergantian dosen | QA-01, QA-05 |
| Development | Component dan package | Komponen dan antarmuka | QA-06, CRN-08 |
| Physical | Deployment | Penempatan komponen pada node | CON-01, CRN-06 |

### 4.1.1 Scenario View: Use Case Diagram

Use case diagram menunjukkan fungsi subsistem *Academic Management* dari sudut pandang aktor. Batas sistem adalah subsistem itu sendiri. Aktor di luar batas adalah admin akademik, ketua jurusan, tim TI SIAKAD, mahasiswa, dan dosen pengampu baru. UC-01 sampai UC-05 mengikuti Tabel 2.1. UC-06 (pemeriksaan hak akses) ditambahkan agar penerapan RBAC (ADR-004) tampak pada diagram.

![Use Case Diagram](../diagram/usecase.png)

**Gambar 4.7. Use Case Diagram Subsistem Academic Management**

**Tabel 4.1.2. Use case, aktor, dan relasi**

| ID | Use case | Aktor | Relasi | Driver |
|---|---|---|---|---|
| UC-01 | Mengajukan pergantian dosen | Admin akademik | «include» UC-06 | QA-03, QA-04 |
| UC-02 | Menyetujui atau menolak pergantian | Ketua jurusan | «include» UC-06 | QA-01, QA-03, CRN-05 |
| UC-03 | Menyinkronkan data dosen | Sistem (tanpa aktor manusia) | «extend» UC-02, kondisi: pengajuan disetujui | QA-01, QA-05, CRN-02 |
| UC-04 | Melihat data dosen terbaru | Mahasiswa, dosen pengampu baru | Tidak ada | QA-02, CRN-04 |
| UC-05 | Menelusuri riwayat pergantian | Ketua jurusan, tim TI SIAKAD | «include» UC-06 | QA-04, CRN-03, CRN-07 |
| UC-06 | Memeriksa hak akses (RBAC) | Disertakan oleh UC-01, UC-02, UC-05 | Tidak ada | QA-03, CON-04 |

UC-03 digambar sebagai *extend* karena penyebaran perubahan hanya terjadi bila ketua jurusan menyetujui, dan dijalankan sistem melalui Event Relay. UC-04 hanya membaca dosen aktif sehingga tidak menyertakan UC-06.

**Skenario utama (UC-01 sampai UC-04):**

1. Admin akademik memilih kelas, dosen pengganti, dan alasan (UC-01). Sistem memeriksa hak akses (UC-06) dan menyimpan pengajuan berstatus Menunggu Persetujuan.
2. Ketua jurusan membuka pengajuan, lalu menyetujuinya (UC-02). Sistem memeriksa peran ketua jurusan (UC-06).
3. Dosen aktif, log audit, dan *outbox* disimpan dalam satu transaksi.
4. Sistem menyebarkan event `InstructorChanged` ke modul jadwal, KRS, presensi, nilai, dan hak input nilai (UC-03).
5. Mahasiswa dan dosen pengampu baru membuka SIAKAD dan melihat dosen yang baru (UC-04).

**Skenario alternatif:** bila ketua jurusan menolak, status menjadi Ditolak dan data dosen aktif tidak berubah. Urutan interaksi rinci ada pada Gambar 4.6.

### 4.1.2 Logical View: Class Diagram

Class diagram menggambarkan struktur kelas pada lapisan aplikasi, domain, data, dan integrasi. Nama kelas sama dengan Gambar 4.3 (*Observer*) dan Gambar 4.4 (*State*). Kelas modul lama dan *adapter* (Gambar 4.5) serta kelas presensi dan nilai milik modul masing-masing tidak digambar ulang. Karena struktur internal SIAKAD tidak dapat diamati (CON-03), kelas pada diagram adalah **rancangan usulan**, bukan salinan struktur SIAKAD saat ini.

```mermaid
classDiagram
    direction LR
    class Pengguna {
        -penggunaId
        -nama
        -peran : Peran
    }
    class Peran {
        <<enumeration>>
        AdminAkademik
        KetuaJurusan
        Dosen
        Mahasiswa
        TimTI
    }
    class Dosen {
        -dosenId
        -nama
    }
    class KelasKuliah {
        -kelasId
        -kodeMataKuliah
        -semester
        -dosenAktifId
        +ambilDosenAktif() Dosen
    }
    class PengajuanPergantian {
        -pengajuanId
        -kelasId
        -dosenLamaId
        -dosenBaruId
        -alasan
        -versi
        -status : StatusPengajuan
        +ajukan(pengguna)
        +setujui(pengguna)
        +tolak(pengguna, alasan)
    }
    class StatusPengajuan {
        <<interface>>
        +ajukan(pengajuan, pengguna)
        +setujui(pengajuan, pengguna)
        +tolak(pengajuan, pengguna, alasan)
    }
    class LogAudit {
        -logId
        -waktu
        -penggunaId
        -pengajuanId
        -dosenLamaId
        -dosenBaruId
        -alasan
        -statusPengajuan
        +tambah(entri)
        +cariRiwayat(kelasId)
    }
    class OutboxEvent {
        -eventId
        -waktuDibuat
        -diterbitkan : boolean
        +tandaiTerbit()
    }
    class InstructorChanged {
        -eventId
        -kelasId
        -dosenLamaId
        -dosenBaruId
        -waktu
    }
    class PengampuanService {
        +ajukanPergantian(pengguna, kelasId, dosenBaruId, alasan)
        +putuskanPengajuan(pengguna, pengajuanId, setuju, alasan)
        +lihatDosenAktif(kelasId) Dosen
        +telusuriRiwayat(pengguna, kelasId)
    }
    class AuthorizationService {
        +periksaHak(pengguna, operasi) boolean
    }
    class EventRelay {
        +terbitkanEventTertunda()
    }
    class EventBus {
        +subscribe(pelanggan)
        +publish(event)
    }
    class InstructorChangedSubscriber {
        <<interface>>
        +handle(event)
    }

    PengampuanService ..> AuthorizationService : memeriksa hak
    PengampuanService ..> PengajuanPergantian : mengelola
    PengampuanService ..> KelasKuliah : membaca dosen aktif
    PengampuanService ..> LogAudit : mencatat
    PengampuanService ..> OutboxEvent : menyimpan event
    Pengguna --> Peran
    KelasKuliah "0..*" --> "1" Dosen : dosen aktif
    PengajuanPergantian "0..*" --> "1" KelasKuliah : untuk kelas
    PengajuanPergantian "0..*" --> "1" Dosen : dosenLama dan dosenBaru
    PengajuanPergantian o-- "1" StatusPengajuan
    LogAudit "0..*" --> "1" PengajuanPergantian : mencatat
    LogAudit "0..*" --> "1" Pengguna : dilakukan oleh
    OutboxEvent "1" *-- "1" InstructorChanged : memuat
    EventRelay ..> OutboxEvent : membaca
    EventRelay ..> EventBus : menerbitkan
    EventBus o-- "0..*" InstructorChangedSubscriber
```

**Gambar 4.8. Class Diagram (Logical View)**

**Tabel 4.1.3. Tanggung jawab kelas dan komponen terkait**

| Kelas | Lapisan | Tanggung jawab | Komponen / keputusan |
|---|---|---|---|
| `PengampuanService` | Application | Mengatur alur UC-01, UC-02, UC-04, dan UC-05 | Modul Pengampuan |
| `AuthorizationService` | Application | Memeriksa peran di sisi server | Autentikasi dan RBAC, ADR-004 |
| `KelasKuliah`, `Dosen` | Domain | Menyimpan dosen pengampu aktif sebagai sumber data tunggal | Modul Pengampuan, ADR-001 |
| `PengajuanPergantian`, `StatusPengajuan` | Domain | Aturan status pengajuan | Pola *State* (Gambar 4.4) |
| `Pengguna`, `Peran` | Domain | Identitas dan peran pemanggil | RBAC |
| `LogAudit` | Data | Riwayat perubahan; hanya dapat ditambah | Audit Log, ADR-005 |
| `OutboxEvent`, `InstructorChanged` | Data | Event yang disimpan satu transaksi dengan perubahan | *Transactional Outbox*, ADR-002 |
| `EventRelay`, `EventBus`, `InstructorChangedSubscriber` | Integration | Menerbitkan event dan menjangkau pelanggan | Event Relay, Event Bus (Gambar 4.3) |

**Aturan yang tercermin pada diagram:**

- Hanya `PengampuanService` yang mengubah `KelasKuliah.dosenAktifId`, yaitu pada transaksi persetujuan. Ini menjaga satu sumber data dosen (CRN-01).
- `LogAudit` hanya memiliki operasi `tambah` dan `cariRiwayat`. Tidak ada operasi ubah atau hapus, sesuai pendekatan *append-only* (ADR-005).
- `PengajuanPergantian` menyimpan `versi` untuk menolak perubahan bersamaan pada satu pengajuan (CRN-05).
- Riwayat presensi dan nilai tetap terhubung dengan dosen lama karena kelasnya tidak diubah oleh diagram ini (CRN-03).


## 4.2 Gaya dan Pola Arsitektur

Bagian ini merangkum gaya dan pola arsitektur yang diputuskan pada BAB III, lalu menunjukkan penerapannya pada tingkat kelas melalui tiga pola desain. Gambar di bagian ini terpisah dari *blueprint* arsitektur.

### 4.2.1 Gaya dan pola arsitektur

**Tabel 4.2.1. Gaya dan pola arsitektur**

| Gaya / pola | Penerapan | Driver | Keputusan | *Trade-off* |
|---|---|---|---|---|
| *Modular Layered Architecture* | Lapisan Presentation, Application, Domain, Data, dan Integration | QA-06, CRN-08 | ADR-001 | Batas lapisan jelas, tetapi alur permintaan lebih panjang |
| *Event-Driven* (*Publish-Subscribe* dan *Transactional Outbox*) | Event `InstructorChanged` diterbitkan melalui Event Relay dan Event Bus | QA-01, QA-05, CRN-02 | ADR-002 | Modul longgar, tetapi konsistensi tidak seketika |
| RBAC dan *Audit Trail* | Pemeriksaan peran di sisi server, persetujuan ketua jurusan, log *append-only* | QA-03, QA-04, CON-04 | ADR-004, ADR-005 | Perubahan lebih terkendali, tetapi prosesnya lebih panjang |

Pola tersebut melanjutkan rancangan UTS (U4). Pada rancangan akhir, *Integration Layer* dipisahkan sebagai lapisan tersendiri, Modul Kelas-Dosen menjadi **Modul Pengampuan**, dan event `DosenDiganti` menjadi `InstructorChanged`.

**Gambar 4.2. Gaya Layered dan Event-Driven**

```mermaid
flowchart TB
    P["Presentation Layer<br/>Antarmuka Web SIAKAD"]
    A["Application Layer<br/>Alur use case dan pemeriksaan RBAC"]
    D["Domain Layer<br/>Aturan pengampuan dan status pengajuan"]
    DT[("Data Layer<br/>Dosen aktif, log audit, outbox")]
    subgraph I["Integration Layer"]
        R["Event Relay"]
        B["Event Bus"]
    end
    S["Pelanggan: Jadwal, KRS, Presensi, Nilai,<br/>Hak Input Nilai, pembatal Cache"]

    P --> A --> D --> DT
    R -->|membaca outbox| DT
    R -->|publish InstructorChanged| B
    B -->|subscribe| S
```

Permintaan pengguna mengalir dari atas ke bawah melalui lapisan. Penyebaran perubahan berjalan asinkron: Modul Pengampuan hanya menulis ke *outbox*, Event Relay menerbitkannya, dan setiap pelanggan memprosesnya sendiri.

### 4.2.2 Pemilihan pola desain

**Tabel 4.2.2. Pola desain terpilih**

| Pola desain [8] | Masalah yang diselesaikan | Alternatif | Alasan tidak dipilih | Driver |
|---|---|---|---|---|
| *Observer* | Banyak modul harus bereaksi terhadap satu pergantian dosen | Modul Pengampuan memanggil setiap modul secara langsung | Setiap modul baru mengubah logika pergantian | QA-01, QA-06 |
| *State* | Tindakan yang boleh dilakukan berbeda pada tiap status pengajuan | Percabangan `if/switch` pada satu layanan | Aturan status tersebar dan transisi tidak sah mudah lolos | QA-03, CON-04 |
| *Adapter* | Modul lama memiliki antarmuka dan salinan data sendiri | Menulis ulang semua modul lama sekaligus | Bertentangan dengan penerapan bertahap | CON-01, CRN-06 |

### 4.2.3 Pola desain 1: Observer

`EventBus` berperan sebagai *subject* dan setiap modul penerima sebagai *observer*. Ini bentuk asinkron dari *Observer*, sejalan dengan *Publish-Subscribe* pada ADR-002.

**Gambar 4.3. Diagram Kelas Observer**

```mermaid
classDiagram
    class EventBus {
        -daftarPelanggan
        +subscribe(pelanggan)
        +unsubscribe(pelanggan)
        +publish(event)
    }
    class InstructorChanged {
        +eventId
        +kelasId
        +dosenLamaId
        +dosenBaruId
        +waktu
    }
    class InstructorChangedSubscriber {
        <<interface>>
        +handle(event)
    }
    class JadwalSubscriber {
        +handle(event)
    }
    class KrsSubscriber {
        +handle(event)
    }
    class PresensiSubscriber {
        +handle(event)
    }
    class NilaiSubscriber {
        +handle(event)
    }
    class HakInputNilaiSubscriber {
        +handle(event)
    }
    class CacheInvalidator {
        +handle(event)
    }

    EventBus o-- "0..*" InstructorChangedSubscriber
    EventBus ..> InstructorChanged
    InstructorChangedSubscriber <|.. JadwalSubscriber
    InstructorChangedSubscriber <|.. KrsSubscriber
    InstructorChangedSubscriber <|.. PresensiSubscriber
    InstructorChangedSubscriber <|.. NilaiSubscriber
    InstructorChangedSubscriber <|.. HakInputNilaiSubscriber
    InstructorChangedSubscriber <|.. CacheInvalidator
```

**Aturan penerapan:**

- Setiap pelanggan memeriksa `eventId` sebelum memproses, sehingga pengiriman ulang aman (QA-05).
- Kegagalan satu pelanggan tidak menghentikan pelanggan lain. Event dikirim ulang dengan jeda maksimal 30 detik.
- Pelanggan presensi dan nilai hanya memperbarui referensi untuk kegiatan berikutnya. Catatan lama tetap atas dosen lama (CRN-03).

**Konsekuensi:** modul baru cukup mendaftar sebagai pelanggan, tetapi alur lebih sulit ditelusuri sehingga status tiap pelanggan harus dipantau.

### 4.2.4 Pola desain 2: State

`PengajuanPergantian` menyerahkan perilaku `ajukan`, `setujui`, dan `tolak` kepada objek status. Alurnya mengikuti ADR-004: Draf → Menunggu Persetujuan → Disetujui / Ditolak.

**Gambar 4.4. Diagram Kelas State**

```mermaid
classDiagram
    class PengajuanPergantian {
        -id
        -kelasId
        -dosenLamaId
        -dosenBaruId
        -alasan
        -versi
        -status : StatusPengajuan
        +ajukan(pengguna)
        +setujui(pengguna)
        +tolak(pengguna, alasan)
        +ubahStatus(status)
    }
    class StatusPengajuan {
        <<interface>>
        +ajukan(pengajuan, pengguna)
        +setujui(pengajuan, pengguna)
        +tolak(pengajuan, pengguna, alasan)
    }
    class Draf
    class MenungguPersetujuan
    class Disetujui
    class Ditolak

    PengajuanPergantian o-- "1" StatusPengajuan
    StatusPengajuan <|.. Draf
    StatusPengajuan <|.. MenungguPersetujuan
    StatusPengajuan <|.. Disetujui
    StatusPengajuan <|.. Ditolak
```

**Tabel 4.2.3. Transisi status yang sah**

| Status asal | Operasi | Peran | Status tujuan |
|---|---|---|---|
| Draf | `ajukan` | Admin akademik | Menunggu Persetujuan |
| Menunggu Persetujuan | `setujui` | Ketua jurusan | Disetujui |
| Menunggu Persetujuan | `tolak` | Ketua jurusan | Ditolak |

Operasi di luar tabel ditolak dan dicatat. Pemeriksaan peran dilakukan di sisi server. Atribut `versi` digunakan untuk menolak perubahan bersamaan pada satu pengajuan (CRN-05); pembatasan satu pengajuan aktif per kelas diperiksa di basis data. Saat `setujui` berhasil, dosen aktif, log audit, dan *outbox* disimpan dalam satu transaksi.

**Konsekuensi:** aturan tiap status terpusat di kelasnya, tetapi jumlah kelas bertambah.

### 4.2.5 Pola desain 3: Adapter

Modul lama belum tentu dapat menerima `InstructorChanged`. Adapter menerjemahkan event menjadi operasi yang dikenali modul lama. Karena struktur internal SIAKAD tidak dapat diamati (CON-03), `ModulJadwalLama` dan `perbaruiDosenKelas` adalah **asumsi ilustratif**.

**Gambar 4.5. Diagram Kelas Adapter**

```mermaid
classDiagram
    class InstructorChangedSubscriber {
        <<interface>>
        +handle(event)
    }
    class JadwalLamaAdapter {
        -modulLama : ModulJadwalLama
        +handle(event)
    }
    class ModulJadwalLama {
        +perbaruiDosenKelas(kodeKelas, kodeDosen)
    }

    InstructorChangedSubscriber <|.. JadwalLamaAdapter
    JadwalLamaAdapter --> ModulJadwalLama : menerjemahkan
```

*Target* adalah `InstructorChangedSubscriber`, *adapter* adalah `JadwalLamaAdapter`, dan *adaptee* adalah `ModulJadwalLama`. Pada masa transisi, `JadwalLamaAdapter` menempati posisi `JadwalSubscriber` pada Gambar 4.3. Adapter yang sama dapat dibuat untuk modul KRS, presensi, dan nilai.

**Konsekuensi:** modul lama tidak perlu ditulis ulang, tetapi adapter menambah komponen yang harus dipantau dan salinan data lama tetap ada sampai migrasi selesai.

### Referensi

[8] E. Gamma, R. Helm, R. Johnson, and J. Vlissides, *Design Patterns: Elements of Reusable Object-Oriented Software*. Reading, MA, USA: Addison-Wesley, 1994.

## 4.3 Diagram Perilaku Sistem

### 4.3.1 Sequence Diagram

Sequence Diagram menggambarkan urutan interaksi antara pengguna dan komponen sistem dalam proses pergantian dosen pengampu. Proses dimulai ketika admin akademik mengajukan pergantian dosen, kemudian ketua jurusan melakukan persetujuan atau penolakan. Jika pengajuan disetujui, sistem memperbarui dosen aktif, mencatat perubahan pada log audit, dan menyimpan event `InstructorChanged` ke dalam *Transactional Outbox* untuk diteruskan ke modul akademik terkait.

**Gambar 4.6. Sequence Diagram Pergantian Dosen Pengampu**

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Admin Akademik
    actor Ketua as Ketua Jurusan
    participant UI as Antarmuka SIAKAD
    participant Auth as Autentikasi dan RBAC
    participant Pengampuan as Modul Pengampuan
    participant DB as Database
    participant Audit as Audit Log
    participant Outbox as Transactional Outbox
    participant Relay as Event Relay
    participant Bus as Event Bus
    participant Modul as Modul Akademik

    Admin->>UI: Membuka menu pergantian dosen
    UI->>Auth: Memeriksa hak akses
    Auth-->>UI: Hak akses admin akademik valid

    Admin->>UI: Mengisi data pergantian dosen dan alasan
    UI->>Pengampuan: Mengirim pengajuan
    Pengampuan->>DB: Memeriksa data kelas dan dosen
    DB-->>Pengampuan: Data ditemukan dan valid
    Pengampuan->>DB: Memeriksa pengajuan aktif pada kelas
    DB-->>Pengampuan: Tidak ada konflik pengajuan

    Pengampuan->>DB: Menyimpan pengajuan berstatus Draf
    Pengampuan->>DB: Mengubah status menjadi Menunggu Persetujuan
    Pengampuan->>Audit: Mencatat aktivitas pengajuan
    Pengampuan-->>UI: Pengajuan berhasil dikirim
    UI-->>Admin: Menampilkan status Menunggu Persetujuan

    Ketua->>UI: Membuka daftar pengajuan
    UI->>Auth: Memeriksa hak akses ketua jurusan
    Auth-->>UI: Hak akses ketua jurusan valid
    UI->>Pengampuan: Meminta detail pengajuan
    Pengampuan->>DB: Mengambil data pengajuan
    DB-->>Pengampuan: Mengirim detail pengajuan
    Pengampuan-->>UI: Menampilkan detail pengajuan

    alt Pengajuan disetujui
        Ketua->>UI: Menyetujui pengajuan
        UI->>Pengampuan: Mengirim keputusan persetujuan
        Pengampuan->>Auth: Memvalidasi peran ketua jurusan
        Auth-->>Pengampuan: Hak akses valid
        Pengampuan->>DB: Memeriksa status dan versi pengajuan
        DB-->>Pengampuan: Pengajuan masih menunggu persetujuan

        Note over Pengampuan,Outbox: Perubahan disimpan dalam satu transaksi
        Pengampuan->>DB: Memperbarui status menjadi Disetujui
        Pengampuan->>DB: Memperbarui dosen pengampu aktif
        Pengampuan->>Audit: Mencatat persetujuan dan perubahan
        Pengampuan->>Outbox: Menyimpan event InstructorChanged
        Outbox-->>Pengampuan: Transaksi berhasil disimpan

        Pengampuan-->>UI: Persetujuan berhasil diproses
        UI-->>Ketua: Menampilkan status Disetujui
        UI-->>Admin: Menampilkan informasi pergantian dosen

        Relay->>Outbox: Mengambil event yang belum diterbitkan
        Outbox-->>Relay: Mengirim event InstructorChanged
        Relay->>Bus: Menerbitkan event InstructorChanged
        Bus->>Modul: Mengirim event ke modul pelanggan

        loop Setiap modul pelanggan
            Modul->>Modul: Memeriksa eventId
            Modul->>DB: Memperbarui data terkait
            DB-->>Modul: Status pemrosesan
        end

        Modul-->>Bus: Mengirim hasil pemrosesan
        Bus-->>Relay: Meneruskan status pelanggan
    else Pengajuan ditolak
        Ketua->>UI: Menolak pengajuan dan mengisi alasan
        UI->>Pengampuan: Mengirim keputusan penolakan
        Pengampuan->>Auth: Memvalidasi peran ketua jurusan
        Auth-->>Pengampuan: Hak akses valid
        Pengampuan->>DB: Memeriksa status pengajuan
        DB-->>Pengampuan: Pengajuan masih menunggu persetujuan
        Pengampuan->>DB: Mengubah status menjadi Ditolak
        Pengampuan->>Audit: Mencatat keputusan dan alasan penolakan
        Pengampuan-->>UI: Penolakan berhasil diproses
        UI-->>Ketua: Menampilkan status Ditolak
        UI-->>Admin: Menampilkan informasi penolakan
    end
```

**Penjelasan Sequence Diagram:**

1. Admin akademik membuka menu pergantian dosen dan mengajukan perubahan dengan mengisi data kelas, dosen lama, dosen baru, serta alasan pergantian.
2. Sistem memeriksa hak akses admin akademik melalui mekanisme RBAC, kemudian Modul Pengampuan memvalidasi data kelas, dosen, dan pengajuan aktif.
3. Jika data valid, sistem menyimpan pengajuan dengan status Menunggu Persetujuan dan mencatat aktivitas tersebut pada Audit Log.
4. Ketua jurusan membuka daftar pengajuan. Sistem memeriksa hak akses ketua jurusan sebelum menampilkan detail pengajuan.
5. Jika pengajuan disetujui, sistem memperbarui status pengajuan dan dosen pengampu aktif. Perubahan data, catatan audit, serta event `InstructorChanged` disimpan dalam satu transaksi melalui *Transactional Outbox*.
6. Event Relay mengambil event dari Outbox dan menerbitkannya ke Event Bus. Modul akademik yang berlangganan kemudian memproses event untuk memperbarui data terkait.
7. Setiap modul pelanggan memeriksa `eventId` agar event yang sama tidak diproses berulang. Jika pengajuan ditolak, sistem mengubah status menjadi Ditolak dan mencatat alasan penolakan pada Audit Log.

Diagram ini menunjukkan penerapan RBAC untuk pembatasan hak akses, pola State untuk pengelolaan status pengajuan, *Transactional Outbox* dan *Publish-Subscribe* untuk penyebaran perubahan, serta Audit Trail untuk mencatat aktivitas pergantian dosen. Riwayat presensi dan nilai yang telah tersimpan tetap mempertahankan keterkaitannya dengan dosen sebelumnya.

### 4.3.2 Activity Diagram

Activity Diagram menggambarkan alur aktivitas dalam proses pergantian dosen pengampu berdasarkan hak akses dan status pengajuan. Admin akademik bertugas mengajukan pergantian dosen, sedangkan ketua jurusan bertugas menyetujui atau menolak pengajuan. Perubahan data dosen aktif hanya dilakukan apabila pengajuan telah disetujui.

**Gambar 4.7. Activity Diagram Pergantian Dosen Pengampu**

```mermaid
flowchart TD
    A([Mulai]) --> B[Pengguna membuka menu pergantian dosen]
    B --> C{Memeriksa hak akses RBAC}

    C -->|Tidak memiliki hak akses| D[Menolak akses]
    D --> E([Selesai])

    C -->|Admin akademik| F[Admin mengisi data pergantian dosen dan alasan]
    F --> G[Memvalidasi data kelas dan dosen]
    G --> H{Data valid dan tidak ada pengajuan aktif lain?}

    H -->|Tidak| I[Menampilkan pesan kesalahan]
    I --> F

    H -->|Ya| J[Menyimpan pengajuan berstatus Draf]
    J --> K[Mengajukan pergantian dosen]
    K --> L[Mengubah status menjadi Menunggu Persetujuan]
    L --> M[Mencatat aktivitas pengajuan pada Audit Log]
    M --> N[Menampilkan pengajuan kepada ketua jurusan]

    N --> O[Ketua jurusan membuka detail pengajuan]
    O --> P[Memeriksa hak akses ketua jurusan]
    P --> Q{Hak akses valid?}

    Q -->|Tidak| R[Menolak akses]
    R --> E

    Q -->|Ya| S[Ketua jurusan meninjau pengajuan]
    S --> T{Keputusan ketua jurusan}

    T -->|Ditolak| U[Mengubah status menjadi Ditolak]
    U --> V[Mencatat keputusan dan alasan penolakan pada Audit Log]
    V --> W[Menampilkan status penolakan kepada admin]
    W --> E

    T -->|Disetujui| X[Memeriksa status pengajuan dan kendali konkurensi]
    X --> Y{Pengajuan masih valid dan belum diproses?}

    Y -->|Tidak| Z[Menolak perubahan karena konflik status atau kelas]
    Z --> AA[Mencatat hasil pemeriksaan]
    AA --> E

    Y -->|Ya| AB[Memulai transaksi basis data]
    AB --> AC[Memperbarui dosen pengampu aktif]
    AC --> AD[Mengubah status pengajuan menjadi Disetujui]
    AD --> AE[Menyimpan catatan Audit Log]
    AE --> AF[Menyimpan event InstructorChanged ke Transactional Outbox]
    AF --> AG{Transaksi berhasil?}

    AG -->|Tidak| AH[Membatalkan transaksi]
    AH --> AI[Menampilkan kegagalan pemrosesan]
    AI --> E

    AG -->|Ya| AJ[Transaksi berhasil disimpan]
    AJ --> AK[Event Relay membaca Outbox setiap 5 detik]
    AK --> AL[Menerbitkan event ke Event Bus]
    AL --> AM[Modul pelanggan menerima event]
    AM --> AN[Memeriksa eventId dan memproses event secara idempoten]
    AN --> AO[Memperbarui referensi dosen pada modul terkait]
    AO --> AP{Pemrosesan berhasil?}

    AP -->|Tidak| AQ[Melakukan pengiriman ulang dengan jeda maksimal 30 detik]
    AQ --> AM

    AP -->|Ya| AR[Mencatat hasil pemrosesan pelanggan]
    AR --> AS([Selesai])
```

**Penjelasan Activity Diagram:**

1. Proses dimulai ketika pengguna membuka menu pergantian dosen. Sistem memeriksa hak akses berdasarkan mekanisme RBAC pada sisi server.
2. Jika pengguna merupakan admin akademik, sistem menampilkan formulir pengajuan pergantian dosen. Admin mengisi data kelas, dosen lama, dosen baru, dan alasan pergantian.
3. Sistem memvalidasi data kelas dan dosen serta memeriksa apakah terdapat pengajuan aktif lain pada kelas yang sama. Jika data tidak valid atau terdapat konflik, sistem menampilkan pesan kesalahan.
4. Jika data valid, sistem menyimpan pengajuan dengan status Draf. Setelah admin mengajukan perubahan, status berubah menjadi Menunggu Persetujuan dan aktivitas pengajuan dicatat pada Audit Log.
5. Ketua jurusan membuka dan meninjau detail pengajuan. Sistem kembali memeriksa hak akses untuk memastikan keputusan hanya dilakukan oleh ketua jurusan.
6. Ketua jurusan dapat menyetujui atau menolak pengajuan. Jika ditolak, sistem mengubah status menjadi Ditolak dan mencatat keputusan beserta alasan penolakan pada Audit Log.
7. Jika disetujui, sistem memeriksa kembali status pengajuan dan kendali konkurensi untuk mencegah perubahan yang saling bertentangan.
8. Apabila pemeriksaan berhasil, sistem memperbarui dosen pengampu aktif, mengubah status pengajuan menjadi Disetujui, menyimpan catatan Audit Log, dan mencatat event `InstructorChanged` ke dalam *Transactional Outbox* pada transaksi basis data yang sama.
9. Setelah transaksi berhasil, Event Relay membaca data dari *Transactional Outbox* setiap 5 detik dan menerbitkan event ke Event Bus.
10. Modul jadwal, KRS, presensi, nilai, dan hak input nilai menerima event untuk memperbarui referensi dosen pengampu. Setiap pelanggan memeriksa `eventId` agar pemrosesan bersifat idempoten.
11. Jika pemrosesan pada modul pelanggan mengalami kegagalan, sistem melakukan pengiriman ulang dengan jeda percobaan maksimal 30 detik. Jika berhasil, pelanggan mencatat hasil pemrosesannya.

Activity Diagram ini menunjukkan bahwa perubahan dosen pengampu membutuhkan persetujuan ketua jurusan dan tidak dapat dilakukan hanya berdasarkan pengajuan admin akademik. Mekanisme RBAC membatasi tindakan berdasarkan peran, sedangkan Audit Log mencatat aktivitas perubahan. Penyebaran informasi ke modul akademik dilakukan secara asinkron melalui *Transactional Outbox* dan Event Bus. Catatan presensi dan nilai yang telah tersimpan tetap mempertahankan hubungan dengan dosen yang mengampu pada waktu catatan tersebut dibuat.

### 4.3.3 State Machine Diagram

State Machine Diagram menggambarkan siklus perubahan status pengajuan pergantian dosen pengampu, mulai dari pengajuan dibuat hingga memperoleh keputusan dari ketua jurusan. Diagram ini menunjukkan kondisi yang dapat menyebabkan perubahan status serta tindakan yang dilakukan sistem pada setiap transisi.

**Gambar 4.8. State Machine Diagram Pengajuan Pergantian Dosen Pengampu**

```mermaid
stateDiagram-v2
    [*] --> Draf

    Draf --> MenungguPersetujuan: Admin mengajukan perubahan
    Draf --> Dibatalkan: Admin membatalkan pengajuan

    MenungguPersetujuan --> DalamPemeriksaan: Ketua jurusan membuka pengajuan

    DalamPemeriksaan --> Disetujui: Ketua jurusan menyetujui
    DalamPemeriksaan --> Ditolak: Ketua jurusan menolak
    DalamPemeriksaan --> MenungguPersetujuan: Pemeriksaan belum selesai

    MenungguPersetujuan --> Dibatalkan: Pengajuan dibatalkan sebelum diproses

    Disetujui --> SinkronisasiBerlangsung: Event diterbitkan ke Event Bus
    SinkronisasiBerlangsung --> Selesai: Seluruh modul berhasil diperbarui
    SinkronisasiBerlangsung --> SinkronisasiGagal: Terjadi kegagalan pemrosesan
    SinkronisasiGagal --> SinkronisasiBerlangsung: Pengiriman ulang event
    SinkronisasiGagal --> PerluIntervensi: Batas percobaan ulang tercapai

    Ditolak --> [*]
    Dibatalkan --> [*]
    Selesai --> [*]
    PerluIntervensi --> [*]
```

**Penjelasan State Machine Diagram:**

| Status | Penjelasan |
|---|---|
| Draf | Pengajuan telah dibuat oleh admin akademik, tetapi belum dikirim untuk memperoleh persetujuan. |
| Menunggu Persetujuan | Pengajuan telah dikirim dan menunggu keputusan ketua jurusan. |
| Dalam Pemeriksaan | Ketua jurusan sedang meninjau data dan alasan pergantian dosen. |
| Disetujui | Ketua jurusan telah menyetujui pergantian dosen dan sistem menyimpan perubahan dosen pengampu aktif. |
| Ditolak | Pengajuan ditolak oleh ketua jurusan dan alasan penolakan dicatat dalam Audit Log. |
| Dibatalkan | Pengajuan dibatalkan sebelum memperoleh keputusan persetujuan. |
| Sinkronisasi Berlangsung | Event pergantian dosen sedang diteruskan melalui Event Bus ke modul akademik terkait. |
| Sinkronisasi Gagal | Terdapat satu atau lebih modul yang gagal memproses event sehingga sistem melakukan pengiriman ulang. |
| Perlu Intervensi | Pengiriman ulang telah mencapai batas percobaan dan memerlukan pemeriksaan atau penanganan oleh pihak berwenang. |
| Selesai | Seluruh modul pelanggan berhasil memproses perubahan dosen pengampu. |

**Aturan Transisi Status:**

1. Pengajuan hanya dapat dikirim oleh admin akademik yang memiliki hak akses sesuai RBAC.
2. Pengajuan yang dikirim berubah dari Draf menjadi Menunggu Persetujuan.
3. Ketua jurusan dapat membuka pengajuan untuk melakukan pemeriksaan sebelum memberikan keputusan.
4. Pengajuan hanya dapat berubah menjadi Disetujui atau Ditolak berdasarkan keputusan ketua jurusan.
5. Ketika pengajuan disetujui, sistem memperbarui dosen pengampu aktif dan menyimpan event `InstructorChanged` ke dalam *Transactional Outbox*.
6. Status Sinkronisasi Berlangsung menunjukkan bahwa event sedang diproses oleh modul akademik terkait.
7. Jika terdapat kegagalan pemrosesan, sistem melakukan pengiriman ulang. Jika batas percobaan tercapai, status berubah menjadi Perlu Intervensi.
8. Status Selesai diberikan setelah seluruh modul pelanggan berhasil memproses perubahan.

State Machine Diagram ini memastikan bahwa setiap pengajuan pergantian dosen memiliki siklus status yang jelas. Pengelolaan status mencegah perubahan dilakukan tanpa persetujuan dan membantu sistem memantau proses sinkronisasi antarmodul. Dengan demikian, perubahan dosen pengampu dapat ditelusuri dari tahap pengajuan hingga seluruh modul akademik selesai diperbarui.
