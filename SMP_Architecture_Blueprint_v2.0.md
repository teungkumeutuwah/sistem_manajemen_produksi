# SMP Architecture Blueprint v2.0
## Domain-Driven Design, Bounded Context, Manufacturing Domain Model, Accounting Integration, dan System Architecture

| Metadata | Nilai |
|---|---|
| Produk | SMP — Sistem Manajemen Produsen |
| Versi | 2.0 |
| Status | Architecture Baseline — Draft for Technical Review |
| Tanggal | 17 Desember 2026 |
| Target pembaca | Product Owner, Software Architect, Developer, QA, DevOps, konsultan manufaktur, akuntan |
| Arsitektur | Domain-Driven Design, Modular Monolith, Internal Event-Driven Integration |
| Stack baseline | Laravel / PHP 8.3+, Vue 3, Inertia.js, Tailwind CSS, PostgreSQL 16, Redis |

> **Status:** Baseline arsitektur berdasarkan delapan dokumen awal SMP. Dokumen ini belum menggantikan validasi lapangan, review akuntansi/perpajakan, ERD rinci, data dictionary, API specification, maupun keputusan implementasi final. Aturan yang memerlukan keputusan bisnis/profesional harus divalidasi sebelum produksi.

## Daftar Isi

1. [Tujuan dan Ruang Lingkup](#1-tujuan-dan-ruang-lingkup)
2. [Prinsip Produk dan Arsitektur](#2-prinsip-produk-dan-arsitektur)
3. [Domain-Driven Design](#3-domain-driven-design)
4. [Bounded Context dan Context Map](#4-bounded-context-dan-context-map)
5. [Manufacturing Domain Model](#5-manufacturing-domain-model)
6. [Distribution dan Consignment](#6-distribution-dan-consignment)
7. [Finance, Accounting, Costing, dan Tax](#7-finance-accounting-costing-dan-tax)
8. [Ledger dan Data Ownership](#8-ledger-dan-data-ownership)
9. [Event-Driven Integration](#9-event-driven-integration)
10. [Application dan Deployment Architecture](#10-application-dan-deployment-architecture)
11. [Multi-Tenancy, Security, dan Audit](#11-multi-tenancy-security-dan-audit)
12. [API dan Application Contracts](#12-api-dan-application-contracts)
13. [Business Workflows](#13-business-workflows)
14. [Non-Functional Requirements](#14-non-functional-requirements)
15. [Testing dan Acceptance Criteria](#15-testing-dan-acceptance-criteria)
16. [Architecture Decision Records](#16-architecture-decision-records)
17. [Roadmap Implementasi](#17-roadmap-implementasi)
18. [Struktur Repository](#18-struktur-repository)
19. [Open Decisions dan Risiko](#19-open-decisions-dan-risiko)
20. [Deliverables Lanjutan](#20-deliverables-lanjutan)

---

# 1. Tujuan dan Ruang Lingkup

## 1.1 Tujuan

SMP adalah platform manajemen manufaktur terintegrasi untuk produsen skala kecil, menengah, dan berkembang. Sistem menghubungkan aktivitas bisnis dari permintaan pelanggan, perencanaan bahan, pengadaan, persediaan, produksi, quality control, distribusi, costing, sampai laporan keuangan.

Dokumen ini bertujuan untuk:
- Menetapkan batas domain dan tanggung jawab modul.
- Menetapkan model manufaktur lintas industri.
- Menentukan dampak transaksi operasional terhadap inventory dan accounting.
- Menetapkan pola komunikasi antarmodul.
- Menjadi acuan desain database, API, UI/UX, testing, dan implementasi.
- Mengurangi risiko perubahan arsitektur besar saat fitur bertambah.

## 1.2 Positioning produk

SMP bukan sekadar aplikasi pencatatan produksi atau aplikasi akuntansi. SMP adalah **Manufacturing Management Platform** dengan pendekatan:

**Manufacturing Core + Industry-Specific Extensions**

Manufacturing Core menyediakan kemampuan umum manufaktur. Extension menyediakan konfigurasi, parameter, proses, dan aturan khusus industri.

Target industri potensial:
- Food & Beverage.
- Tempe dan produk kedelai.
- Bakery dan makanan olahan.
- Minuman.
- Tekstil.
- Furniture.
- Produk kimia.
- Komponen dan perakitan.

Tempe Soya menjadi pilot awal untuk menguji proses produksi, batch, shelf life, retur, route sales, dan konsinyasi. Model inti tidak boleh dibatasi hanya untuk produsen tempe.

## 1.3 Ruang lingkup

Dokumen mencakup DDD, bounded context, manufacturing, inventory, batch, quality, distribution, accounting, costing, tax integration, event contract, deployment, security, testing, dan roadmap.

Dokumen ini belum menetapkan seluruh detail tabel, field API, posting rules, atau tarif pajak. Detail tersebut menjadi dokumen turunan.

## 1.4 Istilah normatif

- **MUST**: wajib dipenuhi.
- **SHOULD**: sangat direkomendasikan; penyimpangan perlu alasan.
- **MAY**: opsional sesuai kebutuhan.

# 2. Prinsip Produk dan Arsitektur

## 2.1 Pertanyaan yang harus dijawab SMP

- Apa yang harus diproduksi dan kapan?
- Berapa bahan baku yang dibutuhkan?
- Berapa stok yang benar-benar tersedia?
- Berapa material yang benar-benar digunakan?
- Berapa output layak jual, reject, scrap, rework, dan loss?
- Batch mana yang digunakan untuk memenuhi pesanan?
- Berapa biaya produksi aktual dan HPP?
- Berapa piutang, kewajiban, kas, margin, dan laba?
- Bagaimana kinerja produksi, penjualan, dan distribusi?

## 2.2 Keputusan arsitektur yang dipertahankan

- Modular Monolith sebagai arsitektur awal; tidak memulai dengan microservices.
- PostgreSQL sebagai database transaksional utama.
- Laravel, Vue 3, Inertia.js, Tailwind sebagai stack baseline.
- Redis untuk cache dan queue.
- Object storage S3-compatible untuk dokumen.
- Multi-tenant dengan isolasi data.
- Internal event-driven communication.
- Append-only stock ledger dan accounting journal.
- API versioning dan idempotency untuk transaksi.
- Audit trail untuk aktivitas penting.
- Pengembangan bertahap berdasarkan validasi pilot.

## 2.3 Prinsip yang wajib dijaga

1. Setiap bounded context memiliki data ownership eksplisit.
2. Satu jenis data bisnis memiliki satu sumber kebenaran.
3. Modul tidak boleh mengubah tabel milik modul lain secara langsung.
4. Transaksi posted tidak boleh dihapus atau diubah diam-diam.
5. Koreksi menggunakan reversal, adjustment, atau transaksi kompensasi.
6. Transaksi bisnis memiliki tenant/company context yang jelas.
7. Perhitungan keuangan dapat ditelusuri ke transaksi operasional.
8. HPP dapat direkonstruksi dari data biaya dan output.
9. Aturan accounting dan tax memiliki versi serta tanggal efektif.
10. Saldo stok dan akun adalah projection dari ledger.
11. Integrasi lintas domain aman terhadap event duplikat.

## 2.4 High-level system context

```mermaid
flowchart TB
    USERS["Owner, Admin, Finance, Sales, Warehouse, Operator"]
    CHANNELS["Web App / Mobile Web / PWA / External API"]
    APP["SMP Application"]
    DOMAINS["Bounded Contexts / Domain Modules"]
    DB[("PostgreSQL")]
    QUEUE["Redis / Queue Workers"]
    FILES["S3-Compatible Object Storage"]
    EXT["Bank / Tax / Marketplace / IoT"]
    OBS["Logs / Metrics / Tracing / Error Monitoring"]

    USERS --> CHANNELS --> APP --> DOMAINS
    DOMAINS --> DB
    DOMAINS --> QUEUE
    DOMAINS --> FILES
    DOMAINS <--> EXT
    APP --> OBS
    QUEUE --> OBS
```

# 3. Domain-Driven Design

## 3.1 Core Domain

Core Domain SMP adalah **Manufacturing Operations & Cost Management**:
- Manufacturing planning.
- Recipe dan BOM versioning.
- Work Order.
- Production execution.
- Material consumption.
- Batch management dan genealogy.
- Yield, loss, scrap, dan rework.
- Quality control.
- Inventory valuation dan manufacturing costing.

## 3.2 Supporting Domains

- Sales & CRM.
- Procurement.
- Inventory & Warehouse.
- Distribution.
- Finance & Accounting.
- Tax.
- Payroll.
- Fixed Assets.
- Reporting & Analytics.

Finance/Accounting diklasifikasikan sebagai supporting domain tetapi memiliki kritikalitas sangat tinggi.

## 3.3 Generic Domains

- Authentication dan authorization.
- Tenant dan company management.
- Audit logging.
- Approval workflow.
- Notification.
- Document management.
- File storage.
- Integration gateway.
- Event infrastructure.
- Feature flags.

## 3.4 Klasifikasi domain

| Domain | Klasifikasi | Prioritas |
|---|---|---|
| Manufacturing Planning & Execution | Core | Sangat tinggi |
| Inventory & Costing | Core | Sangat tinggi |
| Batch Traceability | Core | Sangat tinggi |
| Quality & Compliance | Core pendukung | Tinggi |
| Sales & CRM | Supporting | Tinggi |
| Procurement | Supporting | Tinggi |
| Distribution & Consignment | Supporting strategis | Tinggi |
| Finance & Accounting | Supporting kritikal | Sangat tinggi |
| Tax & Payroll | Supporting | Bertahap |
| Platform & Identity | Generic | Sangat tinggi |
| Intelligence & Integration | Generic/strategic | Bertahap |

## 3.5 Domain model versus database model

Domain model menggambarkan konsep, aturan, perilaku, dan invariant bisnis. Database model menggambarkan cara data disimpan. Developer tidak boleh menerjemahkan setiap class domain secara otomatis menjadi tabel tanpa meninjau aggregate boundary, lifecycle, konsistensi, dan kebutuhan query.

# 4. Bounded Context dan Context Map

## 4.1 Daftar bounded context

| ID | Bounded Context | Tanggung jawab |
|---|---|---|
| BC-01 | Platform & Identity | Tenant, company, branch, user, role, permission, audit |
| BC-02 | Master Data | Product, UOM, customer, supplier, warehouse, price list |
| BC-03 | Sales & CRM | Lead, quotation, sales order, sales return |
| BC-04 | Procurement | Purchase request/order, goods receipt, supplier invoice reference |
| BC-05 | Inventory & Warehouse | Stock movement, reservation, transfer, count, valuation |
| BC-06 | Manufacturing Planning | Recipe, BOM, routing, MRP, production plan |
| BC-07 | Production Execution | Work order execution, material issue/consumption, output, loss, batch |
| BC-08 | Quality & Compliance | Inspection, quality result, quarantine, release, recall |
| BC-09 | Distribution & Fulfillment | Delivery, route, vehicle, consignment, route sales, returns |
| BC-10 | Finance & Accounting | COA, journal, GL, AR/AP, cash/bank, cost accounting |
| BC-11 | Tax & Payroll | Tax rules, tax transaction, tax reporting, payroll |
| BC-12 | Intelligence & Integration | Reporting, KPI, external integration, AI assistant |

## 4.2 Data ownership dan aturan per context

### BC-01 Platform & Identity
**Owns:** `tenants`, `companies`, `branches`, `users`, `roles`, `permissions`, `user_company_access`, `user_branch_access`, `audit_logs`, `feature_flags`.

Aturan:
- Tenant/company context ditentukan pada setiap request bisnis.
- Authorization diperiksa di server.
- RLS menjadi lapisan perlindungan tambahan, bukan pengganti authorization.

### BC-02 Master Data
**Owns:** `products`, `product_variants`, `product_categories`, `units_of_measure`, `uom_conversions`, `customers`, `suppliers`, `warehouses`, `warehouse_locations`, `price_lists`, `tax_classifications`.

Aturan:
- Modul lain menggunakan referensi ID master.
- Perubahan atribut yang berdampak historis harus memiliki audit dan, jika perlu, effective date.
- UOM conversion harus eksplisit dan tervalidasi.

### BC-03 Sales & CRM
**Owns:** `leads`, `opportunities`, `quotations`, `sales_orders`, `sales_order_items`, `sales_returns`.

Aturan:
- Sales Order confirmed menjadi demand fulfillment/produksi.
- Sales tidak mengurangi stok langsung.
- Reservasi dilakukan melalui Inventory application service.
- Revenue recognition ditentukan kebijakan accounting dan kontrak, bukan sekadar status Sales Order.

### BC-04 Procurement
**Owns:** `purchase_requests`, `supplier_quotations`, `purchase_orders`, `purchase_order_items`, `goods_receipts`, `goods_receipt_items`, `supplier_invoice_references`, `purchase_returns`.

Aturan:
- Goods Receipt posted menghasilkan peristiwa penerimaan stok.
- Penerimaan fisik dan pengakuan kewajiban dapat terjadi pada tahapan berbeda.
- Procurement tidak mengubah stock ledger langsung.

### BC-05 Inventory & Warehouse
**Owns:** `stock_movements`, `stock_balances` (projection), `stock_reservations`, `stock_transfers`, `stock_counts`, `inventory_valuation_layers`, `inventory_holds`.

Aturan:
- Stock movement ledger adalah sumber kebenaran kuantitas.
- Stock balance adalah projection yang dapat direkonstruksi.
- Status stok dibedakan: available, reserved, quarantined, damaged, expired, consignment, dan in-transit bila relevan.
- Negative inventory default-nya tidak diizinkan; pengecualian harus menjadi kebijakan eksplisit.

### BC-06 Manufacturing Planning
**Owns:** `recipes`, `recipe_versions`, `recipe_items`, `bills_of_materials`, `bom_versions`, `routings`, `routing_operations`, `production_plans`, `material_requirements`, `work_order_plans`.

Aturan:
- Recipe/BOM dan routing harus berversi.
- Work Order menyimpan snapshot versi yang digunakan.
- Perubahan formula tidak mengubah kebutuhan historis.
- MRP menghasilkan rekomendasi; pembelian/produksi tetap mengikuti approval policy.

### BC-07 Production Execution
**Owns:** `production_runs`, `operation_executions`, `material_issues`, `material_consumptions`, `production_outputs`, `production_losses`, `production_batches`, `labor_records`, `machine_usage_records`.

Aturan:
- Planned dan actual dicatat terpisah.
- Material issue merujuk Work Order dan lot material bila lot tracking aktif.
- Output memiliki status kualitas.
- Penutupan Work Order memerlukan rekonsiliasi material, output, loss, dan biaya.

### BC-08 Quality & Compliance
**Owns:** `quality_specs`, `inspection_plans`, `quality_inspections`, `quality_results`, `non_conformances`, `quality_dispositions`, `recall_cases`.

Aturan:
- QC menentukan disposition produk/material.
- Quarantined/rejected tidak dapat dialokasikan untuk pengiriman normal.
- Hasil QC dapat ditelusuri ke material lot, batch, atau retur.

### BC-09 Distribution & Fulfillment
**Owns:** `delivery_orders`, `delivery_items`, `delivery_routes`, `route_stops`, `vehicle_assignments`, `driver_assignments`, `consignment_orders`, `consignment_settlements`, `route_sales`, `customer_returns`, `delivery_confirmations`.

Aturan:
- Barang dikirim tidak otomatis berarti barang terjual.
- Stok konsinyasi harus tetap dapat diidentifikasi.
- Retur, rusak, expired, hilang, dan tersisa dicatat terpisah.
- Kendaraan dapat dimodelkan sebagai virtual warehouse/location jika sesuai proses.

### BC-10 Finance & Accounting
**Owns:** `chart_of_accounts`, `accounting_periods`, `journal_entries`, `journal_lines`, `account_balances` (projection), `receivables`, `payables`, `cash_transactions`, `bank_transactions`, `cost_allocations`, `posting_rules`, `posting_rule_versions`, `reconciliation_records`.

Aturan:
- Finance pemilik General Ledger.
- Jurnal posted tidak dapat diedit/dihapus.
- Setiap jurnal sumber operasional memiliki source reference.
- Debit dan credit harus balance dalam functional currency.
- Posting rules memiliki versi dan effective date.

### BC-11 Tax & Payroll
**Owns:** `tax_types`, `tax_rule_versions`, `tax_transactions`, `tax_periods`, `tax_reconciliations`, `payroll_runs`, `payroll_items`, `payroll_liabilities`.

Aturan:
- Tax Engine terpisah dari Posting Engine.
- Tarif/aturan dapat berubah menurut jurisdiction dan effective date.
- Tarif tidak boleh di-hardcode dalam business logic.
- Ketentuan pajak divalidasi profesional yang kompeten.

### BC-12 Intelligence & Integration
**Owns:** `dashboard_snapshots`, `kpi_metrics`, `integration_connections`, `integration_logs`, `external_event_mappings`, `notification_jobs`, `reporting_read_models`.

Aturan:
- Dashboard membaca projection/read model, bukan sumber transaksi.
- AI tidak boleh memposting jurnal atau mengubah stok tanpa workflow otorisasi.
- Integrasi eksternal memiliki logging, retry, dan idempotency.

## 4.3 Bounded Context Map

```mermaid
flowchart TB
    subgraph PLATFORM["Platform Foundation"]
        IAM["BC-01 Platform & Identity"]
        MASTER["BC-02 Master Data"]
    end
    subgraph BUSINESS["Business Operations"]
        SALES["BC-03 Sales & CRM"]
        PROC["BC-04 Procurement"]
        DIST["BC-09 Distribution"]
    end
    subgraph MANUFACTURING["Manufacturing Core"]
        PLAN["BC-06 Manufacturing Planning"]
        EXEC["BC-07 Production Execution"]
        QC["BC-08 Quality & Compliance"]
        INV["BC-05 Inventory & Warehouse"]
    end
    subgraph FINANCE["Financial Management"]
        FIN["BC-10 Finance & Accounting"]
        TAX["BC-11 Tax & Payroll"]
    end
    subgraph INTELLIGENCE["Intelligence & Integration"]
        INT["BC-12 Intelligence & Integration"]
    end

    IAM --> MASTER
    MASTER --> SALES
    MASTER --> PROC
    MASTER --> PLAN
    SALES --> PLAN
    SALES --> INV
    PROC --> INV
    PLAN --> EXEC
    INV --> EXEC
    EXEC --> QC
    QC --> INV
    INV --> DIST
    SALES --> DIST
    SALES --> FIN
    PROC --> FIN
    INV --> FIN
    EXEC --> FIN
    DIST --> FIN
    FIN --> TAX
    FIN --> INT
    EXEC --> INT
    QC --> INT
    DIST --> INT
```

> Panah menunjukkan dependency/aliran informasi, bukan izin akses tabel lintas modul.

## 4.4 Pola komunikasi

1. **Synchronous application service:** validasi/tindakan yang membutuhkan hasil langsung, misalnya reservasi stok.
2. **Domain/integration event:** pemberitahuan fakta bisnis yang telah terjadi, misalnya `SalesOrderConfirmed`.
3. **Query/read model:** laporan lintas domain tanpa mengambil alih ownership data.

Hindari dependency melingkar. Jika dua modul saling memanggil terus-menerus, evaluasi kembali ownership use case dan aggregate boundary.

# 5. Manufacturing Domain Model

## 5.1 Dua paradigma manufaktur

### Process Manufacturing
Bahan diproses melalui pencampuran, fermentasi, pemasakan, pemotongan, atau tahapan proses lain. Contoh: tempe, roti, minuman, makanan olahan, kimia.

### Discrete Manufacturing
Komponen dirakit menjadi produk. Contoh: furniture, elektronik, mesin, komponen kendaraan.

Keduanya berbagi core: Product, BOM/Recipe, Routing, Work Order, Material Consumption, Operation, Output, Batch/Serial, QC, dan Costing. Perbedaan ditangani konfigurasi dan extension.

## 5.2 Product model

| Field | Keterangan |
|---|---|
| id | Identifier |
| tenant_id | Tenant pemilik |
| sku | Kode produk |
| name | Nama produk |
| product_type | raw_material, packaging_material, semi_finished, finished_good, consumable, service |
| category_id | Kategori |
| base_uom_id | Satuan dasar |
| tracking_method | none, lot, serial |
| costing_method | Metode costing yang diizinkan |
| shelf_life_days | Masa simpan bila relevan |
| is_active | Status |

Product Variant digunakan untuk ukuran, kemasan, warna, grade, atau karakteristik yang memengaruhi SKU/harga/proses.

Konversi UOM harus eksplisit. Contoh: 1 karung = 25 kg. Jangan menanam angka konversi dalam source code.

## 5.3 BOM dan Recipe

Entitas konseptual:
- `bom`
- `bom_version`
- `bom_item`
- `recipe`
- `recipe_version`
- `recipe_item`
- `recipe_step`
- `recipe_parameter`

Atribut versi:
- version_number
- effective_from
- effective_until
- output_quantity
- output_uom_id
- status
- approved_by
- approved_at

Aturan:
1. Versi yang telah digunakan Work Order tidak boleh diubah retroaktif.
2. Perubahan formula menghasilkan versi baru.
3. Work Order menyimpan referensi dan snapshot versi yang dipakai.
4. Item mendukung planned quantity, expected loss, dan consumption tolerance.
5. Recipe dapat memiliki parameter suhu, durasi, kelembapan, tekanan, ukuran, atau parameter industri.
6. Perubahan versi memiliki alasan dan audit trail.

## 5.4 Routing dan Production Operation

Routing menentukan urutan proses. Contoh Tempe Soya:

1. Penerimaan dan pemeriksaan kedelai.
2. Sortasi dan pencucian.
3. Perendaman.
4. Perebusan.
5. Pengupasan dan pendinginan.
6. Inokulasi ragi.
7. Pengemasan.
8. Fermentasi.
9. Pemeriksaan kualitas.
10. Penyimpanan produk jadi.

Setiap operation dapat memiliki `operation_code`, `operation_name`, `sequence`, `work_center_id`, `planned_duration`, `actual_duration`, `input_quantity`, `output_quantity`, `loss_quantity`, `quality_checkpoint`, dan `process_parameters`.

Routing harus configurable dan versioned.

## 5.5 Work Order lifecycle

Status:
`draft → planned → approved → released → in_progress → completed → closed`

Status tambahan: `on_hold`, `cancelled`.

| Status | Aturan |
|---|---|
| draft | Dapat diedit |
| planned | Material/kapasitas dihitung |
| approved | Mendapat otorisasi |
| released | Boleh dieksekusi |
| in_progress | Actual dicatat |
| completed | Output tercatat; pemeriksaan penutupan |
| closed | Rekonsiliasi selesai |
| on_hold | Eksekusi dihentikan sementara |
| cancelled | Dibatalkan dengan alasan dan audit |

Work Order released tidak boleh dihapus. Pembatalan memproses dampak reservation, issue, dan biaya.

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Planned
    Planned --> Approved
    Approved --> Released
    Released --> InProgress
    InProgress --> OnHold
    OnHold --> InProgress
    InProgress --> Completed
    Completed --> Closed
    Draft --> Cancelled
    Planned --> Cancelled
    Approved --> Cancelled
    Released --> Cancelled: controlled cancellation only
    Closed --> [*]
    Cancelled --> [*]
```

## 5.6 Material Requirement Planning (MRP)

MRP menggunakan:
- Confirmed Sales Order.
- Production Forecast.
- Safety Stock.
- Existing Inventory.
- Reserved Inventory.
- Open Purchase Order.
- Open Work Order.
- BOM/Recipe version.
- Lead Time.
- Minimum order quantity/lot sizing bila digunakan.

```text
Available Stock =
    On-hand Stock
    - Reserved Stock
    - Quarantined Stock
    - Expired Stock
    - Other Unavailable Stock

Net Requirement =
    Gross Requirement
    + Safety Stock
    - Available Stock
    - Confirmed Incoming Supply
```

MRP menghasilkan rekomendasi Purchase Request, Production Plan, atau Stock Transfer Request. MRP tidak otomatis membuat pembelian tanpa approval policy.

## 5.7 Production execution

Planned dan actual wajib dipisahkan.

| Material | Planned | Actual | Variance |
|---|---:|---:|---:|
| Kedelai | 100 kg | 103 kg | +3 kg |
| Ragi | 0,50 kg | 0,52 kg | +0,02 kg |
| Kemasan | 200 unit | 205 unit | +5 unit |

Entitas konseptual:
- `production_run`
- `operation_execution`
- `material_issue`
- `material_consumption`
- `production_output`
- `production_loss`
- `production_batch`
- `labor_record`
- `machine_usage_record`

Material consumption terhubung ke Work Order dan, jika lot tracking aktif, ke lot bahan yang benar-benar digunakan.

## 5.8 Batch dan traceability

Atribut batch minimum:
- batch_number
- tenant_id
- product_id
- work_order_id
- production_date
- expiry_date
- quantity_produced
- quantity_accepted
- quantity_rejected
- status

Genealogy harus menjawab:
- Lot bahan baku apa yang digunakan?
- Work Order mana yang menghasilkan batch?
- Routing/operation apa yang dilalui?
- Work center/mesin mana yang digunakan?
- Operator/supervisor siapa?
- QC result apa yang tercatat?
- Batch dikirim ke pelanggan/mitra mana?

Dukung **backward trace** (produk ke bahan/proses sumber) dan **forward trace** (lot bahan ke batch dan pelanggan terdampak).

## 5.9 Yield, loss, scrap, dan rework

- **Good Output:** output yang diterima sebagai produk layak.
- **Rejected Output:** output tidak memenuhi spesifikasi.
- **Scrap:** material/output yang tidak dapat digunakan kembali.
- **Rework:** produk yang perlu diproses ulang.
- **Process Loss:** kehilangan proses yang dapat diukur.

```text
Yield (%) = Good Output Quantity / Total Input Quantity × 100
Loss (%) = Process Loss Quantity / Total Input Quantity × 100
```

Rumus hanya valid jika basis satuan konsisten. Setiap loss memiliki reason code. Rework tidak boleh dihitung sebagai good output baru tanpa mencegah double counting.

## 5.10 Quality Control

QC dapat dilakukan pada incoming material, in-process production, finished goods, dan customer return.

Status: `pending_inspection`, `accepted`, `rejected`, `quarantined`, `released`.

QC mendukung parameter numerik, teks, pilihan, rentang toleransi, bukti foto/dokumen, inspector, waktu, dan disposition.

Produk quarantined/rejected tidak boleh dialokasikan untuk pengiriman normal.

## 5.11 Expiry dan FEFO

Untuk produk dengan masa simpan, dukung production date, expiry date, shelf life, batch availability, expiry alert, dan FEFO (First Expired, First Out).

Produk expired diblokir dari transaksi normal dan diproses melalui retur, write-off, atau disposition yang sesuai.

## 5.12 Manufacturing domain diagram

```mermaid
flowchart TD
    DEMAND["Sales Demand / Forecast"]
    MRP["Material Requirement Planning"]
    RECIPE["Recipe / BOM Version"]
    ROUTING["Routing Version"]
    PLAN["Production Plan"]
    WO["Work Order"]
    RESERVE["Material Reservation"]
    ISSUE["Material Issue"]
    RUN["Production Run"]
    CONSUME["Actual Material Consumption"]
    OUTPUT["Production Output"]
    BATCH["Production Batch"]
    QC["Quality Inspection"]
    DISP{"QC Disposition"}
    FG["Released Finished Goods"]
    LOSS["Reject / Scrap / Rework / Loss"]
    COST["Actual Cost Calculation"]

    DEMAND --> MRP
    RECIPE --> MRP
    MRP --> PLAN --> WO
    ROUTING --> WO
    WO --> RESERVE --> ISSUE --> RUN
    RUN --> CONSUME
    RUN --> OUTPUT --> BATCH --> QC --> DISP
    DISP -->|Accepted| FG
    DISP -->|Rejected / Hold| LOSS
    CONSUME --> COST
    FG --> COST
    LOSS --> COST
```

# 6. Distribution dan Consignment

## 6.1 Distribution lifecycle

`Sales Order → Delivery Planning → Picking → Dispatch → Delivery Confirmation → Settlement`

Status delivery: `draft`, `planned`, `picked`, `dispatched`, `partially_delivered`, `delivered`, `returned`, `closed`, `cancelled`.

## 6.2 Route sales

Dukung Route, Vehicle, Driver, Salesperson, Opening Stock, Customer Visit, Cash Sale, Credit Sale, Collection, Return, Damaged/Expired Goods, Closing Stock, Daily Settlement.

Kendaraan dapat menjadi virtual warehouse/location. Transfer ke kendaraan harus dicatat sebagai stock movement.

## 6.3 Consignment lifecycle

1. Barang dialokasikan untuk konsinyasi.
2. Barang dikirim ke lokasi mitra.
3. Barang dicatat sebagai stok konsinyasi.
4. Mitra melaporkan barang terjual.
5. Sisa barang direkonsiliasi.
6. Barang rusak, expired, atau hilang dicatat terpisah.
7. Revenue/piutang diakui sesuai kontrak dan kebijakan.
8. Settlement dilakukan.

Barang yang dikirim ke mitra tidak otomatis menjadi penjualan final.

## 6.4 Consignment reconciliation

```text
Opening Consignment Stock
+ Quantity Delivered
- Quantity Sold
- Quantity Returned
- Quantity Damaged/Expired
- Approved Quantity Loss
= Closing Consignment Stock
```

Selisih yang tidak dapat dijelaskan menghasilkan exception dan memerlukan pemeriksaan/approval.

## 6.5 Distribution diagram

```mermaid
flowchart TD
    SO["Sales Order / Consignment Request"]
    PLAN["Delivery & Route Planning"]
    PICK["Picking and Loading"]
    DISPATCH["Dispatch / Transfer"]
    CONFIRM["Delivery Confirmation"]
    TYPE{"Fulfillment Type"}
    DIRECT["Direct Sale"]
    CONSIGN["Consignment Stock"]
    REPORT["Partner Sales Report"]
    RETURN["Return / Damage / Expiry"]
    RECON["Stock Reconciliation"]
    SETTLE["Settlement"]
    FIN["Finance Posting"]

    SO --> PLAN --> PICK --> DISPATCH --> CONFIRM --> TYPE
    TYPE -->|Direct| DIRECT --> FIN
    TYPE -->|Consignment| CONSIGN --> REPORT
    CONSIGN --> RETURN
    REPORT --> RECON
    RETURN --> RECON
    RECON --> SETTLE --> FIN
```

# 7. Finance, Accounting, Costing, dan Tax

## 7.1 Prinsip integrasi

Modul operasional menghasilkan fakta bisnis. Finance menerima fakta yang memenuhi syarat posting dan menerjemahkannya menjadi jurnal sesuai kebijakan akuntansi.

**Operational Transaction → Accounting Event → Posting Rule → Journal Entry → General Ledger**

Finance tidak boleh menghitung ulang transaksi operasional dengan cara yang memutus keterlacakan sumber.

## 7.2 Chart of Accounts

Kategori minimum:
- Assets.
- Liabilities.
- Equity.
- Revenue.
- Cost of Goods Sold.
- Operating Expenses.
- Other Income.
- Other Expenses.

Atribut account:
`account_code`, `account_name`, `account_type`, `normal_balance`, `parent_account_id`, `is_postable`, `is_active`, `effective_from`, `effective_until`.

Account yang pernah digunakan tidak boleh dihapus fisik; penonaktifan mempertahankan histori.

## 7.3 Double-entry accounting

Setiap journal entry wajib memenuhi:

```text
Total Debit = Total Credit
```

Journal header:
- journal_number
- tenant_id
- company_id
- accounting_period_id
- journal_date
- source_context
- source_type
- source_id
- posting_rule_version
- status
- posted_at
- created_by

Journal line:
- account_id
- debit
- credit
- currency
- exchange_rate
- functional_currency_amount
- description
- branch_id
- cost_center_id
- project_id

Untuk multi-currency, simpan nilai transaksi, kurs, dan nilai functional currency. Aturan pembulatan harus ditetapkan.

## 7.4 Journal lifecycle

`draft → validated → posted`

Setelah posted:
- Tidak boleh diedit atau dihapus.
- Koreksi menggunakan reversal atau adjustment.
- Reversal merujuk jurnal asal.
- Tanggal koreksi mengikuti kebijakan period closing.

## 7.5 Posting rules

Posting Rule memetakan transaksi operasional ke akun dan dimensi keuangan.

Field konseptual:
`rule_code`, `source_event_type`, `effective_from`, `effective_until`, `version`, `debit_account_mapping`, `credit_account_mapping`, `dimensions_mapping`, `validation_policy`, `approval_policy`.

### Contoh jurnal ilustratif

**Penerimaan bahan baku** (jika menggunakan GR/IR clearing):

| Account | Debit | Credit |
|---|---:|---:|
| Raw Material Inventory | xxx | — |
| GR/IR Clearing | — | xxx |

**Pengeluaran bahan ke produksi:**

| Account | Debit | Credit |
|---|---:|---:|
| Work in Process (WIP) | xxx | — |
| Raw Material Inventory | — | xxx |

**Pengakuan hasil produksi:**

| Account | Debit | Credit |
|---|---:|---:|
| Finished Goods Inventory | xxx | — |
| Work in Process (WIP) | — | xxx |

**Penjualan:**

| Account | Debit | Credit |
|---|---:|---:|
| Accounts Receivable / Cash | xxx | — |
| Sales Revenue | — | xxx |

**Pengakuan HPP:**

| Account | Debit | Credit |
|---|---:|---:|
| Cost of Goods Sold | xxx | — |
| Finished Goods Inventory | — | xxx |

**Write-off barang rusak/expired:**

| Account | Debit | Credit |
|---|---:|---:|
| Inventory Loss / Write-off Expense | xxx | — |
| Inventory | — | xxx |

> Contoh ilustratif. Akun, waktu pengakuan, pengukuran persediaan, perlakuan pajak, dan jurnal final harus ditetapkan dalam D4 Accounting & Tax Architecture dan divalidasi akuntan kompeten.

## 7.6 Accounting integration contract

Event yang berdampak keuangan membawa minimal:
- event_id
- event_type
- event_version
- tenant_id
- company_id
- source_context
- source_type
- source_id
- transaction_date
- currency
- amount atau referensi detail transaksi
- dimensions
- occurred_at
- correlation_id
- idempotency_key

Posting Service:
1. Validasi schema dan versi event.
2. Validasi tenant/company.
3. Periksa idempotency dan source reference.
4. Pilih posting rule berdasarkan effective date.
5. Tentukan akun dan dimensi.
6. Buat journal draft.
7. Validasi debit/credit dan periode.
8. Posting sesuai policy.
9. Simpan source reference.
10. Terbitkan event hasil posting.

## 7.7 Idempotency

Unique source reference minimum:

```text
tenant_id + company_id + source_context + source_type + source_id + posting_purpose
```

Event berulang tidak boleh menghasilkan jurnal duplikat. Consumer mengembalikan hasil sebelumnya atau melakukan retry aman.

## 7.8 Cost accounting

SMP perlu mendukung Standard Cost, Actual Cost, Weighted Average, dan FIFO jika dipilih serta sesuai kebijakan. Metode ditentukan pada tingkat company atau kelompok persediaan sesuai kebijakan yang disetujui.

Komponen biaya:
- Direct Material.
- Direct Labor.
- Machine/Process Cost.
- Manufacturing Overhead.
- Packaging Cost.
- Rework Cost.
- Production Loss sesuai perlakuan yang ditetapkan.

```text
Total Manufacturing Cost =
    Direct Material Cost
    + Direct Labor Cost
    + Allocated Manufacturing Overhead
    + Other Eligible Production Cost

Cost per Good Unit =
    Allocated Cost of Good Output / Good Output Quantity
```

Driver alokasi dapat berupa machine hours, labor hours, production quantity, batch count, atau process-specific driver. Metode harus berversi dan dapat diaudit. Perlakuan abnormal loss, scrap, dan rework ditetapkan eksplisit.

## 7.9 WIP reconciliation

```text
Opening WIP
+ Material Issued
+ Direct Labor Applied
+ Overhead Applied
- Cost Transferred to Finished Goods
- Approved Write-off / Variance
= Closing WIP
```

Rumus rinci mengikuti metode costing dan kebijakan akuntansi yang dipilih.

## 7.10 Period closing

Status: `open`, `soft_closed`, `closed`, `reopened_with_approval`.

Pemeriksaan minimum:
- Unposted source transactions.
- Inventory reconciliation.
- WIP reconciliation.
- AR/AP reconciliation.
- Bank reconciliation.
- Journal balance.
- Suspense account review.
- Tax reconciliation.
- Approval dan audit.

## 7.11 Tax architecture

Tax Engine terpisah dari Posting Engine, terintegrasi melalui tax transaction records.

Tax Rule:
`jurisdiction`, `tax_type`, `rate_or_formula`, `calculation_method`, `effective_from`, `effective_until`, `applicable_transaction_type`, `exemption_conditions`, `rule_version`, `legal_reference`.

Tarif, ambang batas, dan aturan pajak Indonesia harus diverifikasi terhadap peraturan yang berlaku pada saat implementasi. Jangan mengunci tarif dalam kode. Perubahan aturan tidak boleh mengubah hasil historis transaksi yang telah diproses.

## 7.12 Accounting integration diagram

```mermaid
flowchart TB
    SALES["Sales Context"]
    PROC["Procurement Context"]
    INV["Inventory Context"]
    PROD["Production Context"]
    DIST["Distribution Context"]
    EVENT["Accounting-Relevant Events"]
    OUTBOX["Transactional Outbox"]
    CONSUMER["Finance Event Consumer"]
    IDEM["Idempotency / Source Reference Check"]
    RULES["Versioned Posting Rules"]
    POST["Accounting Posting Service"]
    VALIDATE["Journal & Period Validation"]
    GL[("General Ledger")]
    REPORT["Financial Statements"]
    TAX["Tax Engine"]
    RECON["Operational-to-Financial Reconciliation"]

    SALES --> EVENT
    PROC --> EVENT
    INV --> EVENT
    PROD --> EVENT
    DIST --> EVENT
    EVENT --> OUTBOX --> CONSUMER --> IDEM
    RULES --> POST
    IDEM --> POST --> VALIDATE --> GL
    GL --> REPORT
    GL --> TAX
    GL --> RECON
    INV --> RECON
    PROD --> RECON
```

# 8. Ledger dan Data Ownership

## 8.1 Single source of truth

| Data | Pemilik |
|---|---|
| Product, Customer, Supplier | Master Data |
| Sales Order | Sales |
| Purchase Order | Procurement |
| Stock Movement | Inventory |
| Recipe/BOM/Routing | Manufacturing Planning |
| Production Actual | Production Execution |
| Quality Result | Quality |
| Delivery/Consignment | Distribution |
| Journal dan GL | Finance |
| Tax Transaction | Tax |
| Dashboard Projection | Intelligence |

## 8.2 Append-only ledger

Stock Movement dan Journal Entry posted bersifat append-only. Koreksi menggunakan reversal, adjustment, atau compensating transaction.

Saldo stok dan saldo akun adalah projection/materialized balance yang dapat dibangun ulang dari ledger dan transaksi sumber.

## 8.3 Transaction boundaries

Operasi yang mengubah beberapa record dalam satu bounded context menggunakan database transaction yang sesuai. Contoh:
- Posting stock movement dan balance projection.
- Posting journal header dan journal lines.
- Konfirmasi material issue dan consumption record.

Jangan mengandalkan satu transaksi database global lintas domain. Gunakan transactional outbox, event, consumer idempotent, dan rekonsiliasi.

## 8.4 Ledger diagram

```mermaid
flowchart TB
    subgraph SOURCES["Operational Sources"]
        SO["Sales Transactions"]
        GR["Goods Receipts"]
        WO["Work Orders"]
        PROD["Production Outputs"]
        DEL["Delivery / Returns"]
    end
    subgraph LEDGERS["Authoritative Ledgers"]
        STOCK["Stock Movement Ledger"]
        JOURNAL["Accounting Journal Ledger"]
    end
    subgraph READS["Derived Read Models"]
        SB["Stock Balance"]
        AB["Account Balance"]
        WIP["WIP / Cost Summary"]
        DASH["Dashboard / KPI"]
    end
    SO --> STOCK
    GR --> STOCK
    WO --> STOCK
    PROD --> STOCK
    DEL --> STOCK
    SO --> JOURNAL
    GR --> JOURNAL
    STOCK --> JOURNAL
    PROD --> JOURNAL
    DEL --> JOURNAL
    STOCK --> SB
    JOURNAL --> AB
    STOCK --> WIP
    JOURNAL --> WIP
    SB --> DASH
    AB --> DASH
    WIP --> DASH
```

# 9. Event-Driven Integration

## 9.1 Event envelope

```json
{
  "event_id": "uuid",
  "event_type": "SalesOrderConfirmed",
  "event_version": 1,
  "occurred_at": "2026-12-17T10:00:00Z",
  "tenant_id": "uuid",
  "company_id": "uuid",
  "branch_id": "uuid",
  "aggregate_type": "SalesOrder",
  "aggregate_id": "uuid",
  "aggregate_version": 3,
  "correlation_id": "uuid",
  "causation_id": "uuid",
  "idempotency_key": "string",
  "payload": {}
}
```

Ini adalah kontrak konseptual. Schema final menggunakan JSON Schema atau validasi setara.

## 9.2 Core event catalog

**Sales:** `SalesOrderConfirmed`, `SalesOrderCancelled`, `SalesReturnApproved`.

**Procurement:** `PurchaseOrderApproved`, `GoodsReceiptPosted`, `SupplierInvoiceRecorded`.

**Inventory:** `StockReserved`, `StockMovementPosted`, `StockTransferCompleted`, `StockAdjustmentPosted`.

**Manufacturing:** `BomVersionActivated`, `WorkOrderReleased`, `MaterialIssued`, `ProductionOutputRecorded`, `ProductionBatchCreated`, `WorkOrderCompleted`.

**Quality:** `QualityInspectionCompleted`, `BatchReleased`, `BatchRejected`.

**Distribution:** `DeliveryDispatched`, `DeliveryConfirmed`, `ConsignmentSettlementPosted`, `CustomerReturnReceived`.

**Finance:** `AccountingEventReceived`, `JournalPosted`, `JournalReversed`, `AccountingPeriodClosed`.

## 9.3 Reliability requirements

- Transactional outbox.
- Idempotent consumer.
- Retry dengan exponential backoff.
- Dead-letter queue.
- Event schema validation.
- Event version compatibility.
- Correlation ID dan causation ID.
- Monitoring backlog.
- Controlled replay.
- Consumer failure alert.
- Reconciliation process.

Jangan mengasumsikan event diterima tepat satu kali atau selalu sesuai urutan. Gunakan aggregate version dan idempotency.

## 9.4 Event flow sequence

```mermaid
sequenceDiagram
    participant S as Sales Module
    participant DB as PostgreSQL
    participant O as Outbox Publisher
    participant Q as Queue
    participant M as Manufacturing Planning
    participant F as Finance

    S->>DB: Confirm order + insert outbox event
    DB-->>S: Commit transaction
    O->>DB: Read unpublished outbox
    O->>Q: Publish SalesOrderConfirmed
    Q->>M: Deliver event
    M->>M: Validate schema, tenant, idempotency
    M->>DB: Save demand requirement
    Q->>F: Deliver eligible accounting event
    F->>F: Apply posting policy and source check
```

# 10. Application dan Deployment Architecture

## 10.1 Technology baseline

| Layer | Teknologi |
|---|---|
| Backend | Laravel / PHP 8.3+ |
| Frontend | Vue 3 |
| Server-driven UI | Inertia.js |
| Styling | Tailwind CSS |
| Database | PostgreSQL 16 |
| Cache/Queue | Redis |
| Object Storage | S3-compatible / MinIO |
| API | REST/JSON `/api/v1` |
| Web Auth | Secure session |
| API Auth | Sanctum/OAuth2 sesuai kebutuhan |
| Background Jobs | Laravel Queue |
| Observability | Logs, metrics, tracing, error tracking |

Versi framework/dependency harus dikunci dalam dependency manifest dan diuji sebelum release.

## 10.2 Modular monolith structure

```text
app/
└── Modules/
    ├── Platform/
    │   ├── Domain/
    │   ├── Application/
    │   ├── Infrastructure/
    │   └── Presentation/
    ├── MasterData/
    ├── Sales/
    ├── Procurement/
    ├── Inventory/
    ├── ManufacturingPlanning/
    ├── ProductionExecution/
    ├── Quality/
    ├── Distribution/
    ├── Finance/
    ├── TaxPayroll/
    └── Intelligence/
```

Layer:
- **Domain:** entity, value object, aggregate, domain service, domain event, invariant.
- **Application:** use case, command/query handler, orchestration.
- **Infrastructure:** repository implementation, database mapping, queue, storage, external adapter.
- **Presentation:** HTTP controller, request validation, resource, Inertia page/API.

Domain layer tidak bergantung pada controller/UI. Framework ditempatkan terutama di infrastructure/presentation.

## 10.3 Application architecture diagram

```mermaid
flowchart TB
    CLIENT["Web / PWA / External API"]
    HTTP["HTTP Controllers / Inertia"]
    APP["Application Layer: Use Cases"]
    DOMAIN["Domain Layer: Aggregates, Entities, Rules"]
    PORTS["Ports / Interfaces"]
    INFRA["Infrastructure Adapters"]
    DB[("PostgreSQL")]
    REDIS[("Redis")]
    STORAGE["Object Storage"]
    EXT["External APIs"]

    CLIENT --> HTTP --> APP --> DOMAIN
    DOMAIN --> PORTS
    PORTS --> INFRA
    INFRA --> DB
    INFRA --> REDIS
    INFRA --> STORAGE
    INFRA <--> EXT
```

## 10.4 Deployment architecture

```mermaid
flowchart TB
    USERS["Browser / Mobile Users"]
    EDGE["DNS / TLS / Reverse Proxy / CDN"]
    WEB["Laravel Web Application"]
    WORKERS["Queue Workers"]
    SCHED["Scheduler"]
    DB[("PostgreSQL Primary")]
    REPLICA[("Optional Read Replica")]
    REDIS[("Redis")]
    OBJECT["S3 / MinIO"]
    MON["Monitoring / Logs / Traces"]
    BACKUP["Backup + WAL / PITR"]

    USERS --> EDGE --> WEB
    WEB --> DB
    WEB --> REDIS
    WEB --> OBJECT
    REDIS --> WORKERS
    WORKERS --> DB
    WORKERS --> OBJECT
    SCHED --> WEB
    WEB --> MON
    WORKERS --> MON
    DB --> BACKUP
    DB --> REPLICA
```

## 10.5 Deployment strategy

Tahap awal:
- Satu aplikasi modular monolith.
- Satu PostgreSQL primary.
- Redis untuk cache/queue.
- Worker terpisah dari web process.
- Object storage terpisah.
- Backup dan monitoring.

Scale-out:
- Tambah stateless web instances.
- Tambah queue workers sesuai antrean.
- Tambah read replica jika beban baca memerlukan.
- Dedicated tenant deployment jika kebutuhan keamanan, regulasi, atau performa menuntut.

Microservices hanya dipertimbangkan jika kebutuhan independensi deployment, scaling, ownership tim, atau isolasi operasional telah terbukti.

# 11. Multi-Tenancy, Security, dan Audit

## 11.1 Tenant model

- Tenant: batas pelanggan SaaS.
- Company: badan usaha/legal entity di tenant.
- Branch: lokasi/cabang operasional.
- Warehouse: lokasi penyimpanan.
- User: identitas pengguna dengan akses terotorisasi.

Setiap tabel bisnis wajib memiliki `tenant_id`. Tabel yang membutuhkan legal entity memiliki `company_id`. Transaksi cabang memiliki `branch_id` bila relevan.

## 11.2 Data isolation

Terapkan kombinasi:
- PostgreSQL Row-Level Security.
- Tenant-aware application scope.
- Authorization di application layer.
- Foreign key dan unique constraints yang mempertimbangkan tenant.
- Automated tenant isolation tests.
- Audit akses lintas company/branch.

RLS menggunakan tenant context yang ditetapkan secara aman pada koneksi/transaksi database. Jangan mempercayai tenant ID bebas dari client.

## 11.3 Security controls

1. Role-Based Access Control.
2. Company/branch-level access.
3. Separation of Duties.
4. Approval matrix.
5. Audit trail.
6. Secure password/session handling.
7. TLS.
8. Encryption at rest untuk backup/data sensitif sesuai kebutuhan.
9. Secret management.
10. Rate limiting.
11. API authentication/authorization.
12. Tenant isolation.
13. Backup dan disaster recovery.
14. Validasi upload dan file access.
15. Proteksi CSRF, XSS, SQL injection, dan insecure direct object reference.

## 11.4 Audit record

Audit minimal mencatat `actor_id`, `tenant_id`, `company_id`, `action`, `entity_type`, `entity_id`, `timestamp`, perubahan relevan, `reason`, `correlation_id`, dan metadata perangkat/IP sesuai kebijakan privasi.

Audit trail tidak boleh dapat diubah pengguna operasional biasa. Retention policy harus ditetapkan.

## 11.5 Approval dan separation of duties

Contoh:
- Pembuat purchase request tidak otomatis menjadi satu-satunya approver.
- Operator tidak otomatis menyetujui QC sendiri jika kebijakan mengharuskan pemeriksa terpisah.
- Pembuat jurnal manual tidak otomatis menjadi approver.
- Perubahan rekening supplier memerlukan kontrol tambahan sebelum pembayaran.

Approval matrix dikonfigurasi per company dan jenis transaksi.

# 12. API dan Application Contracts

## 12.1 API standards

- Prefix `/api/v1`.
- JSON.
- Authentication dan authorization wajib.
- Validasi tenant/company context pada transaksi.
- `Idempotency-Key` untuk endpoint pembuatan transaksi.
- Cursor pagination untuk dataset besar.
- Error response konsisten dan tidak membocorkan detail internal.
- Perubahan status menggunakan command/action eksplisit, bukan update status bebas.

Endpoint konseptual:

```text
POST   /api/v1/sales-orders
POST   /api/v1/sales-orders/{id}/confirm
POST   /api/v1/work-orders
POST   /api/v1/work-orders/{id}/release
POST   /api/v1/work-orders/{id}/material-issues
POST   /api/v1/work-orders/{id}/production-outputs
POST   /api/v1/quality-inspections
POST   /api/v1/delivery-orders/{id}/dispatch
POST   /api/v1/consignments/{id}/settlements
POST   /api/v1/journals/{id}/post
POST   /api/v1/journals/{id}/reverse
```

Endpoint final ditetapkan dalam API Specification terpisah.

## 12.2 Core application use cases

**Manufacturing:** `CreateRecipe`, `ActivateRecipeVersion`, `CalculateMaterialRequirements`, `CreateProductionPlan`, `CreateWorkOrder`, `ApproveWorkOrder`, `ReleaseWorkOrder`, `IssueMaterials`, `RecordMaterialConsumption`, `RecordProductionOutput`, `CompleteWorkOrder`.

**Inventory:** `ReserveStock`, `PostStockMovement`, `TransferStock`, `PerformStockCount`, `QuarantineStock`, `ReleaseQuarantinedStock`.

**Quality:** `CreateInspection`, `RecordInspectionResult`, `ReleaseBatch`, `RejectBatch`.

**Distribution:** `CreateDeliveryOrder`, `DispatchDelivery`, `ConfirmDelivery`, `RecordConsignmentSettlement`, `ReconcileRouteSales`.

**Finance:** `ProcessAccountingEvent`, `CreateManualJournal`, `PostJournal`, `ReverseJournal`, `CloseAccountingPeriod`, `ReconcileInventoryLedger`.

## 12.3 Business validation

Validasi penting berada di server/domain/application layer, bukan hanya frontend:
- Stok tidak negatif kecuali policy mengizinkan.
- Work Order tidak released tanpa approval.
- Produk expired tidak dikirim.
- Batch quarantined tidak dijual.
- Jurnal tidak balance tidak boleh diposting.
- Periode closed tidak menerima posting normal.
- Material issue di atas toleransi memerlukan otorisasi.
- Konsinyasi tidak ditutup jika exception belum disetujui.

# 13. Business Workflows

## 13.1 Order-to-production

1. Customer membuat pesanan.
2. Sales mengonfirmasi Sales Order.
3. Inventory memeriksa stok tersedia.
4. Jika cukup, stok direservasi.
5. Jika kurang, Manufacturing Planning membuat demand.
6. MRP menghitung kebutuhan material.
7. Jika material kurang, Procurement membuat Purchase Request.
8. Setelah material tersedia, Work Order disetujui dan dirilis.
9. Production Execution mencatat issue dan actual consumption.
10. Operator mencatat output, batch, dan loss.
11. QC memeriksa hasil.
12. Batch accepted masuk Finished Goods Inventory.
13. Distribution melakukan fulfillment.
14. Finance memproses jurnal sesuai peristiwa yang memenuhi syarat pengakuan.

```mermaid
flowchart TD
    A["Sales Order Confirmed"] --> B["Check Available Finished Goods"]
    B --> C{"Enough Stock?"}
    C -->|Yes| D["Reserve Stock"] --> N["Fulfillment"]
    C -->|No| E["Create Production Demand"] --> F["MRP Calculation"]
    F --> G{"Material Available?"}
    G -->|No| H["Purchase Request / Approval"] --> I["PO & Goods Receipt"] --> F
    G -->|Yes| J["Approve and Release Work Order"]
    J --> K["Material Issue"] --> L["Production Execution"] --> M["Output, Batch & QC"]
    M --> O{"Accepted?"}
    O -->|Yes| P["Finished Goods Stock"] --> N
    O -->|No| Q["Rework / Reject / Scrap"]
```

## 13.2 Procure-to-stock

1. Purchase Request.
2. Approval.
3. Purchase Order.
4. Goods Receipt.
5. Quality inspection bila diwajibkan.
6. Stock Movement.
7. Supplier Invoice.
8. Accounts Payable.
9. Payment.
10. Bank Reconciliation.

## 13.3 Production-to-cost

1. Work Order dirilis.
2. Material dikeluarkan ke WIP.
3. Actual consumption dicatat.
4. Labor dan overhead dikumpulkan.
5. Output dan QC disposition dicatat.
6. Biaya dialokasikan sesuai metode costing.
7. Variance dihitung.
8. Finished Goods dinilai.
9. Finance menerima dampak jurnal.
10. WIP dan inventory direkonsiliasi.

## 13.4 Consignment-to-cash

1. Barang dipindahkan ke lokasi konsinyasi.
2. Stok ditandai sebagai consignment stock.
3. Mitra melaporkan barang terjual.
4. Sistem merekonsiliasi stok awal, kirim, jual, retur, rusak, dan sisa.
5. Revenue/piutang diakui sesuai kontrak/kebijakan.
6. Settlement dilakukan.
7. Finance mencocokkan piutang dan kas.

## 13.5 End-to-end workflow diagram

```mermaid
flowchart LR
    subgraph PLAN["Plan"]
        DEMAND["Demand"] --> MRP["MRP"] --> WO["Work Order"]
    end
    subgraph SOURCE["Source"]
        PR["Purchase Request"] --> PO["Purchase Order"] --> GR["Goods Receipt"]
    end
    subgraph MAKE["Make"]
        ISSUE["Material Issue"] --> RUN["Production Run"] --> OUTPUT["Output & Batch"] --> QC["Quality Control"]
    end
    subgraph DELIVER["Deliver"]
        FG["Finished Goods"] --> DELIVERY["Delivery"] --> CUSTOMER["Customer"]
    end
    subgraph ACCOUNT["Account"]
        COST["Costing"] --> GL["General Ledger"] --> REPORT["Financial Reports"]
    end
    MRP --> PR
    WO --> ISSUE
    GR --> ISSUE
    QC --> FG
    ISSUE --> COST
    OUTPUT --> COST
    FG --> COST
    DELIVERY --> GL
```

# 14. Non-Functional Requirements

Target berikut adalah baseline awal dan harus dibuktikan melalui pengujian dengan dataset/beban yang disepakati.

| Area | Target awal |
|---|---|
| Transaction integrity | Tidak ada transaksi stok/jurnal parsial yang tidak konsisten |
| Tenant isolation | 100% lulus automated isolation tests |
| Core domain tests | Coverage minimal 80% sebagai target awal |
| Critical workflows | E2E tests wajib |
| Journal | Golden tests untuk posting rules |
| Inventory | Ledger-to-balance reconciliation tests |
| API performance | p95 ≤ 500 ms untuk query standar setelah profil beban ditentukan |
| Backup | Daily snapshot + WAL/PITR |
| RPO | ≤ 15 menit sebagai target |
| RTO | ≤ 4 jam sebagai target |
| Restore test | Minimal setiap kuartal |
| Observability | Structured logs, metrics, traces, error monitoring |
| Queue | Retry, dead-letter, backlog alert |
| Accessibility | WCAG 2.1 AA sebagai target desain |
| Offline | Hanya workflow dengan conflict handling eksplisit |

## 14.1 Observability

Log terstruktur menyertakan timestamp, level, module, tenant_id, company_id, user_id bila relevan, trace_id, correlation_id, dan request/job identifier.

Jangan mencatat password, token, secret, atau data sensitif yang tidak diperlukan.

## 14.2 Backup dan disaster recovery

- Backup snapshot terjadwal.
- WAL archiving/PITR.
- Enkripsi backup.
- Pemisahan akses backup dari aplikasi.
- Restore test berkala.
- Disaster recovery runbook.
- RPO/RTO diuji, bukan hanya ditulis.

## 14.3 Offline support

Setiap workflow offline menentukan:
- Data yang boleh disimpan lokal.
- Masa berlaku data lokal.
- Idempotency key transaksi.
- Potensi konflik dan resolusinya.
- Sinkronisasi/retry.
- Status sinkronisasi.
- Pencegahan transaksi ganda.

# 15. Testing dan Acceptance Criteria

## 15.1 Domain tests

Wajib mencakup BOM/Recipe versioning, UOM conversion, MRP, Work Order transitions, material variance, yield, batch genealogy, FEFO, inventory valuation, cost allocation, journal balancing, posting rule effective date, period closing, consignment reconciliation, dan tenant isolation.

## 15.2 Integration tests

- Sales → Inventory.
- Sales → Manufacturing Planning.
- Procurement → Inventory.
- Inventory → Production.
- Production → Quality.
- Production → Costing.
- Distribution → Finance.
- Inventory → Finance.
- Finance → Tax.
- Outbox → consumer.
- Duplicate event → idempotent result.

## 15.3 Critical acceptance criteria

Sistem layak untuk pilot jika:
1. Setiap stock movement memiliki referensi sumber.
2. Saldo stok dapat direkonsiliasi dengan stock ledger.
3. Work Order menyimpan versi BOM/Recipe.
4. Planned dan actual consumption dapat dibandingkan.
5. Batch dapat ditelusuri dari bahan baku sampai pelanggan.
6. Produk expired/quarantined tidak dapat dijual normal.
7. HPP dihitung dari data biaya dan output dengan metode terdokumentasi.
8. Journal entry selalu balance.
9. Jurnal posted tidak dapat diedit/dihapus.
10. Event berulang tidak menghasilkan transaksi/jurnal duplikat.
11. Konsinyasi direkonsiliasi antara dikirim, terjual, dikembalikan, rusak, dan tersisa.
12. Tenant tidak dapat mengakses data tenant lain.
13. Transaksi kritis memiliki audit trail.
14. Backup dapat dipulihkan sesuai target yang diuji.

# 16. Architecture Decision Records

| ID | Keputusan | Status |
|---|---|---|
| ADR-001 | Modular Monolith sebagai arsitektur awal | Accepted |
| ADR-002 | PostgreSQL sebagai database utama | Accepted |
| ADR-003 | DDD dan bounded context | Accepted |
| ADR-004 | Multi-tenant dengan RLS + application authorization | Accepted |
| ADR-005 | Append-only stock ledger | Accepted |
| ADR-006 | Append-only accounting journal | Accepted |
| ADR-007 | Transactional outbox untuk event | Accepted |
| ADR-008 | Manufacturing Core + Industry Extensions | Accepted |
| ADR-009 | Recipe/BOM versioning | Accepted |
| ADR-010 | Batch genealogy dan traceability | Accepted |
| ADR-011 | Versioned accounting posting rules | Accepted |
| ADR-012 | Consignment sebagai domain tersendiri | Accepted |
| ADR-013 | Tax rules dengan effective date | Accepted |
| ADR-014 | Read models untuk dashboard/analytics | Accepted |
| ADR-015 | Process dan discrete manufacturing memakai shared core + extension | Proposed |

## 16.1 ADR template

```markdown
# ADR-XXX: Judul Keputusan

- Status: Proposed / Accepted / Deprecated / Superseded
- Tanggal:
- Pemilik:

## Context
Masalah atau kebutuhan yang harus diselesaikan.

## Decision
Keputusan yang diambil.

## Alternatives
Alternatif yang dipertimbangkan.

## Consequences
Dampak positif, negatif, risiko, dan pekerjaan lanjutan.

## References
Dokumen, issue, atau keputusan terkait.
```

# 17. Roadmap Implementasi

## Phase 0 — Architecture Foundation & Validation
- Review delapan dokumen awal.
- Finalisasi bounded contexts.
- Validasi proses minimal lima pabrik/calon pengguna.
- Buat D4 Accounting & Tax Architecture.
- Buat Master ERD dan Data Dictionary.
- Tetapkan event registry dan posting rules.
- Tetapkan MVP scope dan KPI baseline.

**Exit criteria:** domain utama, workflow prioritas, risiko, dan kebijakan accounting awal disetujui.

## Phase 1 — Core Operational MVP
- Platform & Identity.
- Master Data.
- Sales & CRM.
- Procurement.
- Inventory.
- BOM/Recipe.
- Work Order.
- Basic Production Execution.
- Basic Costing.
- Basic Accounting: COA, journal, AR/AP dasar, cash/bank dasar.

**Exit criteria:** pilot dapat mencatat pesanan, pengadaan, stok, produksi, dan jurnal dasar secara konsisten.

## Phase 2 — Manufacturing Intelligence
- Routing.
- Batch genealogy.
- QC.
- Yield/loss/rework.
- Expiry dan FEFO.
- Actual costing.
- Distribution.
- Route sales.
- Consignment.
- Approval workflow.

**Exit criteria:** pilot mengukur hasil aktual, menelusuri batch, mengelola retur/konsinyasi, dan menghitung biaya dengan metode yang disetujui.

## Phase 3 — Financial Intelligence
- General Ledger lengkap.
- Period closing.
- Cost center.
- Tax engine dan reconciliation.
- Financial statements.
- Payroll/fixed assets sesuai kebutuhan.

**Exit criteria:** laporan keuangan dapat direkonsiliasi dengan transaksi operasional dan ditinjau tenaga ahli.

## Phase 4 — Scale & Intelligence
- Distributor portal.
- Demand forecasting.
- Production optimization.
- AI management assistant.
- Bank/marketplace integration.
- IoT integration.
- Multi-plant analytics.

**Exit criteria:** integrasi dan analitik memiliki kualitas data, keamanan, dan kontrol memadai.

# 18. Struktur Repository

```text
docs/
├── 00-product-foundation/
│   ├── executive-summary.md
│   └── business-requirements.md
├── 01-research-requirements/
│   ├── research-instruments.md
│   ├── validated-requirements.md
│   └── requirements-traceability.md
├── 02-domain-architecture/
│   ├── domain-driven-design.md
│   ├── bounded-context-map.md
│   └── domain-glossary.md
├── 03-system-architecture/
│   ├── architecture-blueprint-v2.md
│   ├── application-architecture.md
│   ├── deployment-architecture.md
│   └── adr/
├── 04-manufacturing/
│   ├── manufacturing-domain-model.md
│   ├── production-planning.md
│   ├── production-execution.md
│   ├── batch-traceability.md
│   ├── quality-management.md
│   └── distribution-consignment.md
├── 05-accounting-tax/
│   ├── accounting-tax-architecture.md
│   ├── chart-of-accounts.md
│   ├── posting-rules-matrix.md
│   ├── manufacturing-costing.md
│   └── tax-rule-governance.md
├── 06-data-architecture/
│   ├── master-erd.md
│   ├── data-dictionary.md
│   └── database-constraints.md
├── 07-api-integration/
│   ├── api-specification.md
│   ├── domain-event-registry.md
│   └── event-schemas/
├── 08-ux-ui/
│   ├── ux-principles.md
│   ├── design-system.md
│   └── role-based-workflows.md
├── 09-quality-assurance/
│   ├── test-strategy.md
│   ├── acceptance-criteria.md
│   └── security-test-plan.md
└── 10-delivery-roadmap/
    ├── implementation-roadmap.md
    └── development-backlog.md
```

Delapan dokumen sumber awal tetap dipertahankan sebagai source/reference sampai pemetaan dan migrasi kontennya selesai. Jangan menghapus/menimpa dokumen sumber tanpa review.

# 19. Open Decisions dan Risiko

| ID | Topik | Keputusan yang diperlukan | Pemilik |
|---|---|---|---|
| OD-01 | Inventory valuation | FIFO, weighted average, atau metode lain per company? | Finance |
| OD-02 | Costing | Standard, actual, atau kombinasi? | Finance + Manufacturing |
| OD-03 | Overhead allocation | Driver biaya tiap industri? | Finance + Production |
| OD-04 | Negative stock | Diizinkan pada kondisi apa dan siapa approver? | Operations |
| OD-05 | Revenue recognition | Kapan pengakuan penjualan tiap kontrak? | Finance |
| OD-06 | Consignment | Kapan kepemilikan/risiko berpindah? | Business + Finance |
| OD-07 | Tax | Aturan pajak dan proses pembaruannya? | Tax professional |
| OD-08 | UOM | Konversi, pembulatan, hasil timbang aktual? | Manufacturing |
| OD-09 | Offline | Workflow mana wajib offline? | Product + Engineering |
| OD-10 | Tenant isolation | Shared DB/schema atau dedicated deployment? | Architecture/DevOps |
| OD-11 | Process manufacturing | Parameter/toleransi proses wajib? | Industry expert |
| OD-12 | Quality | Spesifikasi, sampling, disposition per industri? | Quality |
| OD-13 | Period closing | Siapa yang boleh reopen periode? | Finance |
| OD-14 | Data retention | Retensi transaksi, audit, dokumen, lampiran? | Legal/Operations |

Risiko utama:
- MVP terlalu luas.
- Kebutuhan industri belum divalidasi.
- Accounting rules belum difinalisasi.
- Konsinyasi/retur salah diakui.
- Master data dan UOM tidak konsisten sehingga MRP/HPP salah.
- Event duplikat menghasilkan stok/jurnal ganda jika idempotency gagal.
- Offline synchronization menimbulkan konflik.
- Tax rule tidak diperbarui.

# 20. Deliverables Lanjutan

| Urutan | Dokumen | Isi |
|---:|---|---|
| 1 | D4 Accounting & Tax Architecture | COA, posting rules, journal, GL, WIP, costing, tax governance |
| 2 | D6 Master ERD | Entity relationship seluruh bounded context |
| 3 | Data Dictionary | Field, tipe data, nullability, constraints, indexes |
| 4 | Domain Event Registry | Event type, payload, version, producer, consumer |
| 5 | API Specification | Endpoint, request, response, authorization, error contract |
| 6 | Manufacturing Costing Specification | Cost component, allocation, variance, valuation |
| 7 | Role & Permission Matrix | Role, permission, scope, approval, separation of duties |
| 8 | UX/UI Flow | Role-based screen, workflow, validation, state |
| 9 | Test Strategy | Unit, integration, E2E, golden, isolation, performance |
| 10 | Development Backlog | Epic, feature, user story, dependency, acceptance criteria |

## Definition of Ready

Fitur siap masuk sprint jika:
- Tujuan bisnis dan aktor jelas.
- Bounded context pemilik ditentukan.
- Use case dan status lifecycle ditetapkan.
- Data ownership dan dampak transaksi diketahui.
- API/event contract tersedia jika diperlukan.
- Authorization dan approval ditetapkan.
- Acceptance criteria dapat diuji.
- Dampak inventory/accounting/tax ditinjau jika relevan.
- Error, retry, dan idempotency dipertimbangkan.

## Definition of Done

Fitur transaksi selesai jika:
- Domain rule berjalan di server.
- Authorization dan tenant isolation diuji.
- Audit trail tersedia.
- Transaction boundary benar.
- Event/outbox digunakan bila diperlukan.
- Duplicate request aman.
- Unit dan integration tests lulus.
- E2E workflow kritis lulus.
- Dokumentasi API/operasional diperbarui.
- Monitoring dan error handling tersedia.

---

## Penutup

SMP Architecture Blueprint v2.0 menjadi dokumen induk arsitektur yang menghubungkan kebutuhan bisnis, domain manufaktur, inventory, distribusi, accounting, aplikasi, dan data.

Prinsip yang harus dipertahankan:
1. Manufacturing adalah core domain.
2. Setiap bounded context memiliki ownership yang jelas.
3. Stock ledger dan accounting ledger terpisah tetapi dapat direkonsiliasi.
4. Batch dan traceability dirancang sejak awal.
5. Planned dan actual production dicatat terpisah.
6. Konsinyasi tidak disamakan dengan penjualan langsung.
7. Accounting posting menggunakan rule berversi dan idempotent.
8. Modular monolith dipertahankan sampai kebutuhan pemisahan layanan terbukti.
9. Keputusan penting dicatat melalui ADR.
10. Kebutuhan divalidasi bersama pabrik pilot dan tenaga ahli terkait.

**Dokumen ini adalah baseline untuk review arsitektur. Implementasi database, accounting, pajak, dan workflow produksi harus mengikuti dokumen turunan yang telah disetujui.**
