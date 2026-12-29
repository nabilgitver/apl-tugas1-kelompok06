# BAB IV. DESAIN, DIAGRAM, DAN VIEWS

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
