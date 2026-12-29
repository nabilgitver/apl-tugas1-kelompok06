# BAB V. EVALUASI ARSITEKTUR

## 5.1 Evaluasi arsitektur (ATAM/SAAM)

**Tabel 5.1. Rencana evaluasi**

| Aspek | Isian |
|---|---|
| Metode dan alasan | ATAM sederhana [5] untuk menilai risiko dan *trade-off*; SAAM [6] untuk skenario perubahan |
| Ruang lingkup | Pergantian dosen pengampu, QA-01 sampai QA-06 |
| Peserta / tanggal | [ISI: nama atau kode anggota dan tanggal evaluasi] |
| Artefak desain | Utility tree, hasil iterasi ADD, diagram 4+1, ADR-001 sampai ADR-005 |

Rancangan yang dinilai: Modul Pengampuan sebagai pemilik data, persetujuan ketua jurusan, event dengan *transactional outbox*, *cache* bermasa berlaku 30 detik, pemeriksaan hak nilai langsung ke Modul Pengampuan, dan log audit yang hanya dapat ditambah.

### Analisis skenario

**Tabel 5.2. Analisis skenario**

| Skenario | Pendekatan | Sensitivitas / trade-off | Risiko / non-risiko |
|---|---|---|---|
| QA-01 | Sumber tunggal dan *outbox* | T: modul mudah ditambah, konsistensi tidak seketika | Risiko: modul lama menyimpan salinan sendiri |
| QA-02 | Pembatalan *cache*, TTL 30 detik | S: nilai TTL; T: kemutakhiran vs beban basis data | Non-risiko: data usang maksimum 30 detik jika TTL dipatuhi semua lapisan *cache* |
| QA-03 | Persetujuan dan RBAC | T: kendali vs kecepatan perubahan | Risiko: data peran salah; ketua jurusan berhalangan |
| QA-04 | Log dalam transaksi yang sama | T: akuntabilitas vs tambahan penyimpanan | Non-risiko: lewat aplikasi, perubahan batal bila log gagal; risiko: akses langsung ke basis data |
| QA-05 | *Retry* dan konsumen idempoten | S: interval relay dan jeda ulang | Risiko: relay berhenti tanpa terdeteksi |
| QA-06 | *Publish-subscribe* | S: kestabilan format event | Non-risiko: modul baru cukup berlangganan selama format kompatibel |

### Bukti dan hasil per skenario

**Tabel 5.3. Hasil evaluasi**

| ID | Target | Metode & bukti | Hasil / status | Tindak lanjut |
|---|---|---|---|---|
| QA-01 | ≤ 2 menit, 0 beda | Penalaran desain: relay tiap 5 detik | Memadai secara rancangan | Inventarisasi salinan data |
| QA-02 | ≤ 1 menit | Penalaran desain: TTL 30 detik | Memadai secara rancangan | Uji dengan *cache* aktif |
| QA-03 | 0 tanpa izin | Penalaran desain: pemeriksaan peran di server | Memadai bersyarat | Uji matriks peran |
| QA-04 | 100% tercatat | Penalaran desain: satu transaksi | Memadai bersyarat | Batasi akses basis data |
| QA-05 | 0 hilang, ≤ 2 menit | Penalaran desain: *outbox*, jeda ulang ≤ 30 detik | Memadai bersyarat | Pantau umur event |
| QA-06 | 0 modul lama diubah | Penalaran desain: pelanggan event baru | Memadai bersyarat | Tetapkan versi event |

### Skenario perubahan (SAAM)

**Tabel 5.4. Dampak skenario perubahan**

| Perubahan | Komponen terdampak | Dampak |
|---|---|---|
| Menambah modul evaluasi dosen | Pelanggan event baru | Rendah |
| Persetujuan dua tingkat | Alur persetujuan dan RBAC | Sedang |
| Notifikasi surel | Pelanggan event baru | Rendah |
| Satu kelas diampu beberapa dosen | Model data, event, hak nilai, tampilan | Tinggi |

### Keterbatasan dan mitigasi

