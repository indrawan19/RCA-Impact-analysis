# RCA [ID issue] - [Judul singkat]

Tanggal dokumen: [YYYY-MM-DD] · Penyusun: [Nama engineer]

## 1. Informasi issue

| Field | Isian |
| --- | --- |
| ID issue | [INC-YYYY-NNN] |
| Judul issue | [Deskripsi singkat, mis. "Gagal login aplikasi mobile"] |
| Severity | [SEV-1 Kritis / SEV-2 Tinggi / SEV-3 Sedang / SEV-4 Rendah] |
| Kategori issue | [salah satu dari daftar standar] |
| Service / komponen | [Nama service, modul, environment] |
| Sumber deteksi | [salah satu dari daftar standar] |
| Kategori root cause | [salah satu dari daftar standar] |
| Waktu mulai | [YYYY-MM-DD HH:MM WIB] |
| Waktu terdeteksi | [YYYY-MM-DD HH:MM WIB] |
| Waktu resolved | [YYYY-MM-DD HH:MM WIB] |
| Total durasi | [X jam Y menit] |
| Engineer PIC | [Nama] |
| Tiket terkait | [Link] |
| Status RCA | Draft |

## 2. Ringkasan untuk PM (bahasa non-teknis)

- **Apa yang terjadi:** [1–2 kalimat]
- **Siapa / apa yang terdampak:** [pengguna, fitur, jumlah, durasi]
- **Penyebabnya:** [penjelasan sederhana]
- **Sudah diperbaiki dengan:** [tindakan yang dilakukan]
- **Pencegahan ke depan:** [action item utama + target selesai]
- **Butuh keputusan / tindakan dari PM atau bisnis?** [Tidak / Ya: apa yang dibutuhkan]

> Contoh: Pada 12 Nov 2026 pukul 09:14–10:52 WIB, sekitar 38% pengguna gagal login karena sertifikat keamanan layanan login kedaluwarsa. Sekitar 42.000 transaksi tertunda. Sertifikat sudah diperbarui manual; ke depan perpanjangan dibuat otomatis dengan peringatan 30 hari sebelum kedaluwarsa.

## 3. Kronologi

Wajib untuk SEV-1/SEV-2. Satu zona waktu untuk seluruh tabel.

| Waktu (WIB) | Kejadian / tindakan | Pelaku / sumber | Bukti |
| --- | --- | --- | --- |
| [HH:MM] | [Pemicu, mis. deployment v2.3.1] | [Peran / sistem] | [Link log / commit] |
| [HH:MM] | [Gejala pertama muncul] | [Monitoring / pengguna] | [Link grafik] |
| [HH:MM] | [Issue terdeteksi] | [Tool alert / CS] | [Link] |
| [HH:MM] | [Penanganan dimulai] | [Peran] | [Link] |
| [HH:MM] | [Mitigasi] | [Peran] | [Link] |
| [HH:MM] | [Layanan pulih / resolved] | [Peran] | [Link] |

| Metrik | Durasi |
| --- | --- |
| Time to Detect (mulai → terdeteksi) | [X menit] |
| Time to Mitigate (terdeteksi → dampak berhenti) | [X menit] |
| Time to Resolve (mulai → resolved) | [X menit] |

## 4. Impact analysis

Engineer mengisi dampak teknis dan pengguna. Baris "PM" dilengkapi PM. Angka estimasi ditandai "(estimasi)" beserta dasarnya.

### 4.1 Rincian dampak

| Dimensi | Metrik | Nilai | Sumber data | Diisi oleh |
| --- | --- | --- | --- | --- |
| Pengguna | Jumlah / % pengguna terdampak | [ ] | [ ] | Engineer |
| Pengguna | Fitur / alur yang terganggu | [ ] | [ ] | Engineer |
| Pengguna | Tiket / keluhan masuk | [ ] | [ ] | Engineer / PM |
| Teknis | Error rate / request gagal | [ ] | [ ] | Engineer |
| Teknis | Transaksi gagal / tertunda | [ ] | [ ] | Engineer |
| Teknis | Data hilang / korup / tidak konsisten | [ ] | [ ] | Engineer |
| Teknis | Service / tim lain yang ikut terdampak | [ ] | [ ] | Engineer |
| SLA / SLO | Target vs aktual availability | [ ] | [ ] | Engineer |
| Tim | Waktu penanganan | [X jam-orang] | [ ] | Engineer |
| Bisnis | Estimasi pendapatan hilang / tertunda | [Rp X] | [ ] | PM |
| Bisnis | Kompensasi / refund / penalti | [Rp X] | [ ] | PM |
| Bisnis | Dampak ke target / roadmap produk | [ ] | [ ] | PM |

