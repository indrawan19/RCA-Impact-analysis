# RCA-Impact-analysis

Skill Claude Code untuk membuat dokumen RCA (Root Cause Analysis) dan Impact Analysis dengan format standar tim.

## Install (sekali saja)

Jalankan di terminal:

```bash
claude plugin marketplace add <NAMA-AKUN-ATAU-ORG>/RCA-Impact-analysis
claude plugin install rca-tools@rca-impact-analysis
```

## Cara pakai

Buka Claude Code di project mana saja, lalu ketik:

```
/rca-tools:rca-impact-analysis issue INC-2026-041: checkout gagal 09:10–09:55 WIB
setelah deploy v3.2.0, rollback jam 09:50. Log error: ...
```

Atau cukup minta dengan bahasa biasa, misalnya "buatkan RCA untuk issue ini", lalu tempelkan detail issue, log, atau link tiket.

Hasilnya berupa file `RCA-<ID>-<judul>.md`. Lengkapi field bertanda `[PERLU DIISI]`, lalu minta tech lead untuk me-review.

## Untuk maintainer

Template ada di `plugins/rca-tools/skills/rca-impact-analysis/references/template.md`.
Setiap kali mengubah skill, naikkan `version` di `plugins/rca-tools/.claude-plugin/plugin.json`.
