# Lampiran C. Pembagian Tugas dan Bukti Kontribusi (Final Project)

Satu baris mewakili satu item pekerjaan dengan keluaran terukur. Status dipilih tepat satu: **Selesai**, **Tunda**, atau **Gagal**, dan tidak boleh kosong pada laporan final.

- **Selesai** = target keluaran tercapai dan ada bukti.
- **Tunda** = belum tuntas, masih dapat dilanjutkan.
- **Gagal** = target tidak tercapai pada batas waktu atau tidak dapat diteruskan.

Bukti berupa nomor gambar atau bagian laporan, tautan berkas, atau tautan commit atas akun sendiri. Untuk Tunda atau Gagal, tulis alasan, tindak lanjut, dan target penyelesaian baru. Koordinator: Nabil.

Tanggal pembaruan terakhir: 18 Desember 2026

| ID | Item / topik | PIC | Status | Bukti / keluaran | Alasan / tindak lanjut |
|---|---|---|---|---|---|
| T01 | Struktur repo (`/adr`, `/diagram`, `/bukti`), README peta berkas, rekap status | Nabil | Selesai | Struktur folder di repo | Koordinator |
| T02 | BAB I: latar belakang, masalah dan bukti riil (1.1) | Nabil | Selesai | Bagian 1.1 | Ambil dari U1 dan bukti wawancara |
| T03 | BAB I: tujuan desain, jenis proyek, kriteria keberhasilan (1.2) | Nabil | Selesai | Bagian 1.2 | Baru |
| T04 | BAB I: ruang lingkup dan stakeholder power/interest (1.3) | Nabil | Selesai | Bagian 1.3 | Kembangkan dari U1 |
| T05 | BAB II: fungsional utama dan use case terpilih, UC-01 dst (2.1) | Feri | Tunda | Bagian 2.1 | Baru |
| T06 | BAB II: skenario QA enam bagian, QA-01 dst (2.2) | Feri | Tunda | Bagian 2.2 | Ambil dari U2 |
| T07 | BAB II: utility tree, nilai H/M/L, penentuan ASR (H,H) | Feri | Tunda | Gambar utility tree | Baru |
| T08 | BAB II: kendala, CON-01 dst (2.3) | Feri | Tunda | Bagian 2.3 | Baru |
| T09 | BAB II: concern, CRN-01 dst (2.4) | Agim | Selesai | Bagian 2.4 | Baru |
| T10 | BAB II: daftar driver, prioritas dan status awal (2.5) | Feri | Tunda | Bagian 2.5 | Perbarui tiap iterasi |
| T11 | BAB III: peta iterasi 3–4 iterasi (3.1) | Tedsua | Tunda | Bagian 3.1 | Setelah T12–T15 disepakati |
| T12 | BAB III: iterasi 1 (struktur keseluruhan, layered + event-driven), langkah 2–7 | Tedsua | Tunda | Bagian 3.2 iterasi 1 | Minimal 2 alternatif per driver |
| T13 | BAB III: iterasi 2 (Modul Kelas-Dosen dan Event Bus), langkah 2–7 | Tedsua | Tunda | Bagian 3.2 iterasi 2 | Ambil dari taktik U3 |
| T14 | BAB III: iterasi 3 (keamanan, hak akses, audit log), langkah 2–7 | Agim | Selesai | Bagian 3.2 iterasi 3 | Baru |
| T15 | BAB III: iterasi 4 (deployment dan cloud), langkah 2–7 | Marshandy | Tunda | Bagian 3.2 iterasi 4 | Baru |
| T16 | BAB IV: context diagram | Marshandy | Tunda | Gambar 4.1 | Dari diagram U5 |
| T17 | BAB IV: use case diagram (+1 Scenario View) | Nabil | Tunda | Gambar use case | Cocokkan dengan T05 |
| T18 | BAB IV: class diagram (Logical View) | Nabil | Tunda | Gambar class | Dari UML U5 |
| T19 | BAB IV: blueprint arsitektur, component diagram, package diagram | Marshandy | Tunda | Gambar blueprint, component, package | Blueprint dari U5 |
| T20 | BAB IV: sequence diagram | Agim | Selesai | Gambar sequence | Baru |
| T21 | BAB IV: activity diagram | Agim | Selesai | Gambar activity | Baru |
| T22 | BAB IV: state machine diagram | Agim | Selesai | Gambar state machine | Baru |
| T23 | BAB IV: deployment diagram (Physical View) | Marshandy | Tunda | Gambar deployment | Baru |
| T24 | BAB IV: gaya dan pola arsitektur, gambar terpisah dari blueprint (4.2) | Tedsua | Tunda | Gambar gaya/pola | Dari pola U4 |
| T25a | BAB IV: pola desain 1 beserta diagram kelas | Tedsua | Tunda | Gambar kelas pola 1 | Baru |
| T25b | BAB IV: pola desain 2 beserta diagram kelas | Tedsua | Tunda | Gambar kelas pola 2 | Baru |
| T25c | BAB IV: pola desain 3 beserta diagram kelas | Tedsua | Tunda | Gambar kelas pola 3 | Baru |
| T26 | BAB IV: komponen, antarmuka, model cloud IaaS/PaaS/SaaS (4.3) | Marshandy | Tunda | Bagian 4.3 | Baru |
| T27 | BAB V: evaluasi ATAM/SAAM, risiko, sensitivitas, trade-off (5.1) | Feri | Tunda | Bagian 5.1 | Ambil dari U6 |
| T28 | ADR-001 dan ADR kedua (bagian 5.2 dan folder `/adr`) | Agim | Selesai | Berkas di `/adr` | Ambil dari U7 |
| T29 | Matriks pelacakan driver prioritas tinggi (5.3) | Feri | Tunda | Tabel pelacakan | Setelah BAB III–V selesai |
| T30 | BAB VI: kesimpulan (maksimal 1 halaman) | Marshandy | Tunda | BAB VI | Paling akhir |
| T31 | Daftar pustaka IEEE minimal 5, urutan kutipan, cek konsistensi | Marshandy | Tunda | Daftar pustaka | Setelah semua bab selesai |
| T32 | Lampiran A (ADR lengkap) dan Lampiran B (bukti studi kasus, anonim) | Agim | Selesai | Lampiran A, B | Gabung dengan T28 |
| T33 | Lampiran C, cover berlogo UMI, penyatuan PDF, pemeriksaan placeholder | Nabil | Tunda | PDF final | Format Calibri 11, margin 2 cm |

**Rekap per status:** Selesai 0 · Tunda 35 · Gagal 0 · **Total 35**