Evaluasi dilakukan tanpa prototipe, pengukuran, atau akses ke struktur internal SIAKAD. Hasil tidak boleh dibaca sebagai bukti kinerja. Mitigasi risiko: inventarisasi modul lama dan adaptor bertahap, pemantauan relay, pejabat pengganti persetujuan (perlu kebijakan), dan pembatasan akses basis data.

## 5.2 Architecture Decision Record

Architecture Decision Record (ADR) digunakan untuk mendokumentasikan keputusan penting dalam perancangan arsitektur, termasuk konteks permasalahan, alternatif yang dipertimbangkan, keputusan yang dipilih, serta konsekuensinya. Format dokumentasi mengikuti pendekatan Nygard [7].

Keputusan arsitektur utama yang digunakan dalam rancangan pergantian dosen pengampu adalah sebagai berikut.

**Tabel 5.5. Ringkasan ADR**

| Nomor | Judul Keputusan | Status | Ringkasan Keputusan |
|---|---|---|---|
| ADR-001 | Satu Pemilik Data Dosen Pengampu | Diusulkan | Menjadikan Modul Pengampuan sebagai sumber tunggal data dosen pengampu agar informasi antar modul tetap konsisten. |
| ADR-002 | Sinkronisasi Perubahan Berbasis Event | Diusulkan | Menggunakan Transactional Outbox dan pola Publish-Subscribe untuk menyebarkan perubahan dosen ke modul akademik terkait. |

**ADR-001: Satu Pemilik Data Dosen Pengampu**

Modul Pengampuan ditetapkan sebagai pemilik utama data dosen pengampu (*Single Source of Truth*). Modul lain menggunakan referensi dari Modul Pengampuan sehingga tidak memiliki sumber data dosen aktif yang berdiri sendiri. Keputusan ini bertujuan mengurangi perbedaan informasi dosen antar modul. Konsekuensinya, Modul Pengampuan menjadi komponen penting yang harus dijaga ketersediaan dan keandalannya.

**ADR-002: Sinkronisasi Perubahan Berbasis Event**

Perubahan dosen pengampu disebarkan menggunakan pola *Publish-Subscribe* dengan dukungan *Transactional Outbox*. Perubahan data dan pencatatan event disimpan dalam satu transaksi basis data. Event Relay kemudian menerbitkan event ke Event Bus agar modul akademik terkait dapat memperbarui referensi dosen. Keputusan ini mengurangi ketergantungan langsung antarmodul, tetapi membutuhkan pemantauan relay, penanganan pengiriman ulang, dan konsumen yang idempoten.

Dokumentasi lengkap ADR-001 dan ADR-002 disimpan pada folder `/adr`. Seluruh ADR yang digunakan dalam rancangan juga dihimpun pada Lampiran A.

## 5.3 Pelacakan driver ke keputusan

**Tabel 5.6. Matriks pelacakan**

| Driver | Iterasi | Keputusan / ADR | Diagram | Evaluasi / status |
|---|---|---|---|---|
| QA-01 | 1, 2 | ADR-001, ADR-002 | Class, component, sequence | Memadai secara rancangan; belum diuji |
| QA-05 | 2 | ADR-002 | Sequence, activity, deployment | Bersyarat; belum diuji |
| QA-03 | 3 | ADR-004 | Use case, activity, state machine | Bersyarat; belum diuji |
| QA-02 | 2 | ADR-003 | Sequence, deployment | Memadai secara rancangan; belum diuji |
| QA-04 | 3 | ADR-005 | Class, sequence | Bersyarat; belum diuji |

## Referensi

[5] R. Kazman, M. Klein, and P. Clements, "ATAM: Method for architecture evaluation," Softw. Eng. Inst., Pittsburgh, PA, USA, Tech. Rep. CMU/SEI-2000-TR-004, 2000.

[6] R. Kazman, L. Bass, G. Abowd, and M. Webb, "SAAM: A method for analyzing the properties of software architectures," in *Proc. 16th Int. Conf. Softw. Eng.*, 1994, pp. 81–90.

[7] M. Nygard, "Documenting architecture decisions," 2011.
