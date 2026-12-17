<div align="center">

# 🎨 D5 — UX/UI & Design System

### Acuan Desain untuk Semua Modul SMP

![Versi](https://img.shields.io/badge/versi-1.0-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/status-draft-orange?style=for-the-badge)
![Aksesibilitas](https://img.shields.io/badge/WCAG-2.1%20AA-success?style=for-the-badge)
![Tanggal](https://img.shields.io/badge/tanggal-17%20Des%202026-lightgrey?style=for-the-badge)

**Pendamping:** D0 · D1 · D2 · D3 · D4 · S1 · S2 · S3

</div>

---

> [!NOTE]
> **Tujuan:** menjadi acuan desain UI/UX untuk semua modul SMP, termasuk pola untuk modul baru, *design token*, dan *handoff* ke developer.

## 📑 Daftar Isi

1. [Prinsip Desain](#1--prinsip-desain)
2. [Persona → Kebutuhan UI](#2--persona--kebutuhan-ui)
3. [Navigasi](#3--navigasi)
4. [Halaman per Modul](#4--halaman-per-modul)
5. [Komponen UI](#5--komponen-ui)
6. [Design Token](#6--design-token)
7. [Responsif](#7--responsif)
8. [Aksesibilitas](#8--aksesibilitas)
9. [Handoff ke Developer](#9--handoff-ke-developer)
10. [Ringkasan untuk Tim](#10--ringkasan-untuk-tim)

---

## 1. 🧭 Prinsip Desain

| # | Prinsip | Konsekuensi |
|:-:|---------|-------------|
| 1 | **Bahasa manusia, bukan bahasa akuntansi** | "Uang Masuk" bukan "Debit Kas"; "Laba" bukan "Laba Kotor Sebelum Pajak"; "Stok" bukan "Saldo Persediaan" |
| 2 | **Setiap angka penting punya penjelasan** | Ikon "?" di setiap angka penting → tooltip/panel penjelasan |
| 3 | **Peringatan tidak menakutkan** | "Stok kedelai tinggal 2 hari. Mau pesan sekarang?" bukan "ERROR: STOCK BELOW MINIMUM" |
| 4 | **Mobile-first untuk lapangan** | Sales, pengantar, gudang: form cepat, tombol besar, offline-tolerant |
| 5 | **Desktop-first untuk admin, keuangan, pemilik** | Tabel, filter, laporan, dashboard |
| 6 | **Warna status:** 🟢 hijau (aman), 🟡 kuning (perhatian), 🔴 merah (tindakan) | Konsisten di semua modul |
| 7 | **Tidak ada istilah teknis di permukaan** | Jurnal, COA, WIP, GRNI tersembunyi di "Mode Akuntan" (opsional) |
| 8 | **Edukasi bawaan** | Setiap peringatan disertai penjelasan singkat dan tautan ke panduan |
| 9 | **Konsisten di semua modul** | Komponen, warna, tipografi, spacing sama |
| 10 | **Aksesibel** | WCAG 2.1 AA minimal: kontras, keyboard, screen reader |

---

## 2. 👥 Persona → Kebutuhan UI

| Persona | Perangkat | Kebutuhan UI | Halaman utama |
|---------|:---------:|--------------|---------------|
| 👔 **Pemilik** | 🖥️ 📱 | Dashboard KPI, laporan, peringatan, approval | Dashboard, Laporan, Pajak |
| 🧑‍💻 **Admin/Operator** | 🖥️ | Form input, tabel, filter, impor/ekspor | Produksi, Penjualan, Stok, Keuangan |
| 🧑‍⚖️ **Penanggung Jawab** | 🖥️ | Approval, review jurnal, tutup periode | Keuangan, Pajak, Approval |
| 🏭 **Kepala Produksi** | 📟 🖥️ | Form batch, rendemen, HPP, riwayat | Produksi |
| 📦 **Staf Gudang** | 📟 | Stok, opname, barcode, mutasi | Stok |
| 🛵 **Sales/Pengantar** | 📱 | Nota cepat, setoran, bukti terima, offline | Penjualan, Setoran |
| 🧮 **Akuntan** *(opsional)* | 🖥️ | Jurnal, COA, laporan lengkap | Keuangan (mode akuntan) |

> 🖥️ Desktop · 📟 Tablet · 📱 Ponsel

> [!NOTE]
> Untuk Tempe Soya, tidak ada persona "Akuntan". Fungsi ini digantikan aplikasi. **Mode akuntan** tersembunyi di Pengaturan.

---

## 3. 🧭 Navigasi

### 3.1 Sidebar (Desktop)

```text
┌─────────────────────────┐
│  SMP                    │
│  Tempe Soya             │
├─────────────────────────┤
│  🏠 Dashboard           │
│  🏭 Produksi            │
│  🛒 Penjualan           │
│  📦 Stok                │
│  💰 Keuangan            │
│  🧾 Pajak               │
│  👥 Pelanggan & Piutang │
│  📊 Laporan             │
│  ⚙️ Pengaturan          │
└─────────────────────────┘
```

**Aturan:**

- Sidebar kiri, *collapsible* (desktop), *drawer* (mobile).
- Ikon + label; label selalu tampil di desktop.
- Modul yang belum aktif (feature flag off) **tidak tampil**.
- Modul baru otomatis muncul di sidebar setelah diaktifkan, **tanpa perubahan kode sidebar** (dari manifest).

### 3.2 Topbar

```text
┌─────────────────────────────────────────────────────────────┐
│ 🔍 Cari...              🔔 3  👤 Pemilik ▼                 │
└─────────────────────────────────────────────────────────────┘
```

- 🔍 **Search global:** produk, pelanggan, dokumen.
- 🔔 **Notifikasi:** peringatan kepatuhan, stok, piutang, approval.
- 👤 **Profil:** nama, peran, logout, pengaturan.

### 3.3 Navigasi Mobile

- Bottom navigation untuk 4 menu utama: **Dashboard, Produksi, Penjualan, Stok**.
- Menu lain lewat hamburger.
- Tombol aksi utama (FAB) untuk "Catat Produksi" atau "Buat Nota".

---

## 4. 🖼️ Halaman per Modul

### 4.1 🏠 Dashboard Pemilik

```text
┌─────────────────────────────────────────────────────────────┐
│  Selamat pagi, Pak Budi 👋                                  │
│  Kamis, 17 Desember 2026                                    │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐       │
│  │ Omzet    │ │ Laba     │ │ Kas      │ │ Piutang  │       │
│  │ Hari Ini │ │ Kotor    │ │          │ │ Jatuh    │       │
│  │ Rp 2,5jt │ │ Rp 800rb │ │ Rp 5,2jt │ │ Tempo    │       │
│  │ ▲ 12%    │ │ ▲ 8%     │ │          │ │ Rp 1,2jt │       │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘       │
│  ┌──────────┐ ┌──────────┐                                  │
│  │ Nilai    │ │ Rendemen │                                  │
│  │ Stok     │ │          │                                  │
│  │ Rp 8,1jt │ │ 98,5%    │                                  │
│  └──────────┘ └──────────┘                                  │
├─────────────────────────────────────────────────────────────┤
│  📈 Tren Omzet 30 Hari                                      │
│  [line chart]                                                │
├─────────────────────────────────────────────────────────────┤
│  ⚠️ Perlu Perhatian                                         │
│  • Stok kedelai tinggal 2 hari — [Pesan Sekarang]           │
│  • 3 faktur jatuh tempo — [Lihat Piutang]                   │
│  • Selisih setoran pengantar A: Rp 15.000 — [Cek]           │
├─────────────────────────────────────────────────────────────┤
│  🚀 Aksi Cepat                                              │
│  [Catat Produksi] [Buat Nota] [Lihat Laporan]               │
└─────────────────────────────────────────────────────────────┘
```

**Komponen:**

- 6 kartu KPI: Omzet hari ini, Laba kotor, Kas, Piutang jatuh tempo, Nilai stok, Rendemen.
- Grafik tren omzet 30 hari (*line chart*).
- Panel **"Perlu Perhatian"**: daftar peringatan dengan CTA.
- Tombol cepat: Catat Produksi, Buat Nota, Lihat Laporan.
- Preview laporan harian via WhatsApp.

### 4.2 🏭 Produksi (Batch)

```text
┌─────────────────────────────────────────────────────────────┐
│  🏭 Produksi > Catat Batch Baru                             │
├─────────────────────────────────────────────────────────────┤
│  Tanggal: [17/12/2026]                                      │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ Kedelai (kg)        [ 100 ]  @ Rp 10.000 = Rp 1jt   │    │
│  │ Ragi (kg)           [ 0,5 ]  @ Rp 40.000 = Rp 20rb  │    │
│  │ Kemasan (pcs)       [ 180 ]  @ Rp 555 = Rp 100rb    │    │
│  │ Upah borongan       [ Rp 150.000 ]                  │    │
│  │ Overhead            [ Rp 80.000 ]                   │    │
│  │─────────────────────────────────────────────────────│    │
│  │ Hasil tempe (kg)    [ 180 ]                         │    │
│  │ Kulit kedelai (kg)  [ 10 ]                          │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ HPP per kg: Rp 7.389  ❓                            │    │
│  │ Rendemen: 180%       ❓                             │    │
│  │ Margin (jika jual Rp 12.000/kg): 38%                │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  [Simpan Draft]  [Simpan & Selesaikan]                     │
└─────────────────────────────────────────────────────────────┘
```

**Komponen:**

- Form batch: kedelai, ragi, kemasan, upah borongan, overhead, hasil tempe, kulit kedelai.
- Tampilan otomatis: **HPP per kg, rendemen, margin**.
- Ikon "?" di HPP dan rendemen → panel penjelasan *"Mengapa HPP segini?"*
- Riwayat batch: tabel dengan status (Draft, Berjalan, Selesai), filter tanggal.
- Tombol "Lihat detail" → halaman batch dengan jurnal terkait (mode akuntan).

### 4.3 🛒 Penjualan

```text
┌─────────────────────────────────────────────────────────────┐
│  🛒 Penjualan > Buat Nota                                   │
├─────────────────────────────────────────────────────────────┤
│  Pelanggan: [Pasar Peunayong ▼]                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ Produk          Qty    Harga      Subtotal          │    │
│  │ Tempe Blok      50     Rp 12.000  Rp 600.000        │    │
│  │ Tempe Daun      30     Rp 10.000  Rp 300.000        │    │
│  │ [+ Tambah Produk]                                   │    │
│  └─────────────────────────────────────────────────────┘    │
│  Total: Rp 900.000                                          │
│  Pembayaran: [Tunai ▼] [Tempo ▼] [Titip Jual ▼]            │
│                                                              │
│  [Simpan] [Simpan & Kirim WhatsApp]                         │
└─────────────────────────────────────────────────────────────┘
```

**Komponen:**

- Daftar Sales Order: tabel dengan status (Draft, Terkonfirmasi, Dikirim, Ditagih, Lunas).
- Form **nota cepat** (mobile): pelanggan, produk, qty, harga otomatis, total, tombol "Kirim via WhatsApp".
- Status pembayaran: Lunas, Tempo, Titip Jual.
- Tombol "Buat Surat Jalan" dari SO.
- Filter: tanggal, pelanggan, status.

### 4.4 📦 Stok

```text
┌─────────────────────────────────────────────────────────────┐
│  📦 Stok > Gudang Utama                                     │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐       │
│  │ Kedelai  │ │ Ragi     │ │ Kemasan  │ │ Tempe    │       │
│  │ 250 kg   │ │ 5 kg     │ │ 500 pcs  │ │ 80 kg    │       │
│  │ ⚠️ 2 hari│ │ ✅ Aman  │ │ ✅ Aman  │ │ ✅ Aman  │       │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘       │
├─────────────────────────────────────────────────────────────┤
│  Riwayat Pergerakan Stok                                    │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ Tanggal    Jenis     Qty    Referensi               │    │
│  │ 17/12      Masuk     +100   PO-2026-12-001          │    │
│  │ 17/12      Keluar    -100   WO-2026-1217-01         │    │
│  │ 16/12      Masuk     +50    PO-2026-12-002          │    │
│  └─────────────────────────────────────────────────────┘    │
│  [Stock Opname]                                             │
└─────────────────────────────────────────────────────────────┘
```

**Komponen:**

- Saldo per gudang: kartu untuk kedelai, ragi, kemasan, tempe jadi.
- Peringatan stok minimum (badge 🟠 oranye / 🔴 merah).
- Riwayat pergerakan stok: tabel dengan jenis (masuk, keluar, penyesuaian), referensi dokumen.
- Tombol "Stock Opname" dengan input cepat (*tablet-friendly*).
- Grafik stok 30 hari.

### 4.5 💰 Keuangan

```text
┌─────────────────────────────────────────────────────────────┐
│  💰 Keuangan > Ringkasan                                    │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐       │
│  │ Uang     │ │ Uang     │ │ Laba     │ │ Kas      │       │
│  │ Masuk    │ │ Keluar   │ │          │ │          │       │
│  │ Rp 150jt │ │ Rp 120jt │ │ Rp 30jt  │ │ Rp 5,2jt │       │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘       │
├─────────────────────────────────────────────────────────────┤
│  🧾 PPh Final Bulan Ini                                     │
│  Omzet bruto: Rp 150.000.000                                │
│  PPh Final (0,5%): Rp 750.000  ❓                           │
│  Jatuh tempo: 15 Januari 2027                               │
│  [Setor] [Lihat Template SSP]                               │
├─────────────────────────────────────────────────────────────┤
│  Daftar Transaksi                                           │
│  [filter: jenis, tanggal, akun]                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ Tanggal  Jenis       Keterangan     Jumlah          │    │
│  │ 17/12    Penjualan   Pasar Peunayong Rp 900.000     │    │
│  │ 17/12    Pembelian   Kedelai        Rp 1.000.000    │    │
│  └─────────────────────────────────────────────────────┘    │
│  [Lihat Jurnal] (mode akuntan)                              │
└─────────────────────────────────────────────────────────────┘
```

**Komponen:**

- Ringkasan: Uang Masuk, Uang Keluar, Laba, Kas, Piutang (kartu besar).
- Daftar transaksi: tabel dengan filter jenis, tanggal, akun.
- Tombol "Lihat Jurnal" (default tersembunyi, di mode akuntan).
- **Kartu PPh Final:** "PPh Final bulan ini: Rp 750.000 (0,5% dari omzet)". Tombol "Setor" dan "Lihat Template SSP".
- Grafik arus kas 30 hari.

### 4.6 🧾 Pajak *(Submodul Terisolasi)*

```text
┌─────────────────────────────────────────────────────────────┐
│  🧾 Pajak                                                    │
├─────────────────────────────────────────────────────────────┤
│  [PPN] [PPh Final] [PPh 21] [Faktur Pajak]                 │
├─────────────────────────────────────────────────────────────┤
│  📊 Rekap PPN Bulan Ini                                     │
│  PPN Keluaran: Rp 9.000.000                                 │
│  PPN Masukan:  Rp 2.000.000                                 │
│  Kurang Bayar: Rp 7.000.000                                 │
│  [Lihat Template SPT Masa PPN]                              │
├─────────────────────────────────────────────────────────────┤
│  🧾 PPh Final UMKM                                          │
│  Omzet bruto: Rp 150.000.000                                │
│  Tarif: 0,5%                                                │
│  PPh Final: Rp 750.000                                      │
│  [Setor] [Lihat Template SSP]                               │
├─────────────────────────────────────────────────────────────┤
│  📄 Faktur Pajak                                            │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ No. Faktur   Tanggal   Pelanggan   DPP     PPN     │    │
│  │ 010.000-26   17/12     Pasar       Rp 900rb Rp 99rb│    │
│  └─────────────────────────────────────────────────────┘    │
│  [Ekspor CSV e-Faktur] [Impor Status]                       │
├─────────────────────────────────────────────────────────────┤
│  ⚠️ Peringatan: Omzet mendekati Rp 4,8 M — konsultasi pajak │
│  📖 Panduan: Cara lapor PPN bulanan [Buka]                  │
└─────────────────────────────────────────────────────────────┘
```

**Komponen:**

- Tab: PPN, PPh Final, PPh 21 (bila aktif), Faktur Pajak.
- Rekap PPN masukan/keluaran bulan ini (tabel + total).
- Rekap PPh Final 0,5% (omzet bruto, tarif, jumlah).
- Daftar faktur pajak: nomor, tanggal, pelanggan, DPP, PPN, status (Draft, Terbit, Batal).
- Tombol "Ekspor CSV e-Faktur" dan "Impor Status".
- Panduan langkah demi langkah: "Cara lapor PPN bulanan" (1 halaman, *expandable*).
- Peringatan: "Omzet mendekati Rp 4,8 M — konsultasi pajak" (banner oranye).
- Template SPT/SSP: preview + tombol unduh.

### 4.7 👥 Pelanggan & Piutang

```text
┌─────────────────────────────────────────────────────────────┐
│  👥 Pelanggan & Piutang                                     │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐       │
│  │ 0-30     │ │ 31-60    │ │ 61-90    │ │ >90      │       │
│  │ Rp 2jt   │ │ Rp 1jt   │ │ Rp 500rb │ │ Rp 200rb │       │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘       │
├─────────────────────────────────────────────────────────────┤
│  Daftar Pelanggan                                           │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ Nama          Piutang    Limit     Status           │    │
│  │ Pasar         Rp 1,5jt   Rp 5jt    ✅ Aman          │    │
│  │ Warung Bu Ani Rp 800rb   Rp 2jt    ⚠️ Jatuh tempo   │    │
│  └─────────────────────────────────────────────────────┘    │
│  [Kirim Pengingat via WhatsApp]                             │
└─────────────────────────────────────────────────────────────┘
```

**Komponen:**

- Daftar pelanggan: tabel dengan saldo piutang, limit kredit, status.
- Aging piutang: kartu 0–30, 31–60, 61–90, >90 hari.
- Tombol "Kirim Pengingat via WhatsApp" per pelanggan.
- Detail pelanggan: riwayat transaksi, piutang, pembayaran.

### 4.8 📊 Laporan

```text
┌─────────────────────────────────────────────────────────────┐
│  📊 Laporan                                                  │
├─────────────────────────────────────────────────────────────┤
│  [Laporan Pemilik] [Paket Bank] [Rekap Pajak] [Manufaktur] │
├─────────────────────────────────────────────────────────────┤
│  Periode: [Desember 2026 ▼]                                 │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ Neraca                      [Preview] [Unduh PDF]   │    │
│  │ Laba Rugi                   [Preview] [Unduh PDF]   │    │
│  │ Arus Kas                    [Preview] [Unduh PDF]   │    │
│  │ HPP per Batch               [Preview] [Unduh Excel] │    │
│  │ Varians Rendemen            [Preview] [Unduh Excel] │    │
│  │ Aging Piutang               [Preview] [Unduh Excel] │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

**Komponen:**

- Tab: Laporan Pemilik, Paket Bank, Rekap Pajak, Laporan Manufaktur.
- Preview PDF + tombol unduh Excel.
- Filter periode: bulan, kuartal, tahun, kustom.
- Daftar laporan: neraca, laba rugi, arus kas, HPP per batch, varians rendemen, aging piutang.

### 4.9 ⚙️ Pengaturan

```text
┌─────────────────────────────────────────────────────────────┐
│  ⚙️ Pengaturan                                              │
├─────────────────────────────────────────────────────────────┤
│  [Profil Usaha] [Pengguna & Peran] [Pajak] [COA] [Notifikasi]│
├─────────────────────────────────────────────────────────────┤
│  🏢 Profil Usaha                                            │
│  Nama: Tempe Soya                                           │
│  Bentuk: PT Perorangan                                      │
│  NPWP: 12.345.678.9-012.345                                 │
│  Alamat: Jl. ...                                            │
├─────────────────────────────────────────────────────────────┤
│  🧾 Konfigurasi Pajak                                       │
│  PPh Final UMKM: [✅ Aktif]  Tarif: 0,5%                    │
│  Status PPN Tempe: [Dibebaskan ▼]                           │
│  PPh 21 Upah Borongan: [❌ Nonaktif]                        │
│  Ambang PTKP: Rp 4.500.000                                  │
├─────────────────────────────────────────────────────────────┤
│  🔧 Pengaturan Lanjutan (Mode Akuntan)                      │
│  COA, aturan posting, jurnal manual                         │
└─────────────────────────────────────────────────────────────┘
```

**Komponen:**

- Profil usaha: PT Perorangan, NPWP, alamat, logo.
- Pengguna & peran: tabel pengguna, peran, status.
- Konfigurasi pajak: PPh Final aktif/nonaktif, tarif (0,5%), status PPN tempe (dibebaskan/kena PPN), ambang PTKP.
- COA: tersembunyi di "Pengaturan Lanjutan" untuk akuntan.
- Notifikasi: WhatsApp, email, in-app.

### 4.10 🧑‍💼 Komponen "Akuntan Virtual"

| Komponen | Fungsi | Di mana |
|----------|--------|---------|
| ❓ **Ikon "?"** | Tooltip/panel penjelasan di setiap angka penting | Semua halaman |
| 🩺 **Panel "Kesehatan Usaha"** | Skor hijau/kuning/merah + penjelasan + saran | Dashboard |
| 🚨 **Peringatan kepatuhan** | Bahasa manusia, CTA jelas | Dashboard, Pajak, Keuangan |
| 📖 **Glosarium** | Halaman "Kamus Istilah" dengan penjelasan singkat | Pengaturan / bantuan |
| 💡 **Mode "Jelaskan"** | Toggle yang menampilkan penjelasan di setiap halaman | Pengaturan |

**Contoh tooltip:**

> **HPP:** "HPP = total biaya yang dikeluarkan untuk membuat satu batch tempe, dibagi jumlah kg yang dihasilkan. Ini termasuk kedelai, ragi, kemasan, upah, dan overhead."

> **Rendemen:** "Rendemen = hasil tempe (kg) dibagi kedelai (kg) × 100%. Semakin tinggi, semakin efisien."

> **PPh Final:** "PPh Final UMKM = 0,5% dari omzet bruto. Dibayar bulanan, paling lambat tanggal 15."

---

## 5. 🧩 Komponen UI

### 5.1 Daftar Komponen

| Komponen | Deskripsi | Varian |
|----------|-----------|--------|
| **Sidebar** | Navigasi kiri | Collapsible, drawer (mobile) |
| **Topbar** | Search, notifikasi, profil | — |
| **Kartu KPI** | Angka besar, tren, ikon | Default, warning, danger |
| **Tabel** | Data dengan search, filter, pagination | Default, compact, dengan bulk action |
| **Form** | Input dengan validasi inline | Default, error, disabled |
| **Modal** | Konfirmasi, form, detail | Small, medium, large |
| **Toast** | Notifikasi sementara | Success, error, info, warning |
| **Tooltip** | Penjelasan singkat | — |
| **Empty State** | Kondisi kosong | Dengan CTA |
| **Loading Skeleton** | Placeholder saat loading | — |
| **Badge** | Status berwarna | Success, warning, danger, info, neutral |
| **Grafik** | Line chart, bar chart, donut chart | — |
| **Tabs** | Navigasi tab | — |
| **Accordion** | Konten expandable | — |
| **Stepper** | Panduan langkah demi langkah | — |
| **Date Picker** | Format Indonesia | — |
| **Currency Input** | Rp, ribuan, desimal | — |
| **File Upload** | Bukti terima, faktur pajak | — |
| **Barcode/QR Scanner** | Mobile, untuk opname | — |

### 5.2 Pola UI untuk Modul Baru 🆕

Setiap modul baru wajib punya:

| Halaman | Isi | Wajib |
|---------|-----|:-----:|
| **Halaman daftar** | Tabel dengan search, filter, pagination | ✅ |
| **Halaman detail** | Detail entitas + aksi | ✅ |
| **Form** | Input dengan validasi inline | ✅ |
| **Empty state** | Pesan ramah + CTA | ✅ |
| **Loading state** | Skeleton | ✅ |
| **Error state** | Pesan error + retry | ✅ |
| **Peringatan** | Jika ada kondisi yang perlu perhatian | ✅ *(jika relevan)* |
| **Tooltip "?"** | Untuk angka penting | ✅ *(jika ada angka)* |

**Aturan:**

- ❌ Modul baru tidak boleh membuat komponen baru jika komponen yang ada bisa dipakai.
- ✅ Modul baru wajib memakai *design token* (warna, tipografi, spacing).
- ✅ Modul baru wajib mengikuti pola navigasi (sidebar, topbar).
- ✅ Modul baru wajib mendaftarkan halaman di D5 (dokumen ini) sebelum rilis.

---

## 6. 🎨 Design Token 🆕

### 6.1 Warna

| Token | Skala | Hex |
|-------|:-----:|-----|
| **primary** | 50 | `#E8EEF5` |
| | 100 | `#C5D5E8` |
| | 500 | `#1E3A5F` |
| | 600 | `#172E4B` |
| | 700 | `#111F33` |
| **success** | 50 | `#E8F5E9` |
| | 500 | `#2E7D32` |
| | 700 | `#1B5E20` |
| **warning** | 50 | `#FFF3E0` |
| | 500 | `#E65100` |
| | 700 | `#BF360C` |
| **danger** | 50 | `#FFEBEE` |
| | 500 | `#C62828` |
| | 700 | `#8E0000` |
| **neutral** | 50 | `#F5F5F5` |
| | 100 | `#E0E0E0` |
| | 500 | `#757575` |
| | 700 | `#424242` |
| | 900 | `#212121` |
| **background** | default | `#FFFFFF` |
| | subtle | `#F5F7FA` |

```json
{
  "color": {
    "primary": {
      "50": "#E8EEF5",
      "100": "#C5D5E8",
      "500": "#1E3A5F",
      "600": "#172E4B",
      "700": "#111F33"
    },
    "success": {
      "50": "#E8F5E9",
      "500": "#2E7D32",
      "700": "#1B5E20"
    },
    "warning": {
      "50": "#FFF3E0",
      "500": "#E65100",
      "700": "#BF360C"
    },
    "danger": {
      "50": "#FFEBEE",
      "500": "#C62828",
      "700": "#8E0000"
    },
    "neutral": {
      "50": "#F5F5F5",
      "100": "#E0E0E0",
      "500": "#757575",
      "700": "#424242",
      "900": "#212121"
    },
    "background": {
      "default": "#FFFFFF",
      "subtle": "#F5F7FA"
    }
  }
}
```

### 6.2 Tipografi

```json
{
  "font": {
    "family": "Inter, 'Plus Jakarta Sans', sans-serif",
    "size": {
      "xs": "12px",
      "sm": "14px",
      "base": "16px",
      "lg": "18px",
      "xl": "20px",
      "2xl": "24px",
      "3xl": "28px"
    },
    "weight": {
      "regular": 400,
      "medium": 500,
      "semibold": 600,
      "bold": 700
    },
    "lineHeight": {
      "tight": 1.25,
      "normal": 1.5,
      "relaxed": 1.75
    }
  }
}
```

### 6.3 Spacing

```json
{
  "spacing": {
    "0": "0px",
    "1": "4px",
    "2": "8px",
    "3": "12px",
    "4": "16px",
    "5": "20px",
    "6": "24px",
    "8": "32px",
    "10": "40px",
    "12": "48px",
    "16": "64px"
  }
}
```

### 6.4 Border Radius

```json
{
  "radius": {
    "sm": "4px",
    "md": "8px",
    "lg": "12px",
    "full": "9999px"
  }
}
```

### 6.5 Shadow

```json
{
  "shadow": {
    "sm": "0 1px 2px rgba(0,0,0,0.05)",
    "md": "0 4px 6px rgba(0,0,0,0.07)",
    "lg": "0 10px 15px rgba(0,0,0,0.1)"
  }
}
```

### 6.6 Breakpoint

```json
{
  "breakpoint": {
    "sm": "640px",
    "md": "768px",
    "lg": "1024px",
    "xl": "1280px",
    "2xl": "1440px"
  }
}
```

---

## 7. 📱 Responsif

| Ukuran | Layout | Catatan |
|--------|--------|---------|
| 🖥️ **Desktop (1440px)** | Sidebar tetap, konten lebar, tabel penuh | Default untuk admin, keuangan, pemilik |
| 📟 **Tablet (768px)** | Sidebar collapsible, tabel scroll horizontal, kartu 2 kolom | Default untuk gudang, produksi |
| 📱 **Mobile (375px)** | Sidebar drawer, kartu stacked, form full-width, tombol besar | Default untuk sales, pengantar |

**Aturan:**

- Mobile-first untuk form lapangan (nota, setoran, bukti terima, opname).
- Tabel di mobile: *card view* atau scroll horizontal.
- Tombol aksi utama di mobile: FAB (*floating action button*) atau bottom bar.
- Input di mobile: keyboard type sesuai (angka untuk qty, email untuk email, dll).

---

## 8. ♿ Aksesibilitas

| Aspek | Target |
|-------|--------|
| **Kontras warna** | WCAG 2.1 AA (4.5:1 untuk teks normal, 3:1 untuk teks besar) |
| **Keyboard navigation** | Semua fungsi dapat diakses dengan keyboard |
| **Screen reader** | Label ARIA untuk komponen interaktif |
| **Fokus** | Indikator fokus jelas |
| **Ukuran target sentuh** | Minimal 44×44px di mobile |
| **Teks alternatif** | Untuk gambar dan ikon |
| **Bahasa** | Bahasa Indonesia; istilah teknis dijelaskan |

---

## 9. 🤝 Handoff ke Developer

### 9.1 Deliverable Desain

| Deliverable | Format | Catatan |
|-------------|:------:|---------|
| Design system | Figma | Warna, tipografi, spacing, komponen |
| Halaman utama (10) | Figma | Desktop, tablet, mobile |
| Prototype klik | Figma | Alur: Dashboard → Catat Produksi → Lihat HPP → Buat Nota → Lihat PPh Final |
| Design token | JSON/CSS | Untuk developer |
| Ikon | SVG | Lucide/Heroicons |
| Spesifikasi komponen | Figma | Ukuran, state, interaksi |
| Panduan gaya | PDF/Markdown | Prinsip, warna, tipografi, komponen |

### 9.2 Alur Prototype yang Perlu Dibuat

```mermaid
flowchart LR
    subgraph A["Alur 1 · Produksi"]
        A1["Dashboard"] --> A2["Catat Produksi"] --> A3["Lihat HPP"] --> A4["Simpan"]
    end
    subgraph B["Alur 2 · Penjualan"]
        B1["Dashboard"] --> B2["Buat Nota"] --> B3["Kirim WhatsApp"] --> B4["Lihat Piutang"]
    end
    subgraph C["Alur 3 · Pajak"]
        C1["Dashboard"] --> C2["Pajak"] --> C3["Lihat PPh Final"] --> C4["Unduh SSP"]
    end
    subgraph D["Alur 4 · Stok"]
        D1["Dashboard"] --> D2["Stok"] --> D3["Stock Opname"] --> D4["Penyesuaian"]
    end
```

### 9.3 Yang Perlu Dihindari

- ❌ Istilah teknis di permukaan (debit, kredit, jurnal, COA, WIP, GRNI)
- ❌ Tabel yang terlalu padat di mobile
- ❌ Form yang terlalu panjang tanpa progres
- ❌ Peringatan yang menakutkan tanpa solusi
- ❌ Warna yang tidak konsisten antar modul
- ❌ Komponen baru jika yang ada bisa dipakai

---

## 10. ✅ Ringkasan untuk Tim

### 🛠️ Yang harus dibangun di MVP (UI/UX)

- [ ] Design system: warna, tipografi, spacing, komponen
- [ ] 10 halaman utama × 3 ukuran (desktop, tablet, mobile)
- [ ] Prototype klik untuk 4 alur
- [ ] Design token (JSON/CSS)
- [ ] Komponen "akuntan virtual": tooltip, panel "Kesehatan Usaha", glosarium, mode "Jelaskan"
- [ ] Pola UI untuk modul baru (halaman daftar, detail, form, empty state, loading, error)
- [ ] Aksesibilitas WCAG 2.1 AA
- [ ] Handoff: spesifikasi komponen, aset ikon, panduan gaya

### ⏸️ Yang ditunda

Dark mode · animasi lanjutan · komponen untuk modul fase 2/3 (dibuat saat modul ditambahkan).

### 🧪 Pengujian

Usability test dengan 3–5 pemilik pabrik · uji aksesibilitas · uji responsif.

---

## 🧭 Peta Dokumen

| # | Dokumen | Status |
|:-:|---------|:------:|
| 1 | D0 — Ringkasan Eksekutif & Peta Dokumen | ✅ Selesai |
| 2 | S2 — Katalog Modul & Kontrak Event | ✅ Selesai |
| 3 | D3 — Arsitektur Sistem | ✅ Selesai |
| 4 | D4 — Arsitektur Akuntansi | ✅ Selesai |
| 5 | D2 — Dokumen Teknis | ✅ Selesai |
| 6 | D1 — Dokumen Bisnis | ✅ Selesai |
| 7 | **D5 — UX/UI & Design System** | ✅ **Dokumen ini** |
| 8 | S1 — Instrumen Riset (revisi) | ⏳ Berikutnya |
| 9 | S3 — Glosarium & Panduan Istilah | ⏳ |

---

<div align="center">

*Dokumen ini adalah **D5 v1.0** · Berikutnya: S1 — Instrumen Riset (revisi)*

</div>
