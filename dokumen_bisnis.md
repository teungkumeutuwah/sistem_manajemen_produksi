<div align="center">

# 💼 D1 — Dokumen Bisnis

### SMP · Sistem Manajemen Produsen

![Versi](https://img.shields.io/badge/versi-1.0-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/status-untuk%20diskusi%20internal-orange?style=for-the-badge)
![Vertikal](https://img.shields.io/badge/vertikal%20awal-tempe-green?style=for-the-badge)
![Tanggal](https://img.shields.io/badge/tanggal-17%20Des%202026-lightgrey?style=for-the-badge)

**Menggantikan v0.1** · **Pendamping:** D0 · D2 · D3 · D4 · D5 · S1 · S2 · S3

</div>

---

> [!NOTE]
> **Perubahan utama v1.0:** peta modul dan fase, KPI per modul, kriteria siap rilis, prinsip ekstensibilitas bisnis, dan posisi produk **"akuntan + konsultan pajak virtual"**.
> Status: untuk diskusi internal dan validasi pasar.

## 📑 Daftar Isi

1. [Ringkasan Eksekutif](#1--ringkasan-eksekutif)
2. [Latar Belakang dan Masalah](#2--latar-belakang-dan-masalah)
3. [Visi, Misi, Tujuan](#3--visi-misi-tujuan)
4. [Target Pasar dan Persona](#4--target-pasar-dan-persona)
5. [Proposisi Nilai](#5--proposisi-nilai)
6. [Ruang Lingkup Produk](#6--ruang-lingkup-produk)
7. [Model Bisnis](#7--model-bisnis)
8. [Strategi Go-To-Market](#8--strategi-go-to-market)
9. [Analisis Kompetitif](#9--analisis-kompetitif-kualitatif)
10. [Roadmap](#10--roadmap)
11. [Indikator Keberhasilan (KPI)](#11--indikator-keberhasilan-kpi)
12. [Risiko dan Mitigasi](#12--risiko-dan-mitigasi)
13. [Tim dan Sumber Daya](#13--tim-dan-kebutuhan-sumber-daya-usulan-awal)
14. [Kriteria Modul Siap Rilis](#14--kriteria-modul-siap-rilis)
15. [Prinsip Ekstensibilitas Bisnis](#15--prinsip-ekstensibilitas-bisnis)
16. [Asumsi dan Pertanyaan Terbuka](#16--asumsi-dan-pertanyaan-terbuka)
17. [Ringkasan untuk Tim](#17--ringkasan-untuk-tim)

---

## 1. 📌 Ringkasan Eksekutif

**SMP (Sistem Manajemen Produsen)** adalah platform terpadu yang menggabungkan **CRM, produksi, inventori, distribusi, keuangan, dan pajak** untuk pabrik dan produsen skala kecil-menengah (UKM manufaktur) di Indonesia.

Banyak produsen masih mengelola operasional dengan spreadsheet, nota manual, dan grup WhatsApp sehingga data terpecah, stok tidak akurat, HPP tidak diketahui pasti, dan piutang sulit dikendalikan.

SMP menawarkan **satu sumber kebenaran data** dari pesanan pelanggan sampai laporan keuangan, dengan harga dan kompleksitas yang lebih sesuai untuk UKM dibanding ERP besar.

> [!IMPORTANT]
> **Posisi produk untuk kasus awal (Tempe Soya):** SMP adalah **"akuntan + konsultan pajak virtual"** yang menghitung, menjelaskan, memvalidasi, dan mengingatkan, untuk pemilik pabrik yang tidak paham debit-kredit dan tidak memiliki akuntan/konsultan pajak.

```mermaid
flowchart LR
    A["Pesanan<br/>pelanggan"] --> B["Produksi<br/>& stok"]
    B --> C["Distribusi<br/>& nota"]
    C --> D["Keuangan<br/>& HPP"]
    D --> E["Pajak<br/>& laporan"]
    style A fill:#e3f2fd,stroke:#1976d2
    style B fill:#e8f5e9,stroke:#388e3c
    style C fill:#fff3e0,stroke:#f57c00
    style D fill:#f3e5f5,stroke:#7b1fa2
    style E fill:#ffebee,stroke:#c62828
```

---

## 2. 🔥 Latar Belakang dan Masalah

| # | Masalah umum produsen | Dampak bisnis |
|:-:|-----------------------|---------------|
| 1 | Data pelanggan, order, dan stok tersebar di banyak file | Order terlewat, pengiriman salah, stok tidak sinkron |
| 2 | Perencanaan produksi berdasarkan perkiraan | Bahan baku kurang/berlebih, produksi tertunda |
| 3 | HPP dihitung kasar | Harga jual salah, margin tidak terukur |
| 4 | Distribusi dan pengiriman tidak terlacak | Komplain pelanggan, kehilangan barang |
| 5 | Piutang distributor tidak terkontrol | Arus kas tersendat |
| 6 | Tidak ada jejak audit dan traceability batch | Sulit menangani recall atau klaim kualitas |
| 7 | Pemilik tidak punya dashboard real-time | Keputusan lambat dan reaktif |
| 8 | Tidak ada akuntan/konsultan pajak | Kepatuhan pajak dan laporan keuangan tidak terkelola |

### 🌱 Studi Kasus Tempe Soya *(dari wawancara awal)*

- Produksi harian, penjualan rute, titip jual, **retur tinggi** karena umur simpan pendek
- Pemilik tidak paham debit-kredit, tidak punya akuntan/konsultan
- Aplikasi lama tidak sesuai alur, data stok tidak akurat, tidak ada fitur retur/titip jual
- **Butuh:** nota cepat dari ponsel, setoran harian, HPP per batch, PPh Final otomatis, peringatan stok

---

## 3. 🔭 Visi, Misi, Tujuan

> **Visi:** Menjadi sistem operasional utama bagi produsen UKM Indonesia.

> **Misi:** Menyediakan alat manajemen yang rapi, profesional, mudah dipakai, dan terjangkau, termasuk menggantikan peran akuntan/konsultan pajak untuk kasus sederhana.

### 🎯 Tujuan 12 Bulan Pertama

- [ ] Merilis MVP dan mengimplementasikannya di **3–5 pabrik pilot**
- [ ] Mencapai akurasi stok **≥ 98%** di pelanggan pilot
- [ ] Mengurangi waktu penutupan buku bulanan minimal **50%**
- [ ] Mencapai **100%** faktur pajak terbit tepat waktu di pelanggan pilot
- [ ] Menyediakan HPP per batch untuk **100%** batch produksi

---

## 4. 👥 Target Pasar dan Persona

**Segmen awal:** produsen makanan-minuman, kemasan, furnitur, tekstil/konveksi, bahan bangunan, dan produk rumah tangga dengan **10–300 karyawan**.

**Kasus awal:** produsen tempe (Tempe Soya): PT perorangan, omzet ≤ Rp 4,8 M/tahun, PPh Final UMKM 0,5%, PKP, PPN sederhana.

| Persona | Kebutuhan utama | Modul terkait |
|---------|-----------------|---------------|
| 👔 **Pemilik/Direktur** | Dashboard omzet, margin, kas, stok kritis, laba sebelum/sesudah pajak final | Dashboard, Keuangan, Pajak |
| 🏭 **Kepala Produksi** | Jadwal produksi, BOM, kebutuhan bahan, QC, rendemen | Produksi |
| 📦 **Staf Gudang** | Penerimaan, mutasi, stock opname, barcode | Inventori |
| 🛒 **Sales/Admin Penjualan** | Pipeline, penawaran, order, status kredit pelanggan, nota cepat dari ponsel | Penjualan |
| 🤝 **Distributor/Agen** | Order ulang, cek stok, lacak kiriman, tagihan | Portal Distributor *(Fase 3)* |
| 🧮 **Keuangan/Akuntan** | Piutang-hutang, costing, jurnal, pajak, template SPT/SSP | Keuangan, Pajak |
| 🛵 **Pengantar/Sales Lapangan** | Nota cepat, setoran harian, bukti terima | Penjualan, Distribusi |

> [!NOTE]
> Untuk Tempe Soya, tidak ada persona "Akuntan". Fungsi ini digantikan aplikasi.

---

## 5. 💎 Proposisi Nilai

| | Nilai | Penjelasan |
|:-:|-------|------------|
| 🔗 | **Terintegrasi** | Satu alur dari lead sampai pembayaran |
| 🏭 | **Siap lantai produksi** | BOM, work order, batch, rendemen, dan QC bawaan |
| 🇮🇩 | **Cocok konteks Indonesia** | Faktur pajak, PPN/PPh Final, WhatsApp, rupiah, dan multi-satuan |
| 🪜 | **Bertahap** | Mulai dari modul inti, tambah modul sesuai kebutuhan |
| 📥 | **Mudah bermigrasi** | Impor dari Excel dan pendampingan onboarding |
| 🧑‍💼 | **Akuntan + konsultan pajak virtual** 🆕 | Menghitung, menjelaskan, memvalidasi, mengingatkan, untuk pemilik yang tidak punya akuntan/konsultan |
| 🧩 | **Ekstensibel** 🆕 | Modul baru bisa ditambah tanpa mengubah modul lama, sehingga investasi terlindungi |

---

## 6. 🧱 Ruang Lingkup Produk

### 6.1 🟢 Modul MVP

| Modul | Cakupan ringkas | Fase |
|-------|-----------------|:----:|
| 📋 **Master Data** | Produk, BOM, pelanggan, pemasok, gudang, harga, pekerja, kategori aset | MVP |
| 🛒 **Penjualan & CRM** | Lead, penawaran, SO, limit kredit, riwayat interaksi, nota cepat, WhatsApp | MVP |
| 📦 **Inventori & Pengadaan** | Multi-gudang, PR/PO/GRN, stok minimum, reservasi, snapshot | MVP |
| 🏭 **Produksi** | BOM, work order, status produksi, waste, rendemen, HPP per batch | MVP |
| 💰 **Keuangan & Akuntansi** | Faktur, piutang/hutang, jurnal otomatis, laporan, costing, setoran, upah, aset tetap, maker-checker, mode "jelaskan" | MVP |
| 🧾 **Pajak** *(submodul)* | PPN, PPh Final 0,5%, PPh 21, faktur pajak, template SPT/SSP, peringatan kepatuhan, panduan | MVP |
| 👷 **Upah** | Upah borongan, hutang upah, PPh 21 | MVP |
| 🏗️ **Aset Tetap** | Register, penyusutan, pelepasan | MVP |
| 🛡️ **Platform** | Auth, RBAC, audit, approval, notifikasi, feature flag, manifest modul, validasi boundary | MVP |

### 6.2 🟡 Modul Fase 2

| Modul | Cakupan ringkas |
|-------|-----------------|
| 🔬 **QC & Traceability** | Inspeksi, batch/lot, reject, karantina |
| 🚚 **Distribusi & Logistik** | Surat jalan, rute, armada, bukti terima, setoran harian |
| 📊 **Costing & Anggaran** | HPP per batch, varians, anggaran vs realisasi |

### 6.3 🟠 Modul Fase 3

| Modul | Cakupan ringkas |
|-------|-----------------|
| 🌐 **Portal Distributor** | Order mandiri, tracking, tagihan |
| 🤖 **Analitik & AI** | Forecast permintaan, anomali stok, rekomendasi |
| 🔌 **Integrasi** | e-Faktur API, bank, marketplace, IoT mesin |

### 6.4 💡 Modul Kandidat

| Modul | Alasan kandidat |
|-------|-----------------|
| Manajemen Kontrak Pelanggan | Pelanggan besar minta kontrak harga |
| Manajemen Proyek Produksi | Produksi custom/musiman |
| E-commerce Storefront | Penjualan langsung ke konsumen |
| Payroll Penuh | Karyawan tetap dengan tunjangan |
| Manajemen Mutu Lanjutan | Sertifikasi ISO/HACCP |
| Manajemen Energi | Konsumsi energi per batch |

> [!WARNING]
> **Di luar lingkup awal:** payroll penuh, e-commerce storefront, MES tingkat mesin yang mendalam.
> Setiap modul baru wajib melewati SOP di **S2 §5**.

---

## 7. 💵 Model Bisnis

**Pendapatan** *(usulan, perlu validasi)*:

| Paket | Sasaran | Kisaran model harga | Modul |
|-------|---------|---------------------|-------|
| 🌱 **Starter** | Produsen kecil, 1 gudang | Langganan bulanan per perusahaan + batas pengguna | Master Data, Penjualan, Inventori, Produksi, Keuangan dasar, Pajak dasar |
| 🌿 **Growth** | Menengah, multi-gudang, QC | Langganan lebih tinggi + modul distribusi | + QC, Distribusi, Costing, Upah, Aset Tetap |
| 🌳 **Enterprise** | Multi-cabang, integrasi khusus | Kustom | + Portal Distributor, Analitik, Integrasi |

**Pendapatan tambahan:**

- Biaya onboarding dan migrasi data
- Pelatihan
- Kustomisasi
- Integrasi khusus
- Konsultasi pajak *(jika diperlukan, di luar kasus sederhana)*

**Model harga untuk Tempe Soya** (PT perorangan, omzet ≤ Rp 4,8 M):

- Starter: langganan bulanan + onboarding
- Fitur MVP: PPh Final 0,5%, PPN, faktur pajak, HPP per batch, setoran harian
- Tidak perlu konsultan pajak untuk operasi harian, karena aplikasi menggantikan

---

## 8. 📣 Strategi Go-To-Market

1. 🎯 **Pilot terarah:** pilih 3–5 pabrik pada satu vertikal (tempe) agar fitur terfokus.
2. 📚 **Studi kasus:** dokumentasikan penghematan waktu, penurunan selisih stok, percepatan penagihan, kepatuhan pajak.
3. 📡 **Kanal:** jaringan asosiasi industri, komunitas UKM, mitra konsultan akuntansi, referral antar pabrik.
4. 🧑‍🏫 **Onboarding berpendampingan:** sesi pelatihan per peran dan masa paralel dengan sistem lama.
5. 🌍 **Ekspansi vertikal:** tambah template per industri (mis. makanan: kedaluwarsa dan sertifikasi).
6. 🧾 **Edukasi pajak** 🆕: konten "cara lapor PPh Final", "cara lapor PPN", yang menarik pemilik tanpa konsultan.
7. 🏦 **Kemitraan dengan bank** 🆕: paket laporan bank yang diterima bank, memudahkan akses kredit.

---

## 9. ⚔️ Analisis Kompetitif (Kualitatif)

| Alternatif | Kelebihan | Kekurangan bagi UKM produsen |
|------------|-----------|------------------------------|
| 📊 **Spreadsheet** | Murah, fleksibel | Tidak terintegrasi, rawan salah, tanpa audit |
| 🧮 **Software akuntansi** | Kuat di keuangan | Lemah di produksi dan CRM; tidak menghitung PPh Final otomatis |
| 🏢 **ERP besar** | Lengkap | Mahal, implementasi lama, kompleks |
| ⭐ **SMP** | Terintegrasi, ringan, lokal, akuntan + konsultan pajak virtual, ekstensibel | Perlu membangun reputasi dan modul bertahap |

**🏆 Diferensiasi kunci:**

- **Akuntan + konsultan pajak virtual**, bukan sekadar software akuntansi
- **PPh Final 0,5% otomatis**: default untuk PT perorangan
- **HPP per batch**: untuk produksi tempe
- **Setoran harian**: untuk penjualan rute
- **Ekstensibel**: modul baru bisa ditambah tanpa mengubah yang lama

---

## 10. 🗺️ Roadmap

```mermaid
timeline
    title Roadmap SMP (perkiraan, bulan ke-)
    section Fase 0 · Discovery
        Bulan 0-1 : Wawancara 5+ pabrik
                  : Finalisasi kebutuhan
                  : Baseline KPI
    section Fase 1 · MVP
        Bulan 2-5 : Modul inti
                  : Pilot di 3 pabrik
    section Fase 2 · Penguatan
        Bulan 6-9 : QC, distribusi, costing
                  : Approval workflow
                  : PWA offline
    section Fase 3 · Skala
        Bulan 10-15 : Portal distributor
                    : Analitik
                    : Integrasi
```

| Fase | Perkiraan | Hasil utama | Modul |
|------|:---------:|-------------|-------|
| **0. Discovery** | Bulan 0–1 | Wawancara 5+ pabrik, finalisasi kebutuhan, baseline KPI | — |
| **1. MVP** | Bulan 2–5 | Modul inti, pilot di 3 pabrik | Master Data, Penjualan, Inventori, Produksi, Keuangan, Pajak, Upah, Aset Tetap, Platform |
| **2. Penguatan** | Bulan 6–9 | QC, distribusi, costing, approval workflow, PWA offline | + QC, Distribusi, Costing |
| **3. Skala** | Bulan 10–15 | Portal distributor, analitik, integrasi | + Portal, Analitik, Integrasi |

---

## 11. 📈 Indikator Keberhasilan (KPI)

### 11.1 KPI Perusahaan

| KPI | Target | Modul terkait |
|-----|:------:|---------------|
| Akurasi stok sistem vs fisik | ≥ 98% | Inventori |
| Waktu order → surat jalan | Turun ≥ 40% | Penjualan, Distribusi |
| DSO (hari penagihan piutang) | Turun ≥ 15% | Keuangan |
| Adopsi pengguna aktif mingguan | ≥ 80% | Platform |
| Retensi pelanggan berlangganan | ≥ 90%/tahun | Bisnis |
| NPS pelanggan | ≥ 40 | Bisnis |
| Kepatuhan pajak | 100% faktur pajak terbit tepat waktu | Pajak |
| Rendemen | ≥ 98% dari standar | Produksi |
| HPP per batch | Tersedia untuk 100% batch | Keuangan |

### 11.2 KPI Per Modul 🆕

| Modul | KPI | Target |
|-------|-----|:------:|
| Master Data | Akurasi master data (produk, pelanggan) | 100% |
| Penjualan | Waktu buat nota (mobile) | < 1 menit |
| Inventori | Selisih opname | < 2% |
| Produksi | Rendemen | ≥ 98% |
| Keuangan | Waktu tutup buku bulanan | Turun ≥ 50% |
| Pajak | Faktur pajak terbit tepat waktu | 100% |
| Upah | Rekap upah selesai | ≤ 1 hari |
| Aset Tetap | Penyusutan tercatat | 100% aset |
| Platform | Uptime | ≥ 99,5% |

### 11.3 Baseline Measurement Plan 🆕

Sebelum implementasi di 3–5 pabrik pilot, ukur kondisi awal:

| Metrik | Cara ukur | Kapan |
|--------|-----------|:-----:|
| Akurasi stok | Opname vs catatan | Minggu 1 |
| Waktu order → surat jalan | Sampling 20 order | Minggu 1–2 |
| DSO | Data piutang 3 bulan terakhir | Minggu 1 |
| Waktu tutup buku | Wawancara pemilik | Minggu 1 |
| Rendemen | Data produksi 1 bulan | Minggu 1–4 |
| Kepatuhan pajak | Cek faktur pajak 3 bulan terakhir | Minggu 1 |

> [!IMPORTANT]
> Target penurunan dihitung dari **baseline**, bukan angka absolut.

---

## 12. ⚠️ Risiko dan Mitigasi

| Risiko | Mitigasi |
|--------|----------|
| Resistensi pengguna lantai produksi | UI sederhana, pelatihan, mode paralel, champion internal |
| Kualitas data awal buruk | Template impor, validasi, pendampingan pembersihan data |
| Scope creep dari kustomisasi | Katalog fitur, kustomisasi berbayar dan terjadwal, SOP modul baru |
| Kepatuhan pajak/regulasi berubah | Modul pajak terpisah, pembaruan berkala, peringatan otomatis |
| Keamanan data pelanggan | Enkripsi, RBAC, audit log, backup terjadwal, RLS |
| Ketergantungan pada satu vertikal | Arsitektur modular dan template industri |
| PPh Final salah hitung | Golden test + peringatan ambang 4,8 M |
| Faktur pajak tidak terbit tepat waktu | Peringatan otomatis + template SPT/SSP |
| Modul baru melanggar boundary | Static analysis di CI + checklist validasi |
| Tidak ada akuntan/konsultan | Aplikasi sebagai "akuntan + konsultan pajak virtual"; batas kemampuan jelas (D4 §17) |

---

## 13. 🧑‍🤝‍🧑 Tim dan Kebutuhan Sumber Daya *(Usulan Awal)*

| Peran | Jumlah | Fokus |
|-------|:------:|-------|
| Product Owner / Analis Bisnis | 1 | Kebutuhan, prioritas, koordinasi |
| Backend Engineer | 2 | Modul, event, akuntansi |
| Frontend Engineer | 1–2 | UI, PWA, mobile |
| UI/UX Designer | 1 *(paruh waktu)* | Design system, halaman |
| QA | 1 | Test, golden test, UAT |
| Implementation & Support | 1–2 | Onboarding, pelatihan, dukungan |
| Konsultan akuntansi/pabrik *(advisor)* | 1 | Validasi COA, pajak, praktik manufaktur |
| DevOps 🆕 | 1 *(paruh waktu)* | CI/CD, monitoring, RLS, backup |

> [!NOTE]
> Untuk Tempe Soya, tidak ada akuntan/konsultan pajak di sisi pelanggan; peran ini digantikan aplikasi. **Advisor akuntansi/pajak tetap diperlukan di sisi tim pengembang** untuk validasi desain.

---

## 14. ✅ Kriteria "Modul Siap Rilis" 🆕

Setiap modul baru wajib memenuhi kriteria ini sebelum rilis:

| # | Kriteria | Wajib |
|:-:|----------|:-----:|
| 1 | Manifest lengkap (`module.yaml`) | ✅ |
| 2 | Event terdaftar di S2 | ✅ |
| 3 | Aturan posting (jika menyentuh uang/stok) + golden test | ✅ |
| 4 | Halaman UI (jika menyentuh pengguna) sesuai D5 | ✅ |
| 5 | Test: unit, integrasi, E2E | ✅ |
| 6 | Feature flag | ✅ |
| 7 | Dokumentasi di D2 (FR) dan D5 (UI) | ✅ |
| 8 | Review boundary | ✅ |
| 9 | UAT dengan data nyata | ✅ |
| 10 | Monitoring dan alert | ✅ |

*Detail di D2 §12 dan S2 §5.*

---

## 15. 🧩 Prinsip Ekstensibilitas Bisnis 🆕

Modul baru harus memenuhi prinsip bisnis berikut:

| # | Prinsip | Konsekuensi |
|:-:|---------|-------------|
| 1 | **Nilai bisnis jelas** | Modul baru harus menjawab masalah nyata pelanggan, bukan sekadar fitur teknis |
| 2 | **Tidak mengubah model bisnis yang ada** | Modul baru tidak boleh mengubah harga, paket, atau proposisi nilai tanpa keputusan |
| 3 | **Tidak merusak modul lama** | Modul baru tidak boleh mengubah perilaku modul lama (kecuali titik ekstensi yang disediakan) |
| 4 | **Dapat diaktifkan per tenant** | Feature flag; tidak semua pelanggan harus memakai modul baru |
| 5 | **Dapat diukur** | Modul baru punya KPI sendiri |
| 6 | **Dapat dijual terpisah** | Modul baru bisa menjadi bagian dari paket atau add-on |

---

## 16. ❓ Asumsi dan Pertanyaan Terbuka

### 16.1 Asumsi

| # | Asumsi | Status |
|:-:|--------|:------:|
| 1 | Vertikal pertama: tempe (Tempe Soya) | ✅ Ditetapkan |
| 2 | Model hosting: SaaS multi-tenant untuk MVP; on-premise di Fase 3 | ✅ Ditetapkan |
| 3 | Bentuk usaha: PT perorangan | ✅ Ditetapkan |
| 4 | PPh Final UMKM 0,5% berlaku (PP 20/2026) | ✅ Ditetapkan |
| 5 | Status PPN tempe: default B (dibebaskan), flag konfigurasi | ✅ Ditetapkan *(sementara)* |
| 6 | PPh 21 upah borongan: default nonaktif | ✅ Ditetapkan |
| 7 | Opening balance: akhir bulan | ✅ Ditetapkan |
| 8 | Anggaran MVP: perlu ditetapkan | ⏳ Terbuka |
| 9 | Target waktu rilis MVP: perlu ditetapkan | ⏳ Terbuka |

### 16.2 Pertanyaan Terbuka

| # | Pertanyaan | Butuh |
|:-:|------------|-------|
| 1 | Status PPN tempe (A atau B): konfirmasi konsultan | Konsultan pajak |
| 2 | Kebijakan penyisihan piutang dan umur layak jual | Data retur 3–6 bulan |
| 3 | Daftar aset tetap aktual | Inventarisasi |
| 4 | Tanggal potong saldo awal | Pemilik |
| 5 | Ambang nilai jurnal manual yang butuh approval | Pemilik |
| 6 | Anggaran pengembangan MVP | Pemilik/investor |
| 7 | Target waktu rilis MVP | Pemilik/investor |
| 8 | Format laporan bank spesifik | Bank |
| 9 | Kebutuhan sertifikasi (halal, BPOM, ISO) | Pemilik |
| 10 | Integrasi dengan sistem akuntansi yang sudah ada | Pemilik |

---

## 17. ✅ Ringkasan untuk Tim

### 🛠️ Yang harus dibangun di MVP (bisnis)

- [ ] **9 modul MVP:** Master Data, Penjualan, Inventori, Produksi, Keuangan, Pajak, Upah, Aset Tetap, Platform
- [ ] 58 FR Must
- [ ] Posisi produk "akuntan + konsultan pajak virtual"
- [ ] PPh Final 0,5% otomatis (PT perorangan)
- [ ] HPP per batch + rendemen
- [ ] Setoran harian + kas dalam perjalanan
- [ ] Faktur pajak + template SPT/SSP
- [ ] Peringatan kepatuhan
- [ ] Maker-checker approval
- [ ] Mode "jelaskan"
- [ ] Feature flag + manifest modul + validasi boundary

### ⏸️ Yang ditunda

Modul fase 2/3 · portal distributor · analitik · integrasi IoT.

### 🎯 KPI utama

Akurasi stok ≥ 98% · DSO turun ≥ 15% · kepatuhan pajak 100% · rendemen ≥ 98% · HPP per batch 100%.

---

## 🧭 Peta Dokumen

| # | Dokumen | Status |
|:-:|---------|:------:|
| 1 | D0 — Ringkasan Eksekutif & Peta Dokumen | ✅ Selesai |
| 2 | S2 — Katalog Modul & Kontrak Event | ✅ Selesai |
| 3 | D3 — Arsitektur Sistem | ✅ Selesai |
| 4 | D4 — Arsitektur Akuntansi | ✅ Selesai |
| 5 | D2 — Dokumen Teknis | ✅ Selesai |
| 6 | **D1 — Dokumen Bisnis (revisi)** | ✅ **Dokumen ini** |
| 7 | D5 — UX/UI & Design System | ⏳ Berikutnya |
| 8 | S1 — Instrumen Riset (revisi) | ⏳ |
| 9 | S3 — Glosarium & Panduan Istilah | ⏳ |

---

<div align="center">

*Dokumen ini adalah **D1 v1.0** · Berikutnya: D5 — UX/UI & Design System*

</div>
