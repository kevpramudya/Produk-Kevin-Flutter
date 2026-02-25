# Kevin's Produk Management System

Sistem komprehensif bagi penjual / kasir untuk melihat dan mengelola barang, menggunakan Flutter dan backend PHP mandiri.

---

### Apa Saja yang Ada di Sini?
*   **Aplikasi Flutter (`lib/`)**: Termasuk konsep dasar Flutter seperti integrasi Row dan Column logic (`row_widget.dart` & `column_widget.dart`). Folder `ui/` memuat tampilan halaman produk, sementara `service/` menampung kelas yang mem-*fetch* HTTP request.
*   **Sistem Server (`crudproduk/`)**: Di sinilah API kita "tinggal". Termasuk instruksi *query database* di `database.sql` yang siap pakai.

### Bagaimana Cara Membangun (Build) Proyek Ini?
Proyek ini menggunakan dua jalan paralel.

**[ SISI SERVER ]**
Install web server lokal ringan (seperti Laragon atau XAMPP). Import file sql `database.sql` ke MariaDB/MySQL. Simpan folder `crudproduk/` ke folder publik *web server*.

**[ SISI APLIKASI ]**
Jalankan dependensi flutter dengan `flutter pub get`. Aplikasi siap diproses kompilasi (compile) ke Android, Web, atau Desktop lewat instruksi `flutter build` maupun untuk fase *debug* menggunakan `flutter run`.
