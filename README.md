# Web Inventory Application

Aplikasi web manajemen inventaris gudang berbasis Laravel yang digunakan untuk mengelola data masuk dan keluarnya barang secara sistematis. Aplikasi ini dilengkapi dengan fitur pengelolaan multi-user dengan role yang berbeda, pencatatan master barang lengkap, fitur transaksi masuk-keluar, hingga pencetakan laporan.

## Fitur Utama

*   **Dashboard & Statistik:** Ringkasan jumlah barang, transaksi harian, dan total pelanggan.
*   **Manajemen Multi-User & Hak Akses:** Mendukung beberapa peran (Super Admin, Admin, Operator, Manajer) dengan hak akses spesifik per modul.
*   **Master Data:**
    *   Kategori / Jenis Barang
    *   Satuan Barang
    *   Merk Barang
    *   Data Barang (termasuk kode, harga, stok, gambar)
*   **Manajemen Pelanggan (Customer):** Pendataan supplier atau pihak yang menerima barang.
*   **Transaksi Gudang:**
    *   Pencatatan Barang Masuk
    *   Pencatatan Barang Keluar 
*   **Laporan (Reporting):**
    *   Laporan Barang Masuk
    *   Laporan Barang Keluar
    *   Laporan Sisa Stok Barang
*   **Pengaturan Sistem:** Kustomisasi nama, deskripsi, dan logo aplikasi. Tema antarmuka yang bisa diubah (Terang/Gelap).

## Kebutuhan Sistem (Prerequisites)

Untuk menjalankan aplikasi ini, pastikan komputer/server Anda telah menginstal beberapa sistem berikut:
*   [PHP](https://www.php.net/downloads) versi >= 8.1
*   [Composer](https://getcomposer.org/download/)
*   Database MySQL (bisa menggunakan aplikasi bundle seperti [XAMPP](https://www.apachefriends.org/download.html), WAMP, atau Laragon)
*   [Node.js dan NPM](https://nodejs.org/en/download/) (Opsional untuk asset building)

---

## Panduan Instalasi (Installation Guide)

Ikuti langkah-langkah di bawah ini untuk menginstal dan menjalankan kode aplikasi di perangkat lokal Anda:

### 1. Kloning Repository (Clone the Repository)

Jalankan perintah clone berikut di dalam terminal git:
```bash
git clone https://github.com/USERNAME_ANDA/NAMA_REPOSITORY_ANDA.git
cd NAMA_REPOSITORY_ANDA
```

### 2. Instalasi Dependensi (Install Dependencies)

Unduh paket library PHP yang dibutuhkan oleh Laravel dengan mengeksekusi composer:
```bash
composer install
```

### 3. Konfigurasi Environment (Environment Setup)

Salin file contoh konfigurasi dan buat menjadi pengaturan aktif milik Anda:
```bash
cp .env.example .env
```
_Catatan: Jika di Windows, Anda bisa mengubah nama filenya secara manual dari .env.example menjadi .env_

Buka file `.env` dan perbarui kredensial database sesuai dengan server MySQL lokal Anda:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=db_inventoryweb   # Pastikan Anda telah membuat database ini di phpMyAdmin
DB_USERNAME=root              # Username database (biasanya root pada XAMPP)
DB_PASSWORD=                  # Kosongkan password jika menggunakan default XAMPP
```

Lalu silakan hasilkan (Generate) Application key:
```bash
php artisan key:generate
```

### 4. Setup Database & Data Awal (Migrate & Seed)

Langkah terpenting! Migrasikan struktur tabel dan lakukan seed (isi data struktur awal aplikasi termasuk Akun dan Menu):
```bash
php artisan migrate:fresh --seed
```
_Jika ada data bawaan yang di-restore di versi awal, masukkan (import) file `.sql` Anda jika diperlukan._

### 5. Hubungkan Folder Penyimpanan (Link Storage)
Agar foto/logo yang diunggah dapat diakses dari browser, Anda harus membuat link simbolis.
```bash
php artisan storage:link
```

### 6. Jalankan Aplikasi (Run the Server)

Nyalakan server bawaan Laravel:
```bash
php artisan serve
```

Aplikasi kini dapat Anda akses di: **[http://127.0.0.1:8000](http://127.0.0.1:8000)**

---

## Daftar Akun Default (Default Credentials)

Gunakan detail di bawah ini saat pertama kali login:
| Role | Username | Password |
| :--- | :--- | :--- |
| **Super Admin** | `superadmin` | `superadmin` (MD5 encryption bawaan, abaikan password hash. Gunakan password yang disetting saat login jika menggunakan MD5, atau login normal jika bawaan Laravel). *Biasanya login awal adalah `admin` atau `superadmin` tergantung seeding, password yang disarankan adalah sama dengan username atau `password`* |
_(Silakan hubungi pembuat aplikasi jika ada sandi khusus)_

## Dibuat Dengan
- [Laravel 9.x](https://laravel.com/)
- [Bootstrap 5](https://getbootstrap.com/)
- JQuery
- Tema UI Volgh/Sash (Customizado)

## Kontribusi
Kontribusi dipersilakan! Silakan Fork repository ini lalu ajukan _Pull Request_.
