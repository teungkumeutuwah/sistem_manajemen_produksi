<div align="center">

# 🏭 SMP — Sistem Manajemen Produsen

### D0 · Ringkasan Eksekutif & Peta Dokumen

![Versi](https://img.shields.io/badge/versi-1.0-blue)
![Status](https://img.shields.io/badge/status-draft-orange)
![Tanggal](https://img.shields.io/badge/tanggal-17%20Desember%202026-lightgrey)
![Fokus](https://img.shields.io/badge/fokus-UKM%20Manufaktur-green)

*Dari pesanan pelanggan sampai laporan keuangan dan pajak — dalam satu sistem.*

</div>

> **Status:** Untuk diskusi internal dan validasi pasar
> **Pendamping:** D1–D5, S1–S3

---

## 📑 Daftar Isi

1. [Apa Itu SMP?](#1--apa-itu-smp)
2. [Masalah yang Diselesaikan](#2--masalah-yang-diselesaikan)
3. [Solusi: Modul Inti](#3--solusi-modul-inti)
4. [Peta Dokumen](#4--peta-dokumen)
5. [Peta Modul & Integrasi](#5--peta-modul--integrasi)
6. [Prinsip Ekstensibilitas](#6--prinsip-ekstensibilitas)
7. [Ringkasan KPI](#7--ringkasan-kpi)
8. [Status Dokumen](#8--status-dokumen)

---

## 1. 🎯 Apa Itu SMP?

**SMP (Sistem Manajemen Produsen)** adalah platform terpadu yang menggabungkan **CRM, produksi, inventori, distribusi, keuangan, dan pajak** untuk pabrik dan produsen skala kecil-menengah (UKM manufaktur) di Indonesia.

Banyak produsen masih mengelola operasional dengan spreadsheet, nota manual, dan grup WhatsApp. Akibatnya data terpecah, stok tidak akurat, HPP tidak diketahui pasti, dan piutang sulit dikendalikan.

SMP menawarkan **satu sumber kebenaran data** dari pesanan pelanggan sampai laporan keuangan, dengan harga dan kompleksitas yang lebih sesuai untuk UKM dibanding ERP besar.

> 💡 **Posisi produk untuk kasus awal (Tempe Soya)**
> SMP adalah **"akuntan + konsultan pajak virtual"**: menghitung, menjelaskan, memvalidasi, dan mengingatkan — untuk pemilik pabrik yang tidak paham debit-kredit dan tidak memiliki akuntan/konsultan pajak.

---

## 2. ⚠️ Masalah yang Diselesaikan

| # | Masalah | Dampak |
|:-:|---------|--------|
| 1 | Data pelanggan, order, stok tersebar di banyak file | Order terlewat, pengiriman salah, stok tidak sinkron |
| 2 | Perencanaan produksi berdasarkan perkiraan | Bahan baku kurang/berlebih, produksi tertunda |
| 3 | HPP dihitung kasar | Harga jual salah, margin tidak terukur |
| 4 | Distribusi dan pengiriman tidak terlacak | Komplain pelanggan, kehilangan barang |
| 5 | Piutang distributor tidak terkontrol | Arus kas tersendat |
| 6 | Tidak ada jejak audit dan traceability batch | Sulit menangani recall atau klaim kualitas |
| 7 | Pemilik tidak punya dashboard real-time | Keputusan lambat dan reaktif |
| 8 | Tidak ada akuntan/konsultan pajak | Kepatuhan pajak dan laporan keuangan tidak terkelola |

---

## 3. 🧩 Solusi: Modul Inti

### 🟢 Fase 1 — MVP

| Modul | Cakupan |
|-------|---------|
| 📦 **Master Data** | Produk, BOM, pelanggan, pemasok, gudang, harga |
| 🤝 **Penjualan & CRM** | Lead, penawaran, SO, limit kredit, riwayat interaksi |
| 🏬 **Inventori & Pengadaan** | Multi-gudang, PR/PO/GRN, stok minimum |
| 🏭 **Produksi** | BOM, work order, status produksi, waste, rendemen |
| 💰 **Keuangan & Akuntansi** | Faktur, piutang/hutang, jurnal otomatis, laporan |
| 🧾 **Pajak** *(submodul)* | PPN, PPh Final 0,5%, PPh 21, faktur pajak, template SPT/SSP |
| 👷 **Upah** | Upah borongan, hutang upah, PPh 21 |
| 🏗️ **Aset Tetap** | Register, penyusutan, pelepasan |

### 🟡 Fase 2

| Modul | Cakupan |
|-------|---------|
| 🔬 **QC & Traceability** | Inspeksi, batch/lot, reject |
| 🚚 **Distribusi & Logistik** | Surat jalan, rute, armada, bukti terima |
| 📊 **Costing & Anggaran** | HPP per batch, varians, anggaran vs realisasi |

### 🔵 Fase 3

| Modul | Cakupan |
|-------|---------|
| 🌐 **Portal Distributor** | Order mandiri, tracking, tagihan |
| 🤖 **Analitik & AI** | Forecast permintaan, anomali stok, rekomendasi |
| 🔌 **Integrasi** | e-Faktur, bank, marketplace, IoT mesin |

---

## 4. 🗺️ Peta Dokumen

### 4.1 Dokumen Induk (6)

| # | Dokumen | Isi | Pertanyaan yang Dijawab |
|:-:|---------|-----|-------------------------|
| **D0** | Ringkasan Eksekutif & Peta Dokumen *(dokumen ini)* | Visi, masalah, solusi, peta dokumen, peta modul, cara membaca | *"Apa ini dan mulai dari mana?"* |
| **D1** | Dokumen Bisnis | Masalah, visi, misi, target pasar, persona, proposisi nilai, ruang lingkup, model bisnis, GTM, kompetisi, roadmap, KPI, risiko, tim, asumsi | *"Mengapa kita bangun ini?"* |
| **D2** | Dokumen Teknis | Kebutuhan fungsional (FR) per modul, non-fungsional, model data inti, alur proses, desain API, keamanan, pengujian, migrasi, rilis | *"Apa yang dibangun?"* |
| **D3** | Arsitektur Sistem | Prinsip arsitektur, konteks sistem, arsitektur logis & data, alur runtime, deployment, keamanan, skalabilitas, observabilitas, DR, integrasi, ADR, kontrak ekstensi modul | *"Bagaimana dibangun agar bisa tumbuh?"* |
| **D4** | Arsitektur Akuntansi Manufaktur | COA, posting engine, pajak, costing, upah, subledger, periode, pelaporan, model data akuntansi, kontrol internal, fase, ADR akuntansi, batas kemampuan aplikasi | *"Bagaimana uang dan pajak dihitung?"* |
| **D5** | UX/UI & Design System | Prinsip desain, persona→kebutuhan UI, navigasi, halaman per modul, komponen, design token, mode "akuntan virtual", responsif, aksesibilitas, handoff | *"Bagaimana pengguna memakainya?"* |

### 4.2 Dokumen Pendukung (3)

| # | Dokumen | Isi |
|:-:|---------|-----|
| **S1** | Instrumen Riset | Lembar wawancara produsen tempe, survei evaluasi aplikasi lama, lembar observasi, traceability matrix riset → desain, rubrik skoring |
| **S2** | Katalog Modul & Kontrak Event | Daftar semua modul (MVP + fase 2/3 + kandidat), event, payload, versi, aturan posting, cara menambah modul baru |
| **S3** | Glosarium & Panduan Istilah | Istilah bisnis, teknis, akuntansi, pajak — untuk tim non-akuntansi dan untuk UI |

### 4.3 Cara Membaca

| Jika Anda... | Mulai dari |
|--------------|------------|
| 👔 Pemilik / investor | D0 → D1 → D5 (dashboard) → S2 (peta modul) |
| 📋 Product manager | D0 → D1 → D2 → S2 → D5 |
| 🏛️ Arsitek / tech lead | D0 → D3 → D4 → S2 → D2 |
| 💻 Developer | D0 → D2 → D3 → S2 → S3 |
| 🧮 Akuntan / konsultan pajak | D0 → D4 → S3 |
| 🎨 Desainer UI/UX | D0 → D5 → S1 → D1 (persona) |
| 🔍 Peneliti / tim riset | D0 → S1 → D1 → S2 |

---

## 5. 🔗 Peta Modul & Integrasi

### 5.1 Arsitektur Modul MVP

```mermaid
flowchart TB
    U["👥 PENGGUNA<br/>Pemilik · Admin · Penanggung Jawab · Produksi · Gudang · Sales/Pengantar · (Opsional) Akuntan"]

    subgraph APP["APLIKASI SMP"]
        direction TB
        subgraph OPS["Modul Operasional"]
            direction LR
            MD["📦 Master Data"]
            SL["🤝 Penjualan & CRM"]
            IV["🏬 Inventori & Pengadaan"]
            PR["🏭 Produksi"]
        end
        BUS(["⚡ Domain Event Bus"])
        subgraph FIN["Modul Keuangan"]
            direction LR
            FN["💰 Keuangan & Akuntansi"]
            TX["🧾 Pajak"]
            PY["👷 Upah"]
            AS["🏗️ Aset Tetap"]
        end
        PLT["🛡️ Platform: Auth · RBAC · Audit · Approval · Notifikasi"]
        OPS --> BUS --> FIN
        FIN --- PLT
    end

    DB[("🗄️ DATA TIER<br/>PostgreSQL · Redis · Object Storage · Read Replica")]

    U --> APP --> DB
```

### 5.2 Peta Integrasi Antar Modul

| Dari modul | Ke modul | Mekanisme | Event / Service |
|------------|----------|:---------:|-----------------|
| Penjualan | Keuangan | 📨 Event | `SalesOrderConfirmed`, `InvoiceIssued` |
| Penjualan | Inventori | 📞 Service (sinkron) | `reserveStock` |
| Penjualan | Produksi | 📨 Event | `SalesOrderConfirmed` → usul Work Order |
| Inventori | Keuangan | 📨 Event | `GoodsReceived`, `StockMoved` |
| Produksi | Inventori | 📨 Event | `ProductionOutputPosted` |
| Produksi | Keuangan | 📨 Event | `WorkOrderReleased`, `ProductionOutputPosted` |
| Distribusi | Inventori | 📨 Event | `DeliveryPosted` |
| Distribusi | Keuangan | 📨 Event | `DeliveryPosted` → COGS, faktur |
| Upah | Keuangan | 📨 Event | `PayrollAccrued`, `WagePaid` |
| Aset Tetap | Keuangan | 📨 Event | `DepreciationPosted` |
| Pajak | Keuangan | 📞 Service | `calculateTax`, `issueTaxInvoice` |
| Semua modul | Platform | 📨 Event | Audit, notifikasi, approval |

> 📌 **Aturan emas:** modul **tidak membaca tabel modul lain**. Komunikasi lewat **event** (efek samping) atau **service interface** (keputusan yang butuh jawaban segera). Detail di [S2](S2-Katalog-Modul-Kontrak-Event.md).

### 5.3 Modul Kandidat (Jika Nanti Ditambahkan)

| Modul | Fase | Menyentuh akuntansi? | Kontrak event |
|-------|:----:|:--------------------:|---------------|
| QC & Traceability | 2 | ➖ Tidak langsung | `BatchQuarantined`, `BatchReleased` |
| Distribusi & Logistik | 2 | ✅ COGS, kas transit | `DeliveryPosted`, `DeliveryDelivered` |
| Costing & Anggaran | 2 | ✅ Varians, anggaran | `CostingClosed`, `BudgetVariance` |
| Portal Distributor | 3 | ➖ Tidak langsung | `DistributorOrderPlaced` |
| Analitik & AI | 3 | ➖ Tidak langsung | `ForecastGenerated` |
| Integrasi e-Faktur | 3 | ✅ Pajak | `TaxInvoiceSubmitted` |
| Integrasi Bank | 3 | ✅ Rekonsiliasi | `BankStatementImported` |
| Manajemen Kontrak Pelanggan | Kandidat | ✅ Piutang | `ContractSigned` |
| E-commerce Storefront | Kandidat | ✅ Penjualan | `OnlineOrderPlaced` |
| Payroll Penuh | Kandidat | ✅ Upah, PPh 21 | `PayrollProcessed` |

> ⚠️ Setiap modul baru **wajib** melewati SOP di S2 §5 — tidak boleh langsung masuk tanpa manifest dan kontrak event.

---

## 6. 🧱 Prinsip Ekstensibilitas

Prinsip yang membuat SMP bisa tumbuh tanpa merusak yang lama:

| # | Prinsip | Konsekuensi |
|:-:|---------|-------------|
| 1 | **Modul = boundary yang dideklarasikan** | Setiap modul punya `module.yaml` yang mendeklarasikan event, tabel, peran akun, API |
| 2 | **Modul baru tidak boleh mengubah modul lama** | Menambah modul = menambah folder + manifest + migrasi + event |
| 3 | **Komunikasi lewat kontrak, bukan tabel** | Tidak ada `SELECT` lintas tabel modul |
| 4 | **Titik ekstensi eksplisit** | Hook dan event yang boleh didaftari modul baru |
| 5 | **Feature flag per modul** | Modul baru bisa diaktifkan per tenant tanpa deploy ulang |
| 6 | **Katalog modul = sumber kebenaran** | S2 adalah daftar resmi modul |

Detail lengkap di **D3 §1 dan §14**, serta **S2**.

---

## 7. 📈 Ringkasan KPI

| KPI | Target | Modul terkait |
|-----|:------:|---------------|
| Akurasi stok sistem vs fisik | **≥ 98%** | Inventori |
| Waktu order → surat jalan | **Turun ≥ 40%** | Penjualan, Distribusi |
| DSO (hari penagihan piutang) | **Turun ≥ 15%** | Keuangan |
| Adopsi pengguna aktif mingguan | **≥ 80%** | Platform |
| Retensi pelanggan berlangganan | **≥ 90%/tahun** | Bisnis |
| NPS pelanggan | **≥ 40** | Bisnis |
| Kepatuhan pajak | **100%** faktur pajak terbit tepat waktu | Pajak |
| Rendemen | **≥ 98%** dari standar | Produksi |
| HPP per batch | Tersedia untuk **100%** batch | Keuangan |

---

## 8. 📋 Status Dokumen

| Dokumen | Versi | Status | Catatan |
|:-------:|:-----:|:------:|---------|
| D0 | 1.0 | 🟠 Draft | Dokumen ini |
| D1 | 0.1 | 🔴 Perlu revisi | Tambah peta modul, KPI per modul, kriteria siap rilis |
| D2 | 0.1 | 🔴 Perlu revisi | Tambah aturan komunikasi antar modul, DoD per modul |
| D3 | 0.1 | 🔴 Perlu revisi | Tambah prinsip ekstensibilitas, manifest modul, ADR-08–11 |
| D4 | 0.2.1 | 🟢 Lengkap | Sudah mencakup PPh Final, PT perorangan, "akuntan virtual" |
| D5 | — | ⚪ Belum ada | Akan ditulis |
| S1 | 0.1 | 🔴 Perlu revisi | Tambah traceability matrix, rubrik skoring |
| S2 | 1.0 | 🟠 Draft | Dokumen berikutnya |
| S3 | — | ⚪ Belum ada | Akan ditulis |

---

<div align="center">

**SMP · D0 v1.0 (Draft)** — Berikutnya: [S2 — Katalog Modul & Kontrak Event](S2-Katalog-Modul-Kontrak-Event.md)

</div>
