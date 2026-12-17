<div align="center">

# 🛠️ D2 — Dokumen Teknis

### Kebutuhan Fungsional · Non-Fungsional · Model Data · API · Pengujian · Rilis

![Versi](https://img.shields.io/badge/versi-1.0-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/status-draft-orange?style=for-the-badge)
![FR](https://img.shields.io/badge/total%20FR-80-informational?style=for-the-badge)
![Tanggal](https://img.shields.io/badge/tanggal-17%20Des%202026-lightgrey?style=for-the-badge)

**Menggantikan v0.1** · **Pendamping:** D0 · D1 · D3 · D4 · D5 · S2 · S3

</div>

---

> [!NOTE]
> **Perubahan utama v1.0:** FR per modul selaras dengan S2, aturan komunikasi antar modul, DoD per modul, checklist modul baru, dan kontrak event dipindah ke S2.

## 📑 Daftar Isi

1. [Tujuan Dokumen](#1--tujuan-dokumen)
2. [Teknologi yang Direkomendasikan](#2--teknologi-yang-direkomendasikan)
3. [Kebutuhan Fungsional per Modul](#3--kebutuhan-fungsional-per-modul)
4. [Kebutuhan Non-Fungsional](#4--kebutuhan-non-fungsional)
5. [Model Data Inti](#5--model-data-inti)
6. [Alur Proses Utama](#6--alur-proses-utama)
7. [Desain API](#7--desain-api)
8. [Keamanan dan Hak Akses](#8--keamanan-dan-hak-akses)
9. [Strategi Pengujian](#9--strategi-pengujian)
10. [Migrasi Data dan Onboarding](#10--migrasi-data-dan-onboarding)
11. [Lingkungan dan Rilis](#11--lingkungan-dan-rilis)
12. [Definition of Done per Modul](#12--definition-of-done-dod-per-modul)
13. [Checklist Modul Baru](#13--checklist-modul-baru)
14. [Aturan Komunikasi Antar Modul](#14--aturan-komunikasi-antar-modul)
15. [Risiko Teknis](#15--risiko-teknis)
16. [Ringkasan untuk Tim Pengembang](#16--ringkasan-untuk-tim-pengembang)

---

## 1. 🎯 Tujuan Dokumen

Menjabarkan **kebutuhan fungsional (FR)** per modul, kebutuhan non-fungsional, model data inti, alur proses, desain API, keamanan, pengujian, migrasi, dan strategi rilis untuk SMP agar tim pengembang memiliki acuan yang sama.

**📦 Yang tidak ada di dokumen ini (sudah pindah):**

| Topik | Lokasi baru |
|-------|:-----------:|
| Kontrak event | `S2 §3` |
| Service interface | `S2 §4` |
| SOP menambah modul | `S2 §5` |
| Titik ekstensi | `S2 §6` |
| Manifest modul | `S2 §8` |
| Aturan posting akuntansi | `D4 §5` |
| Design system dan UI | `D5` |

---

## 2. 🧰 Teknologi yang Direkomendasikan

| Lapisan | Pilihan | Alasan |
|---------|---------|--------|
| ⚙️ **Backend** | Laravel (PHP 8.3+) | Produktif, ekosistem queue/policy/migrasi matang |
| 🎨 **Frontend** | Vue 3 + Inertia.js + Tailwind | SPA tanpa API terpisah untuk UI internal |
| 🐘 **Database** | PostgreSQL 16 | Transaksional kuat, JSONB, indeks lanjutan, RLS |
| ⚡ **Cache & Queue** | Redis | Antrian job, cache, rate limit, lock |
| 🗄️ **Penyimpanan berkas** | S3-compatible (MinIO/S3) | Dokumen, foto QC, bukti terima |
| 🔎 **Pencarian** | PostgreSQL FTS (awal), OpenSearch (opsional) | Sederhana dulu |
| 📄 **Laporan/PDF** | Browsershot/DomPDF, Excel via Laravel Excel | Faktur, surat jalan, laporan |
| 💬 **Notifikasi** | WhatsApp gateway, email SMTP | Sesuai kebiasaan pengguna lokal |
| 🚀 **CI/CD** | GitHub Actions + Docker | Build dan deploy berulang |
| 📊 **Monitoring** | Sentry, Prometheus + Grafana, log terpusat | Visibilitas produksi |
| 🔍 **Static analysis** | PHPStan/Larastan + grep boundary check | Validasi manifest dan boundary modul |
| 🚩 **Feature flag** | Konfigurasi per tenant + LaunchDarkly-style | Aktivasi modul bertahap |

> [!TIP]
> Teknologi dapat diganti selama prinsip pada **D3** dipertahankan.

---

## 3. 📋 Kebutuhan Fungsional per Modul

**Prioritas:** 🟥 **M** = Must (MVP) · 🟨 **S** = Should · 🟦 **C** = Could

Kolom *Modul* merujuk ke `S2 §2`. Kolom *Event* merujuk ke `S2 §3`.

### 3.1 📋 Master Data `master`

| ID | Kebutuhan | Prio | Event |
|----|-----------|:----:|-------|
| FR-MD-01 | CRUD produk dengan SKU, varian, kategori, multi-satuan dan konversi | M | `ProductUpdated` |
| FR-MD-02 | BOM multi-level dengan versi dan status aktif | M | `BomVersionActivated` |
| FR-MD-03 | CRUD pelanggan, distributor, pemasok, kontak, dan alamat kirim | M | `CustomerUpdated` |
| FR-MD-04 | Daftar harga bertingkat per segmen dan periode berlaku | M | — |
| FR-MD-05 | Impor/ekspor Excel dengan validasi dan laporan galat | M | — |
| FR-MD-06 | Master pekerja dan skema upah | M | — |
| FR-MD-07 | Kategori aset tetap (akun aset, akumulasi, beban) | M | — |

### 3.2 🛒 Penjualan & CRM `sales`

| ID | Kebutuhan | Prio | Event |
|----|-----------|:----:|-------|
| FR-SL-01 | Pipeline lead → penawaran → sales order dengan tahapan yang dapat dikonfigurasi | M | `QuotationSent`, `SalesOrderConfirmed` |
| FR-SL-02 | Penawaran bernomor, versi revisi, dan ekspor PDF | M | — |
| FR-SL-03 | Validasi limit kredit dan piutang jatuh tempo saat SO dibuat | M | — |
| FR-SL-04 | Log interaksi, tugas follow-up, dan pengingat | S | — |
| FR-SL-05 | Manajemen retur, klaim, dan komplain dengan SLA | S | — |
| FR-SL-06 | Target dan insentif sales/distributor per wilayah | C | — |
| FR-SL-07 | Nota cepat dari ponsel (mobile-first) | M | — |
| FR-SL-08 | Kirim nota via WhatsApp | M | — |

### 3.3 📦 Inventori & Pengadaan `inventory`

| ID | Kebutuhan | Prio | Event |
|----|-----------|:----:|-------|
| FR-IN-01 | Multi-gudang dengan mutasi antar gudang dan lokasi rak | M | `StockMoved` |
| FR-IN-02 | Buku stok (stock ledger) tak dapat diubah; koreksi lewat transaksi penyesuaian | M | — |
| FR-IN-03 | PR → PO → GRN dengan approval | M | `GoodsReceived` |
| FR-IN-04 | Stok minimum, reorder point, dan peringatan | S | `StockBelowMinimum` |
| FR-IN-05 | Stock opname dengan pemindaian barcode/QR | S | — |
| FR-IN-06 | Pelacakan batch/lot dan tanggal kedaluwarsa | S | — |
| FR-IN-07 | Reservasi stok untuk SO | M | — |
| FR-IN-08 | Snapshot saldo stok harian | M | — |

### 3.4 🏭 Produksi `production`

| ID | Kebutuhan | Prio | Event |
|----|-----------|:----:|-------|
| FR-PR-01 | Work order dari SO atau rencana, dengan kalkulasi kebutuhan bahan dari BOM | M | `WorkOrderReleased` |
| FR-PR-02 | Status: Draft → Released → In Progress → Completed → Closed | M | — |
| FR-PR-03 | Pengambilan bahan (material issue) dan hasil produksi (output) memperbarui stok otomatis | M | `ProductionOutputPosted` |
| FR-PR-04 | Pencatatan waste/scrap dan rework beserta alasan | S | `WasteRecorded` |
| FR-PR-05 | Penjadwalan lini/mesin dan kapasitas | S | — |
| FR-PR-06 | Perawatan mesin preventif dan pencatatan downtime | C | — |
| FR-PR-07 | Hitung rendemen otomatis per batch | M | — |
| FR-PR-08 | Tampilkan HPP per kg otomatis | M | — |

### 3.5 🔬 QC & Traceability `qc` · *Fase 2*

| ID | Kebutuhan | Prio | Event |
|----|-----------|:----:|-------|
| FR-QC-01 | Checklist inspeksi per produk pada tahap incoming, in-process, final | S | `InspectionCompleted` |
| FR-QC-02 | Pelacakan maju-mundur: batch bahan ↔ batch barang jadi ↔ pelanggan | S | — |
| FR-QC-03 | Status karantina dan penolakan batch | S | `BatchQuarantined`, `BatchReleased` |

### 3.6 🚚 Distribusi & Logistik `delivery` · *Fase 2*

| ID | Kebutuhan | Prio | Event |
|----|-----------|:----:|-------|
| FR-DS-01 | Surat jalan dan packing list dari SO | M | `DeliveryPosted` |
| FR-DS-02 | Pengelolaan armada, driver, dan ekspedisi | S | — |
| FR-DS-03 | Status pengiriman dan bukti terima (foto/tanda tangan) | S | `DeliveryDelivered` |
| FR-DS-04 | Perencanaan rute dan biaya logistik | C | — |
| FR-DS-05 | Setoran harian per rute dan pengantar | M | — |
| FR-DS-06 | Rekonsiliasi setoran harian | M | — |

### 3.7 💰 Keuangan `finance`

| ID | Kebutuhan | Prio | Event |
|----|-----------|:----:|-------|
| FR-FN-01 | Faktur penjualan dan pembelian dengan PPN | M | `InvoiceIssued` |
| FR-FN-02 | Piutang/hutang, pembayaran, aging, dan alokasi pelunasan | M | `InvoicePaid` |
| FR-FN-03 | Jurnal otomatis dari transaksi dan bagan akun yang dapat dikonfigurasi | M | `JournalPosted` |
| FR-FN-04 | Laporan: neraca, laba rugi, arus kas, buku besar | M | — |
| FR-FN-05 | Costing: HPP per batch (bahan, tenaga kerja, overhead) dan varians | M | — |
| FR-FN-06 | Anggaran vs realisasi, rekonsiliasi bank | S | — |
| FR-FN-07 | Integrasi e-Faktur dan pajak | M untuk PPN masukan/keluaran; C untuk e-Faktur API | — |
| FR-FN-08 | Setoran harian dan kas dalam perjalanan | M | — |
| FR-FN-09 | Upah borongan dan hutang upah | M | — |
| FR-FN-10 | Aset tetap dan penyusutan | M | — |
| FR-FN-11 | Maker-checker approval | M | — |
| FR-FN-12 | Mode "jelaskan": tooltip/glosarium untuk jurnal dan istilah | M | — |

### 3.8 🧾 Pajak `tax` · *submodul terisolasi*

| ID | Kebutuhan | Prio | Event |
|----|-----------|:----:|-------|
| FR-TX-01 | Kode pajak per item dan transaksi | M | — |
| FR-TX-02 | Tarif pajak berversi dengan tanggal berlaku | M | — |
| FR-TX-03 | PPh Final UMKM 0,5% otomatis (PP 20/2026) | M | `TaxCalculated` |
| FR-TX-04 | PPN masukan/keluaran dengan skenario A/B | M | — |
| FR-TX-05 | Faktur pajak dari aplikasi (ekspor/impor berkas) | M | `TaxInvoiceIssued` |
| FR-TX-06 | Template SPT/SSP | M | — |
| FR-TX-07 | Peringatan kepatuhan (ambang 4,8 M, PTKP, jatuh tempo) | M | `ComplianceAlertRaised` |
| FR-TX-08 | Panduan langkah demi langkah (faktur pajak, PPN) | M | — |
| FR-TX-09 | Integrasi e-Faktur via API | C *(Fase 3)* | — |

### 3.9 👷 Upah `payroll`

| ID | Kebutuhan | Prio | Event |
|----|-----------|:----:|-------|
| FR-PY-01 | Master pekerja dan skema upah | M | — |
| FR-PY-02 | Catat output/kehadiran | M | — |
| FR-PY-03 | Rekap upah mingguan/bulanan | M | `PayrollAccrued` |
| FR-PY-04 | Hutang upah dan pembayaran | M | `WagePaid` |
| FR-PY-05 | PPh 21 (default nonaktif untuk borongan; aktif untuk gaji tetap) | M | — |
| FR-PY-06 | Peringatan ambang PTKP | M | — |

### 3.10 🏗️ Aset Tetap `assets`

| ID | Kebutuhan | Prio | Event |
|----|-----------|:----:|-------|
| FR-FA-01 | Register aset tetap | M | `FixedAssetAcquired` |
| FR-FA-02 | Kategori aset (akun aset, akumulasi, beban) | M | — |
| FR-FA-03 | Penyusutan otomatis (produksi ke overhead, non-produksi ke beban) | M | `DepreciationPosted` |
| FR-FA-04 | Pelepasan aset | M | `AssetDisposed` |

### 3.11 🛡️ Platform `platform`

| ID | Kebutuhan | Prio | Event |
|----|-----------|:----:|-------|
| FR-PL-01 | Autentikasi, RBAC per peran dan per cabang | M | — |
| FR-PL-02 | Audit log semua perubahan data penting | M | — |
| FR-PL-03 | Approval workflow yang dapat dikonfigurasi (PO, diskon, pengeluaran) | S | `ApprovalRequested`, `ApprovalDecided` |
| FR-PL-04 | Dashboard per peran dan laporan terjadwal | S | — |
| FR-PL-05 | Notifikasi WhatsApp/email dan in-app | S | `NotificationSent` |
| FR-PL-06 | Portal distributor | C | — |
| FR-PL-07 | Feature flag per modul | M | — |
| FR-PL-08 | Manifest modul (`module.yaml`) | M | — |
| FR-PL-09 | Validasi boundary di CI | M | — |

### 3.12 📊 Ringkasan Prioritas (MVP)

| Kategori | Jumlah FR | 🟥 Must | 🟨 Should | 🟦 Could |
|----------|:---------:|:-------:|:---------:|:--------:|
| Master Data | 7 | 7 | 0 | 0 |
| Penjualan & CRM | 8 | 5 | 2 | 1 |
| Inventori & Pengadaan | 8 | 5 | 3 | 0 |
| Produksi | 8 | 5 | 2 | 1 |
| QC & Traceability | 3 | 0 | 3 | 0 |
| Distribusi & Logistik | 6 | 3 | 2 | 1 |
| Keuangan | 12 | 10 | 2 | 0 |
| Pajak | 9 | 8 | 0 | 1 |
| Upah | 6 | 6 | 0 | 0 |
| Aset Tetap | 4 | 4 | 0 | 0 |
| Platform | 9 | 5 | 4 | 0 |
| **Total** | **80** | **58** | **18** | **4** |

---

## 4. 📐 Kebutuhan Non-Fungsional

| Aspek | Target |
|-------|--------|
| ⚡ **Kinerja** | Halaman utama < 2 dtk (p95); API CRUD < 500 ms (p95); laporan besar via job asinkron |
| 🟢 **Ketersediaan** | ≥ 99,5% jam kerja; maintenance terjadwal di luar jam produksi |
| 📈 **Skalabilitas** | 100 pengguna bersamaan/tenant, 1 juta baris transaksi stok/tahun tanpa penurunan berarti |
| 🔐 **Keamanan** | OWASP ASVS L2, enkripsi TLS 1.2+, enkripsi at-rest, hashing kata sandi Argon2/bcrypt |
| 🧱 **Integritas** | Transaksi ACID, stock ledger append-only, idempotensi pada API tulis |
| 📝 **Auditabilitas** | Siapa, kapan, apa, nilai lama/baru tersimpan minimal 5 tahun |
| 💾 **Backup/DR** | Backup harian + WAL; RPO ≤ 15 menit, RTO ≤ 4 jam |
| 📱 **Usabilitas** | Responsif (tablet untuk gudang, ponsel untuk sales/driver); bahasa Indonesia |
| 📴 **Offline** | Aplikasi lapangan (stock opname, bukti terima) dapat antre data lalu sinkron |
| 🇮🇩 **Lokalisasi** | IDR, zona WIB/WITA/WIT, format tanggal Indonesia |
| 🏢 **Multi-tenant** | Isolasi lewat `tenant_id` + RLS wajib + uji otomatis isolasi |
| 🧩 **Ekstensibilitas** | Modul baru bisa ditambah tanpa edit modul lama (manifest + kontrak) |
| 🔭 **Observabilitas** | Log terstruktur, metrik, trace, alert |
| ⚖️ **Kepatuhan** | PPh Final 0,5%, PPN, faktur pajak, template SPT/SSP |

---

## 5. 🗃️ Model Data Inti

```mermaid
erDiagram
    COMPANY ||--o{ BRANCH : has
    BRANCH ||--o{ WAREHOUSE : has
    PRODUCT ||--o{ PRODUCT_VARIANT : has
    PRODUCT ||--o{ BOM : "has versions"
    BOM ||--o{ BOM_ITEM : contains
    CUSTOMER ||--o{ SALES_ORDER : places
    SALES_ORDER ||--o{ SALES_ORDER_LINE : contains
    SALES_ORDER ||--o{ DELIVERY : fulfilled_by
    SALES_ORDER ||--o{ INVOICE : billed_by
    SALES_ORDER ||--o{ WORK_ORDER : triggers
    WORK_ORDER ||--o{ MATERIAL_ISSUE : consumes
    WORK_ORDER ||--o{ PRODUCTION_OUTPUT : yields
    PRODUCTION_OUTPUT ||--|| BATCH : creates
    SUPPLIER ||--o{ PURCHASE_ORDER : receives
    PURCHASE_ORDER ||--o{ GOODS_RECEIPT : received_by
    STOCK_LEDGER }o--|| WAREHOUSE : in
    STOCK_LEDGER }o--|| PRODUCT_VARIANT : of
    INVOICE ||--o{ PAYMENT : settled_by
    INVOICE ||--o{ JOURNAL_ENTRY : posts
```

**Prinsip data:**

- 🏷️ Semua tabel transaksi memiliki `tenant_id`, `branch_id`, `created_by`, `created_at`, `updated_at`, dan *soft delete* bila perlu.
- 📒 **Stock ledger** hanya menerima *insert* (tanpa update/delete). Saldo stok = agregasi ledger, dengan tabel snapshot untuk kinerja.
- 🔒 Dokumen yang sudah *posted* terkunci; perubahan lewat dokumen pembalik/koreksi.
- 🔢 Nomor dokumen berurut per jenis, cabang, dan periode (mis. `SO/JKT/2026/12/0001`).
- 💵 Uang disimpan sebagai `NUMERIC(18,2)` (bukan float); kuantitas `NUMERIC(18,4)`.
- 🏢 `tenant` = `company` (satu tenant satu PT perorangan) untuk MVP. Multi-company di Fase 3.
- 🛡️ RLS wajib di semua tabel dengan `tenant_id`.

> [!NOTE]
> Model data akuntansi lengkap ada di **D4 §12**. Model data untuk modul baru (QC, Distribusi, Costing) ada di dokumen modul masing-masing saat modul ditambahkan.

---

## 6. 🔄 Alur Proses Utama

### 6.1 Order-to-Cash

```mermaid
flowchart LR
    A["Lead"] --> B["Penawaran"]
    B --> C["Sales Order"]
    C --> D{"Cek kredit & stok"}
    D -- Stok cukup --> F["Surat Jalan"]
    D -- Stok kurang --> E["Work Order"]
    E --> G["Produksi & QC"]
    G --> F
    F --> H["Pengiriman"]
    H --> I["Faktur"]
    I --> J["Pembayaran"]
    J --> K["Jurnal & Rekonsiliasi"]
```

### 6.2 Procure-to-Pay

```mermaid
flowchart LR
    A["Kebutuhan / Reorder"] --> B["Purchase Request"]
    B --> C{"Approval"}
    C --> D["Purchase Order"]
    D --> E["Goods Receipt + QC"]
    E --> F["Faktur Pemasok"]
    F --> G["3-way matching"]
    G --> H["Pembayaran"]
```

### 6.3 Plan-to-Produce

```mermaid
flowchart LR
    A["SO / Rencana produksi"] --> B["Work Order Draft"]
    B --> C["Hitung kebutuhan bahan dari BOM"]
    C --> D{"Bahan cukup?"}
    D -- Tidak --> E["Purchase Request"]
    E --> C
    D -- Ya --> F["Release Work Order"]
    F --> G["Material Issue"]
    G --> H["Produksi"]
    H --> I["Output + Batch"]
    I --> J["QC"]
    J --> K["Stok barang jadi"]
    K --> L["HPP per batch & rendemen"]
```

### 6.4 PPh Final UMKM 🆕

```mermaid
flowchart LR
    A["Omzet bruto bulan"] --> B["Hitung 0,5%"]
    B --> C["Jurnal: TAX_EXP → PPH_FINAL_PAY"]
    C --> D["Template SSP"]
    D --> E["Setor tanggal 15"]
    E --> F["Jurnal: PPH_FINAL_PAY → BANK"]
```

### 6.5 Modul Baru 🆕

```mermaid
flowchart LR
    A["Deklarasi di S2"] --> B["Manifest module.yaml"]
    B --> C["CI: validasi manifest + boundary"]
    C --> D["Golden test aturan posting"]
    D --> E["Rilis dengan feature flag off"]
    E --> F["Aktifkan per tenant"]
    F --> G["Monitor"]
```

---

## 7. 🔌 Desain API

| Aspek | Ketentuan |
|-------|-----------|
| **Gaya** | REST/JSON, versi lewat prefiks `/api/v1`; UI internal via Inertia |
| **Autentikasi** | Sesi (web), token Sanctum/OAuth2 (mobile, portal, integrasi) |
| **Konvensi** | `snake_case`, paginasi berbasis kursor untuk daftar besar, filter `?filter[status]=open`, urutan `?sort=-created_at` |
| **Idempotensi** | Header `Idempotency-Key` untuk `POST` yang membuat dokumen/transaksi |
| **Kesalahan** | Format seragam (lihat di bawah) |

**Format kesalahan:**

```json
{
  "error": {
    "code": "INSUFFICIENT_STOCK",
    "message": "Stok tidak mencukupi untuk SKU ABC-001",
    "details": [{ "sku": "ABC-001", "available": 20, "requested": 50 }],
    "trace_id": "9f1c..."
  }
}
```

**Contoh endpoint:**

| Metode | Endpoint | Fungsi | Modul |
|:------:|----------|--------|:-----:|
| `GET/POST` | `/api/v1/sales-orders` | Daftar / buat SO | sales |
| `POST` | `/api/v1/sales-orders/{id}/confirm` | Konfirmasi SO (cek kredit & stok) | sales |
| `POST` | `/api/v1/work-orders/{id}/release` | Rilis work order | production |
| `POST` | `/api/v1/work-orders/{id}/material-issues` | Catat pengambilan bahan | production |
| `POST` | `/api/v1/work-orders/{id}/outputs` | Catat hasil produksi & batch | production |
| `POST` | `/api/v1/deliveries/{id}/proof` | Unggah bukti terima | delivery |
| `GET` | `/api/v1/inventory/stock?warehouse_id=` | Saldo stok | inventory |
| `POST` | `/api/v1/invoices/{id}/payments` | Catat pembayaran | finance |
| `GET` | `/api/v1/reports/ar-aging` | Aging piutang | finance |
| `GET` | `/api/v1/tax/summary?period=` | Rekap PPN & PPh Final | tax |
| `POST` | `/api/v1/tax/invoices` | Terbitkan faktur pajak | tax |
| `GET` | `/api/v1/tax/spt-template?type=pph_final` | Template SPT/SSP | tax |
| `POST` | `/api/v1/payroll/accrue` | Akrual upah | payroll |
| `POST` | `/api/v1/assets/{id}/depreciate` | Penyusutan aset | assets |

**🔔 Webhook keluar (opsional):** `sales_order.confirmed` · `delivery.delivered` · `invoice.paid` · `stock.below_minimum` · `tax.invoice.issued` · `compliance.alert.raised`

> Kontrak event lengkap ada di **S2 §3**.

---

## 8. 🔐 Keamanan dan Hak Akses

- 🎭 **RBAC** berbasis peran + izin granular (`sales_order.create`, `invoice.void`, `tax.edit`, `coa.edit`, `period.close`, dst.), dibatasi per cabang/gudang.
- 🧑‍⚖️ **Pemisahan tugas:** pembuat PO ≠ penyetuju; pembuat pembayaran ≠ pemverifikasi; pembuat jurnal manual ≠ penyetuju.
- 🔑 **Autentikasi:** kata sandi kuat, 2FA (TOTP) untuk peran sensitif, kunci akun saat gagal berulang.
- 🛡️ **Perlindungan data:** TLS, enkripsi kolom sensitif, masking data pada log, kebijakan retensi.
- 🧩 **Aplikasi:** validasi input, proteksi CSRF/XSS/SQLi, rate limiting, header keamanan, pemindaian dependensi.
- 📝 **Audit:** log tak dapat diubah untuk aksi keuangan, stok, pajak, dan perubahan hak akses.
- 🏢 **Multi-tenant:** isolasi lewat `tenant_id` + RLS wajib + pengujian otomatis kebocoran lintas tenant.
- 🧾 **Faktur pajak:** nomor, status, dan jejak audit di submodul Pajak.

**Enkripsi kolom sensitif** *(dari D3 §7)*: `customers.phone/email/npwp` · `workers.salary/bank_account` · `users.two_factor_secret` · `tax_invoices.npwp/external_ref` · `payments.bank_account/reference_no`

---

## 9. 🧪 Strategi Pengujian

| Jenis | Cakupan | Alat |
|-------|---------|------|
| **Unit** | Logika bisnis (costing, kalkulasi BOM, pajak) | Pest / PHPUnit |
| **Integrasi** | Alur lintas modul, transaksi DB | Pest + DB uji |
| **API / Kontrak** | Skema respons dan galat | Pest, Postman/Newman |
| **E2E** | Order-to-Cash, Procure-to-Pay, Plan-to-Produce, PPh Final | Playwright |
| **Kinerja** | Beban 100 pengguna, laporan besar | k6 |
| **Keamanan** | SAST/DAST, uji hak akses, uji RLS isolasi tenant | Larastan, OWASP ZAP |
| **Golden test** | Setiap aturan posting (29 aturan) | Pest |
| **Kontrak event** | Schema validation untuk 20+ event | Pest |
| **Boundary check** | Modul tidak baca tabel modul lain | Grep / PHPStan |
| **UAT** | Skenario nyata bersama pabrik pilot | Daftar uji + sign-off |

**🎯 Target:**

- [ ] Cakupan logika inti ≥ 80%
- [ ] Semua alur kritis memiliki uji E2E
- [ ] Setiap aturan posting punya golden test
- [ ] Setiap event punya schema test
- [ ] Uji isolasi tenant minimal 20 test case per tabel sensitif
- [ ] Uji RLS: dua tenant, akses lintas tenant harus gagal

---

## 10. 📥 Migrasi Data dan Onboarding

1. Inventarisasi sumber data (Excel, nota, sistem lama).
2. Template impor untuk produk, BOM, pelanggan, pemasok, saldo awal stok, dan saldo awal piutang/hutang.
3. Validasi dan *dry-run* dengan laporan galat sebelum commit.
4. Saldo awal diposting sebagai dokumen **opening balance** (bukan edit langsung), pada akhir bulan (awal bulan berikutnya).
5. Masa paralel 2–4 minggu, lalu *cut-over* di akhir periode.
6. Data lama menjadi arsip baca (transaksi tidak dimigrasi).

**Daftar saldo awal:**

| Akun | Sumber |
|------|--------|
| Kas/Bank | Saldo rekening + kas fisik |
| Piutang | Per faktur |
| Hutang | Per faktur |
| Persediaan | Per item/batch |
| Aset Tetap | Per aset + akumulasi penyusutan |
| Ekuitas | Modal disetor + laba ditahan |

---

## 11. 🚀 Lingkungan dan Rilis

| Lingkungan | Fungsi |
|------------|--------|
| 💻 **Local** | Pengembangan |
| 🧪 **Staging** | UAT dan uji regresi, data sintetis/anonim |
| 🌐 **Production** | Pelanggan |

- 🌿 **Git flow ringkas:** `main` (produksi), `develop`, `feature/*`; PR wajib review + CI hijau.
- 🔁 **Rilis:** blue-green atau rolling; migrasi DB kompatibel mundur (*expand → migrate → contract*).
- 🚩 Feature flag untuk modul yang dirilis bertahap.
- 🏷️ **Versioning:** SemVer; changelog tiap rilis.
- ⏪ **Rollback:** feature flag off + revert deploy; migrasi DB tidak di-rollback (expand-contract).

---

## 12. ✅ Definition of Done (DoD) per Modul 🆕

Setiap modul baru wajib memenuhi DoD ini sebelum rilis:

| # | Kriteria | Wajib |
|:-:|----------|:-----:|
| 1 | Manifest lengkap (`module.yaml`) | ✅ |
| 2 | Event terdaftar di S2 | ✅ |
| 3 | Aturan posting (jika menyentuh uang/stok) + golden test | ✅ |
| 4 | Halaman UI (jika menyentuh pengguna) sesuai D5 | ✅ |
| 5 | Test: unit, integrasi, E2E | ✅ |
| 6 | Feature flag | ✅ |
| 7 | Dokumentasi di D2 (FR) dan D5 (UI) | ✅ |
| 8 | Review boundary (checklist S2 §7) | ✅ |
| 9 | UAT dengan data nyata | ✅ |
| 10 | Monitoring dan alert | ✅ |
| 11 | Kontrak event punya schema test | ✅ |
| 12 | Uji isolasi tenant (jika menyentuh data tenant) | ✅ |

---

## 13. 📝 Checklist "Modul Baru" 🆕

> Ringkasan **S2 §5**.

| # | Langkah | Output |
|:-:|---------|--------|
| 1 | Deklarasikan modul di S2 §2 | Entri di daftar modul |
| 2 | Buat folder `app/Modules/<Nama>` + `module.yaml` | Manifest |
| 3 | Deklarasikan `owns_tables`, `publishes`, `consumes`, `exposes`, `requires_account_roles`, `contributes_posting_rules`, `extension_points` | Manifest lengkap |
| 4 | Jika menyentuh uang/stok: tambahkan aturan posting di D4 + golden test | Aturan + test |
| 5 | Jika menyentuh UI: tambahkan halaman di D5 | Halaman UI |
| 6 | Daftarkan event di S2 §3 + versi payload | Kontrak event |
| 7 | Tambahkan feature flag | Flag |
| 8 | Tulis test: unit, integrasi, E2E, golden | Test suite |
| 9 | Review boundary (checklist S2 §7) | Checklist |
| 10 | Rilis dengan feature flag off → aktifkan per tenant → monitor | Rilis |

---

## 14. 🔗 Aturan Komunikasi Antar Modul 🆕

> Ringkasan **D3 §3.2**.

| Mekanisme | Kapan dipakai | Contoh | Sifat |
|-----------|---------------|--------|-------|
| 📨 **Domain event** | Efek samping yang boleh tertunda; tidak butuh jawaban segera | `DeliveryPosted` → jurnal COGS | Asinkron, *eventual consistency* |
| 🔗 **Service interface** | Keputusan yang butuh jawaban segera; memblokir sampai jawaban | `reserveStock` saat SO confirm | Sinkron, dalam transaksi atau dengan timeout |
| 👁️ **Read model** | Query baca yang tidak boleh mengubah data; boleh di-cache | `getStockBalance` | Sinkron, read-only |
| 🪝 **Hook** | Modul baru menyisipkan logika di titik yang disediakan modul lama | `before_output_posted` | Sinkron, berurutan prioritas |

**🚫 Larangan:**

- ❌ `SELECT` langsung ke tabel modul lain
- ❌ `UPDATE`/`DELETE` tabel modul lain
- ❌ Service call yang memanggil balik (siklus)
- ❌ Event yang membawa data sensitif tanpa enkripsi

*Detail lengkap di D3 §3.2 dan S2 §4.*

---

## 15. ⚠️ Risiko Teknis

| Risiko | Mitigasi |
|--------|----------|
| Inkonsistensi stok akibat konkurensi | Lock baris/advisory lock, transaksi, ledger append-only |
| Laporan lambat pada data besar | Indeks, tabel ringkasan, job asinkron, replika baca |
| Perubahan BOM mengganggu produksi berjalan | Versioning BOM; work order mengunci versi saat dirilis |
| Kompleksitas costing | Mulai dari metode rata-rata bergerak, kembangkan bertahap |
| Konektivitas buruk di lapangan | Mode offline dan sinkronisasi dengan resolusi konflik manual (D3 §10) |
| Modul baru melanggar boundary | Static analysis di CI + checklist validasi |
| Aturan posting salah | Golden test wajib; CI gagal bila tidak ada |
| Kebocoran data lintas tenant | RLS wajib + uji isolasi otomatis |
| Event hilang | Outbox pattern + idempotency + antrian pengecualian |
| PPh Final salah hitung | Golden test + peringatan ambang 4,8 M |
| Faktur pajak tidak terbit tepat waktu | Peringatan otomatis + template SPT/SSP |

---

## 16. ✅ Ringkasan untuk Tim Pengembang

### 🛠️ Yang harus dibangun di MVP (teknis)

- [ ] 80 FR, 58 Must
- [ ] Modular monolith dengan manifest modul
- [ ] Event bus + outbox + idempotency
- [ ] Service interface untuk 7 service
- [ ] RLS untuk semua tabel dengan `tenant_id`
- [ ] Golden test untuk 29 aturan posting
- [ ] Schema test untuk 20+ event
- [ ] Boundary check di CI
- [ ] Feature flag per modul
- [ ] Enkripsi kolom sensitif
- [ ] Audit log
- [ ] Backup + DR
- [ ] Observabilitas
- [ ] DoD per modul

### ⏸️ Yang ditunda

Modul fase 2/3 · read replica · partisi tabel besar · integrasi IoT.

### 🧪 Pengujian wajib

Golden test · schema test event · uji isolasi tenant · uji RLS · uji boundary · uji periode terkunci · uji peringatan kepatuhan · UAT.

---

## 🧭 Peta Dokumen

| # | Dokumen | Status |
|:-:|---------|:------:|
| 1 | D0 — Ringkasan Eksekutif & Peta Dokumen | ✅ Selesai |
| 2 | S2 — Katalog Modul & Kontrak Event | ✅ Selesai |
| 3 | D3 — Arsitektur Sistem | ✅ Selesai |
| 4 | D4 — Arsitektur Akuntansi | ✅ Selesai |
| 5 | **D2 — Dokumen Teknis (revisi)** | ✅ **Dokumen ini** |
| 6 | D1 — Dokumen Bisnis (revisi) | ✅ Selesai |
| 7 | D5 — UX/UI & Design System | ⏳ Berikutnya |
| 8 | S1 — Instrumen Riset (revisi) | ⏳ |
| 9 | S3 — Glosarium & Panduan Istilah | ⏳ |

---

<div align="center">

*Dokumen ini adalah **D2 v1.0** · Berikutnya: [D1 — Dokumen Bisnis](./D1_Dokumen_Bisnis.md)*

</div>
