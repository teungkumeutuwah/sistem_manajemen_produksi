<div align="center">

# 🏗️ D3 — Arsitektur Sistem

### Sistem Manajemen Produksi · Dari Bahan Baku sampai Pajak

![Versi](https://img.shields.io/badge/versi-1.0-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/status-draft-orange?style=for-the-badge)
![Arsitektur](https://img.shields.io/badge/arsitektur-modular%20monolith-success?style=for-the-badge)
![Tanggal](https://img.shields.io/badge/tanggal-17%20Des%202026-lightgrey?style=for-the-badge)

**Menggantikan v0.1** · **Pendamping:** D0 · D1 · D2 · D4 · D5 · S2

</div>

---

> [!NOTE]
> **Perubahan utama v1.0:** prinsip ekstensibilitas, manifest modul, kontrak ekstensi, ADR-08 sampai ADR-11, dan aturan komunikasi antar modul.

## 📑 Daftar Isi

1. [Prinsip Arsitektur](#1--prinsip-arsitektur)
2. [Konteks Sistem](#2--konteks-sistem)
3. [Arsitektur Logis (Modular Monolith)](#3--arsitektur-logis-modular-monolith)
4. [Arsitektur Data](#4--arsitektur-data)
5. [Alur Runtime Kunci](#5--alur-runtime-kunci)
6. [Arsitektur Deployment](#6--arsitektur-deployment)
7. [Keamanan Arsitektural](#7--keamanan-arsitektural)
8. [Skalabilitas dan Kinerja](#8--skalabilitas-dan-kinerja)
9. [Observabilitas dan Operasional](#9--observabilitas-dan-operasional)
10. [Pemulihan Bencana dan Kontinuitas](#10--pemulihan-bencana-dan-kontinuitas)
11. [Integrasi](#11--integrasi)
12. [Keputusan Arsitektur (ADR)](#12--keputusan-arsitektur-adr)
13. [Roadmap Arsitektur](#13--roadmap-arsitektur)
14. [Kontrak Ekstensi Modul](#14--kontrak-ekstensi-modul)
15. [Ringkasan untuk Tim Pengembang](#15--ringkasan-untuk-tim-pengembang)

---

## 1. 🧭 Prinsip Arsitektur

### 1.1 Prinsip Dasar *(dari v0.1, dipertahankan)*

| # | Prinsip | Konsekuensi |
|:-:|---------|-------------|
| 1 | **Modular monolith dulu**, bukan microservices | Tim kecil lebih cepat dan konsisten; batas modul dijaga agar bisa dipisah kelak |
| 2 | **Satu sumber kebenaran** untuk stok dan keuangan | Database transaksional tunggal |
| 3 | **Event-driven** di dalam sistem | Modul berkomunikasi lewat domain event (mis. `DeliveryPosted` → jurnal & stok) |
| 4 | **Append-only** untuk data kritis | Stock ledger dan jurnal tidak diubah, hanya dikoreksi |
| 5 | **Multi-tenant dan multi-cabang** sejak awal | Isolasi lewat `tenant_id` + RLS |
| 6 | **Aman secara default** | Izin eksplisit, audit menyeluruh, enkripsi |
| 7 | **Dapat diamati** | Log terstruktur, metrik, trace di setiap permintaan |
| 8 | **Offline-tolerant** untuk perangkat lapangan | PWA dengan antrean sinkronisasi |

### 1.2 Prinsip Ekstensibilitas 🆕 *(dari S2)*

| # | Prinsip | Konsekuensi |
|:-:|---------|-------------|
| 9 | **Modul = boundary yang dideklarasikan** | Setiap modul punya `module.yaml` yang mendeklarasikan event, tabel, peran akun, API |
| 10 | **Modul baru tidak boleh mengubah modul lama** | Menambah modul = menambah folder + manifest + migrasi + event. Tidak ada edit di modul lama kecuali titik ekstensi yang sudah disediakan |
| 11 | **Komunikasi lewat kontrak, bukan tabel** | Modul baru tidak boleh `SELECT` tabel modul lain. Hanya lewat event, service interface, atau read-model |
| 12 | **Titik ekstensi eksplisit** | Modul lama menyediakan hook dan event yang boleh didaftari modul baru |
| 13 | **Feature flag per modul** | Modul baru dapat diaktifkan/dinonaktifkan per tenant tanpa deploy ulang |
| 14 | **Katalog modul adalah sumber kebenaran** | S2 adalah daftar resmi modul yang ada, sedang dikembangkan, dan kandidat |

**Aturan turunan dari prinsip 9–14:**

- ✅ Static analysis di CI memeriksa modul baru tidak melanggar boundary (lihat [§14](#14--kontrak-ekstensi-modul)).
- ✅ Manifest modul adalah kontrak formal; perubahan manifest = perubahan kontrak.
- ✅ Modul baru wajib melewati SOP 10 langkah (S2 §5).
- ✅ Tidak ada "modul siluman": semua modul terdaftar di S2.

---

## 2. 🌐 Konteks Sistem

```mermaid
flowchart LR
    subgraph USERS["👥 Pengguna"]
        OWN["Owner"]
        ADM["Admin / Operator"]
        PJ["Penanggung Jawab"]
        FLD["Sales / Pengantar<br/>(PWA lapangan)"]
        ACC["Akuntan Eksternal<br/>(opsional)"]
    end

    SYS(("🏭 Sistem Manajemen<br/>Produksi"))

    subgraph EXT["🔌 Sistem Eksternal"]
        WA["WhatsApp / Email"]
        BANK["Bank / Pembayaran"]
        EFK["e-Faktur DJP"]
        SHP["Ekspedisi"]
        IOT["IoT / Mesin"]
        EACC["Akuntansi Eksternal"]
    end

    OWN & ADM & PJ & FLD & ACC --> SYS
    SYS <--> WA
    SYS <--> BANK
    SYS <--> EFK
    SYS <--> SHP
    IOT --> SYS
    SYS --> EACC
```

> [!TIP]
> **Akuntan eksternal** adalah pengguna opsional (baca penuh, usul penyesuaian). Untuk Tempe Soya, peran ini belum ada, sehingga aplikasi menggantikan fungsi akuntan/konsultan untuk kasus sederhana (lihat D4 §17).

---

## 3. 🧱 Arsitektur Logis (Modular Monolith)

```mermaid
flowchart TB
    subgraph CLIENT["🖥️ Klien"]
        WEB["Web App"]
        PWA["PWA Lapangan<br/>(offline queue)"]
    end

    API["API Layer<br/>Auth · Policy · Rate Limit"]

    subgraph MONO["📦 Modular Monolith"]
        direction TB
        MD["Master Data"]
        SAL["Penjualan & CRM"]
        INV["Inventori & Pengadaan"]
        PRD["Produksi"]
        FIN["Keuangan & Akuntansi"]
        TAX["Pajak<br/>(submodul terisolasi)"]
        PAY["Upah"]
        AST["Aset Tetap"]
        PLT["Platform<br/>User · Peran · Audit · Approval"]
    end

    BUS[["Event Bus<br/>Outbox + Queue"]]

    subgraph DATA["💾 Penyimpanan"]
        PG[("PostgreSQL<br/>+ RLS")]
        RD[("Redis")]
        OBJ[("Object Storage")]
        RR[("Read Replica")]
    end

    WEB & PWA --> API
    API --> MONO
    MONO <--> BUS
    MONO --> PG
    MONO --> RD
    MONO --> OBJ
    PG -. replikasi .-> RR
```

### 3.1 Tanggung Jawab Modul (Ringkas)

> Detail lengkap di **S2 §2**.

| Modul | Memiliki (*owns*) | Menerbitkan event | Mengonsumsi event |
|-------|-------------------|-------------------|-------------------|
| 📋 **Master Data** | Produk, BOM, mitra, harga | `ProductUpdated`, `BomVersionActivated` | — |
| 🛒 **Penjualan & CRM** | Lead, penawaran, SO | `SalesOrderConfirmed`, `SalesOrderCancelled` | `InvoicePaid`, `DeliveryDelivered` |
| 📦 **Inventori & Pengadaan** | Stock ledger, PR/PO/GRN | `StockMoved`, `StockBelowMinimum`, `GoodsReceived` | `DeliveryPosted`, `ProductionOutputPosted` |
| 🏭 **Produksi** | Work order, material issue, output | `WorkOrderReleased`, `ProductionOutputPosted` | `SalesOrderConfirmed`, `StockBelowMinimum` |
| 💰 **Keuangan & Akuntansi** | Faktur, pembayaran, jurnal, HPP | `InvoiceIssued`, `InvoicePaid` | `DeliveryPosted`, `GoodsReceived`, `ProductionOutputPosted` |
| 🧾 **Pajak** *(submodul)* | Kode pajak, tarif, faktur pajak, rekap | `TaxInvoiceIssued`, `TaxCalculated`, `ComplianceAlertRaised` | `InvoiceIssued`, `SalesOrderConfirmed` |
| 👷 **Upah** | Pekerja, skema upah, pembayaran | `PayrollAccrued`, `WagePaid` | `ProductionOutputPosted` |
| 🏗️ **Aset Tetap** | Register aset, penyusutan | `FixedAssetAcquired`, `DepreciationPosted` | — |
| 🛡️ **Platform** | User, peran, audit, approval, notifikasi | `ApprovalRequested`, `ApprovalDecided` | Semua event (audit/notifikasi) |

### 3.2 Aturan Komunikasi Antar Modul 🆕

| Mekanisme | Kapan dipakai | Contoh | Sifat |
|-----------|---------------|--------|-------|
| 📨 **Domain event** | Efek samping yang boleh tertunda; tidak butuh jawaban segera | `DeliveryPosted` → jurnal COGS | Asinkron, *eventual consistency* |
| 🔗 **Service interface** | Keputusan yang butuh jawaban segera; memblokir sampai jawaban | `reserveStock` saat SO confirm | Sinkron, dalam transaksi atau dengan timeout |
| 👁️ **Read model** | Query baca yang tidak boleh mengubah data; boleh di-cache | `getStockBalance` | Sinkron, read-only |
| 🪝 **Hook (titik ekstensi)** | Modul baru menyisipkan logika di titik yang disediakan modul lama | `before_output_posted` | Sinkron, berurutan prioritas |

**🚫 Larangan:**

- ❌ `SELECT` langsung ke tabel modul lain
- ❌ `UPDATE`/`DELETE` tabel modul lain
- ❌ Service call yang memanggil balik (siklus)
- ❌ Event yang membawa data sensitif tanpa enkripsi

*Validasi: checklist di [§14](#14--kontrak-ekstensi-modul) dan S2 §7.*

### 3.3 Manifest Modul

Setiap modul punya `module.yaml` yang mendeklarasikan:

| Field | Keterangan |
|-------|------------|
| `name`, `code`, `version`, `phase`, `owner`, `description` | Identitas modul |
| `owns_tables` | Tabel yang dimiliki (tidak boleh diakses modul lain) |
| `publishes` | Event yang diterbitkan (nama, versi, payload) |
| `consumes` | Event yang dikonsumsi (nama, versi, handler) |
| `exposes` | Service interface (method, input, output) |
| `requires_account_roles` | Peran akun yang dibutuhkan (dipetakan tenant di COA) |
| `contributes_posting_rules` | Aturan posting yang disumbangkan ke akuntansi |
| `extension_points` | Hook dan event yang disediakan untuk modul lain |
| `extension_subscriptions` | Hook dan event yang didaftari modul ini |
| `feature_flag` | Flag aktivasi per tenant |

*Contoh lengkap di S2 §8.*

**Aturan:**

- Manifest adalah kontrak formal; perubahan manifest = perubahan kontrak.
- Manifest di-*version-control* bersama kode.
- CI memvalidasi manifest terhadap S2 (semua event terdaftar, semua peran terpetakan).

---

## 4. 💾 Arsitektur Data

### 4.1 Penyimpanan

| Penyimpanan | Isi | Catatan |
|-------------|-----|---------|
| 🐘 **PostgreSQL** | Semua data transaksional | Skema tunggal dengan `tenant_id`; **RLS wajib** untuk isolasi tenant |
| ⚡ **Redis** | Cache, sesi, antrian, lock terdistribusi, rate limit | Bukan sumber kebenaran |
| 🗄️ **Object Storage** | Lampiran, foto QC, bukti terima, PDF terbit | Bucket per tenant/prefiks; URL bertanda tangan berumur pendek |
| 📖 **Read replica** | Laporan berat dan dashboard | Mengurangi beban transaksi |

### 4.2 Pola Penting

| Pola | Penjelasan |
|------|------------|
| 📒 **Stock ledger append-only** | Setiap perubahan stok adalah baris baru (`in`, `out`, `adjust`, `transfer`) dengan referensi dokumen sumber. Saldo dihitung dari ledger dan di-snapshot berkala |
| 🧮 **Posting jurnal otomatis** | Event bisnis memicu pembuatan jurnal berbasis aturan (mapping akun dapat dikonfigurasi). Jurnal tidak dapat diubah |
| 📤 **Outbox pattern** | Event ditulis ke tabel `outbox` dalam transaksi yang sama dengan data, lalu dikirim worker, sehingga tidak ada event hilang saat gagal |
| 🔒 **Locking** | *Optimistic locking* (`version`) untuk dokumen yang diedit banyak orang; *pessimistic/advisory lock* untuk alokasi stok |
| 🗓️ **Partisi tabel besar** | Stock ledger dan audit log dipartisi per bulan/tahun |
| 🛡️ **RLS** | Kebijakan per tabel berdasarkan `tenant_id`; **wajib, bukan opsional** |

### 4.3 RLS — Spesifikasi 🆕

| Tabel | Kebijakan | Catatan |
|-------|-----------|---------|
| Semua tabel dengan `tenant_id` | `USING (tenant_id = current_setting('app.tenant_id')::bigint)` | Setiap koneksi men-set `app.tenant_id` |
| Tabel tanpa `tenant_id` (mis. `migrations`) | Tidak ada RLS | Bukan data tenant |
| Tabel **audit** | `USING (tenant_id = ...)` + *insert-only* | Tidak ada update/delete |
| Tabel **jurnal** | `USING (tenant_id = ...)` + trigger immutability | Jurnal yang sudah *posted* tidak bisa diubah |

> [!IMPORTANT]
> **Uji isolasi tenant:** test otomatis di CI. Buat dua tenant, coba akses data lintas tenant, hasilnya harus gagal. Minimal **20 test case per tabel sensitif**.

### 4.4 Advisory Lock untuk Alokasi Stok

```sql
-- Contoh: alokasi stok untuk variant_id + warehouse_id
SELECT pg_advisory_xact_lock(
  hashtext('stock:' || variant_id || ':' || warehouse_id)
);
-- Lakukan alokasi dalam transaksi yang sama
```

> [!WARNING]
> Lock harus diambil dalam **urutan yang konsisten** (mis. urut `variant_id`, lalu `warehouse_id`) untuk menghindari *deadlock*.

---

## 5. 🔄 Alur Runtime Kunci

### 5.1 Konfirmasi Sales Order

```mermaid
sequenceDiagram
    autonumber
    actor U as Admin
    participant S as Penjualan
    participant I as Inventori
    participant T as Pajak
    participant O as Outbox / Event Bus
    participant P as Produksi
    participant L as Platform (Audit)

    U->>S: Konfirmasi SO
    S->>I: reserveStock (sinkron)
    I-->>S: Stok dialokasikan
    S->>T: calculateTax
    T-->>S: tax_lines
    S->>O: Tulis SalesOrderConfirmed (transaksi sama)
    S-->>U: SO terkonfirmasi
    O-->>P: SalesOrderConfirmed
    O-->>T: SalesOrderConfirmed
    O-->>L: Catat audit
    P->>P: Cek kebutuhan produksi, buat WO bila perlu
```

### 5.2 Pengiriman hingga Faktur

```mermaid
sequenceDiagram
    autonumber
    actor D as Pengantar
    participant DL as Distribusi
    participant O as Event Bus
    participant I as Inventori
    participant F as Keuangan
    participant T as Pajak
    participant S as Penjualan

    D->>DL: Posting pengiriman
    DL->>O: DeliveryPosted
    O-->>I: Stok keluar (stock ledger)
    O-->>F: Jurnal COGS (Dr COGS, Cr INV_FG)
    F->>F: Terbitkan faktur
    F->>O: InvoiceIssued
    O-->>T: Buat faktur pajak bila kena PPN
    T->>O: TaxInvoiceIssued
    D->>DL: Bukti terima / DeliveryDelivered
    DL->>O: DeliveryDelivered
    O-->>S: Update status SO
```

### 5.3 Penambahan Modul Baru 🆕

```mermaid
flowchart TD
    A["1️⃣ Daftarkan modul di S2"] --> B["2️⃣ Buat folder + module.yaml"]
    B --> C["3️⃣ Isi manifest:<br/>owns, publishes, consumes, exposes,<br/>roles, posting rules, extension points"]
    C --> D{"Menyentuh<br/>uang / stok?"}
    D -- Ya --> E["Tambah aturan posting di D4<br/>+ golden test"]
    D -- Tidak --> F
    E --> F{"Menyentuh UI?"}
    F -- Ya --> G["Tambah halaman di D5"]
    F -- Tidak --> H
    G --> H["Daftarkan event di S2 §3<br/>+ versi payload"]
    H --> I["Tambah feature flag"]
    I --> J["Tulis test:<br/>unit · integrasi · E2E · golden"]
    J --> K["Review boundary<br/>CI static analysis"]
    K --> L["🚀 Rilis flag OFF"]
    L --> M["Aktifkan per tenant"]
    M --> N["📊 Monitor"]
```

---

## 6. ☁️ Arsitektur Deployment

```mermaid
flowchart TB
    USER["👤 Pengguna"] --> CDN["CDN + WAF"]
    CDN --> LB["Load Balancer<br/>TLS"]

    subgraph APP["Subnet Aplikasi"]
        A1["App Instance 1<br/>(stateless)"]
        A2["App Instance 2<br/>(stateless)"]
        W1["Worker<br/>Queue · Outbox · Jadwal"]
    end

    subgraph PRIV["Subnet Privat"]
        PGP[("PostgreSQL Primary")]
        PGR[("Read Replica")]
        REDIS[("Redis")]
    end

    OBJ[("Object Storage")]
    SEC["🔐 Secrets Manager"]
    OBS["📊 Observabilitas<br/>Log · Metrik · Trace"]
    BK[("Backup + WAL<br/>region berbeda")]

    LB --> A1 & A2
    A1 & A2 --> PGP
    A1 & A2 --> REDIS
    A1 & A2 --> OBJ
    W1 --> PGP
    W1 --> REDIS
    PGP -. replikasi .-> PGR
    PGP -. backup .-> BK
    A1 & A2 & W1 -.-> SEC
    A1 & A2 & W1 -.-> OBS
```

**Opsi hosting:**

| Opsi | Cocok untuk | Catatan |
|------|-------------|---------|
| ☁️ **SaaS multi-tenant (cloud)** | Mayoritas UKM | Biaya efisien, pembaruan terpusat |
| 🏢 **Dedicated per pelanggan** | Pelanggan besar/sensitif | Isolasi lebih kuat, biaya lebih tinggi |
| 🖥️ **On-premise** | Pabrik dengan kebijakan data ketat atau konektivitas terbatas | Butuh paket instalasi dan SOP pembaruan |

> [!NOTE]
> Untuk data di Indonesia, pilih region/penyedia yang memenuhi kebutuhan **residensi data** pelanggan.

---

## 7. 🔐 Keamanan Arsitektural

| Lapisan | Kontrol |
|---------|---------|
| 🌐 **Jaringan** | WAF, TLS di semua sisi, subnet privat untuk database, security group minimal |
| 🪪 **Identitas** | RBAC + 2FA, SSO opsional (OIDC), token berumur pendek untuk API |
| 🧩 **Aplikasi** | Policy per aksi, validasi input, proteksi CSRF/XSS/SQLi, rate limit |
| 🗃️ **Data** | Enkripsi at-rest, enkripsi kolom sensitif, masking log, URL berkas bertanda tangan |
| 🏢 **Tenant** | `tenant_id` global scope + RLS wajib + uji otomatis isolasi |
| ⚙️ **Operasional** | Secrets manager, rotasi kunci, backup terenkripsi, akses produksi minimal dan tercatat |
| 📦 **Rantai pasok** | Pemindaian dependensi dan image, pin versi, SBOM |

### Enkripsi Kolom Sensitif 🆕

| Tabel | Kolom | Alasan |
|-------|-------|--------|
| `customers` | `phone`, `email`, `npwp` | Data pribadi |
| `workers` | `salary`, `bank_account` | Data pribadi + keuangan |
| `users` | `password_hash` *(sudah di-hash)*, `two_factor_secret` | Kredensial |
| `tax_invoices` | `npwp`, `external_ref` | Data pajak |
| `payments` | `bank_account`, `reference_no` | Data keuangan |

### Secrets Management

- 🔑 Semua secret (DB password, API key, encryption key) disimpan di **secrets manager** (Vault / AWS Secrets Manager).
- 🔄 Rotasi otomatis setiap **90 hari** untuk secret non-user.
- 📝 Akses produksi minimal dan tercatat di audit log.

---

## 8. 📈 Skalabilitas dan Kinerja

| Strategi | Penjelasan |
|----------|------------|
| ↔️ **Horizontal** | Tambah instance aplikasi dan worker (stateless; sesi di Redis) |
| ↕️ **Vertikal** | Database dinaikkan lebih dulu; baru pertimbangkan sharding bila perlu |
| 🧠 **Cache** | Konfigurasi, master data, hasil dashboard (invalidasi lewat event) |
| ⏳ **Asinkron** | Laporan besar, impor Excel, PDF massal, notifikasi lewat queue |
| 🗂️ **Indeks & partisi** | Pada tabel besar; tinjau *slow query* tiap rilis |
| ✂️ **Batas pertumbuhan** | Bila satu modul (mis. Produksi/IoT) menjadi hotspot, ekstrak menjadi layanan terpisah via event, **bukan penulisan ulang** |

### Snapshot Saldo Stok 🆕

| Aspek | Rancangan |
|-------|-----------|
| **Frekuensi** | Harian (job scheduler) + on-demand untuk laporan real-time |
| **Trigger** | Setelah transaksi besar (mis. > 1000 baris) atau manual |
| **Tabel** | `stock_balances` (snapshot) + `stock_ledger` (append-only) |
| **Rebuild** | Dapat dibangun ulang dari ledger; uji integritas harian |

---

## 9. 🔭 Observabilitas dan Operasional

| Sinyal | Contoh | Alat |
|--------|--------|------|
| 📜 **Log terstruktur** | `trace_id`, `tenant_id`, `user_id`, modul | Loki / ELK |
| 📊 **Metrik** | Latensi p95, error rate, antrian tertunda, selisih stok | Prometheus / Grafana |
| 🧵 **Trace** | Permintaan lintas modul dan job | OpenTelemetry |
| 🐞 **Error** | Pengecualian beserta konteks | Sentry |
| 💼 **Bisnis** | Order/hari, waktu produksi, aging piutang | Dashboard internal |

**🚨 Alert utama:**

- Error rate di atas ambang
- Antrian macet
- Replikasi tertinggal
- Disk database > 80%
- Job impor gagal
- Login anomali
- Event gagal diproses (antrian pengecualian > 0)
- Modul baru aktif tetapi error rate tinggi

---

## 10. 🛟 Pemulihan Bencana dan Kontinuitas

| Aspek | Rancangan |
|-------|-----------|
| 💾 **Backup** | Snapshot harian + arsip WAL (PITR), disalin ke region berbeda |
| ⏱️ **RPO / RTO** | **≤ 15 menit** / **≤ 4 jam** |
| 🧪 **Uji pemulihan** | Restore ke staging setiap kuartal |
| 🔁 **Failover** | Replika database dapat dipromosikan; aplikasi stateless dibuat ulang dari image |
| 📴 **Mode degradasi** | Aplikasi lapangan tetap dapat mencatat secara offline lalu sinkron |

### Resolusi Konflik Offline 🆕

| Skenario | Rancangan |
|----------|-----------|
| **Setoran ganda** (dua sales, rute sama) | Append-only queue; konflik dideteksi saat sinkron; diselesaikan manual di kantor dengan approval |
| **Opname offline vs transaksi online** | Opname offline masuk antrean; bila ada transaksi online di antaranya, opname ditandai *"perlu review"* |
| **Bukti terima ganda** | *Idempotency key* per dokumen; duplikat ditolak |
| **Nota offline vs online** | Nota offline punya `client_id`; bila bentrok saat sinkron, dibuat nota baru dengan referensi |

> [!IMPORTANT]
> **Aturan:** offline hanya untuk *append-only* (catat baru), bukan edit. Konflik diselesaikan **manual**, bukan otomatis.

---

## 11. 🔌 Integrasi

| Integrasi | Pola | Catatan |
|-----------|------|---------|
| 💬 **WhatsApp / Email** | Outbound via queue + template | Retry dan pelacakan status kirim |
| 🏦 **Bank / Pembayaran** | Webhook masuk + rekonsiliasi terjadwal | Verifikasi tanda tangan webhook |
| 🧾 **e-Faktur / Pajak** | Ekspor berkas / API sesuai ketentuan | Modul terisolasi agar mudah menyesuaikan regulasi |
| 🚚 **Ekspedisi** | Adapter per penyedia | Antarmuka seragam `ShippingProvider` |
| 🏭 **IoT / Mesin** | MQTT/HTTP ingest → antrian → modul Produksi | Tahap lanjut |
| 📚 **Akuntansi eksternal** | Ekspor jurnal / API | Opsional |

Semua integrasi lewat **lapisan adapter** agar penyedia dapat diganti tanpa mengubah logika bisnis.

### Pola Adapter *(dipertegas)*

```php
interface ShippingProvider {
    public function createShipment(ShipmentRequest $request): ShipmentResponse;
    public function trackShipment(string $trackingNumber): TrackingResponse;
    public function cancelShipment(string $trackingNumber): bool;
}
```

Setiap penyedia (JNE, SiCepat, dll.) mengimplementasikan interface ini. Modul Distribusi **tidak tahu** penyedia mana yang dipakai.

---

## 12. 📜 Keputusan Arsitektur (ADR)

| # | Keputusan | Alasan | Konsekuensi |
|:-:|-----------|--------|-------------|
| **ADR-01** | Modular monolith | Tim kecil, konsistensi transaksi, iterasi cepat | Disiplin batas modul wajib |
| **ADR-02** | PostgreSQL tunggal sebagai sumber kebenaran | ACID untuk stok/keuangan | Perlu replika baca untuk laporan |
| **ADR-03** | Ledger append-only untuk stok dan jurnal | Audit dan koreksi aman | Koreksi lewat dokumen pembalik |
| **ADR-04** | Outbox + queue untuk event | Menghindari event hilang | Konsistensi akhir antar modul |
| **ADR-05** | Multi-tenant lewat `tenant_id` + RLS | Efisiensi biaya SaaS | Uji isolasi otomatis wajib |
| **ADR-06** | PWA untuk perangkat lapangan | Satu basis kode, dapat offline | Sinkronisasi dan resolusi konflik perlu dirancang |
| **ADR-07** | Adapter untuk setiap integrasi | Mengurangi ketergantungan vendor | Sedikit lapisan tambahan |
| **ADR-08** 🆕 | Manifest modul sebagai kontrak formal | Modul baru bisa ditambah tanpa edit dokumen arsitektur | Manifest wajib di-version-control; CI validasi |
| **ADR-09** 🆕 | Modul baru tidak boleh membaca tabel modul lain | Mencegah *spaghetti*; boundary jelas | Static analysis di CI; service interface untuk kebutuhan sinkron |
| **ADR-10** 🆕 | Titik ekstensi eksplisit (hook + event) | Modul baru bisa menyisipkan logika tanpa mengubah modul lama | Hook harus didokumentasikan dan di-version |
| **ADR-11** 🆕 | Feature flag per modul | Aktivasi bertahap per tenant; rollback cepat | Konfigurasi tenant bertambah; monitoring per flag |
| **ADR-12** 🆕 | Offline hanya untuk append-only, konflik diselesaikan manual | Menghindari resolusi konflik otomatis yang rumit | UX harus jelas: *"data akan disinkron, cek konflik"* |

---

## 13. 🗺️ Roadmap Arsitektur

```mermaid
timeline
    title Roadmap Arsitektur
    MVP : Modular monolith, satu region
        : Backup + monitoring dasar
        : RBAC dan audit
        : Manifest modul + kontrak event + feature flag
    Fase 2 : Read replica
           : Partisi tabel besar
           : Workflow approval
           : PWA offline
           : Modul QC / Distribusi / Costing
    Fase 3 : Portal distributor
           : Integrasi IoT
           : Analitik / forecast
           : Opsi dedicated / on-premise
           : Integrasi e-Faktur / bank / marketplace
    Lanjutan : Ekstraksi modul bermuatan tinggi menjadi layanan terpisah bila terbukti perlu
```

| Fase | Fokus |
|:----:|-------|
| 🟢 **MVP** | Modular monolith, satu region, backup + monitoring dasar, RBAC dan audit, manifest modul + kontrak event + feature flag |
| 🟡 **Fase 2** | Read replica, partisi tabel besar, workflow approval, PWA offline, modul QC/Distribusi/Costing |
| 🟠 **Fase 3** | Portal distributor, integrasi IoT, analitik/forecast, opsi dedicated/on-premise, integrasi e-Faktur/bank/marketplace |
| 🔵 **Lanjutan** | Ekstraksi modul bermuatan tinggi menjadi layanan terpisah bila terbukti perlu |

---

## 14. 🧩 Kontrak Ekstensi Modul 🆕

### 14.1 Prinsip

Modul baru harus bisa ditambahkan **tanpa mengubah modul lama** dan **tanpa mengubah dokumen arsitektur**. Ini dicapai lewat:

1. 📄 **Manifest modul** (`module.yaml`): kontrak formal
2. 📨 **Event bus**: komunikasi asinkron
3. 🔗 **Service interface**: komunikasi sinkron yang dideklarasikan
4. 🪝 **Titik ekstensi**: hook yang disediakan modul lama
5. 🚩 **Feature flag**: aktivasi bertahap
6. 🤖 **CI validasi**: boundary check otomatis

### 14.2 Anatomi Modul

```text
app/Modules/<Nama>/
├── module.yaml              # Manifest (kontrak formal)
├── Models/                  # Eloquent models (hanya tabel yang dimiliki)
├── Services/                # Logika bisnis
├── Policies/                # Otorisasi
├── Events/                  # Event yang diterbitkan
├── Listeners/               # Event yang dikonsumsi
├── Http/
│   ├── Controllers/
│   └── Requests/
├── Database/
│   ├── Migrations/          # Hanya tabel yang dimiliki
│   └── Seeders/
├── Tests/
│   ├── Unit/
│   ├── Feature/
│   └── Golden/              # Golden test aturan posting
└── README.md                # Dokumentasi modul
```

**Aturan:**

- ❌ Modul tidak boleh mengakses `app/Modules/<Lain>` secara langsung.
- ❌ Modul tidak boleh `SELECT`/`UPDATE`/`DELETE` tabel di luar `owns_tables`.
- ✅ Modul boleh memanggil service interface yang dideklarasikan modul lain.
- ✅ Modul boleh mendaftar di titik ekstensi modul lain.

### 14.3 Static Analysis di CI

| Cek | Alat | Gagal jika |
|-----|------|------------|
| Query ke tabel modul lain | Grep/AST (`DB::table('...')`, `Model::query()`) | Ada tabel di luar `owns_tables` |
| Update/delete tabel modul lain | Grep/AST | Ada operasi tulis ke tabel modul lain |
| Event tidak terdaftar di S2 | Bandingkan manifest vs S2 | Ada event tidak terdaftar |
| Peran akun tidak terpetakan | Bandingkan manifest vs `account_roles` | Ada peran belum terpetakan |
| Aturan posting tanpa golden test | Cek test suite | Ada aturan tanpa test |
| Feature flag tidak ada | Cek konfigurasi | Tidak ada flag |

**Contoh aturan grep:**

```bash
# Gagal jika modul production query tabel sales_orders
grep -r "sales_orders" app/Modules/Production/
# Output harus kosong
```

### 14.4 SOP Menambah Modul Baru

> Ringkasan. Detail di **S2 §5**.

1. Deklarasikan modul di S2 §2
2. Buat folder + `module.yaml`
3. Deklarasikan `owns_tables`, `publishes`, `consumes`, `exposes`, `requires_account_roles`, `contributes_posting_rules`, `extension_points`
4. Jika menyentuh uang/stok: tambahkan aturan posting di D4 + golden test
5. Jika menyentuh UI: tambahkan halaman di D5
6. Daftarkan event di S2 §3 + versi payload
7. Tambahkan feature flag
8. Tulis test: unit, integrasi, E2E, golden
9. Review boundary (checklist §14.3)
10. Rilis dengan feature flag **off** → aktifkan per tenant → monitor

### 14.5 Kriteria "Modul Siap Rilis"

| # | Kriteria | Wajib |
|:-:|----------|:-----:|
| 1 | Manifest lengkap (`module.yaml`) | ✅ |
| 2 | Event terdaftar di S2 | ✅ |
| 3 | Aturan posting (jika menyentuh uang/stok) + golden test | ✅ |
| 4 | Halaman UI (jika menyentuh pengguna) | ✅ |
| 5 | Test: unit, integrasi, E2E | ✅ |
| 6 | Feature flag | ✅ |
| 7 | Dokumentasi di D2 (FR) dan D5 (UI) | ✅ |
| 8 | Review boundary | ✅ |
| 9 | UAT dengan data nyata | ✅ |
| 10 | Monitoring dan alert | ✅ |

---

## 15. ✅ Ringkasan untuk Tim Pengembang

### 🛠️ Yang harus dibangun di MVP

- [ ] Modular monolith dengan folder `app/Modules/<Nama>`
- [ ] Manifest modul (`module.yaml`) untuk **9 modul MVP**
- [ ] Event bus + outbox pattern + idempotency
- [ ] Service interface untuk **7 service MVP**
- [ ] Titik ekstensi untuk **10 hook MVP**
- [ ] RLS untuk semua tabel dengan `tenant_id` + **20 test case isolasi**
- [ ] Advisory lock untuk alokasi stok
- [ ] Snapshot saldo stok harian
- [ ] Feature flag per modul
- [ ] CI validasi boundary (static analysis + manifest check)
- [ ] Observabilitas: log, metrik, trace, alert
- [ ] Backup + DR + uji restore kuartalan
- [ ] Adapter untuk integrasi eksternal (WhatsApp, email, bank, e-Faktur, ekspedisi)

### ⏸️ Yang ditunda

Read replica · partisi tabel besar · modul fase 2/3 · integrasi IoT · ekstraksi microservices.

### 🧪 Pengujian wajib

Kontrak event (schema) · idempotency · boundary check · golden test · uji isolasi tenant · uji RLS · uji offline sinkronisasi · uji feature flag.

---

## 🧭 Peta Dokumen

| # | Dokumen | Status |
|:-:|---------|:------:|
| 1 | D0 — Ringkasan Eksekutif & Peta Dokumen | ✅ Selesai |
| 2 | S2 — Katalog Modul & Kontrak Event | ✅ Selesai |
| 3 | **D3 — Arsitektur Sistem (revisi)** | ✅ **Dokumen ini** |
| 4 | D4 — Arsitektur Akuntansi | ⏳ Berikutnya |
| 5 | D2 — Dokumen Teknis (revisi) | ⏳ |
| 6 | D1 — Dokumen Bisnis (revisi) | ⏳ |
| 7 | D5 — UX/UI & Design System | ⏳ |
| 8 | S1 — Instrumen Riset (revisi) | ⏳ |
| 9 | S3 — Glosarium & Panduan Istilah | ⏳ |

---

<div align="center">

*Dokumen ini adalah **D3 v1.0** · Berikutnya: [D4 — Arsitektur Akuntansi Manufaktur](./D4_Arsitektur_Akuntansi.md)*

</div>
