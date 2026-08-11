# ⚙️ GigaGears

**GigaGears** adalah platform marketplace inovatif berbasis **Laravel 12** yang dirancang khusus untuk ekosistem produk teknologi dan digital. Platform ini mendukung sistem multi-role (**Customer**, **Seller**, dan **Admin**) yang terintegrasi secara dinamis untuk menyajikan pengalaman belanja, penjualan, manajemen logistik, forum diskusi komunitas, hingga registrasi seminar/workshop teknologi.

---

## 🚀 Fitur Utama Berdasarkan Peran

### 1. 🛒 Fitur Customer (Pembeli)
* **Katalog Produk & Pencarian**: Menjelajahi produk single maupun **Product Bundles** (paket hemat) dengan fitur pencarian teks dan filter kategori yang responsif.
* **Sistem Keranjang & Checkout**: Manajemen keranjang belanja dinamis (edit quantity, hapus) dengan fitur **Buy Now** (beli instan), kalkulasi biaya pengiriman real-time, dan validasi stok otomatis.
* **Manajemen Pesanan**: Halaman daftar pesanan (*My Orders*) dengan detail status pengiriman (*Pending, Processing, Shipped, Delivered, Completed, Cancelled*) beserta opsi pembatalan pesanan mandiri.
* **Autentikasi Sosial (Google OAuth)**: Login dan registrasi cepat menggunakan akun Google melalui Laravel Socialite.
* **Profil & Alamat**: Pengaturan profil terpusat termasuk pembaruan kata sandi dan alamat pengiriman default.

### 2. 🏪 Fitur Seller (Penjual)
* **Setup & Reaktivasi Toko**: Pengaturan identitas toko mulai dari logo, banner, nama, nomor telepon, alamat lengkap (provinsi, kota, negara), deskripsi, hingga jam operasional.
* **Seller Dashboard & Analitik**: 
  * Grafik performa penjualan dan pendapatan bulanan.
  * Informasi jumlah produk aktif dan rata-rata rating toko.
  * Halaman analisis mendalam: Tren pesanan harian (grafik interaktif), daftar produk terlaris (*best-selling*), dan daftar pelanggan setia (*top customers*).
* **Manajemen Produk & Bundling**: 
  * Menambahkan produk baru lengkap dengan gambar, video demonstrasi, variasi (warna, ukuran, harga spesifik, stok), berat barang, diameter, dan SKU kustom.
  * Membuat **Product Bundles** (paket produk gabungan) dengan harga diskon khusus yang secara otomatis mengurangi stok produk penyusunnya saat terjual.
* **Fulfillment & Pengiriman**: Melakukan proses pengiriman dengan memasukkan nama kurir (JNE, J&T, SiCepat, dll), nomor resi (*tracking number*), biaya pengiriman aktual, dan estimasi waktu sampai (ETA).
* **Inbox Ulasan & Feedback**: Membaca serta merespons ulasan produk dan ulasan toko secara langsung dari pelanggan.

### 3. 🛡️ Fitur Admin (Pengelola Sistem)
* **Dashboard Ringkasan Eksekutif**:
  * Grafik pertumbuhan jumlah customer bulanan.
  * Statistik total pendapatan per kategori produk dalam persentase kontribusi.
  * Monitoring pesanan dan seminar terbaru secara real-time.
* **Moderasi Pengguna & Toko**:
  * Mengelola, memblokir (*ban*), menangguhkan (*suspend*), atau mengaktifkan kembali akun customer.
  * Melakukan verifikasi/persetujuan (*approval*), suspensi, atau penonaktifkan toko seller.
* **Moderasi Produk**: Memantau daftar semua produk marketplace dan menonaktifkan (*ban*) produk yang melanggar aturan.
* **Manajemen Kurir & Pengiriman**: Menambahkan opsi ekspedisi pengiriman baru, mengedit biaya tarif dasar (*base rate*), tarif per kg, cakupan area (*coverage*), serta mengaktifkan/menonaktifkan status kurir.
* **Manajemen Workshop / Seminar**: Menyusun jadwal workshop teknologi (menambah, mengubah, menghapus) lengkap dengan deskripsi, kuota kapasitas, pemateri/instruktur, lokasi, dan persyaratan peserta.

---

## 💬 Fitur Komunitas & Seminar Pendukung

### 👥 Forum Komunitas (Customer Communities)
Sebagai wadah interaksi antarpengguna untuk berbagi pengalaman teknologi, forum ini dilengkapi dengan:
* Membuat thread/posting diskusi (judul, konten teks, gambar pendukung, dan tag kategori).
* Sistem komentar bersarang (*nested comments*) untuk membalas komentar pengguna lain secara hierarkis.
* Fitur menyukai (*like*) postingan.
* Filter berdasarkan tag forum dan pencarian teks secara asinkron (API-driven).

