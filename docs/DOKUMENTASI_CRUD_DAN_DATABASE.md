# Dokumentasi CRUD, Skema Database, & Catatan Teknis — PHP CRUD Data Barang

Dokumen ini menjelaskan konsep dasar CRUD yang diimplementasikan, struktur database MySQL yang diperlukan, serta daftar catatan teknis untuk pengembangan lebih lanjut.

## 1. Ringkasan Konsep CRUD

**CRUD** (*Create, Read, Update, Delete*) adalah empat operasi fundamental pengelolaan data pada basis data relasional:
- **Create (`tambah.php`):** Menambahkan baris baru ke tabel `data_barang`.
- **Read (`index.php`):** Membaca dan menampilkan seluruh isi tabel `data_barang`.
- **Update (`ubah.php`):** Mengubah nilai kolom barang yang dipilih berdasarkan `id_Barang`.
- **Delete (`delet.php`):** Menghapus baris barang dari tabel `data_barang`.

## 2. Skema Database MySQL (`latihan1`)

Jalankan kueri SQL berikut di phpMyAdmin atau MySQL CLI sebelum menjalankan aplikasi:

```sql
CREATE DATABASE IF NOT EXISTS latihan1
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

USE latihan1;

CREATE TABLE IF NOT EXISTS data_barang (
  id_Barang INT AUTO_INCREMENT PRIMARY KEY,
  nama VARCHAR(150) NOT NULL,
  Katagori VARCHAR(50) NOT NULL,
  harga_jual DECIMAL(12, 2) NOT NULL DEFAULT 0,
  harga_beli DECIMAL(12, 2) NOT NULL DEFAULT 0,
  stok INT NOT NULL DEFAULT 0,
  gambar VARCHAR(255) DEFAULT NULL
);
```

## 3. Peta File & Alur Operasi

| File | Method HTTP | Operasi SQL | Keterangan |
| :--- | :--- | :--- | :--- |
| `konek.php` | *(Include)* | Koneksi `mysqli` | Menghubungkan PHP ke database `latihan1`. |
| `index.php` | `GET` | `SELECT * FROM data_barang` | Menampilkan tabel daftar barang + tautan Edit & Hapus. |
| `tambah.php` | `GET`, `POST` | `INSERT INTO data_barang ...` | Form tambah barang & unggah gambar ke `gambar/`. |
| `ubah.php` | `GET`, `POST` | `SELECT ...`, `UPDATE data_barang ...` | Memuat data barang berdasarkan `$_GET['id']` lalu menyimpan pembaruan. |
| `delet.php` | `GET` | `DELETE FROM data_barang ...` | Menghapus data berdasarkan `$_GET['id']` dan redirect ke `index.php`. |

## 4. Catatan Bug & Rekomendasi Perbaikan Keamanan

Kode saat ini dibuat untuk latihan dasar perkuliahan. Jika ingin ditingkatkan ke standar produksi, perhatikan beberapa hal berikut:

1. **Pencegahan SQL Injection:** Seluruh kueri di `tambah.php`, `ubah.php`, dan `delet.php` masih menggunakan interpolasi string langsung. Ganti dengan *Prepared Statements* (`$konek->prepare(...)` dan `bind_param(...)`).
2. **Pencegahan XSS:** Bungkus seluruh output HTML di `index.php` dan `ubah.php` menggunakan `htmlspecialchars(..., ENT_QUOTES, 'UTF-8')`.
3. **Urutan Kolom di `index.php`:** Header tabel menampilkan `Harga Jual` lalu `Harga Beli`, sedangkan isi sel tabel mencetak `$row['harga_beli']` lalu `$row['harga_jual']`. Pastikan urutannya diselaraskan.
4. **Path Upload & Select di `ubah.php`:**
   - Baris `$destination = dirname(__FILE__) . '' . $filename;` kehilangan segmen `'/gambar/'` sehingga file tidak tersimpan di folder `gambar/`.
   - Opsi `<select name="Katagori">` memanggil `is_select('Komputer', ...)` pada ketiga opsi; opsi kedua dan ketiga seharusnya membandingkan `'Elektronik'` dan `'Hand Phone'`.
5. **Validasi Unggah Gambar & Metode Hapus:** Batasi ekstensi/MIME file yang boleh diunggah (misalnya hanya `jpg`, `png`, `webp`) dan gunakan metode `POST` + token CSRF untuk aksi hapus data (`delet.php`).
