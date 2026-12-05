# OVABET — Sportsbook, Parlay & Kasir Deposit

Aplikasi web **OVABET** bergaya *mobile-first dark mode* yang dilengkapi dengan sistem **Slip Parlay** interaktif, katalog mini-games (**OvaGames**), serta modul **Kasir Deposit, Withdraw, dan Riwayat Transaksi Dana**.

## Fitur Utama

* **Sportsbook & LIVE Teratas:** Daftar pertandingan sepak bola, basket, esports, dan hoki es dengan koefisien odds `1x2` (`M1`, `X`, `M2`) yang interaktif.
* **Slip Parlay & Tunggal:** Perhitungan total koefisien odds dan potensi kemenangan secara otomatis saat memilih satu atau beberapa pertandingan.
* **Kasir Deposit & Withdraw:** Mendukung simulasi pengisian saldo via **QRIS Instan**, **E-Wallet (DANA, OVO, GoPay)**, dan **Bank Virtual Account**, lengkap dengan mutasi riwayat dana.
* **OvaGames & Promo:** Akses cepat ke permainan arkade instan (*Crash*, *Crystal*, *Solitaire*, dll.) dan kartu promo harian.
* **Dukungan PWA (`manifest.json`):** Dapat ditambahkan langsung ke layar utama (*Add to Home Screen*) pada perangkat Android maupun iOS.

## Struktur File

```text
├── index.html      # Kode utama antarmuka dan logika aplikasi OVABET
├── manifest.json   # Konfigurasi Progressive Web App (PWA)
└── README.md       # Dokumentasi dan panduan publikasi
```

## Cara Publikasi ke GitHub Pages

1. Pastikan ketiga file (`index.html`, `manifest.json`, dan `README.md`) berada di folder utama (*root*) repositori GitHub Anda.
2. Buka tab **Settings** pada repositori Anda, lalu pilih menu **Pages** di bilah sisi kiri.
3. Pada bagian **Build and deployment > Branch**, pilih branch **`main`** dan folder **`/ (root)`**, kemudian klik **Save**.
4. Tunggu sekitar 1–2 menit hingga tautan publik (`https://<username>.github.io/<nama-repositori>/`) aktif dan siap dibuka dari browser maupun ponsel.