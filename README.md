Markdown
# Praktikum 9 - Pemrograman Web: CRUD Operations (Insert Data)

Repositori ini berisi hasil pengerjaan Praktikum 9 Mata Kuliah Pemrograman Web (Teknik Informatika). Praktikum ini berfokus pada implementasi operasi **Create (Insert Data)** pada Laravel menggunakan Eloquent ORM dan basis data MySQL.

---

## 🚀 Fitur yang Diimplementasikan
* **Form Input Produk:** Form sederhana untuk menambahkan produk baru (Nama, Deskripsi, Harga).
* **Keamanan @csrf:** Proteksi token dari serangan CSRF untuk setiap request POST.
* **Eloquent Model Integration:** Menyimpan data langsung ke tabel `tblproduk` tanpa mengaktifkan fitur default timestamps (`public $timestamps = false`).
* **Flash Session Notification:** Menampilkan pesan sukses *"Data berhasil disimpan!"* setelah proses submit.

---

## 🛠️ Langkah Instalasi & Menjalankan Project

Jika Anda ingin menjalankan project ini secara lokal, ikuti langkah-langkah berikut:

1. **Clone Repositori**
   ```bash
   git clone [https://github.com/username-github-anda/nama-repo-anda.git](https://github.com/username-github-anda/nama-repo-anda.git)
   cd nama-repo-anda
Instalasi Dependency (Composer)

Bash
composer install
Konfigurasi Environment (.env)

Duplikat file .env.example menjadi .env

Sesuaikan konfigurasi database Anda:

Cuplikan kode
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=webtoko
DB_USERNAME=root
DB_PASSWORD=
Generate Application Key

Bash
php artisan key:generate
Jalankan Aplikasi

Pastikan Apache dan MySQL di XAMPP sudah aktif.

Jalankan server local Laravel:

Bash
php artisan serve
Akses form produk di browser melalui URL: http://127.0.0.1:8000/listproduk

📂 Berkas yang Diubah/Ditambahkan
resources/views/list_produk.blade.php - Menambahkan Form Input Produk & Notifikasi Sukses.

routes/web.php - Menambahkan Route::post untuk handle action simpan produk.

app/Http/Controllers/ListProdukController.php - Menambahkan fungsi simpan() untuk memproses Request ke database.

app/Models/Produk.php - Menambahkan properti $table dan mematikan $timestamps.


> 💡 *Jangan lupa ganti tulisan `username-github-anda` dan `nama-repo-anda` pada bagian clone dengan link GitHub Anda yang asli.*

---

## Langkah 2: Cara Push ke GitHub lewat Terminal VS Code

Setelah file `README.md` dibuat dan disimpan, jalankan perintah-perintah ini secara berurutan di Terminal VS Code Anda untuk mengirimkan semua pekerjaan ke GitHub:

1. **Cek status file yang berubah:**
   ```bash
   git status
Kumpulkan semua perubahan file (termasuk kodingan controller, view, model, dan README yang kita perbaiki tadi):

Bash
git add .
Beri catatan komit untuk tugas Praktikum 9 ini:

Bash
git commit -m "Menyelesaikan Praktikum 9 - Form Input dan Insert Data Produk"
Kirimkan kodingan ke akun GitHub Anda:

Bash
git push origin main
(Catatan: Jika branch utama Anda bernama master, ganti menjadi git push origin master)
