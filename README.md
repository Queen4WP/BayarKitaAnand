# BayarKita — Aplikasi Web Pembayaran Tagihan Multi-Layanan & Pengisian Pulsa

**BayarKita** adalah aplikasi web frontend berbasis **Single Page Application (SPA)** yang mensimulasikan alur pembayaran tagihan rutin masyarakat Indonesia, pembayaran biaya kuliah/SPP mahasiswa, serta pengisian pulsa dan paket data secara lengkap di sisi klien (*client-side*) menggunakan **HTML5**, **CSS3**, dan **Vanilla JavaScript (ES6+)** dengan penyimpanan persisten **`localStorage`**.

---

## Cara Menjalankan Aplikasi

1. Unduh atau clone folder proyek `Bayar Kita_Adi`.
2. Buka file **`index.html`** secara langsung menggunakan browser modern (Google Chrome, Microsoft Edge, atau Mozilla Firefox), **atau** jalankan melalui ekstensi *Live Server* di VS Code.
3. Tidak memerlukan instalasi backend, database, maupun *build tool*.

---

## Daftar Fitur yang Diimplementasikan

### 1. Halaman Utama (SPA Navigation)
- **Dashboard / Beranda**: Ringkasan saldo simulasi (dengan tombol isi ulang saldo cepat), total pengeluaran, statistik transaksi, *promo banner carousel*, tombol akses cepat layanan, transaksi terakhir, serta panduan nomor demo.
- **Bayar Tagihan Multi-Layanan**: Mendukung 4 kategori:
  - **Listrik (PLN)** (5 pelanggan demo, termasuk 1 akun berstatus sudah lunas untuk menguji *edge case*)
  - **Air Minum (PDAM)** (3 pelanggan demo)
  - **Internet & TV Kabel** (3 pelanggan demo)
  - **Seminar & Event** (3 kode referensi alfanumerik)
- **Biaya Kuliah / SPP (Fitur Unggulan)**:
  - **Mode NIM (12 digit angka)**: Menampilkan identitas mahasiswa dan daftar 6–8 cicilan semester dalam tabel interaktif dengan checkbox multi-pilih, tombol *Pilih Semua*, serta kalkulasi total pembayaran otomatis secara *real-time*.
  - **Mode Nomor / Kode Tagihan**: Pencarian kode tagihan spesifik (contoh: `986248962486438 | Tagihan UTS | Semester 20252 | Belum Lunas`).
- **Isi Pulsa & Paket Data**:
  - 6 Provider utama: **Telkomsel, XL Axiata, Indosat Ooredoo, Tri (3), Smartfren, Axis**.
  - **Auto-detect provider** berdasarkan prefix 4 digit awal nomor HP (`08xx`).
  - Pilihan nominal pulsa (`Rp10.000` – `Rp200.000`) + input **nominal custom** (`Rp5.000` – `Rp1.000.000`) serta pilihan **Paket Data** sesuai provider.
- **Riwayat Transaksi & Statistik**:
  - Grafik distribusi pengeluaran per kategori menggunakan **Chart.js** (CDN).
  - Filter berdasarkan pencarian teks, kategori layanan, dan metode pembayaran.
  - Tombol **Lihat Struk** pada setiap baris transaksi dan **Hapus Riwayat** dengan dialog konfirmasi.
- **Bantuan & FAQ + Fitur Tambahan**:
  - Accordion FAQ, daftar lengkap nomor demo, tombol reset data simulasi, modal **Profil User** (edit nama/email/NIM + top-up saldo simulasi), serta toggle **Dark / Light Mode**.

### 2. Alur Pembayaran & 3 Metode Pembayaran Wajib
Setiap modul pembayaran menyediakan alur lengkap (`Input → Validasi Real-Time → Preview/Cek Tagihan → Pilih Metode → Loading State → Modal Struk`):
1. **Virtual Account (VA)**: Pilihan bank (BCA, BNI, Mandiri, BRI), nomor VA unik otomatis, tombol salin, dan instruksi transfer.
2. **QRIS**: Kode QR dinamis menggunakan `qrcode.js` (dilengkapi *fallback* Canvas offline) + **countdown timer 5 menit (`05:00`)**.
3. **Bayar di Teller / Kasir**: Generate kode pembayaran unik (`BYK-XXXX-XXXX`) + daftar alamat gerai mitra (Indomaret, Alfamart, Kantor Pos, Loket Mitra).

### 3. Bukti Pembayaran (Struk) & Persistensi
- **Modal Konfirmasi & Struk Resmi**: Menampilkan ID transaksi, waktu, detail pelanggan, rincian biaya, dan total bayar.
- **Cetak & Ekspor PDF**: Tombol **Cetak Struk** (`window.print()` dengan `@media print` khusus struk) dan **Unduh PDF** (via `jsPDF` CDN).
- **LocalStorage**: Saldo, riwayat transaksi, status lunas tagihan, status cicilan SPP, profil pengguna, dan tema tersimpan otomatis di browser.

---

## Data Simulasi (Untuk Pengujian)

| Kategori | Nomor / Kode Uji | Keterangan |
| :--- | :--- | :--- |
| **Listrik PLN** | `123456789012`, `538901234567`, `512345678901`, `549012345678` | Tagihan belum lunas |
| **Listrik PLN (Lunas)** | `550011223344` | Uji *edge case* tagihan sudah lunas |
| **PDAM** | `3201009876`, `3201004512`, `3175008899` | Tagihan air bulanan |
| **Internet** | `122800451234`, `144500987123`, `131100778899` | IndiHome / Biznet / MyRepublic |
| **Seminar / Event** | `SEM2026TECH01`, `CONF2026UX99`, `WORKSHOPAI08` | Alfanumerik 8–16 karakter |
| **NIM Kuliah (12 Digit)** | `202310110001`, `202310110002`, `202310110003` | Masing-masing 6–8 cicilan |
| **Kode Tagihan Kuliah** | `986248962486438`, `986248962486439`, `986248962486440` | UTS, UAS, Daftar Ulang (Lunas) |
| **Nomor HP (Pulsa/Data)** | `081234567890`, `081798765432`, `085612345678`, `089611223344` | Auto-detect TSEL, XL, IM3, Tri |

---

## Struktur Proyek

```text
Bayar Kita_Adi/
├── index.html          # Struktur semantik HTML5 SPA, modal, dan integrasi CDN
├── css/
│   └── styles.css      # Desain modern Desktop-first, Dark/Light mode, responsif & print CSS
├── js/
│   ├── data.js         # Data simulasi (PLN, PDAM, Internet, Seminar, SPP, Pulsa, FAQ)
│   ├── utils.js        # Helper format Rupiah, validasi regex, toast, QR & export PDF
│   ├── storage.js      # Manajemen state aplikasi & persistensi LocalStorage
│   └── app.js          # Controller utama SPA, event handling, dan alur pembayaran
└── README.md           # Dokumentasi proyek
```

---

## Teknologi & Library

- **HTML5 Semantik & ARIA Accessibility**
- **CSS3 Modern** (Flexbox, CSS Grid, Custom Properties, Media Queries, `@media print`)
- **Vanilla JavaScript (ES6+)**
- **CDN Pendukung**:
  - `qrcodejs` (Render QRIS)
  - `jsPDF` (Generate & unduh struk PDF)
  - `Chart.js` (Grafik statistik pengeluaran)