### 4.2 Matriks penilaian dampak

Skor 1 (sangat rendah) sampai 5 (sangat tinggi). Tingkat keseluruhan = skor tertinggi.

| Dimensi | Skor (1–5) | Justifikasi singkat |
| --- | --- | --- |
| Pengguna | [ ] | [ ] |
| Teknis / data | [ ] | [ ] |
| SLA / SLO | [ ] | [ ] |
| Bisnis (PM) | [ ] | [ ] |
| **Tingkat dampak keseluruhan** | **[Rendah / Sedang / Tinggi / Kritis]** | [ ] |

Pemetaan skor tertinggi: 1–2 = Rendah, 3 = Sedang, 4 = Tinggi, 5 = Kritis.

### 4.3 Risiko residual

- **Risiko yang masih terbuka:** [ ]
- **Workaround sementara yang masih aktif:** [ ]
- **Sudah dikomunikasikan ke:** [CS, PM, tim terkait; kapan dan lewat apa]

## 5. Root cause analysis

### 5.1 Pernyataan masalah

[Satu kalimat faktual: apa yang salah, di mana, kapan, seberapa besar.]

### 5.2 Analisis 5 Whys

| # | Pertanyaan | Jawaban | Bukti |
| --- | --- | --- | --- |
| 1 | Mengapa [masalah] terjadi? | [ ] | [ ] |
| 2 | Mengapa [jawaban 1] terjadi? | [ ] | [ ] |
| 3 | Mengapa [jawaban 2] terjadi? | [ ] | [ ] |
| 4 | Mengapa [jawaban 3] terjadi? | [ ] | [ ] |
| 5 | Mengapa [jawaban 4] terjadi? | [ ] | [ ] |

### 5.3 Analisis fishbone (opsional; wajib untuk SEV-1/SEV-2)

| Kategori | Kemungkinan penyebab | Terbukti? (Ya/Tidak) |
| --- | --- | --- |
| People | [ ] | [ ] |
| Process | [ ] | [ ] |
| Technology | [ ] | [ ] |
| Environment | [ ] | [ ] |
| Data / input | [ ] | [ ] |
| Monitoring | [ ] | [ ] |

### 5.4 Kesimpulan penyebab

- **Akar penyebab:** [ ]
- **Pemicu langsung:** [ ]
- **Faktor kontributor:** [ ]
- **Mengapa tidak tertangkap lebih awal:** [ ]

### 5.5 Apakah ini issue berulang?

[Ya/Tidak. Jika ya, ID issue sebelumnya dan mengapa action item sebelumnya tidak mencegahnya.]

## 6. Evaluasi penanganan (opsional)

| Aspek | Berjalan baik | Perlu diperbaiki |
| --- | --- | --- |
| Deteksi | [ ] | [ ] |
| Eskalasi | [ ] | [ ] |
| Diagnosis | [ ] | [ ] |
| Mitigasi & pemulihan | [ ] | [ ] |
| Komunikasi | [ ] | [ ] |
| Runbook / dokumentasi | [ ] | [ ] |

## 7. Action items

| # | Tindakan | Jenis | Mengatasi penyebab | PIC | Tenggat | Prioritas | Status | Tiket |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | [ ] | [Korektif / Preventif / Deteksi] | [ ] | [ ] | [YYYY-MM-DD] | [P1/P2/P3] | Belum mulai | [ ] |

## 8. Lessons learned (opsional)

- [ ]

## 9. Lampiran (opsional)

- [Grafik monitoring, potongan log, link thread, diagram arsitektur]

## 10. Review

| Peran | Nama | Tanggal | Catatan |
| --- | --- | --- | --- |
| Engineer penyusun | [ ] | [ ] | [ ] |
| Tech lead (review teknis) | [ ] | [ ] | [ ] |
| Product manager (diterima untuk laporan) | [ ] | [ ] | [ ] |

Checklist sebelum status RCA diubah ke Final:

- [ ] Semua field kategori di Bagian 1 terisi
- [ ] Ringkasan untuk PM bisa dipahami orang non-teknis
- [ ] Angka dampak disertai sumber data atau ditandai estimasi
- [ ] Akar penyebab sampai level proses/sistem, bukan hanya gejala
- [ ] Setiap action item punya PIC, tenggat, dan tiket