### 🎓 Seminar & Workshop Teknologi
* Halaman daftar seminar mendatang (*upcoming*) beserta detail event.
* Sistem pendaftaran mandiri terverifikasi dengan batas kuota kapasitas (*capacity limit*).
* Alokasi **Seat Number** (Nomor Kursi) otomatis saat pendaftaran berhasil.
* Halaman registrasi saya (*My Seminars*) untuk melacak event yang diikuti.

---

## 🛠️ Tech Stack & Arsitektur

* **Backend Framework**: [Laravel 12.x](https://laravel.com) (PHP >= 8.2 / 8.4)
* **Real-time & Interactivity**: [Livewire 3.7](https://livewire.laravel.com) & [Alpine.js](https://alpinejs.dev)
* **Authentication**: [Laravel Fortify](https://laravel.com/docs/fortify) (Secure Auth & 2FA support) & [Laravel Socialite](https://laravel.com/docs/socialite) (Google Login)
* **Frontend Build Tool**: [Vite](https://vitejs.dev) dengan [Tailwind CSS](https://tailwindcss.com)
* **Database**: PostgreSQL (Production) / SQLite (Development)
* **Task Runner & Process Concurrency**: Concurrently (menjalankan server Laravel, queue worker, dan Vite dev server secara bersamaan)

---

## 📦 Struktur Folder Penting

```bash
giga_gears/
├── app/
│   ├── Http/
│   │   └── Controllers/
│   │       ├── AdminController.php      # Panel kontrol utama Admin
│   │       ├── SellerController.php     # Panel & operasional Toko Seller
│   │       ├── CustController.php       # Pencarian produk & pesanan customer
│   │       ├── CheckoutController.php   # Logika transaksi, keranjang, & stok
│   │       ├── CommunityController.php  # API & Web Controller Forum Komunitas
│   │       └── SeminarController.php    # Registrasi seminar & alokasi kursi
│   └── Models/
│       ├── User.php                     # Model pengguna (Role: Customer/Seller/Admin)
│       ├── SellerStore.php              # Data toko & kurir pilihan
│       ├── Product.php                  # Data produk, diskon, varian & status
│       ├── ProductBundle.php            # Relasi komposisi paket bundling
│       ├── Order.php / OrderItem.php    # Invoice transaksi & item pembelian
│       ├── ShippingOrder.php            # Pengiriman, no. resi & kurir
│       ├── ForumPost.php / Comment      # Basis data forum komunitas
│       └── Seminar.php                  # Data workshop & kuota pendaftaran
├── database/
│   ├── migrations/                      # Skema migrasi tabel database lengkap
│   └── seeders/                         # Data uji/seeder untuk demo platform
├── resources/
│   └── views/                           # Template Blade (HTML, Tailwind CSS, Alpine.js)
└── routes/
    ├── web.php                          # Rute utama aplikasi & middleware roles
    └── auth.php                         # Rute autentikasi Laravel Fortify
```

---

## ⚙️ Petunjuk Instalasi & Pengembangan Lokal

Ikuti langkah-langkah berikut untuk menjalankan project GigaGears di komputer lokal Anda:

### 1. Prasyarat Sistem
Pastikan Anda sudah menginstal:
* PHP >= 8.2 (Sangat direkomendasikan PHP 8.4)
* Composer
* Node.js & npm
* PostgreSQL (atau gunakan SQLite secara lokal)

### 2. Kloning Repositori & Masuk ke Direktori
```bash
git clone https://github.com/SamuelAndreass/giga_gears.git
cd giga_gears
```

### 3. Setup Lingkungan (Environment Variables)
Salin file konfigurasi `.env.example` ke `.env`:
```bash
cp .env.example .env
```
Buka file `.env` dan sesuaikan pengaturan koneksi database Anda (seperti `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`).

### 4. Instalasi Otomatis via Composer Script
Project ini dilengkapi dengan shortcut Composer script untuk mempercepat proses setup awal. Jalankan perintah berikut:
```bash
composer run setup
```
Perintah ini akan otomatis menjalankan:
1. `composer install` (instalasi package PHP)
2. `php artisan key:generate` (generasi security key)
3. `php artisan migrate --force` (migrasi tabel database)
4. `npm install` (instalasi package Javascript)
5. `npm run build` (kompilasi aset frontend)

### 5. Jalankan Aplikasi Secara Bersamaan (Concurrent Mode)
Untuk kenyamanan pengembangan, kami telah menyediakan perintah khusus untuk menjalankan server PHP local, Vite, log tailing, dan queue worker secara sekaligus:
```bash
composer run dev
```
Setelah berjalan, buka browser Anda dan akses aplikasi di:
* **Marketplace URL**: [http://localhost:5000](http://localhost:5000)
* **Vite HMR Server**: [http://localhost:5173](http://localhost:5173)

---

## 🧪 Pengujian (Testing)
Untuk menjalankan suite pengujian otomatis (menggunakan Pest PHP):
```bash
composer run test
```
