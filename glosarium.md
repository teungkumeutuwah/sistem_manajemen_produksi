<div align="center">

# 📖 S3 — Glosarium & Panduan Istilah

### Satu Bahasa untuk Pemilik, Developer, Desainer, dan Akuntan

![Versi](https://img.shields.io/badge/versi-1.0-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/status-draft-orange?style=for-the-badge)
![Dokumen](https://img.shields.io/badge/dokumen%20terakhir-9%20dari%209-success?style=for-the-badge)
![Tanggal](https://img.shields.io/badge/tanggal-17%20Des%202026-lightgrey?style=for-the-badge)

**Pendamping:** D0 · D1 · D2 · D3 · D4 · D5 · S1 · S2

</div>

---

> [!NOTE]
> **Tujuan:** menjadi acuan istilah untuk tim non-akuntansi, tim pengembang, dan untuk teks UI (tooltip, glosarium, panduan).

## 📑 Daftar Isi

1. [Cara Menggunakan Dokumen Ini](#1--cara-menggunakan-dokumen-ini)
2. [Istilah Bisnis](#2--istilah-bisnis)
3. [Istilah Teknis](#3--istilah-teknis)
4. [Istilah Akuntansi](#4--istilah-akuntansi)
5. [Istilah Pajak](#5--istilah-pajak)
6. [Teks UI (Tooltip, Label, Pesan)](#6--teks-ui-tooltip-label-pesan)
7. [Panduan Singkat untuk Pengguna](#7--panduan-singkat-untuk-pengguna)
8. [Ringkasan untuk Tim](#8--ringkasan-untuk-tim)

---

## 1. 🧭 Cara Menggunakan Dokumen Ini

| Jika Anda... | Baca bagian |
|--------------|-------------|
| 👔 **Pemilik / pengguna** | §2 Istilah Bisnis, §5 Istilah Pajak (versi "manusia") |
| 💻 **Developer** | §3 Istilah Teknis, §4 Istilah Akuntansi |
| 🎨 **Desainer UI** | §6 Teks UI (tooltip, label, pesan) |
| 🧮 **Akuntan / konsultan** | §4 Istilah Akuntansi, §5 Istilah Pajak (versi teknis) |
| 🔍 **Tim riset** | §2 Istilah Bisnis |

> [!TIP]
> **Prinsip:** setiap istilah punya penjelasan **"manusia"** (untuk UI) dan penjelasan **teknis** (untuk tim).

---

## 2. 💼 Istilah Bisnis

| Istilah | Penjelasan "Manusia" | Penjelasan Teknis | Dokumen |
|---------|----------------------|-------------------|---------|
| **Lead** | Calon pelanggan yang belum membeli | Prospek yang belum dikualifikasi | D2 §3.2 |
| **Pipeline** | Daftar calon pelanggan dan tahapannya | Tahapan lead → penawaran → SO | D2 §3.2 |
| **Penawaran (Quotation)** | Harga yang ditawarkan ke calon pelanggan | Dokumen penawaran bernomor, berversi | D2 §3.2 |
| **Sales Order (SO)** | Pesanan pelanggan yang sudah dikonfirmasi | Dokumen pesanan yang mengikat | D2 §3.2 |
| **Surat Jalan** | Dokumen pengantar barang | Dokumen pengiriman | D2 §3.6 |
| **Purchase Order (PO)** | Pesanan ke pemasok | Dokumen pembelian | D2 §3.3 |
| **Purchase Request (PR)** | Permintaan pembelian internal | Dokumen permintaan sebelum PO | D2 §3.3 |
| **Goods Receipt (GRN)** | Barang yang diterima dari pemasok | Dokumen penerimaan barang | D2 §3.3 |
| **Titip Jual (Konsinyasi)** | Barang dititipkan ke penjual, dibayar setelah laku | Barang di pihak ketiga, belum diakui sebagai penjualan | D2 §3.2, D4 §5.1 |
| **Retur** | Barang yang dikembalikan pembeli | Pengembalian barang, koreksi pendapatan | D2 §3.2, D4 §5.1 |
| **Rendemen** | Seberapa banyak tempe yang dihasilkan dari kedelai | Rasio output/input (kg tempe per kg kedelai) | D4 §7 |
| **HPP** | Total biaya membuat satu batch, dibagi jumlah kg | Harga Pokok Produksi/Penjualan | D4 §7 |
| **Margin** | Selisih harga jual dan HPP | (Harga jual − HPP) / Harga jual | D4 §7 |
| **Setoran Harian** | Uang yang disetor pengantar setelah jualan | Kas dalam perjalanan yang disetor | D4 §5.1 |
| **Selisih Setoran** | Uang yang disetor kurang/lebih dari seharusnya | Selisih kas, ke `CASH_DIFF` atau `AR_COURIER` | D4 §5.1 |
| **Limit Kredit** | Batas piutang pelanggan | Batas kredit yang diizinkan | D2 §3.2 |
| **Aging Piutang** | Umur piutang (berapa lama belum dibayar) | Klasifikasi piutang berdasarkan umur | D4 §9 |
| **DSO** | Rata-rata hari penagihan piutang | Days Sales Outstanding | D1 §11 |
| **Baseline** | Kondisi awal sebelum sistem dipakai | Pengukuran awal untuk perbandingan | D1 §11.3 |
| **Pilot** | Pabrik pertama yang mencoba sistem | Implementasi awal di 3–5 pabrik | D1 §10 |
| **Onboarding** | Proses awal memakai sistem | Implementasi, migrasi, pelatihan | D2 §10 |
| **Cut-over** | Perpindahan dari sistem lama ke baru | Titik perpindahan resmi | D2 §10 |
| **Masa Paralel** | Memakai sistem lama dan baru bersamaan | Periode 2–4 minggu sebelum cut-over | D2 §10 |
| **Feature Flag** | Tombol untuk mengaktifkan fitur | Konfigurasi per tenant untuk aktivasi modul | D3 §1.2 |
| **Manifest Modul** | Daftar isi modul | File `module.yaml` yang mendeklarasikan kontrak modul | S2 §8 |
| **Titik Ekstensi** | Tempat modul baru bisa "colok" | Hook/event yang disediakan modul lama | S2 §6 |

---

## 3. ⚙️ Istilah Teknis

| Istilah | Penjelasan "Manusia" | Penjelasan Teknis | Dokumen |
|---------|----------------------|-------------------|---------|
| **Modular Monolith** | Satu aplikasi besar tapi terbagi modul | Aplikasi tunggal dengan boundary modul jelas | D3 §1 |
| **Domain Event** | Kejadian yang diberitahukan ke modul lain | Fakta yang sudah terjadi, dikirim lewat event bus | D3 §3.2, S2 §3 |
| **Outbox Pattern** | Catat dulu, kirim nanti | Event ditulis ke tabel `outbox` dalam transaksi yang sama | D3 §4.2 |
| **Idempotency** | Aman diulang tanpa efek ganda | Operasi yang sama menghasilkan hasil sama | D2 §7 |
| **Service Interface** | Panggilan langsung ke modul lain | Panggilan sinkron yang dideklarasikan | S2 §4 |
| **Read Model** | Data baca yang bisa di-cache | Query baca yang tidak mengubah data | D3 §3.2 |
| **Hook** | Titik ekstensi untuk modul baru | Fungsi yang dipanggil di titik tertentu | S2 §6 |
| **RLS (Row-Level Security)** | Setiap tenant hanya lihat datanya sendiri | Kebijakan PostgreSQL berdasarkan `tenant_id` | D3 §4.3 |
| **Multi-Tenant** | Satu aplikasi untuk banyak perusahaan | Isolasi data lewat `tenant_id` | D3 §4.3 |
| **Append-Only** | Hanya bisa tambah, tidak bisa ubah/hapus | Tabel yang hanya menerima insert | D3 §4.2 |
| **Snapshot** | Salinan saldo pada saat tertentu | Tabel saldo teragregasi | D3 §8 |
| **Advisory Lock** | Kunci sementara untuk mencegah bentrok | Lock PostgreSQL untuk alokasi stok | D3 §4.4 |
| **Optimistic Locking** | Cek versi sebelum update | Kolom `version` untuk mencegah konflik | D3 §4.2 |
| **Pessimistic Locking** | Kunci baris sebelum update | Lock baris database | D3 §4.4 |
| **PWA (Progressive Web App)** | Aplikasi web yang bisa offline | Web app dengan service worker | D3 §1 |
| **Offline Queue** | Antrean data saat tidak ada internet | Data disimpan lokal, disinkron saat online | D3 §10 |
| **Sinkronisasi** | Kirim data offline ke server | Proses mengirim data antrean ke server | D3 §10 |
| **Resolusi Konflik** | Menyelesaikan data yang bentrok | Penanganan konflik saat sinkronisasi | D3 §10 |
| **Feature Flag** | Tombol on/off fitur | Konfigurasi per tenant | D3 §1.2 |
| **CI/CD** | Otomatisasi build dan rilis | Continuous Integration/Deployment | D2 §2 |
| **Static Analysis** | Cek kode otomatis | Analisis kode tanpa menjalankan | D3 §14.3 |
| **Boundary Check** | Cek modul tidak melanggar batas | Validasi modul tidak baca tabel modul lain | D3 §14.3 |
| **Golden Test** | Test yang jadi acuan | Test dengan input dan output yang diharapkan | D4 §5.4 |
| **Schema Test** | Test format event | Validasi payload event terhadap schema | D2 §9 |
| **UAT (User Acceptance Test)** | Uji coba oleh pengguna | Pengujian oleh pengguna sebelum rilis | D2 §9 |
| **E2E (End-to-End)** | Uji alur lengkap | Pengujian alur dari awal sampai akhir | D2 §9 |
| **RPO (Recovery Point Objective)** | Batas data yang boleh hilang | Batas waktu kehilangan data | D3 §10 |
| **RTO (Recovery Time Objective)** | Batas waktu pemulihan | Batas waktu sistem kembali normal | D3 §10 |
| **PITR (Point-in-Time Recovery)** | Pemulihan ke waktu tertentu | Pemulihan database ke titik waktu | D3 §10 |
| **Observabilitas** | Kemampuan memantau sistem | Log, metrik, trace | D3 §9 |
| **Trace ID** | ID unik untuk satu permintaan | ID untuk melacak permintaan lintas modul | D3 §9 |
| **Alert** | Peringatan otomatis | Notifikasi saat ada anomali | D3 §9 |
| **Adapter** | Lapisan penghubung | Interface untuk integrasi eksternal | D3 §11 |
| **Webhook** | Notifikasi dari pihak ketiga | HTTP callback dari sistem eksternal | D2 §7 |
| **Rate Limit** | Batas permintaan | Pembatasan jumlah permintaan | D2 §8 |
| **CSRF/XSS/SQLi** | Serangan web umum | Cross-Site Request Forgery, Cross-Site Scripting, SQL Injection | D2 §8 |
| **RBAC** | Hak akses berdasarkan peran | Role-Based Access Control | D2 §8 |
| **2FA** | Verifikasi dua langkah | Two-Factor Authentication | D2 §8 |
| **Audit Log** | Catatan semua perubahan | Log yang tidak dapat diubah | D2 §8 |
| **Maker-Checker** | Pembuat ≠ penyetuju | Pemisahan tugas | D4 §13 |
| **Secrets Manager** | Penyimpanan rahasia | Penyimpanan kunci/password | D3 §7 |
| **SBOM** | Daftar komponen software | Software Bill of Materials | D3 §7 |

---

## 4. 🧮 Istilah Akuntansi

| Istilah | Penjelasan "Manusia" | Penjelasan Teknis | Dokumen |
|---------|----------------------|-------------------|---------|
| **COA (Chart of Accounts)** | Daftar akun-akun | Bagan akun | D4 §4 |
| **Akun** | Tempat mencatat uang | Akun buku besar | D4 §4 |
| **Debit** | Sisi kiri jurnal | Penambahan aset/beban, pengurangan kewajiban/ekuitas/pendapatan | D4 §5 |
| **Kredit** | Sisi kanan jurnal | Penambahan kewajiban/ekuitas/pendapatan, pengurangan aset/beban | D4 §5 |
| **Jurnal** | Catatan transaksi | Entri jurnal (debit = kredit) | D4 §5 |
| **Buku Besar (GL)** | Kumpulan jurnal per akun | General Ledger | D4 §3 |
| **Neraca** | Laporan posisi keuangan | Balance sheet | D4 §11 |
| **Laba Rugi** | Laporan pendapatan dan beban | Income statement | D4 §11 |
| **Arus Kas** | Laporan uang masuk dan keluar | Cash flow statement | D4 §11 |
| **Laba Kotor** | Pendapatan − HPP | Gross profit | D4 §11 |
| **Laba Bersih** | Laba kotor − beban | Net profit | D4 §11 |
| **HPP** | Total biaya membuat barang | Harga Pokok Penjualan | D4 §7 |
| **WIP (Work in Progress)** | Barang yang masih dalam proses | Barang dalam proses | D4 §4.4 |
| **Persediaan** | Barang yang belum terjual | Inventory | D4 §9 |
| **NRV (Net Realizable Value)** | Nilai jual dikurangi biaya jual | Nilai realisasi bersih | D4 §7 |
| **FIFO** | Barang pertama masuk, pertama keluar | First In First Out | D4 §7 |
| **Rata-rata Bergerak** | Harga rata-rata yang bergerak | Moving average | D4 §7 |
| **Absorption Costing** | Semua biaya produksi masuk HPP | Bahan + tenaga kerja + overhead | D4 §7 |
| **Varians** | Selisih antara standar dan aktual | Variance | D4 §7 |
| **Varians Rendemen** | Selisih hasil tempe dari standar | Yield variance | D4 §7 |
| **Produk Sampingan** | Produk tambahan dari proses | By-product | D4 §7 |
| **Pemborosan Abnormal** | Pemborosan di luar toleransi | Abnormal waste | D4 §7 |
| **Subledger** | Buku detail per pelanggan/pemasok | Buku pembantu | D4 §9 |
| **AR (Accounts Receivable)** | Piutang | Piutang usaha | D4 §9 |
| **AP (Accounts Payable)** | Hutang | Hutang usaha | D4 §9 |
| **GRNI (Goods Received Not Invoiced)** | Barang diterima belum ditagih | Barang diterima belum ditagih | D4 §5.1 |
| **3-Way Matching** | Cocokkan PO, GRN, faktur | Pencocokan tiga dokumen | D4 §9 |
| **Opening Balance** | Saldo awal | Saldo awal periode | D2 §10, D4 §14 |
| **Tutup Buku** | Menutup periode | Period close | D4 §10 |
| **Kunci Periode** | Mengunci periode | Period lock | D4 §10 |
| **Akrual** | Catat saat kejadian, bukan saat bayar | Accrual basis | D4 §1 |
| **Penyisihan Piutang** | Cadangan untuk piutang tak tertagih | Allowance for doubtful accounts | D4 §9 |
| **Penyusutan** | Penurunan nilai aset | Depreciation | D4 §5.1 |
| **Aset Tetap** | Aset jangka panjang | Fixed asset | D4 §9 |
| **Akumulasi Penyusutan** | Total penyusutan aset | Accumulated depreciation | D4 §4.4 |
| **Ekuitas** | Modal pemilik | Equity | D4 §4.4 |
| **Modal Disetor** | Modal yang disetor pemilik | Paid-in capital | D4 §4.4 |
| **Laba Ditahan** | Laba yang tidak dibagikan | Retained earnings | D4 §4.4 |
| **Dividen** | Bagian laba ke pemegang saham | Dividend | D4 §4.4 |
| **Prive** | Pengambilan pemilik (perorangan) | Owner withdrawal | D4 §4.4 |
| **Hutang Usaha** | Hutang ke pemasok | Accounts payable | D4 §4.4 |
| **Piutang Usaha** | Piutang dari pelanggan | Accounts receivable | D4 §4.4 |
| **Kas dalam Perjalanan** | Uang yang belum disetor | Cash in transit | D4 §4.4 |
| **Selisih Kas** | Selisih uang fisik dan catatan | Cash difference | D4 §4.4 |
| **Rekonsiliasi** | Cocokkan dua catatan | Reconciliation | D4 §9 |
| **Rekonsiliasi Bank** | Cocokkan catatan bank dan buku | Bank reconciliation | D4 §9 |
| **Posting** | Mencatat jurnal | Posting to ledger | D4 §5 |
| **Jurnal Pembalik** | Jurnal untuk mengoreksi | Reversing journal | D4 §5 |
| **Immutability** | Tidak bisa diubah | Tidak dapat diubah | D4 §1 |
| **Dimensi Analitik** | Label tambahan di jurnal | Analytic dimension | D4 §4.6 |
| **Pusat Biaya** | Unit yang menanggung biaya | Cost center | D4 §4.6 |
| **Batch** | Satu kelompok produksi | Production batch | D4 §7 |
| **Work Order** | Perintah produksi | Production order | D4 §5.1 |
| **BOM (Bill of Materials)** | Daftar bahan untuk produk | Bill of Materials | D2 §3.1 |
| **Material Issue** | Pengambilan bahan ke produksi | Pengeluaran bahan | D4 §5.1 |
| **Production Output** | Hasil produksi | Output produksi | D4 §5.1 |
| **Waste** | Pemborosan | Sisa produksi | D4 §5.1 |
| **Scrap** | Sisa yang tidak bisa dipakai | Sisa produksi | D4 §5.1 |
| **Rework** | Perbaikan produk | Pengerjaan ulang | D4 §5.1 |
| **QC (Quality Control)** | Kontrol kualitas | Pengendalian mutu | D2 §3.5 |
| **Traceability** | Kemampuan melacak asal barang | Ketertelusuran | D2 §3.5 |
| **Batch/Lot** | Nomor kelompok produksi | Nomor batch | D2 §3.5 |
| **Karantina** | Barang ditahan sementara | Status karantina | D2 §3.5 |
| **Reject** | Barang ditolak | Barang tidak lolos QC | D2 §3.5 |

---

## 5. 🧾 Istilah Pajak

| Istilah | Penjelasan "Manusia" | Penjelasan Teknis | Dokumen |
|---------|----------------------|-------------------|---------|
| **PPN** | Pajak Pertambahan Nilai | Value Added Tax | D4 §6 |
| **PPN Masukan** | PPN yang dibayar saat beli | Input VAT | D4 §6.2 |
| **PPN Keluaran** | PPN yang dipungut saat jual | Output VAT | D4 §6.2 |
| **PKP** | Pengusaha Kena Pajak | Taxable entrepreneur | D4 §6 |
| **PPh** | Pajak Penghasilan | Income tax | D4 §6 |
| **PPh Final UMKM** | Pajak 0,5% dari omzet | Final income tax for SMEs | D4 §6.4 |
| **PPh 21** | Pajak penghasilan karyawan | Employee income tax | D4 §6.3 |
| **PPh Badan** | Pajak penghasilan perusahaan | Corporate income tax | D4 §6.4 |
| **PTKP** | Penghasilan tidak kena pajak | Non-taxable income threshold | D4 §6.3 |
| **SSP** | Surat Setoran Pajak | Tax payment slip | D4 §6.6 |
| **SPT** | Surat Pemberitahuan Pajak | Tax return | D4 §6.6 |
| **SPT Masa** | SPT bulanan | Monthly tax return | D4 §6.6 |
| **SPT Tahunan** | SPT tahunan | Annual tax return | D4 §6.6 |
| **e-Faktur** | Faktur pajak elektronik | Electronic tax invoice | D4 §6.5 |
| **Faktur Pajak** | Dokumen pajak penjualan | Tax invoice | D4 §6.5 |
| **DPP** | Dasar Pengenaan Pajak | Tax base | D4 §6.5 |
| **NPWP** | Nomor Pokok Wajib Pajak | Tax ID number | D4 §6 |
| **Kode Pajak** | Kode untuk jenis pajak | Tax code | D4 §6.1 |
| **Tarif Pajak** | Persentase pajak | Tax rate | D4 §6.1 |
| **Masa Pajak** | Periode pajak | Tax period | D4 §6.4 |
| **Pembulatan PPN** | Pembulatan angka PPN | VAT rounding | D4 §6.3 |
| **Rekonsiliasi Fiskal** | Penyesuaian laporan keuangan dan pajak | Fiscal reconciliation | D4 §11 |
| **Kredit Pajak** | Pengurang pajak | Tax credit | D4 §6.2 |
| **Pajak Masukan Tidak Dapat Dikreditkan** | PPN masukan yang tidak bisa dikurangkan | Non-creditable input VAT | D4 §6.2 |
| **PP 20/2026** | Peraturan Pemerintah tentang PPh Final UMKM | Government regulation | D4 §6.4 |
| **PP 55/2022** | Peraturan sebelumnya | Previous regulation | D4 §6.4 |
| **SAK EMKM** | Standar akuntansi untuk UKM | Accounting standard for SMEs | D4 §2 |
| **Tarif Efektif** | Tarif pajak yang sebenarnya | Effective tax rate | D4 §6.4 |
| **Batas Omzet 4,8 M** | Batas omzet untuk PPh Final | Revenue threshold | D4 §6.4 |

---

## 6. 💬 Teks UI (Tooltip, Label, Pesan)

> **Tujuan:** teks siap pakai untuk UI, dengan bahasa "manusia".

### 6.1 Tooltip

| Istilah | Teks Tooltip |
|---------|--------------|
| **HPP** | "HPP = total biaya yang dikeluarkan untuk membuat satu batch tempe, dibagi jumlah kg yang dihasilkan. Ini termasuk kedelai, ragi, kemasan, upah, dan overhead." |
| **Rendemen** | "Rendemen = hasil tempe (kg) dibagi kedelai (kg) × 100%. Semakin tinggi, semakin efisien." |
| **Margin** | "Margin = selisih harga jual dan HPP. Semakin tinggi, semakin untung." |
| **PPh Final** | "PPh Final UMKM = 0,5% dari omzet bruto. Dibayar bulanan, paling lambat tanggal 15." |
| **PPN Masukan** | "PPN yang dibayar saat membeli bahan. Bisa dikreditkan jika penjualan kena PPN." |
| **PPN Keluaran** | "PPN yang dipungut saat menjual. Disetor ke negara." |
| **Piutang** | "Uang yang belum dibayar pelanggan." |
| **Hutang** | "Uang yang belum kita bayar ke pemasok." |
| **Kas** | "Uang tunai yang ada di tangan." |
| **Bank** | "Uang yang ada di rekening bank." |
| **Stok** | "Barang yang belum terjual atau belum dipakai." |
| **WIP** | "Barang yang masih dalam proses produksi." |
| **Selisih Setoran** | "Uang yang disetor pengantar kurang atau lebih dari seharusnya." |
| **Aging Piutang** | "Berapa lama piutang belum dibayar. Semakin lama, semakin berisiko." |
| **Limit Kredit** | "Batas maksimal piutang pelanggan. Jika melewati, order tidak bisa diproses." |
| **Titip Jual** | "Barang dititipkan ke penjual. Penjualan diakui saat barang terjual." |
| **Retur** | "Barang yang dikembalikan pembeli." |
| **Varians Rendemen** | "Selisih antara hasil tempe aktual dan standar. Jika negatif, rendemen turun." |
| **Penyusutan** | "Penurunan nilai aset karena dipakai. Dicatat setiap bulan." |
| **Aset Tetap** | "Aset jangka panjang seperti timbangan, kendaraan, bangunan." |
| **Opening Balance** | "Saldo awal saat mulai memakai sistem." |
| **Tutup Buku** | "Menutup periode akuntansi. Setelah ditutup, transaksi tidak bisa diubah." |

### 6.2 Label Tombol

| Konteks | Label | Catatan |
|---------|-------|---------|
| Dashboard | **"Catat Produksi"** | ❌ Bukan "Buat Work Order" |
| Dashboard | **"Buat Nota"** | ❌ Bukan "Buat Sales Order" |
| Dashboard | **"Lihat Laporan"** | ❌ Bukan "Lihat Neraca" |
| Produksi | **"Simpan & Selesaikan"** | ❌ Bukan "Post Work Order" |
| Penjualan | **"Kirim via WhatsApp"** | ❌ Bukan "Kirim Notifikasi" |
| Pajak | **"Setor"** | ❌ Bukan "Post Tax Payment" |
| Pajak | **"Lihat Template SSP"** | ❌ Bukan "Generate SSP" |
| Keuangan | **"Lihat Jurnal"** | Hanya di mode akuntan |
| Stok | **"Stock Opname"** | ✅ Boleh, sudah umum |
| Pengaturan | **"Mode Akuntan"** | Toggle untuk menampilkan fitur akuntansi |

### 6.3 Pesan Peringatan

| Kondisi | Pesan | CTA |
|---------|-------|-----|
| 📦 Stok menipis | "Stok kedelai tinggal 2 hari. Mau pesan sekarang?" | "Pesan Sekarang" |
| 💸 Piutang jatuh tempo | "3 faktur jatuh tempo. Total Rp 1,2 juta." | "Lihat Piutang" |
| 🛵 Selisih setoran | "Selisih setoran pengantar A: Rp 15.000." | "Cek" |
| 🟡 Omzet mendekati 4,8 M | "Omzet Anda sudah 85% dari batas PPh Final. Siapkan konsultasi pajak." | "Pelajari" |
| 🔴 Omzet melewati 4,8 M | "Omzet Anda melewati batas PPh Final. Konsultasikan dengan konsultan pajak." | "Konsultasi" |
| 👷 Upah melewati PTKP | "Upah pekerja X melewati ambang PTKP. Konsultasikan apakah perlu potong PPh 21." | "Pelajari" |
| 🧾 Faktur pajak belum terbit | "3 faktur pajak belum terbit. Segera terbitkan sebelum tanggal 15." | "Terbitkan" |
| 📅 PPN jatuh tempo | "PPN bulan ini jatuh tempo tanggal 15. Jangan lupa setor." | "Lihat Rekap" |
| 🔒 Periode terkunci | "Periode sudah dikunci. Transaksi tidak bisa diubah." | "Buka Periode" *(jika berwenang)* |

### 6.4 Pesan Sukses

| Kondisi | Pesan |
|---------|-------|
| ✅ Batch tersimpan | "Batch tersimpan. HPP per kg: Rp 7.389." |
| ✅ Nota terkirim | "Nota terkirim via WhatsApp." |
| ✅ PPh Final dihitung | "PPh Final bulan ini: Rp 750.000. Jatuh tempo 15 Januari." |
| ✅ Faktur pajak terbit | "Faktur pajak terbit. Nomor: 010.000-26." |
| ✅ Setoran diterima | "Setoran diterima. Selisih: Rp 0." |
| ✅ Periode ditutup | "Periode Desember 2026 ditutup." |

### 6.5 Pesan Error

| Kondisi | Pesan |
|---------|-------|
| ❌ Stok tidak cukup | "Stok tidak mencukupi untuk SKU ABC-001. Tersedia 20, diminta 50." |
| ❌ Limit kredit terlampaui | "Limit kredit pelanggan terlampaui. Sisa limit: Rp 500.000." |
| ❌ Periode terkunci | "Periode sudah dikunci. Transaksi tidak bisa diproses." |
| ❌ Akun belum terpetakan | "Akun untuk peran INV_RAW belum dipetakan. Hubungi admin." |
| ❌ Aturan posting tidak ada | "Aturan posting untuk event ini tidak ditemukan. Hubungi admin." |
| 📴 Koneksi terputus | "Koneksi terputus. Data akan disinkron saat online." |

### 6.6 Empty State

| Halaman | Pesan | CTA |
|---------|-------|-----|
| Produksi | "Belum ada batch. Mulai catat produksi pertama Anda." | "Catat Produksi" |
| Penjualan | "Belum ada pesanan. Buat nota pertama Anda." | "Buat Nota" |
| Stok | "Belum ada pergerakan stok. Catat pembelian atau produksi." | "Catat Pembelian" |
| Keuangan | "Belum ada transaksi. Mulai dari produksi atau penjualan." | "Catat Produksi" |
| Pajak | "Belum ada faktur pajak. Terbitkan faktur pertama Anda." | "Terbitkan Faktur" |
| Pelanggan | "Belum ada pelanggan. Tambahkan pelanggan pertama Anda." | "Tambah Pelanggan" |
| Laporan | "Belum ada data untuk periode ini." | "Pilih Periode Lain" |

---

## 7. 📚 Panduan Singkat untuk Pengguna

### 7.1 ❓ "Apa itu HPP?"

**HPP** adalah total biaya yang dikeluarkan untuk membuat satu batch tempe, dibagi jumlah kg yang dihasilkan.

**Contoh:**

| Komponen | Nilai |
|----------|------:|
| Kedelai 100 kg @ Rp 10.000 | Rp 1.000.000 |
| Ragi + kemasan | Rp 120.000 |
| Upah | Rp 150.000 |
| Overhead | Rp 80.000 |
| **Total biaya** | **Rp 1.350.000** |
| Hasil tempe | 180 kg |
| **HPP per kg** = Rp 1.350.000 / 180 | **≈ Rp 7.389** |

**Kenapa penting?**

- Untuk menentukan harga jual
- Untuk menghitung margin
- Untuk tahu apakah usaha untung atau rugi

### 7.2 ❓ "Apa itu PPh Final?"

**PPh Final UMKM** adalah pajak penghasilan yang dihitung dari **omzet bruto** (bukan dari laba), dengan tarif **0,5%**.

**Contoh:**

- Omzet bulan Desember = Rp 150.000.000
- PPh Final = 0,5% × Rp 150.000.000 = **Rp 750.000**
- Dibayar paling lambat tanggal 15 Januari

**Kenapa penting?**

- Wajib bagi PT Perorangan dengan omzet ≤ Rp 4,8 M/tahun
- Jika tidak dibayar, bisa kena sanksi
- Aplikasi menghitung otomatis dan mengingatkan

### 7.3 ❓ "Apa itu PPN?"

**PPN** adalah pajak pertambahan nilai yang dipungut saat menjual barang.

**Contoh:**

- Anda menjual tempe Rp 900.000
- PPN 11% = Rp 99.000
- Pembeli membayar Rp 999.000
- Anda menyetor PPN Rp 99.000 ke negara

**PPN Masukan:**

- Anda membeli kemasan Rp 100.000
- PPN 11% = Rp 11.000
- PPN ini bisa dikreditkan (mengurangi PPN keluaran)

**Kenapa penting?**

- Jika Anda PKP, wajib memungut PPN
- Jika tidak, bisa kena sanksi
- Aplikasi menghitung otomatis

### 7.4 ❓ "Apa itu Rendemen?"

**Rendemen** adalah seberapa banyak tempe yang dihasilkan dari kedelai.

**Contoh:**

- Kedelai 100 kg
- Hasil tempe 180 kg
- Rendemen = 180/100 × 100% = **180%**

**Kenapa penting?**

- Semakin tinggi rendemen, semakin efisien
- Jika rendemen turun, HPP per kg naik
- Aplikasi menghitung otomatis dan menampilkan varians

### 7.5 ❓ "Apa itu Setoran Harian?"

**Setoran harian** adalah uang yang disetor pengantar setelah berjualan.

**Contoh:**

- Pengantar A berjualan di Pasar Peunayong
- Total jualan: Rp 900.000
- Setoran: Rp 885.000
- Selisih: **Rp 15.000**

**Kenapa penting?**

- Untuk tahu apakah uang setoran sesuai
- Jika selisih, bisa dicek
- Aplikasi mencatat selisih otomatis

---

## 8. ✅ Ringkasan untuk Tim

### 🛠️ Yang harus dilakukan

| Untuk | Gunakan |
|-------|---------|
| 🖥️ **UI** | §6 Teks UI untuk tooltip, label, pesan |
| 💻 **Developer** | §3 dan §4 untuk istilah teknis |
| 🎨 **Desainer** | §2 dan §5 untuk penjelasan "manusia" |
| 🔍 **Tim riset** | §2 untuk istilah bisnis |
| 🧮 **Akuntan** | §4 dan §5 untuk istilah teknis |

### 🛡️ Yang perlu dijaga

- [ ] Konsistensi istilah di semua dokumen (D0–D5, S1–S3)
- [ ] Tidak ada istilah teknis di permukaan UI (kecuali mode akuntan)
- [ ] Setiap istilah penting punya tooltip
- [ ] Glosarium diperbarui saat ada istilah baru

---

## 🎉 Seluruh Dokumen Lengkap

```mermaid
flowchart TB
    D0["📘 D0<br/>Konteks & Peta"]
    D1["💼 D1<br/>Mengapa<br/>(Bisnis)"]
    D2["🛠️ D2<br/>Apa<br/>(Teknis)"]
    D3["🏗️ D3<br/>Bagaimana tumbuh<br/>(Arsitektur)"]
    D4["🧮 D4<br/>Uang & pajak<br/>(Akuntansi)"]
    D5["🎨 D5<br/>Bagaimana dipakai<br/>(UX/UI)"]
    S1["🔍 S1<br/>Riset → desain"]
    S2["🧩 S2<br/>Modul & kontrak event"]
    S3["📖 S3<br/>Istilah"]

    D0 --> D1 & D2 & D3 & D4 & D5
    S1 --> D1 & D2 & D5
    S2 --> D2 & D3 & D4
    S3 -.-> D1 & D2 & D3 & D4 & D5
```

| # | Dokumen | Status |
|:-:|---------|:------:|
| 1 | D0 — Ringkasan Eksekutif & Peta Dokumen | ✅ Selesai |
| 2 | D1 — Dokumen Bisnis | ✅ Selesai |
| 3 | D2 — Dokumen Teknis | ✅ Selesai |
| 4 | D3 — Arsitektur Sistem | ✅ Selesai |
| 5 | D4 — Arsitektur Akuntansi Manufaktur | ✅ Selesai |
| 6 | D5 — UX/UI & Design System | ✅ Selesai |
| 7 | S1 — Instrumen Riset | ✅ Selesai |
| 8 | S2 — Katalog Modul & Kontrak Event | ✅ Selesai |
| 9 | **S3 — Glosarium & Panduan Istilah** | ✅ **Dokumen ini** |

### 🧱 Apa yang sudah dibangun

6 dokumen induk + 3 dokumen pendukung yang saling merujuk:

| Dokumen | Menjawab |
|---------|----------|
| **D0** | Konteks dan peta |
| **D1** | "Mengapa" |
| **D2** | "Apa" |
| **D3** | "Bagaimana agar tumbuh" |
| **D4** | "Bagaimana uang dan pajak dihitung" |
| **D5** | "Bagaimana pengguna memakainya" |
| **S1** | Menghubungkan riset ke desain |
| **S2** | Jantung ekstensibilitas (modul baru) |
| **S3** | Menyatukan istilah |

### ✨ Yang membuat dokumen ini "lengkap"

- **Semua modul tercakup:** MVP, fase 2, fase 3, kandidat
- **Integrasi modul baru terdefinisi:** manifest, kontrak event, service interface, titik ekstensi, SOP 10 langkah
- **Akuntansi dan pajak konkret:** PPh Final 0,5%, PPN, faktur pajak, template SPT/SSP
- **Posisi produk jelas:** "akuntan + konsultan pajak virtual"
- **UX/UI lengkap:** design token, halaman, komponen, teks UI
- **Riset terhubung ke desain:** traceability matrix
- **Istilah konsisten:** glosarium

### 🚀 Langkah berikutnya

1. **Review internal:** tim baca D0 dulu, lalu dokumen sesuai peran
2. **Validasi akuntan/pajak:** untuk pertanyaan terbuka (status PPN tempe, kebijakan penyisihan)
3. **Discovery:** wawancara 5+ pabrik, isi S1
4. **Baseline KPI:** ukur kondisi awal
5. **Mulai MVP:** sesuai D2 dan D4

---

<div align="center">

*Dokumen ini adalah **S3 v1.0** · Dokumen terakhir dari 9 dokumen*

</div>
