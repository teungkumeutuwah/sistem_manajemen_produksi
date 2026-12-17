# SMP — Sistem Manajemen Produksi
## Paket UI Mockup: Accounting & Finance

Paket ini mengumpulkan mockup visual modul akuntansi dan keuangan SMP untuk produsen tempe Indonesia. Seluruh gambar menggunakan arah visual dashboard web desktop dengan dominasi hijau-putih dan teks berbahasa Indonesia.

## Isi paket

- `assets/` — gambar-gambar mockup UI.
- `MANIFEST.csv` — daftar file, nama modul, deskripsi singkat, dan nama file sumber.
- `README.md` — panduan paket ini.

## Daftar mockup

1. **Aset Tetap & Penyusutan** — `01-aset-tetap-penyusutan.png`  \n   Daftar aset produktif, nilai perolehan, akumulasi penyusutan, dan nilai buku.\n2. **Neraca Saldo (Trial Balance)** — `02-neraca-saldo.png`  \n   Saldo akun debit dan kredit, ringkasan keseimbangan, serta pemeriksaan saldo.\n3. **Ringkasan Akuntansi Empat Panel** — `03-ringkasan-akuntansi-empat-panel.png`  \n   Jurnal umum, HPP per batch, laporan laba rugi, serta piutang dan hutang dalam satu tampilan.\n4. **Financial Consolidation & Multi-Branch** — `04-konsolidasi-multi-cabang.png`  \n   Konsolidasi laporan keuangan dan perbandingan kinerja antar cabang.\n5. **Laporan Arus Kas** — `05-laporan-arus-kas.png`  \n   Arus kas aktivitas operasi, investasi, dan pendanaan.\n6. **Financial Analytics & Business Performance** — `06-financial-analytics.png`  \n   Analisis pendapatan, laba, margin, tren, dan performa bisnis.\n7. **Piutang & Hutang** — `07-piutang-hutang.png`  \n   Daftar piutang pedagang, hutang pemasok, status pembayaran, dan umur tagihan.\n8. **Neraca Keuangan (Balance Sheet)** — `08-neraca-keuangan.png`  \n   Posisi aset, kewajiban, dan ekuitas perusahaan.\n9. **Chart of Accounts (COA)** — `09-chart-of-accounts.png`  \n   Struktur akun, kelompok akun, kode akun, dan pengaturan akun.\n10. **Accounting Intelligence** — `10-accounting-intelligence.png`  \n   Dashboard insight, indikator risiko, dan analisis keuangan berbantuan AI.\n11. **Financial Settings & Accounting Automation** — `11-financial-settings-automation.png`  \n   Pengaturan akuntansi dan pemetaan transaksi operasional ke jurnal otomatis.\n12. **Financial Simulation & What-If Analysis** — `12-financial-simulation-what-if.png`  \n   Simulasi perubahan harga kedelai, harga jual, kapasitas produksi, dan skenario bisnis.\n13. **Financial Period Closing & Audit Trail** — `13-period-closing-audit-trail.png`  \n   Checklist penutupan periode, rekonsiliasi, persetujuan, dan jejak audit.\n14. **Budgeting & Financial Planning** — `14-budgeting-financial-planning.png`  \n   Anggaran, realisasi, proyeksi, target laba, dan kebutuhan modal kerja.\n15. **Financial Approval & Internal Control** — `15-financial-approval-internal-control.png`  \n   Alur persetujuan, pemisahan tugas, dan kontrol transaksi keuangan.\n16. **Manajemen Pajak** — `16-manajemen-pajak.png`  \n   Ringkasan pajak, kewajiban, kalender, dan rekapitulasi pajak.\n17. **AI Financial Control** — `17-ai-financial-control.png`  \n   Analisis anomali, potensi kebocoran, dan rekomendasi pengendalian keuangan.\n18. **Financial Document Management & Digital Archive** — `18-financial-document-archive.png`  \n   Arsip invoice, kuitansi, bukti pembayaran, dokumen pajak, dan dokumen audit.\n19. **Kas & Bank** — `19-kas-bank.png`  \n   Saldo kas dan rekening, transaksi masuk/keluar, transfer, serta rekonsiliasi bank.\n20. **Jurnal Umum** — `20-jurnal-umum.png`  \n   Daftar jurnal, debit-kredit, status posting, dan detail transaksi.\n21. **Master Data & Quality/Compliance** — `21-master-data-quality-compliance.png`  \n   Master produk dan BOM, pemasok dan pelanggan, inspeksi QC, serta kesiapan audit halal/BPOM.\n22. **Laporan Laba Rugi** — `22-laporan-laba-rugi.png`  \n   Pendapatan, HPP, beban, laba kotor, laba bersih, dan tren kinerja.\n23. **Accounting & Finance Overview** — `23-accounting-finance-overview.png`  \n   Tampilan ringkasan modul keuangan dan indikator utama perusahaan.\n
## Cara menggunakan di GitHub

1. Ekstrak ZIP ini ke folder dokumentasi proyek, misalnya `docs/ui-mockups/accounting-finance/`.
2. Commit folder tersebut ke repository GitHub.
3. Tampilkan gambar di README repository menggunakan Markdown, contoh:

```md
![Dashboard Kas & Bank](assets/19-kas-bank.png)
```

Jika gambar dipindahkan ke subfolder lain, sesuaikan path relatifnya.

## Catatan penting

- Gambar-gambar ini adalah **mockup konsep UI**, bukan aplikasi yang sudah berfungsi.
- Angka, nama pemasok/pedagang, status, dan data contoh di dalam gambar bersifat ilustratif.
- Sebelum implementasi, validasi kembali alur akuntansi, Chart of Accounts, pemetaan jurnal otomatis, pajak, dan aturan penutupan periode bersama kebutuhan bisnis serta ketentuan yang berlaku.
- Mockup yang tampak mirip atau mengulang area tertentu tetap disertakan agar riwayat desain yang sudah dibuat tidak hilang. Tim produk dapat memilih versi final saat proses design review.
- Gunakan gambar sebagai referensi visual; jangan menjadikan angka simulasi sebagai data bisnis aktual.

## Saran struktur repository

```text
SMP/
├── README.md
├── docs/
│   └── ui-mockups/
│       └── accounting-finance/
│           ├── README.md
│           ├── MANIFEST.csv
│           └── assets/
│               ├── 01-aset-tetap-penyusutan.png
│               └── ...
└── src/
```
