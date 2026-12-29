# ADR-001: Satu Pemilik Data Dosen Pengampu

- **Status:** Diusulkan
- **Tanggal:** 27-12-2026
- **Pengambil keputusan:** Agim  

## Context

Data dosen pengampu digunakan oleh beberapa modul akademik, seperti modul jadwal, KRS, presensi, nilai, dan hak input nilai. Apabila setiap modul menyimpan serta mengelola data dosen secara terpisah, terdapat kemungkinan informasi dosen pengampu tidak sama antar modul.

Permasalahan tersebut berkaitan dengan QA-01 yang menargetkan konsistensi informasi dosen pengampu maksimal 2 menit setelah perubahan dan tidak terdapat perbedaan data antar modul. Selain itu, CRN-01 mengharuskan adanya sumber kebenaran data dosen pengampu yang jelas.

Terdapat dua alternatif yang dipertimbangkan:

1. **Modul Pengampuan sebagai pemilik tunggal data.** Modul lain menggunakan referensi dosen pengampu dari Modul Pengampuan.
2. **Setiap modul memiliki salinan data sendiri.** Perubahan data dosen disebarkan melalui mekanisme sinkronisasi berkala ke seluruh modul.

Alternatif kedua tidak dipilih karena penyimpanan salinan data pada setiap modul dapat menimbulkan perbedaan informasi ketika proses sinkronisasi terlambat atau gagal.

## Decision

Kami akan menetapkan Modul Pengampuan sebagai satu-satunya pemilik utama data dosen pengampu (*Single Source of Truth*).

Modul akademik lain menggunakan identitas atau referensi kelas dan dosen yang dikelola oleh Modul Pengampuan. Perubahan dosen pengampu aktif dilakukan melalui proses pergantian dosen pada modul tersebut setelah memperoleh persetujuan ketua jurusan.

Dengan keputusan ini, Modul Pengampuan menjadi pusat pengelolaan data dosen pengampu, sedangkan modul lain menggunakan informasi yang disebarkan melalui mekanisme integrasi berbasis event.

## Consequences

**Dampak positif:**

- Mengurangi kemungkinan perbedaan informasi dosen pengampu antar modul.
- Memusatkan aturan perubahan dosen pada satu modul.
- Mempermudah penelusuran sumber data dosen pengampu.
- Memudahkan penambahan modul baru karena modul tersebut dapat menggunakan referensi dari sumber data yang sama.

**Dampak negatif dan trade-off:**

- Modul Pengampuan menjadi komponen penting yang memengaruhi ketersediaan informasi dosen pengampu.
- Gangguan pada Modul Pengampuan dapat menghambat proses perubahan data dosen.
- Modul lain tetap membutuhkan mekanisme integrasi agar memperoleh informasi perubahan terbaru.
- Penerapan pada sistem lama membutuhkan penyesuaian terhadap modul yang masih menyimpan salinan data dosen.

## Compliance

Keputusan ini dipastikan melalui beberapa mekanisme berikut:

1. Menetapkan Modul Pengampuan sebagai pemilik utama data dosen pengampu.
2. Memeriksa agar modul akademik lain tidak melakukan perubahan langsung terhadap data dosen pengampu aktif.
3. Menggunakan referensi atau identitas kelas dan dosen yang konsisten pada modul terkait.
4. Memeriksa kesesuaian data dosen setelah proses sinkronisasi.
5. Memantau ketersediaan Modul Pengampuan dan proses penyebaran event.

Verifikasi dilakukan melalui pemeriksaan rancangan integrasi dan pengujian konsistensi data antar modul. Keberhasilan aktual masih memerlukan pengujian pada lingkungan sistem SIAKAD.


