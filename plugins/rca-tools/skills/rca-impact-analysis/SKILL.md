---
name: rca-impact-analysis
description: Buat dokumen RCA (Root Cause Analysis) dan Impact Analysis standar tim dari sebuah issue/insiden yang sudah resolved. Gunakan saat engineer minta "buat RCA", "impact analysis", "postmortem", atau "laporan insiden".
---

# RCA & Impact Analysis (standar tim)

Skill ini menghasilkan dokumen RCA dan Impact Analysis dengan struktur, kategori, dan gaya bahasa yang **sama untuk setiap engineer**. Dokumen dipakai internal: engineer mengisinya setelah issue resolved, lalu product manager (PM) memakainya untuk menyusun laporan berkala.

Template lengkap ada di `references/template.md`. Selalu baca file itu sebelum menulis dokumen, dan ikuti strukturnya persis: urutan bagian, judul, nama kolom, dan pilihan kategori tidak boleh diubah.

## Alur kerja

### 1. Kumpulkan informasi issue

Ambil dari apa pun yang diberikan engineer: deskripsi di chat, log, stack trace, tiket (Jira/Linear/GitHub), thread Slack, screenshot grafik monitoring, commit/PR perbaikan. Jika ada connector yang tersedia (issue tracker, Slack, monitoring), gunakan untuk melengkapi data.

Informasi **minimum** yang harus ada sebelum menulis:

- Apa yang terjadi (gejala) dan service/komponen yang terdampak
- Waktu mulai, waktu terdeteksi, waktu resolved (perkiraan boleh)
- Apa yang dilakukan untuk memperbaikinya
- Dugaan penyebab

Jika ada yang belum tersedia, tanyakan **sekali** dalam satu pesan berisi semua pertanyaan yang kurang. Jangan bertanya satu per satu. Jika engineer tidak tahu, lanjutkan dan tandai field itu.

### 2. Analisis

- **Kronologi:** susun urut waktu (WIB, kecuali engineer memakai zona lain; konsisten di seluruh dokumen). Hitung Time to Detect, Time to Mitigate, Time to Resolve dari timestamp, bukan tebakan.
- **5 Whys:** telusuri sampai penyebab di level proses/sistem yang bisa diperbaiki, bukan berhenti di gejala atau kesalahan individu.
- **Klasifikasi:** pilih tepat satu nilai dari daftar kategori standar di bawah untuk setiap field kategori.
- **Dampak:** isi angka dari data yang diberikan. Baris bertanda PM (dampak bisnis) boleh dibiarkan untuk PM.
- **Action items:** setiap action item harus spesifik, terukur, punya jenis (Korektif / Preventif / Deteksi), dan terhubung ke akar penyebab atau faktor kontributor. Minimal satu Preventif.

### 3. Tulis dokumen

- Bahasa Indonesia, kalimat pendek dan faktual.
- **Ringkasan untuk PM (Bagian 2)** wajib dalam bahasa non-teknis: bayangkan pembacanya bukan engineer.
- **Blameless:** tulis "deployment tanpa validasi konfigurasi", bukan "Budi lupa mengecek konfigurasi". Sebut peran/sistem, bukan menyalahkan orang.
- **Jangan mengarang data.** Field yang belum diketahui ditulis `[PERLU DIISI: <apa yang dibutuhkan>]`. Angka estimasi ditandai `(estimasi)` beserta dasarnya.
- Hapus contoh dan teks panduan dari template; yang tersisa hanya isi.
- Bagian opsional (fishbone, evaluasi penanganan, lessons learned, lampiran) boleh dihapus jika tidak relevan, kecuali untuk SEV-1/SEV-2 (sertakan kronologi dan fishbone).
- Status RCA awal selalu `Draft`.

### 4. Format output

- Jika tersedia jenis dokumen Claude (Docs), buat sebagai dokumen dengan judul `RCA <ID issue> - <judul singkat>`.
- Jika tidak (mis. di Claude Code), tulis file Markdown bernama `RCA-<ID issue>-<judul-singkat>.md`.
- Setelah selesai, beri engineer daftar singkat field `[PERLU DIISI]` yang masih kosong, lalu ingatkan bahwa tech lead perlu me-review sebelum status diubah ke Final.

## Kategori standar (wajib dipakai persis)

**Severity**

| Nilai | Kriteria |
| --- | --- |
| SEV-1 Kritis | Layanan utama mati total, mayoritas pengguna terdampak, atau ada kebocoran data |
| SEV-2 Tinggi | Fitur penting terganggu, sebagian besar pengguna terdampak, workaround terbatas |
| SEV-3 Sedang | Fitur sekunder terganggu, sebagian kecil pengguna terdampak, ada workaround |
| SEV-4 Rendah | Dampak minimal atau kosmetik, tanpa dampak bisnis berarti |

**Kategori issue:** Bug aplikasi · Infrastruktur · Performa · Data · Integrasi / third-party · Keamanan

**Sumber deteksi:** Monitoring / alert · Laporan pelanggan / CS · Tim internal / QA · Lainnya

**Kategori root cause:** Kode / logika · Deployment / perubahan · Konfigurasi · Kapasitas / resource · Dependency eksternal · Data · Proses / human error

**Jenis action item:** Korektif · Preventif · Deteksi

**Prioritas action item:** P1 · P2 · P3

**Status action item:** Belum mulai · Berjalan · Selesai · Diblokir

**Status RCA:** Draft · Review tech lead · Final

Jika sebuah issue tidak cocok dengan kategori mana pun, pilih yang paling dekat dan jelaskan di kolom catatan. Jangan membuat kategori baru.

## Checklist sebelum menyerahkan dokumen

- [ ] Semua field kategori di Bagian 1 terisi dengan nilai dari daftar standar
- [ ] Ringkasan untuk PM bisa dipahami orang non-teknis
- [ ] Durasi dihitung dari timestamp dan konsisten dengan kronologi
- [ ] Akar penyebab sampai level proses/sistem, bukan hanya gejala
- [ ] Tidak ada bahasa yang menyalahkan individu
- [ ] Setiap action item punya jenis, PIC (atau `[PERLU DIISI]`), tenggat, dan terhubung ke penyebab
- [ ] Tidak ada angka yang dikarang
