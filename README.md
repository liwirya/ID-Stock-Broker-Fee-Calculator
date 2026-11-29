# Kalkulator Fee Saham BEI

[![Platform](https://img.shields.io/badge/Platform-Android%207.0%2B-3DDC84?logo=android&logoColor=white)](https://github.com/liwirya/ID-Stock-Broker-Fee-Calculator/releases)
[![Kotlin](https://img.shields.io/badge/Kotlin-Android-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Jetpack Compose](https://img.shields.io/badge/UI-Jetpack%20Compose%20%26%20M3-4285F4?logo=jetpackcompose&logoColor=white)](https://developer.android.com/jetpack/compose)
[![Build APK](https://github.com/liwirya/ID-Stock-Broker-Fee-Calculator/actions/workflows/build-apk.yml/badge.svg)](https://github.com/liwirya/ID-Stock-Broker-Fee-Calculator/actions/workflows/build-apk.yml)
[![Release](https://img.shields.io/github/v/release/liwirya/ID-Stock-Broker-Fee-Calculator?label=Release)](https://github.com/liwirya/ID-Stock-Broker-Fee-Calculator/releases)
[![License](https://img.shields.io/badge/License-MIT-black.svg)](LICENSE)

**Fee Saham BEI** adalah aplikasi Android untuk membantu investor dan trader menghitung biaya transaksi saham di Bursa Efek Indonesia (BEI) secara transparan dan cepat.

Aplikasi ini menghitung biaya beli maupun jual—mulai dari fee broker, PPN, levy bursa, biaya kliring KPEI, hingga PPh Final—serta menampilkan *Break-Even Point* (BEP), keuntungan/kerugian bersih, dan rincian komponen biaya terpisah.

## Daftar Isi

* [Fitur Utama](#fitur-utama)
* [Daftar Sekuritas dan Tarif Fee (V2.1)](#daftar-sekuritas-dan-tarif-fee-v21)
* [Teknologi yang Digunakan](#teknologi-yang-digunakan)
* [Instalasi dan Menjalankan Project](#instalasi-dan-menjalankan-project)
* [Struktur Project](#struktur-project)
* [Contoh Penggunaan](#contoh-penggunaan)
* [Catatan Rilis](#catatan-rilis)
* [Lisensi](#lisensi)

---

## Fitur Utama

### 1. Kalkulasi Biaya Transaksi

Menyediakan rincian biaya yang umum muncul pada *Trade Confirmation* sekuritas:

* Komisi broker.
* PPN atas komisi broker (11% efektif).
* Levy BEI dan jasa KSEI (0,03%).
* Biaya kliring KPEI (0,01% untuk Reguler/Tunai dan 0,009% untuk Negosiasi).
* PPN atas levy (0,0033%).
* PPh Final penjualan saham (0,10%).
* Estimasi biaya e-Meterai.

Mendukung dua metode tarif broker agar tidak terjadi penghitungan ganda:

* **All-In:** tarif yang sudah mencakup komponen biaya terkait.
* **Base Fee:** komisi dasar broker sebelum ditambah komponen biaya lainnya.

### 2. Mendukung 5 Jenis Transaksi

| Jenis Transaksi | Keterangan |
| :--- | :--- |
| Pasar Reguler (RG) | Penyelesaian transaksi T+2 |
| Pasar Negosiasi (NG) | Transaksi menggunakan satuan lembar saham |
| Pasar Tunai (TN) | Penyelesaian transaksi T+0 |
| Day Trade | Simulasi transaksi beli dan jual dalam satu hari |
| e-IPO | Simulasi pembelian saham saat penjatahan dengan biaya 0% |

### 3. Katalog 38 Sekuritas

Pilihan sekuritas dengan tarif beli dan jual, dapat dicari berdasarkan nama perusahaan, kode AB, atau aplikasi trading (seperti Stockbit, IPOT, MOST, dan BIONS). Dilengkapi:

* Ikon sekuritas dengan *cache* dan *fallback* saat *offline*.
* Pencarian broker secara instan.
* Penyimpanan broker *default* secara lokal.
* Tarif kustom **All-In** (`CST`) dan **Base Fee** (`BASE`).

### 4. BEP, Minimum Fee, dan e-Meterai

* **BEP & Minimum Fee:** menghitung harga jual minimum mencapai titik impas setelah biaya beli dan jual diperhitungkan, termasuk dukungan aturan minimum fee harian (seperti Mandiri Sekuritas minimum Rp5.000/hari).
* **Estimasi e-Meterai:** estimasi bea meterai Rp10.000 untuk nilai transaksi di atas Rp10.000.000, termasuk pengaturan akumulasi transaksi harian untuk *Day Trade*.

### 5. Ticker Saham, Animasi, dan Portfolio Flexing Share Studio

* **Input Kode & Nama Saham:** mendukung ticker seperti `BBCA`, `BBRI`, `BMRI`, atau `IRSX` dengan pilihan ticker cepat yang tampil di hasil Net RDN, *Trade Confirmation*, teks salinan, dan kartu hasil.
* **Animasi Candlestick:** tampil pada layar pembuka dan saat proses perhitungan dengan gaya *Neo-Brutalist*.
* **Portfolio Flexing Share Studio:** ekspor kartu HD berukuran **1080 × 1350 piksel** dengan 6 tema kartu, opsi sembunyikan/tampilkan nominal Rupiah, simpan ke galeri, bagikan ke Instagram Story / WhatsApp / Facebook, atau salin *Trade Confirmation* ke *clipboard*.

### 6. Media Player, Background Video, dan Dukungan Offline

* **Background Video:** berjalan otomatis dalam mode *mute* dan *looping*.
* **Pemutar Musik MP3:** impor/simpan lagu lokal, kontrol *Play/Pause*, *Next/Previous*, *Repeat*, dan *Seekbar*. Tetap berjalan saat diminimalkan dan berhenti saat aplikasi ditutup lewat *Close All*.
* **Offline-First & Responsif:** desain *Neo-Brutalist* untuk ponsel dan tablet dengan font lokal *Space Grotesk* dan *Space Mono*. Perhitungan utama berjalan *offline*; internet hanya dibutuhkan untuk memuat ikon sekuritas yang belum ada di *cache*.

---

## Daftar Sekuritas dan Tarif Fee (V2.1)

### Retail dan Digital

| Sekuritas (Kode AB) | Fee Beli | Fee Jual |
| :--- | :---: | :---: |
| Stockbit Sekuritas Digital (XL) | 0,15% | 0,25% |
| Ajaib Sekuritas Asia (XC) | 0,1513% | 0,2513% |
| Mirae Asset Sekuritas (YP) | 0,15% | 0,25% |
| Indo Premier Sekuritas / IPOT (PD) | 0,19% | 0,29% |
| Pluang Saham ID (PLU) | 0,15% | 0,25% |
| Pluang Maju Sekuritas (RO) | 0,30% | 0,30% |

> **Catatan:** Mirae Asset memiliki tarif *Day Trade* sebesar **0,08%** (beli) dan **0,18%** (jual).

### BUMN dan Bank

| Sekuritas (Kode AB) | Fee Beli | Fee Jual |
| :--- | :---: | :---: |
| Mandiri Sekuritas / MOST (CC) | 0,18% | 0,28% |
| BNI Sekuritas / BIONS (NI) | 0,17% | 0,27% |
| BRI Danareksa / BRIGHTS (OD) | 0,17% | 0,27% |
| BCA Sekuritas / BEST (SQ) | 0,18% | 0,28% |
| Bahana Sekuritas / DX Trade (DX) | 0,18% | 0,28% |

> **Catatan:** Mandiri Sekuritas memiliki *minimum fee* **Rp5.000 per hari**.

### Swasta dan Asing

| Sekuritas (Kode AB) | Fee Beli | Fee Jual |
| :--- | :---: | :---: |
| Panca Global Sekuritas / Hei5 (PG) | 0,10% | 0,20% |
| Paramitra Alfa Sekuritas (PS) | 0,10% | 0,20% |
| Korea Investment / KISI (BQ) | 0,13% | 0,23% |
| Phintraco / Profits (AT) | 0,15% | 0,18% |
| Sinarmas / SimInvest (DH) | 0,15% | 0,25% |
| Lotus Andalan Sekuritas (YJ) | 0,15% | 0,25% |
| KB Valbury (CP) | 0,15% | 0,25% |
| Sucor Sekuritas (AZ) | 0,15% | 0,25% |
| RHB Sekuritas (DR) | 0,15% | 0,25% |
| Samuel Sekuritas (IF) | 0,15% | 0,25% |
| Yuanta Sekuritas (FS) | 0,15% | 0,25% |
| Mega Capital Sekuritas (CD) | 0,17% | 0,28% |
| NH Korindo (XA) | 0,18% | 0,28% |
| Phillip Sekuritas (KK) | 0,18% | 0,28% |
| Pilarmas (PO) | 0,18% | 0,28% |
| Profindo (RG) | 0,18% | 0,28% |
| CGS (YU) | 0,18% | 0,28% |
| Trimegah (LG) | 0,18% | 0,28% |
| Henan (HP) | 0,18% | 0,28% |
| MNC (EP) | 0,18% | 0,28% |
| Kiwoom (AG) | 0,18% | 0,28% |
| Ciptadana (KI) | 0,18% | 0,28% |
| Maybank (ZP) | 0,18% | 0,28% |
| Panin Sekuritas (GR) | 0,20% | 0,30% |
| Pacific Sekuritas (AP) | 0,20% | 0,30% |
| Minna Padi Investama (MU) | 0,25% | 0,35% |
| UOB Kay Hian (AI) | 0,25% | 0,35% |

### Tarif Custom

Jika tarif sekuritas tidak tercantum atau berbeda, gunakan opsi **Custom All-In (`CST`)** atau **Custom Base Fee (`BASE`)**.

---

## Teknologi yang Digunakan

| Kategori | Teknologi | Kegunaan |
| :--- | :--- | :--- |
| Bahasa & UI | Kotlin, Jetpack Compose, Material 3 | Bahasa utama dan komponen antarmuka |
| Arsitektur & State | MVVM, `ViewModel`, `StateFlow` | Pemisahan logika kalkulasi, data, dan UI |
| Penyimpanan & Media | DataStore Preferences, Coil Compose | Preferensi broker dan *cache* ikon sekuritas |
| Tipografi | Space Grotesk, Space Mono | Font lokal aplikasi |
| Build & CI/CD | Gradle `9.3.1`, AGP `9.1.1`, GitHub Actions | Build APK otomatis dan publikasi GitHub Releases |

---

## Instalasi dan Menjalankan Project

### Prasyarat

* **Pengguna:** Android 7.0 (API 24) atau lebih baru serta ruang penyimpanan memadai.
* **Pengembang:** JDK 17 (Temurin/OpenJDK), Android Studio terbaru, Android SDK (`compileSdk 36`), Gradle `9.3.1`, dan Git.

### A. Instal APK Langsung

1. Buka halaman [Releases](https://github.com/liwirya/ID-Stock-Broker-Fee-Calculator/releases).
2. Pilih rilis **`Kalkulator Fee Saham BEI (V2.1)`**.
3. Unduh file APK pada bagian **Assets** dan instal di perangkat Android.

> **Catatan pembaruan:** Jika sebelumnya menginstal **V1.0.0** atau **V1.0.1** dengan *keystore* sementara lama, hapus aplikasi lama terlebih dahulu sebelum memasang **V2.0** atau lebih baru. Pembaruan dari **V2.0** ke **V2.1** dan versi berikutnya dapat dilakukan langsung tanpa menghapus data.

### B. Build dari Source Code

```bash
git clone https://github.com/liwirya/ID-Stock-Broker-Fee-Calculator.git
cd ID-Stock-Broker-Fee-Calculator
gradle :app:assembleDebug --stacktrace --no-daemon
gradle :app:testDebugUnitTest --tests "com.example.StockFeeCalculatorTest"
```

---

## Struktur Project

```text
Fee-Saham-BEI/
├── .github/workflows/build-apk.yml
├── app/
│   ├── build.gradle.kts
│   └── src/
│       ├── main/
│       │   ├── java/com/example/
│       │   │   ├── MainActivity.kt
│       │   │   ├── data/BrokerPreferencesRepository.kt
│       │   │   ├── domain/
│       │   │   │   ├── BrokerCatalog.kt
│       │   │   │   ├── MarketModels.kt
│       │   │   │   └── StockFeeCalculator.kt
│       │   │   ├── music/
│       │   │   │   ├── MusicModels.kt
│       │   │   │   ├── MusicPlaylistRepository.kt
│       │   │   │   └── MusicPlaybackService.kt
│       │   │   ├── presentation/CalculatorViewModel.kt
│       │   │   └── ui/
│       │   │       ├── CalculatorScreen.kt
│       │   │       ├── components/
│       │   │       └── theme/
│       │   └── res/
│       └── test/java/com/example/StockFeeCalculatorTest.kt
├── gradle/libs.versions.toml
├── CHANGELOG.md
└── README.md
```

| Path | Keterangan |
| :--- | :--- |
| `MainActivity.kt` | *Entry point* dan pengaturan fitur utama |
| `data/` | Penyimpanan preferensi broker via DataStore |
| `domain/` | Katalog broker, model pasar, dan logika kalkulasi fee |
| `music/` | Manajemen *playlist* dan layanan pemutar audio |
| `presentation/` | Pengelolaan *state* lewat `CalculatorViewModel` |
| `ui/` | Layar utama, komponen *Neo-Brutalist*, *Share Studio*, dan tema |
| `res/` | Font lokal, *background video*, ikon, dan *resource* Android |
| `test/` | *Unit test* kalkulator biaya saham |
| `.github/workflows/build-apk.yml` | Otomatisasi build APK melalui GitHub Actions |

---

## Contoh Penggunaan

Simulasi preset **`Contoh: BBCA 10 Lot`** (`1.000 lembar`) dengan sekuritas **Stockbit Sekuritas Digital (XL)** (*All-In*):

| Parameter | Nilai |
| :--- | :--- |
| Harga Beli / Harga Jual | Rp9.500 / Rp9.800 |
| Fee Beli / Fee Jual | 0,15% / 0,25% |
| Total Nilai Beli / Jual | Rp9.500.000 / Rp9.800.000 |
| Profit Kotor | Rp300.000 |
| Biaya Beli / Biaya Jual | Rp14.250 / Rp24.500 |
| **Total Biaya** | **Rp38.750** |
| **Harga BEP** | **Rp9.539** |
| **Net Profit** | **Rp261.250** |
| **ROI Bersih** | **+2,75%** |

*Catatan: Nilai beli maupun jual pada simulasi ini berada di bawah batas Rp10.000.000 sehingga tidak dikenai e-Meterai.*

---

## Catatan Rilis

Ringkasan perubahan utama per versi (riwayat lengkap tersedia di [CHANGELOG.md](CHANGELOG.md):

### V2.1
* **UI & Branding:** logo baru pada *loading screen*, cincin progres `0%–100%`, *header* dua kolom, *watermark* kartu hasil, serta kredit `CREDIT BY LIWIRYA` dan `VERSION: 2.1`.
* **Ikon & Media:** pembaruan *launcher icon*, penggantian ikon Sucor Sekuritas (AZ) ke logo SPOT, *background video* *mute & looping*, serta pemutar MP3 lokal dengan kontrol *Play/Pause*, *Next/Previous*, *Repeat*, *Seekbar*, dan perilaku *background/Close All*.
* **Footer & Sosial:** tautan Instagram (`mynameisliwirya`) dan GitHub (`liwirya`).

### V2.0
* *Keystore* konsisten di GitHub Actions dan `ReplaceFileCorruptionHandler` untuk DataStore.
* Input kode/nama saham, pilihan ticker BEI, serta penyertaan ticker pada hasil Net RDN, *Trade Confirmation*, teks salinan, dan kartu bagikan.
* Animasi *loading candlestick* dan **Portfolio Flexing Share Studio** (6 tema kartu HD, sembunyikan/tampilkan nominal Rupiah, serta *share* ke Instagram Story, WhatsApp, dan Facebook).

### V1.0.1
* Penambahan 8 sekuritas (`PS`, `YJ`, `CD`, `MU`, `AP`, `PO`, `RO`, `RG`) dan pembaruan tarif `PG`, `XA`, `DH`, `GR`, `KK`, serta `AT`.
* Ikon resmi sekuritas dengan *cache* Coil dan *fallback offline*, serta integrasi *Release Notes* dengan `CHANGELOG.md`.

### V1.0.0
* Rilis perdana kalkulator biaya transaksi saham BEI, 5 jenis pasar, katalog sekuritas, penyimpanan broker *default*, serta fitur salin dan bagikan hasil.

---

## Lisensi

Proyek ini dirilis di bawah **MIT License**. Silakan gunakan, pelajari, modifikasi, dan distribusikan sesuai ketentuan lisensi dengan tetap menyertakan pemberitahuan hak cipta dan lisensi asli.
