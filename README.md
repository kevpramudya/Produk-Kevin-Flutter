# Kevin Produk Management System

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
<img width="1366" height="636" alt="image" src="https://github.com/user-attachments/assets/2c74a9c5-1936-4eb7-974d-456021e482bb" />
<img width="1366" height="552" alt="image" src="https://github.com/user-attachments/assets/63bafd19-aa50-4df5-b786-a9a5a5dbb7bb" />
<img width="1366" height="638" alt="image" src="https://github.com/user-attachments/assets/077b1ccd-4923-48ef-b4a4-cb3ca918d1c3" />
<img width="1366" height="595" alt="image" src="https://github.com/user-attachments/assets/119c2f0c-45f0-4d2f-ab8d-efc8c6fb43ab" />
