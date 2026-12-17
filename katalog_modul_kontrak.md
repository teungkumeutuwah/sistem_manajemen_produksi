<div align="center">

# 📚 SMP — Katalog Modul & Kontrak Event

### S2 · Sumber Kebenaran untuk Modul, Event, dan Cara Menambah Modul Baru

![Versi](https://img.shields.io/badge/versi-1.0-blue)
![Status](https://img.shields.io/badge/status-draft-orange)
![Tanggal](https://img.shields.io/badge/tanggal-17%20Desember%202026-lightgrey)

</div>

> **Pendamping:** [D0](D0-Ringkasan-Eksekutif.md), D2, D3, D4
> **Tujuan:** menjadi sumber kebenaran untuk semua modul, event, dan cara menambah modul baru.

---

## 📑 Daftar Isi

1. [Cara Menggunakan Dokumen Ini](#1--cara-menggunakan-dokumen-ini)
2. [Daftar Modul](#2--daftar-modul)
3. [Kontrak Event](#3--kontrak-event)
4. [Service Interface](#4--service-interface)
5. [SOP Menambah Modul Baru](#5--sop-menambah-modul-baru)
6. [Titik Ekstensi](#6--titik-ekstensi)
7. [Checklist Validasi Boundary](#7--checklist-validasi-boundary)
8. [Contoh Manifest Modul](#8--contoh-manifest-modul)
9. [Peta Integrasi](#9--peta-integrasi)
10. [Ringkasan untuk Tim Pengembang](#10--ringkasan-untuk-tim-pengembang)

---

## 1. 🧭 Cara Menggunakan Dokumen Ini

| Jika Anda... | Baca bagian |
|--------------|-------------|
| Ingin tahu modul apa saja yang ada | [§2 Daftar Modul](#2--daftar-modul) |
| Ingin tahu event yang diterbitkan/dikonsumsi | [§3 Kontrak Event](#3--kontrak-event) |
| Ingin tahu service interface antar modul | [§4 Service Interface](#4--service-interface) |
| Ingin menambah modul baru | [§5 SOP](#5--sop-menambah-modul-baru) |
| Ingin tahu titik ekstensi | [§6 Titik Ekstensi](#6--titik-ekstensi) |
| Ingin tahu validasi boundary | [§7 Checklist](#7--checklist-validasi-boundary) |
| Ingin melihat contoh manifest | [§8 Contoh Manifest](#8--contoh-manifest-modul) |
| Ingin melihat peta integrasi | [§9 Peta Integrasi](#9--peta-integrasi) |

---

## 2. 🧩 Daftar Modul

### 2.1 🟢 Modul MVP

**Kepemilikan & data**

| Modul | Kode | Pemilik | Tabel yang dimiliki |
|-------|:----:|---------|---------------------|
| Master Data | `master` | Tim Produk | `products`, `product_variants`, `boms`, `bom_items`, `customers`, `suppliers`, `warehouses`, `price_lists` |
| Penjualan & CRM | `sales` | Tim Penjualan | `leads`, `quotations`, `sales_orders`, `sales_order_lines` |
| Inventori & Pengadaan | `inventory` | Tim Gudang | `stock_ledger`, `stock_balances`, `purchase_requests`, `purchase_orders`, `goods_receipts` |
| Produksi | `production` | Tim Produksi | `work_orders`, `work_order_lines`, `material_issues`, `production_outputs`, `waste_records` |
| Keuangan & Akuntansi | `finance` | Tim Keuangan | `accounts`, `account_roles`, `journal_entries`, `journal_lines`, `invoices`, `payments`, `account_balances` |
| Pajak *(submodul)* | `tax` | Tim Pajak | `tax_codes`, `tax_rates`, `tax_invoices`, `tax_settings`, `compliance_alerts` |
| Upah | `payroll` | Tim HR | `workers`, `wage_schemes`, `wage_records`, `wage_payments` |
| Aset Tetap | `assets` | Tim Keuangan | `fixed_assets`, `asset_categories`, `depreciation_runs` |
| Platform | `platform` | Tim Platform | `users`, `roles`, `permissions`, `audit_logs`, `approvals`, `notifications` |

**Event & peran akun**

| Modul | Event diterbitkan | Event dikonsumsi | Peran akun |
|-------|-------------------|------------------|------------|
| Master Data | `ProductUpdated`, `BomVersionActivated`, `CustomerUpdated` | — | — |
| Penjualan & CRM | `SalesOrderConfirmed`, `SalesOrderCancelled`, `QuotationSent` | `InvoicePaid`, `DeliveryDelivered` | `SALES`, `AR`, `TAX_OUT` |
| Inventori & Pengadaan | `StockMoved`, `StockBelowMinimum`, `GoodsReceived` | `DeliveryPosted`, `ProductionOutputPosted` | `INV_RAW`, `INV_PACK`, `INV_FG`, `INV_BYPROD`, `INV_CONSIGN`, `GRNI` |
| Produksi | `WorkOrderReleased`, `ProductionOutputPosted`, `WasteRecorded` | `SalesOrderConfirmed`, `StockBelowMinimum` | `WIP`, `INV_FG`, `INV_BYPROD`, `WASTE_ABN` |
| Keuangan & Akuntansi | `InvoiceIssued`, `InvoicePaid`, `JournalPosted` | `DeliveryPosted`, `GoodsReceived`, `ProductionOutputPosted`, `PayrollAccrued` | Inti |
| Pajak | `TaxInvoiceIssued`, `TaxCalculated`, `ComplianceAlertRaised` | `InvoiceIssued`, `SalesOrderConfirmed` | `TAX_IN`, `TAX_OUT`, `PPH_FINAL_PAY`, `PPH21_PAY` |
| Upah | `PayrollAccrued`, `WagePaid` | `ProductionOutputPosted` | `WAGE_PAY`, `LABOR_ACTUAL`, `LABOR_APPLIED`, `PPH21_PAY` |
| Aset Tetap | `FixedAssetAcquired`, `DepreciationPosted`, `AssetDisposed` | — | Akun aset per kategori |
| Platform | `ApprovalRequested`, `ApprovalDecided`, `NotificationSent` | Semua event (audit/notifikasi) | — |

### 2.2 🟡 Modul Fase 2

| Modul | Kode | Tabel | Event diterbitkan | Event dikonsumsi | Peran akun |
|-------|:----:|-------|-------------------|------------------|------------|
| QC & Traceability | `qc` | `inspections`, `inspection_items`, `batch_status`, `batch_traceability` | `BatchQuarantined`, `BatchReleased`, `InspectionCompleted` | `GoodsReceived`, `ProductionOutputPosted` | — |
| Distribusi & Logistik | `delivery` | `deliveries`, `delivery_lines`, `routes`, `vehicles`, `proof_of_delivery` | `DeliveryPosted`, `DeliveryDelivered`, `RouteCompleted` | `SalesOrderConfirmed` | `COGS`, `CASH_TRANSIT`, `AR_COURIER` |
| Costing & Anggaran | `costing` | `cost_layers`, `cost_entries`, `budgets`, `budget_lines`, `variance_records` | `CostingClosed`, `BudgetVarianceCalculated` | `ProductionOutputPosted`, `GoodsReceived` | `VAR_PROD`, `PPV` |

### 2.3 🔵 Modul Fase 3

| Modul | Kode | Tabel | Event diterbitkan | Event dikonsumsi |
|-------|:----:|-------|-------------------|------------------|
| Portal Distributor | `portal` | `portal_users`, `portal_orders`, `portal_invoices` | `DistributorOrderPlaced`, `DistributorPaymentMade` | `InvoiceIssued`, `DeliveryDelivered` |
| Analitik & AI | `analytics` | `forecasts`, `anomalies`, `recommendations` | `ForecastGenerated`, `AnomalyDetected`, `RecommendationGenerated` | Semua event transaksi |
| Integrasi e-Faktur | `efaktur` | `efaktur_submissions`, `efaktur_responses` | `TaxInvoiceSubmitted`, `TaxInvoiceAccepted` | `TaxInvoiceIssued` |
| Integrasi Bank | `bank` | `bank_accounts`, `bank_statements`, `bank_reconciliations` | `BankStatementImported`, `ReconciliationCompleted` | `PaymentReceived` |
| Integrasi Marketplace | `marketplace` | `marketplace_orders`, `marketplace_sync_logs` | `MarketplaceOrderReceived` | — |
| Integrasi IoT | `iot` | `iot_devices`, `iot_readings`, `machine_events` | `MachineReadingReceived`, `DowntimeDetected` | — |

### 2.4 ⚪ Modul Kandidat (Belum Dijadwalkan)

| Modul | Kode | Alasan kandidat | Menyentuh akuntansi? |
|-------|:----:|-----------------|:--------------------:|
| Manajemen Kontrak Pelanggan | `contracts` | Pelanggan besar minta kontrak harga | ✅ Piutang |
| Manajemen Proyek Produksi | `projects` | Produksi custom/musiman | ✅ WIP |
| E-commerce Storefront | `storefront` | Penjualan langsung ke konsumen | ✅ Penjualan |
| Payroll Penuh | `payroll_full` | Karyawan tetap dengan tunjangan | ✅ Upah, PPh 21 |
| Manajemen Mutu Lanjutan | `quality` | Sertifikasi ISO/HACCP | ➖ Tidak langsung |
| Manajemen Energi | `energy` | Konsumsi energi per batch | ✅ `OH_ACTUAL` |

> ⚠️ Setiap kandidat wajib melewati [SOP §5](#5--sop-menambah-modul-baru) sebelum masuk.

---

## 3. 📨 Kontrak Event

### 3.1 Prinsip

| # | Prinsip | Konsekuensi |
|:-:|---------|-------------|
| 1 | **Event = fakta yang sudah terjadi** | Nama pakai *past tense*: `SalesOrderConfirmed`, bukan `ConfirmSalesOrder` |
| 2 | **Event immutable** | Tidak ada update event; koreksi lewat event baru |
| 3 | **Event berversi** | Payload punya versi; perubahan *breaking* = versi baru |
| 4 | **Idempotency** | `idempotency_key = hash(source_type, source_id, event_version)` |
| 5 | **Outbox pattern** | Event ditulis ke tabel outbox dalam transaksi yang sama dengan data |
| 6 | **Kontrak jelas** | Payload punya JSON schema; konsumen tidak boleh mengandalkan field yang tidak dideklarasikan |

### 3.2 Format Event

```json
{
  "event_id": "uuid",
  "event_type": "SalesOrderConfirmed",
  "event_version": 1,
  "occurred_at": "2026-12-17T10:30:00+07:00",
  "tenant_id": 123,
  "branch_id": 456,
  "source_type": "sales_order",
  "source_id": 789,
  "idempotency_key": "hash(sales_order,789,1)",
  "payload": {
    "sales_order_id": 789,
    "customer_id": 101,
    "total_amount": 15000000,
    "lines": [
      { "product_id": 1, "variant_id": 2, "qty": 100, "unit_price": 150000 }
    ],
    "confirmed_by": 5,
    "confirmed_at": "2026-12-17T10:30:00+07:00"
  }
}
```

### 3.3 Daftar Event MVP

<details open>
<summary><b>📦 Master Data</b></summary>

| Event | Versi | Payload | Produsen | Konsumen |
|-------|:-----:|---------|----------|----------|
| `ProductUpdated` | 1 | `{ product_id, changes }` | Master Data | Penjualan, Inventori, Produksi |
| `BomVersionActivated` | 1 | `{ bom_id, product_id, version, activated_at }` | Master Data | Produksi |
| `CustomerUpdated` | 1 | `{ customer_id, changes }` | Master Data | Penjualan, Keuangan |

</details>

<details>
<summary><b>🤝 Penjualan & CRM</b></summary>

| Event | Versi | Payload | Produsen | Konsumen |
|-------|:-----:|---------|----------|----------|
| `QuotationSent` | 1 | `{ quotation_id, customer_id, total, sent_at }` | Penjualan | Platform (notifikasi) |
| `SalesOrderConfirmed` | 1 | `{ sales_order_id, customer_id, total, lines, confirmed_at }` | Penjualan | Produksi, Inventori, Keuangan, Pajak |
| `SalesOrderCancelled` | 1 | `{ sales_order_id, reason, cancelled_at }` | Penjualan | Produksi, Inventori |

</details>

<details>
<summary><b>🏬 Inventori & Pengadaan</b></summary>

| Event | Versi | Payload | Produsen | Konsumen |
|-------|:-----:|---------|----------|----------|
| `StockMoved` | 1 | `{ movement_id, variant_id, warehouse_id, qty, direction, reference_type, reference_id }` | Inventori | Keuangan |
| `StockBelowMinimum` | 1 | `{ variant_id, warehouse_id, current_qty, minimum_qty }` | Inventori | Produksi, Platform (notifikasi) |
| `GoodsReceived` | 1 | `{ grn_id, po_id, supplier_id, lines, received_at }` | Inventori | Keuangan, QC |

</details>

<details>
<summary><b>🏭 Produksi</b></summary>

| Event | Versi | Payload | Produsen | Konsumen |
|-------|:-----:|---------|----------|----------|
| `WorkOrderReleased` | 1 | `{ work_order_id, batch_id, product_id, qty_planned, bom_version, released_at }` | Produksi | Keuangan, Inventori |
| `ProductionOutputPosted` | 1 | `{ work_order_id, batch_id, qty_output, qty_byproduct, output_at }` | Produksi | Keuangan, Inventori, QC, Upah |
| `WasteRecorded` | 1 | `{ work_order_id, qty_waste, reason, recorded_at }` | Produksi | Keuangan |

</details>

<details>
<summary><b>💰 Keuangan</b></summary>

| Event | Versi | Payload | Produsen | Konsumen |
|-------|:-----:|---------|----------|----------|
| `InvoiceIssued` | 1 | `{ invoice_id, customer_id, total, tax_amount, issued_at }` | Keuangan | Pajak, Penjualan |
| `InvoicePaid` | 1 | `{ invoice_id, payment_id, amount, paid_at }` | Keuangan | Penjualan, Platform |
| `JournalPosted` | 1 | `{ journal_id, entry_no, source_type, source_id, posted_at }` | Keuangan | Platform (audit) |

</details>

<details>
<summary><b>🧾 Pajak</b></summary>

| Event | Versi | Payload | Produsen | Konsumen |
|-------|:-----:|---------|----------|----------|
| `TaxInvoiceIssued` | 1 | `{ tax_invoice_id, invoice_no, dpp, ppn, issued_at }` | Pajak | Keuangan, Integrasi e-Faktur |
| `TaxCalculated` | 1 | `{ tax_type, period, amount, calculated_at }` | Pajak | Keuangan |
| `ComplianceAlertRaised` | 1 | `{ alert_type, severity, message, related_entity }` | Pajak | Platform (notifikasi) |

</details>

<details>
<summary><b>👷 Upah</b></summary>

| Event | Versi | Payload | Produsen | Konsumen |
|-------|:-----:|---------|----------|----------|
| `PayrollAccrued` | 1 | `{ payroll_id, period, total_wages, total_pph21, accrued_at }` | Upah | Keuangan |
| `WagePaid` | 1 | `{ payment_id, worker_id, amount, paid_at }` | Upah | Keuangan |

</details>

<details>
<summary><b>🏗️ Aset Tetap</b></summary>

| Event | Versi | Payload | Produsen | Konsumen |
|-------|:-----:|---------|----------|----------|
| `FixedAssetAcquired` | 1 | `{ asset_id, category_id, cost, acquired_at }` | Aset Tetap | Keuangan |
| `DepreciationPosted` | 1 | `{ asset_id, period, amount, posted_at }` | Aset Tetap | Keuangan |
| `AssetDisposed` | 1 | `{ asset_id, disposal_date, proceeds }` | Aset Tetap | Keuangan |

</details>

<details>
<summary><b>🛡️ Platform</b></summary>

| Event | Versi | Payload | Produsen | Konsumen |
|-------|:-----:|---------|----------|----------|
| `ApprovalRequested` | 1 | `{ approval_id, entity_type, entity_id, requested_by }` | Platform | Semua modul |
| `ApprovalDecided` | 1 | `{ approval_id, decision, decided_by, decided_at }` | Platform | Semua modul |
| `NotificationSent` | 1 | `{ notification_id, channel, recipient, sent_at }` | Platform | — |

</details>

---

## 4. 📞 Service Interface

Service interface adalah **panggilan sinkron** antar modul untuk keputusan yang butuh jawaban segera. Berbeda dengan event (efek samping), service call **memblokir** sampai jawaban diterima.

### 4.1 Daftar Service Interface MVP

| Service | Penyedia | Pemakai | Input | Output |
|---------|----------|---------|-------|--------|
| `reserveStock` | Inventori | Penjualan | `{ lines, warehouse_id }` | `{ reserved: true/false, shortages: [...] }` |
| `checkCreditLimit` | Keuangan | Penjualan | `{ customer_id, amount }` | `{ allowed: true/false, available_credit }` |
| `calculateMaterialRequirement` | Produksi | Penjualan | `{ product_id, qty }` | `{ materials: [{ variant_id, qty }] }` |
| `calculateTax` | Pajak | Keuangan | `{ lines, customer_id }` | `{ tax_lines: [{ tax_code, amount }] }` |
| `issueTaxInvoice` | Pajak | Keuangan | `{ invoice_id }` | `{ tax_invoice_id, invoice_no }` |
| `getStockBalance` | Inventori | Semua | `{ variant_id, warehouse_id }` | `{ qty }` |
| `getWorkOrderStatus` | Produksi | Penjualan | `{ work_order_id }` | `{ status, qty_produced, qty_remaining }` |

### 4.2 Aturan Service Interface

| # | Aturan | Alasan |
|:-:|--------|--------|
| 1 | Service call tidak boleh memanggil balik | Menghindari siklus |
| 2 | Service call harus idempoten | Retry aman |
| 3 | Service call punya timeout | Menghindari blocking |
| 4 | Service call tidak boleh mengubah data modul lain | Hanya baca atau operasi di modul penyedia |
| 5 | Service call didokumentasikan di S2 | Kontrak jelas |

---

## 5. 🛠️ SOP Menambah Modul Baru

### 5.1 Sepuluh Langkah

```mermaid
flowchart LR
    A["1️⃣ Deklarasi<br/>di S2 §2"] --> B["2️⃣ Folder +<br/>module.yaml"]
    B --> C["3️⃣ Isi<br/>manifest"]
    C --> D["4️⃣ Aturan posting<br/>+ golden test"]
    D --> E["5️⃣ Halaman UI<br/>di D5"]
    E --> F["6️⃣ Daftar event<br/>di S2 §3"]
    F --> G["7️⃣ Feature<br/>flag"]
    G --> H["8️⃣ Tulis<br/>test"]
    H --> I["9️⃣ Review<br/>boundary"]
    I --> J["🔟 Rilis<br/>flag off → on"]
```

| # | Langkah | Output | Penanggung jawab |
|:-:|---------|--------|------------------|
| 1 | Deklarasikan modul di S2 §2 | Entri di daftar modul (nama, kode, fase, pemilik, tujuan) | Product Owner |
| 2 | Buat folder `app/Modules/<Nama>` + `module.yaml` | Manifest modul | Tech Lead |
| 3 | Deklarasikan di manifest: `owns_tables`, `publishes`, `consumes`, `exposes`, `requires_account_roles`, `contributes_posting_rules`, `extension_points` | Manifest lengkap | Tech Lead |
| 4 | Jika menyentuh uang/stok: tambahkan aturan posting di D4 + golden test | Aturan posting + test | Tech Lead + Akuntan |
| 5 | Jika menyentuh UI: tambahkan halaman di D5 | Halaman UI | Desainer |
| 6 | Daftarkan event di S2 §3 + versi payload | Kontrak event | Tech Lead |
| 7 | Tambahkan feature flag di konfigurasi tenant | Flag | Tech Lead |
| 8 | Tulis test: unit, integrasi (event), E2E (alur), golden test (posting) | Test suite | QA |
| 9 | Review boundary: modul baru tidak boleh baca tabel modul lain | Checklist [§7](#7--checklist-validasi-boundary) | Tech Lead |
| 10 | Rilis dengan feature flag *off* → aktifkan per tenant → monitor | Rilis | DevOps |

### 5.2 Kriteria "Modul Siap Rilis"

- [x] Manifest lengkap (`module.yaml`)
- [x] Event terdaftar di S2
- [x] Aturan posting (jika menyentuh uang/stok) + golden test
- [x] Halaman UI (jika menyentuh pengguna)
- [x] Test: unit, integrasi, E2E
- [x] Feature flag
- [x] Dokumentasi di D2 (FR) dan D5 (UI)
- [x] Review boundary
- [x] UAT dengan data nyata
- [x] Monitoring dan alert

> Semua 10 kriteria **wajib** dipenuhi.

---

## 6. 🔌 Titik Ekstensi

Titik ekstensi adalah **hook** atau **event** yang disediakan modul lama untuk didaftari modul baru. Modul baru **tidak boleh mengedit modul lama**; cukup mendaftar di titik ekstensi.

### 6.1 Daftar Titik Ekstensi MVP

| Modul | Titik ekstensi | Tipe | Kapan dipanggil | Contoh penggunaan |
|-------|----------------|:----:|-----------------|-------------------|
| Penjualan | `before_sales_order_confirmed` | 🪝 Hook | Sebelum SO dikonfirmasi | Modul kontrak cek apakah pelanggan punya kontrak |
| Penjualan | `after_sales_order_confirmed` | 📨 Event | Setelah SO dikonfirmasi | Modul produksi usul Work Order |
| Inventori | `before_stock_moved` | 🪝 Hook | Sebelum stok bergerak | Modul QC cek status batch |
| Inventori | `after_goods_received` | 📨 Event | Setelah GRN | Modul QC buat inspeksi |
| Produksi | `before_output_posted` | 🪝 Hook | Sebelum output diposting | Modul QC cek inspeksi final |
| Produksi | `after_batch_closed` | 📨 Event | Setelah batch selesai | Modul costing hitung varians |
| Keuangan | `before_journal_posted` | 🪝 Hook | Sebelum jurnal diposting | Modul audit cek anomali |
| Keuangan | `after_invoice_issued` | 📨 Event | Setelah faktur terbit | Modul pajak buat faktur pajak |
| Pajak | `before_tax_invoice_issued` | 🪝 Hook | Sebelum faktur pajak terbit | Modul e-Faktur validasi |
| Platform | `before_approval_decided` | 🪝 Hook | Sebelum approval diputuskan | Modul audit cek konflik kepentingan |

### 6.2 Cara Mendaftar di Titik Ekstensi

```yaml
# modules/qc/module.yaml
extension_subscriptions:
  - point: after_goods_received
    handler: CreateInspection
    priority: 10
  - point: before_output_posted
    handler: CheckFinalInspection
    priority: 20
```

---

## 7. ✅ Checklist Validasi Boundary

Dijalankan di **CI** untuk setiap modul baru:

| # | Cek | Cara | Gagal jika |
|:-:|-----|------|------------|
| 1 | Modul tidak `SELECT` tabel modul lain | Static analysis (grep `DB::table('...')` untuk tabel di luar `owns_tables`) | Ada query ke tabel modul lain |
| 2 | Modul tidak `UPDATE`/`DELETE` tabel modul lain | Static analysis | Ada update/delete ke tabel modul lain |
| 3 | Semua event yang diterbitkan terdaftar di S2 | Cek manifest vs S2 | Ada event tidak terdaftar |
| 4 | Semua event yang dikonsumsi terdaftar di S2 | Cek manifest vs S2 | Ada event tidak terdaftar |
| 5 | Semua peran akun yang dibutuhkan terpetakan | Cek manifest vs `account_roles` tenant | Ada peran belum terpetakan |
| 6 | Aturan posting punya golden test | Cek test suite | Ada aturan tanpa test |
| 7 | Feature flag ada | Cek konfigurasi | Tidak ada flag |
| 8 | Dokumentasi di D2 dan D5 | Cek manual | Tidak ada dokumentasi |

---

## 8. 📄 Contoh Manifest Modul

<details open>
<summary><b>8.1 Modul Produksi (lengkap)</b></summary>

```yaml
# modules/production/module.yaml
name: production
code: production
version: 1.2.0
phase: mvp
owner: tim-produksi
description: Work order, material issue, output, waste, rendemen

owns_tables:
  - work_orders
  - work_order_lines
  - material_issues
  - production_outputs
  - waste_records

publishes:
  - event: WorkOrderReleased
    version: 1
    payload:
      work_order_id: integer
      batch_id: integer
      product_id: integer
      qty_planned: decimal
      bom_version: integer
      released_at: datetime
  - event: ProductionOutputPosted
    version: 1
    payload:
      work_order_id: integer
      batch_id: integer
      qty_output: decimal
      qty_byproduct: decimal
      output_at: datetime
  - event: WasteRecorded
    version: 1
    payload:
      work_order_id: integer
      qty_waste: decimal
      reason: string
      recorded_at: datetime

consumes:
  - event: SalesOrderConfirmed
    version: 1
    handler: CreateWorkOrderSuggestion
  - event: StockBelowMinimum
    version: 1
    handler: CreateReorderSuggestion

exposes:
  - method: getWorkOrderStatus
    input:
      work_order_id: integer
    output:
      status: string
      qty_produced: decimal
      qty_remaining: decimal
  - method: calculateMaterialRequirement
    input:
      product_id: integer
      qty: decimal
    output:
      materials:
        - variant_id: integer
          qty: decimal

requires_account_roles:
  - WIP
  - INV_FG
  - INV_BYPROD
  - WASTE_ABN

contributes_posting_rules:
  - event: WorkOrderReleased
    rule_id: PR-WO-01
  - event: ProductionOutputPosted
    rule_id: PR-WO-02
  - event: WasteRecorded
    rule_id: PR-WO-03

extension_points:
  - name: before_output_posted
    type: hook
  - name: after_batch_closed
    type: event

feature_flag: production_enabled
```

</details>

<details>
<summary><b>8.2 Modul QC (contoh modul baru)</b></summary>

```yaml
# modules/qc/module.yaml
name: qc
code: qc
version: 1.0.0
phase: phase-2
owner: tim-qc
description: Inspeksi, batch status, traceability

owns_tables:
  - inspections
  - inspection_items
  - batch_status
  - batch_traceability

publishes:
  - event: BatchQuarantined
    version: 1
    payload:
      batch_id: integer
      reason: string
      quarantined_at: datetime
  - event: BatchReleased
    version: 1
    payload:
      batch_id: integer
      released_at: datetime
  - event: InspectionCompleted
    version: 1
    payload:
      inspection_id: integer
      batch_id: integer
      result: string
      completed_at: datetime

consumes:
  - event: GoodsReceived
    version: 1
    handler: CreateIncomingInspection
  - event: ProductionOutputPosted
    version: 1
    handler: CreateFinalInspection

exposes:
  - method: getBatchStatus
    input:
      batch_id: integer
    output:
      status: string
      quarantine_reason: string

requires_account_roles: []

contributes_posting_rules: []

extension_subscriptions:
  - point: after_goods_received
    handler: CreateIncomingInspection
    priority: 10
  - point: before_output_posted
    handler: CheckFinalInspection
    priority: 20

feature_flag: qc_enabled
```

</details>

---

## 9. 🗺️ Peta Integrasi

### 9.1 Diagram Alur Event & Service (MVP)

```mermaid
flowchart LR
    MD["📦 Master Data"]
    SL["🤝 Penjualan"]
    IV["🏬 Inventori"]
    PR["🏭 Produksi"]
    FN["💰 Keuangan"]
    TX["🧾 Pajak"]
    PY["👷 Upah"]
    AS["🏗️ Aset Tetap"]
    PL["🛡️ Platform"]

    MD -. "ProductUpdated<br/>BomVersionActivated" .-> SL & IV & PR
    SL -- "SalesOrderConfirmed" --> PR & IV & FN & TX
    SL == "reserveStock (sinkron)" ==> IV
    SL == "checkCreditLimit (sinkron)" ==> FN
    IV -- "GoodsReceived<br/>StockMoved" --> FN
    PR -- "ProductionOutputPosted" --> IV & FN & PY
    PR -- "WorkOrderReleased<br/>WasteRecorded" --> FN
    FN -- "InvoiceIssued" --> TX
    FN == "calculateTax (sinkron)" ==> TX
    TX -- "TaxInvoiceIssued" --> FN
    PY -- "PayrollAccrued<br/>WagePaid" --> FN
    AS -- "DepreciationPosted" --> FN
    FN & SL & IV & PR & TX & PY & AS -. "Audit · Notifikasi · Approval" .-> PL
```

**Legenda:** panah `—→` = event (asinkron) · panah tebal `══▶` = service call (sinkron) · panah putus-putus = event pendukung/platform.

### 9.2 Tabel Ringkas

| Dari | Ke | Mekanisme | Event / Service |
|------|----|:---------:|-----------------|
| Master Data | Penjualan, Inventori, Produksi | 📨 Event | `ProductUpdated`, `BomVersionActivated` |
| Penjualan | Produksi, Inventori, Keuangan, Pajak | 📨 Event | `SalesOrderConfirmed` |
| Penjualan | Inventori | 📞 Service | `reserveStock` |
| Penjualan | Keuangan | 📞 Service | `checkCreditLimit` |
| Inventori | Keuangan | 📨 Event | `GoodsReceived`, `StockMoved` |
| Produksi | Inventori, Keuangan, Upah | 📨 Event | `ProductionOutputPosted` |
| Produksi | Keuangan | 📨 Event | `WorkOrderReleased`, `WasteRecorded` |
| Keuangan | Pajak | 📨 Event + 📞 Service | `InvoiceIssued` + `calculateTax`, `issueTaxInvoice` |
| Pajak | Keuangan | 📨 Event | `TaxInvoiceIssued`, `TaxCalculated` |
| Upah | Keuangan | 📨 Event | `PayrollAccrued`, `WagePaid` |
| Aset Tetap | Keuangan | 📨 Event | `FixedAssetAcquired`, `DepreciationPosted`, `AssetDisposed` |
| Semua modul | Platform | 📨 Event | Audit, notifikasi, approval |

---

## 10. 👨‍💻 Ringkasan untuk Tim Pengembang

### ✅ Yang harus dibangun di MVP

1. Manifest modul (`module.yaml`) untuk **9 modul MVP**
2. Event bus dengan **outbox pattern + idempotency**
3. Kontrak event untuk **20+ event MVP**
4. Service interface untuk **7 service MVP**
5. Titik ekstensi untuk **10 hook MVP**
6. Checklist validasi boundary di **CI**
7. Feature flag per modul

### ⏸️ Yang ditunda

Modul fase 2/3, event fase 2/3, dan service interface fase 2/3.

### 🧪 Pengujian wajib

Kontrak event (*schema validation*) · idempotency · boundary check · golden test per aturan posting.

---

<div align="center">

**SMP · S2 v1.0 (Draft)** — Berikutnya: **D3 — Arsitektur Sistem** (revisi dengan prinsip ekstensibilitas dan §14 Kontrak Ekstensi Modul)

[⬅️ Kembali ke D0](D0-Ringkasan-Eksekutif.md)

</div>
