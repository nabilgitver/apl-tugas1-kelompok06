# ADR-002: Sinkronisasi Perubahan Berbasis Event

- **Status:** Diusulkan
- **Tanggal:** 27-12-2026
- **Pengambil keputusan:** Agim

## Context

Setelah pergantian dosen pengampu disetujui, informasi dosen baru perlu disebarkan ke modul akademik terkait, seperti modul jadwal, KRS, presensi, nilai, dan hak input nilai.

Jika Modul Pengampuan memperbarui seluruh modul secara langsung dalam satu proses, kegagalan pada salah satu modul dapat menghambat proses perubahan secara keseluruhan. Selain itu, perubahan data dapat berhasil disimpan tetapi informasi event gagal dikirim apabila terjadi gangguan setelah transaksi basis data selesai.

Permasalahan tersebut berkaitan dengan QA-05 yang menargetkan tidak adanya perubahan yang hilang dan pemulihan sinkronisasi maksimal 2 menit. QA-06 juga mengharuskan penambahan modul baru tanpa perlu mengubah keseluruhan logika pergantian dosen.

Terdapat dua alternatif yang dipertimbangkan:

1. **Sinkronisasi langsung antarmodul.** Modul Pengampuan memanggil setiap modul tujuan untuk memperbarui data dosen pengampu setelah persetujuan.
2. **Sinkronisasi berbasis event.** Modul Pengampuan menyimpan event dalam Transactional Outbox, kemudian Event Relay menerbitkannya ke Event Bus menggunakan pola Publish-Subscribe.

Alternatif pertama tidak dipilih karena menimbulkan ketergantungan langsung antarmodul. Kegagalan satu modul juga dapat memengaruhi proses komunikasi dengan modul lainnya.

## Decision

Kami akan menggunakan mekanisme sinkronisasi berbasis event dengan pola *Publish-Subscribe* dan dukungan *Transactional Outbox*.

Ketika pergantian dosen disetujui, sistem akan memperbarui data dosen pengampu aktif dan menyimpan event `InstructorChanged` ke dalam tabel Transactional Outbox pada transaksi basis data yang sama.

Event Relay bertugas membaca event yang belum diterbitkan setiap 5 detik, kemudian mengirimkannya ke Event Bus. Modul akademik yang berlangganan event tersebut akan menerima dan memproses perubahan sesuai tanggung jawab masing-masing.

Setiap modul pelanggan menggunakan identitas event (`eventId`) untuk memastikan pemrosesan bersifat idempoten. Jika terjadi kegagalan sementara, sistem melakukan pengiriman ulang dengan jeda percobaan maksimal 30 detik.

## Consequences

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

## Compliance

Keputusan ini dipastikan melalui beberapa mekanisme berikut:

1. Menyimpan perubahan data dosen aktif dan event `InstructorChanged` dalam satu transaksi basis data.
2. Memastikan Event Relay membaca Outbox setiap 5 detik.
3. Memastikan event diterbitkan melalui Event Bus kepada modul yang berlangganan.
4. Memastikan setiap modul pelanggan memeriksa `eventId` agar pemrosesan bersifat idempoten.
5. Menerapkan pengiriman ulang dengan jeda percobaan maksimal 30 detik ketika terjadi kegagalan sementara.
6. Memantau umur event yang belum berhasil diproses dan status pemrosesan setiap modul pelanggan.

Verifikasi dilakukan melalui pengujian skenario perubahan dosen, kegagalan modul pelanggan, pengiriman ulang event, dan penambahan pelanggan baru. Target QA-05 dan QA-06 masih perlu dibuktikan melalui pengujian pada lingkungan sistem.
