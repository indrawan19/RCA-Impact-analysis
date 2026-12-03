# RCA-Impact-analysis

Skill Claude untuk membuat dokumen **RCA (Root Cause Analysis)** dan **Impact Analysis** dengan format standar tim.

Setiap engineer yang selesai menangani issue cukup menjalankan skill ini. Hasilnya selalu memakai struktur, kategori, dan gaya bahasa yang sama, sehingga product manager mudah menyusun laporan dari dokumen-dokumen RCA tersebut.

---

## Pilih cara install

| Anda memakai | Cara install |
| --- | --- |
| Claude Code di **aplikasi desktop** (tab Code) atau **VS Code** | [Cara A](#cara-a--claude-code-tanpa-terminal) |
| Claude Code di **terminal** | [Cara B](#cara-b--claude-code-lewat-terminal) |
| **Claude chat** biasa (claude.ai atau aplikasi desktop, bukan Code) | [Cara C](#cara-c--claude-chat-claudeai) |

Install cukup dilakukan **sekali saja**.

---

### Cara A — Claude Code (tanpa terminal)

1. Buka sesi Claude Code (tab **Code** di aplikasi desktop Claude, atau extension Claude di VS Code).
2. Ketik di kotak chat, lalu tekan Enter:
   ```
   /plugin marketplace add indrawan19/RCA-Impact-analysis
   ```
3. Lanjutkan dengan:
   ```
   /plugin install rca-tools@rca-impact-analysis
   ```
4. Ikuti konfirmasi yang muncul. Selesai.

### Cara B — Claude Code lewat terminal

**Prasyarat:** Claude Code sudah ter-install di terminal. Cek dengan `claude --version`. Jika muncul `command not found`, install dulu:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Tutup Terminal, buka jendela baru, lalu jalankan `claude` sekali untuk login.

**Install skill:**

```bash
claude plugin marketplace add indrawan19/RCA-Impact-analysis
claude plugin install rca-tools@rca-impact-analysis
```

### Cara C — Claude chat (claude.ai)

1. Unduh file [`rca-impact-analysis.skill`](./rca-impact-analysis.skill) dari repo ini: klik file tersebut, lalu klik tombol **Download** (ikon ⬇) di kanan atas.
2. Buka Claude, lalu masuk ke **Settings → Capabilities → Skills**.
3. Klik **Upload skill**, lalu pilih file yang sudah diunduh.

> Jika menu Skills tidak muncul, minta admin organisasi untuk mengaktifkannya.

---

## Cek apakah skill sudah ter-install

**Di Claude Code:**

- Ketik `/rca` di kotak chat (jangan tekan Enter). Jika muncul saran `/rca-tools:rca-impact-analysis`, skill sudah ter-install.
- Atau ketik `/plugin`, buka bagian **Installed**, dan pastikan `rca-tools` ada dengan status enabled.
- Atau lewat terminal: `claude plugin list`, lalu pastikan ada `rca-tools@rca-impact-analysis` dengan status `✔ enabled`.

**Di Claude chat:** buka **Settings → Capabilities → Skills** dan pastikan `rca-impact-analysis` ada dan aktif.

---

## Cara pakai

### 1. Jalankan skill

**Di Claude Code**, ketik:

```
/rca-tools:rca-impact-analysis <ceritakan issue-nya>
```

**Di Claude chat**, cukup tulis dengan bahasa biasa:

```
Buatkan RCA untuk issue ini: <ceritakan issue-nya>
```

Di Claude Code, permintaan dengan bahasa biasa seperti "buatkan RCA untuk issue ini" juga akan otomatis memakai skill ini.

### 2. Berikan informasi issue

Semakin lengkap informasinya, semakin sedikit bagian yang perlu dilengkapi manual. Usahakan sertakan:

- Apa yang terjadi dan service/komponen yang terdampak
- Waktu mulai, waktu terdeteksi, dan waktu resolved
- Apa yang dilakukan untuk memperbaikinya
- Dugaan penyebab
- Bahan pendukung: log error, link tiket (Jira/Linear), thread Slack, link PR perbaikan, screenshot grafik monitoring

Jika ada informasi penting yang kurang, Claude akan menanyakannya sekaligus dalam satu pesan.

### Contoh

```
/rca-tools:rca-impact-analysis
Issue INC-2026-041: checkout gagal 09:10–09:55 WIB setelah deploy v3.2.0.
Terdeteksi dari alert error rate jam 09:18. Sekitar 1.200 order gagal.
Rollback ke v3.1.9 jam 09:50, normal kembali 09:55.
Penyebab: query baru ke tabel promo tanpa index, timeout saat traffic tinggi.
Tiket: https://jira.example.com/browse/INC-2026-041
```

### 3. Hasil

- **Claude Code:** file `RCA-<ID issue>-<judul>.md` di folder project.
- **Claude chat:** dokumen RCA di percakapan.

Dokumen berisi 10 bagian: informasi issue, ringkasan untuk PM, kronologi, impact analysis, root cause analysis (5 Whys dan fishbone), evaluasi penanganan, action items, lessons learned, lampiran, dan review.

### 4. Setelah dokumen jadi

1. Lengkapi semua field bertanda `[PERLU DIISI: ...]`. Claude akan memberikan daftarnya.
2. Minta **tech lead** me-review.
3. Setelah disetujui, ubah **Status RCA** dari `Draft` ke `Final`, lalu serahkan ke **PM**.

---

## Aturan yang dijaga skill ini

- **Kategori seragam:** severity, kategori issue, sumber deteksi, dan kategori root cause selalu diambil dari daftar yang sama, sehingga PM bisa merekap tren antar-issue.
- **Tidak mengarang data:** informasi yang tidak diketahui ditandai `[PERLU DIISI]`, dan angka estimasi diberi label `(estimasi)`.
- **Blameless:** fokus pada sistem dan proses, bukan menyalahkan individu.
- **Ringkasan untuk PM** selalu ditulis dalam bahasa non-teknis.

---

## Update skill

Jika skill diperbarui di repo ini:

- **Claude Code:** ketik `/plugin`, buka **Marketplaces**, lalu update `rca-impact-analysis`. Atau lewat terminal: `claude plugin marketplace update rca-impact-analysis`.
- **Claude chat:** unduh ulang `rca-impact-analysis.skill`, lalu upload ulang di Settings.

---

## Untuk maintainer

| File | Isi |
| --- | --- |
| `plugins/rca-tools/skills/rca-impact-analysis/SKILL.md` | Alur kerja dan aturan skill |
| `plugins/rca-tools/skills/rca-impact-analysis/references/template.md` | Template dokumen RCA |
| `plugins/rca-tools/.claude-plugin/plugin.json` | Versi plugin |
| `rca-impact-analysis.skill` | Paket untuk pengguna Claude chat |

Setiap kali mengubah skill:

1. Edit `SKILL.md` dan/atau `template.md`.
2. Naikkan `version` di `plugin.json` (misalnya `1.0.0` → `1.1.0`).
3. Buat ulang file `.skill` dari folder skill:
   ```bash
   cd plugins/rca-tools/skills
   zip -r ../../../rca-impact-analysis.skill rca-impact-analysis
   ```
4. Commit dan push.
