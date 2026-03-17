<div align="center">

# ⚽ Mitra Sampangan Sport Center

**Sistem Informasi Booking Lapangan Sepak Bola Online**

Platform penyewaan lapangan sepak bola yang memudahkan Anda melakukan booking secara online dengan cepat, mudah, dan aman.

[![Laravel](https://img.shields.io/badge/Laravel-11-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com)
[![Livewire](https://img.shields.io/badge/Livewire-3-4E56A6?style=for-the-badge&logo=livewire&logoColor=white)](https://livewire.laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.2+-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://php.net)
[![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://mysql.com)

</div>

---

## 📋 Daftar Isi

- [Tentang Proyek](#-tentang-proyek)
- [Fitur Utama](#-fitur-utama)
- [Tampilan Aplikasi](#-tampilan-aplikasi)
- [Teknologi](#-teknologi)
- [Instalasi & Setup](#-instalasi--setup)
- [Akun Default](#-akun-default)

---

## 🏟️ Tentang Proyek

**Mitra Sampangan Sport Center** adalah sistem informasi booking lapangan sepak bola berbasis web yang memungkinkan pelanggan untuk melihat jadwal, memesan lapangan, dan melakukan pembayaran secara online — semua dalam satu platform. Admin dapat mengelola pesanan, memverifikasi pembayaran, dan menghasilkan laporan transaksi secara real-time.

---

## ✨ Fitur Utama

### 👤 Untuk Pelanggan
- **Cek Jadwal Real-Time** — Kalender interaktif dengan tampilan Month / Week / Day / List
- **Booking Online** — Pilih tanggal, sesi jam, dan selesaikan dalam hitungan menit
- **Pembayaran via Transfer Bank** — Upload bukti transfer langsung di platform
- **Riwayat Pesanan** — Pantau status semua pesanan lengkap dengan invoice
- **Invoice Digital** — Cetak invoice resmi setiap transaksi yang lunas

### 🛡️ Untuk Admin
- **Dashboard Ringkasan** — Statistik booking berhasil, batal, dan pendapatan
- **Manajemen Pesanan** — Filter & verifikasi pembayaran dengan bukti foto
- **Manajemen Pengguna** — Kelola data admin dan pelanggan
- **Laporan Transaksi** — Filter berdasarkan tanggal dan status
- **Laporan Pendapatan** — Rekap bulanan dengan detail transaksi & cetak PDF
- **Manajemen Lapangan** — Atur info, harga, dan jam operasional lapangan

---

## 📸 Tampilan Aplikasi

### Landing Page & Autentikasi

| Halaman Utama | Login | Register |
|:---:|:---:|:---:|
| ![Home](sample/sample-17.png) | ![Login](sample/sample-13.png) | ![Register](sample/sample-16.png) |

### Halaman Publik

| Jadwal (Guest) | Detail Booking | Kontak & FAQ |
|:---:|:---:|:---:|
| ![Jadwal Guest](sample/sample-9.png) | ![Jadwal Booking](sample/sample-10.png) | ![FAQ](sample/sample-4.png) |

### Panel Pelanggan

| Kalender Jadwal | Riwayat Pesanan | Instruksi Pembayaran |
|:---:|:---:|:---:|
| ![Jadwal User](sample/sample-2.png) | ![Pesanan](sample/sample-3.png) | ![Pembayaran](sample/sample-8.png) |

| Invoice | Pengaturan Profil |
|:---:|:---:|
| ![Invoice](sample/sample-7.png) | ![Profil](sample/sample-1.png) |

### Panel Admin

| Dashboard | Manajemen Pesanan | Verifikasi Pembayaran |
|:---:|:---:|:---:|
| ![Dashboard](sample/sample-6.png) | ![Pesanan Admin](sample/sample-14.png) | ![Bukti Bayar](sample/sample-14.png) |

| Laporan Transaksi | Laporan Pendapatan | Detail Lapangan |
|:---:|:---:|:---:|
| ![Transaksi](sample/sample-15.png) | ![Pendapatan](sample/sample-11.png) | ![Lapangan](sample/sample-12.png) |

---

## 🛠️ Teknologi

| Layer | Teknologi |
|---|---|
| Backend Framework | Laravel 11 |
| Frontend Reactive | Livewire 3 |
| Database | MySQL 8 |
| Authentication | Laravel Auth |
| Templating | Blade |
| Styling | Bootstrap 4 + Custom CSS |
| Calendar UI | FullCalendar.js |
| Build Tool | Vite |

---

## 🚀 Instalasi & Setup

Ikuti langkah-langkah berikut untuk menjalankan proyek secara lokal:

### 1. Clone Repositori

```bash
git clone https://github.com/fnilvuwu/SI-Booking-Lapangan-Sepak-Bola.git
cd SI-Booking-Lapangan-Sepak-Bola
```

### 2. Instal Dependensi

```bash
composer install
npm install
```

### 3. Konfigurasi Environment

```bash
cp .env.example .env
php artisan key:generate
```

Buka file `.env` dan sesuaikan konfigurasi database:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=mitra_sampangan
DB_USERNAME=root
DB_PASSWORD=
```

### 4. Migrasi & Seed Database

```bash
php artisan migrate:fresh --seed
```

### 5. Buat Storage Link

```bash
php artisan storage:link
```

### 6. Build Frontend

```bash
npm run build
```

### 7. Optimalkan & Jalankan

```bash
php artisan optimize
php artisan serve
```

Aplikasi berjalan di **`http://127.0.0.1:8000`** 🎉

---

## 🔑 Akun Default

Setelah menjalankan seeder, gunakan akun berikut untuk login:

| Role | Email | Password |
|---|---|---|
| **Admin** | `admin@mitra.com` | `password` |
| **Pelanggan** | `user@mitra.com` | `password` |

---

<div align="center">

© 2026 Mitra Sampangan Sport Center. All rights reserved.

</div>