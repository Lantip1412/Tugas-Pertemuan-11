# Tugas Pertemuan 11 — Aplikasi CRUD Data Barang (PHP & MySQL)

Aplikasi web **CRUD (*Create, Read, Update, Delete*)** sederhana menggunakan **PHP natif (`mysqli`)** dan **MySQL** untuk mengelola daftar barang beserta fitur unggah gambar produk.

## Fitur Utama

- **Read (`index.php`):** Menampilkan seluruh daftar barang (gambar, nama barang, kategori, harga beli, harga jual, dan stok) dalam tabel HTML bergaya responsif sederhana.
- **Create (`tambah.php`):** Menambahkan data barang baru lengkap dengan pilihan kategori (`Komputer`, `Elektronik`, `Hand Phone`) dan unggah file gambar ke folder `gambar/`.
- **Update (`ubah.php`):** Memperbarui informasi barang yang sudah ada berdasarkan `id_Barang`, termasuk opsi mengganti gambar.
- **Delete (`delet.php`):** Menghapus data barang dari database berdasarkan parameter `id` dan mengarahkan kembali ke `index.php`.

## Struktur Repositori

```text
.
├── index.php                                 # Halaman utama daftar data barang (Read)
├── tambah.php                                # Formulir & proses tambah barang (Create)
├── ubah.php                                  # Formulir & proses ubah barang (Update)
├── delet.php                                 # Proses hapus barang (Delete)
├── konek.php                                 # Konfigurasi koneksi MySQL (database: latihan1)
├── gambar/                                   # Direktori penyimpanan gambar barang
├── README.md                                 # Ringkasan proyek & panduan instalasi
├── .gitignore                                # Daftar pengecualian file lokal/rahasia
└── docs/
    └── DOKUMENTASI_CRUD_DAN_DATABASE.md      # Skema SQL tabel data_barang, alur CRUD, & catatan teknis
```

## Prasyarat

- **PHP 7.4+** atau **PHP 8.x** dengan ekstensi `mysqli` aktif.
- **MySQL / MariaDB** (misalnya melalui XAMPP atau Laragon).

## Cara Instalasi & Menjalankan Secara Lokal

1. **Kloning repositori** ke direktori server lokal (`htdocs/` untuk XAMPP atau `www/` untuk Laragon):
   ```bash
   git clone https://github.com/Lantip1412/Tugas-Pertemuan-11.git
   ```
2. **Buat database & tabel di MySQL:**
   - Buat database bernama `latihan1`.
   - Jalankan skema SQL pembuatan tabel `data_barang` yang tersedia di [`docs/DOKUMENTASI_CRUD_DAN_DATABASE.md`](docs/DOKUMENTASI_CRUD_DAN_DATABASE.md).
3. **Periksa koneksi database:**
   - Pastikan kredensial di `konek.php` (`$host`, `$username`, `$password`, `$database`) sesuai dengan lingkungan MySQL lokal Anda.
4. **Jalankan di browser:**
   - Buka `http://localhost/Tugas-Pertemuan-11/index.php` (atau jalankan `php -S localhost:8000` di folder proyek lalu buka `http://localhost:8000/index.php`).

## Dokumentasi Lengkap

Lihat [`docs/DOKUMENTASI_CRUD_DAN_DATABASE.md`](docs/DOKUMENTASI_CRUD_DAN_DATABASE.md) untuk skema SQL `data_barang`, penjelasan konsep CRUD, rincian tiap file PHP, serta catatan perbaikan keamanan & bug yang direkomendasikan.
