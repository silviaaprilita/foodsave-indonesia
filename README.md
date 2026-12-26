# FoodSave Indonesia — Platform Marketplace Sisa Makanan

Platform marketplace berbasis web yang menghubungkan pelaku usaha kuliner (restoran, bakery, katering) dengan pembeli untuk memanfaatkan sisa makanan layak guna secara transparan, efisien, dan bernilai ekonomi. Proyek ini dikembangkan untuk memenuhi tugas mata kuliah **Pemrograman Web** dan **Analisis dan Perancangan Sistem** (Semester 2), D3 Teknik Informatika, Sekolah Vokasi, Universitas Sebelas Maret.

🔗 **Live Demo:** [https://foodsave.infy.click/?i=1](https://foodsave.infy.click/?i=1)

## Fitur Utama
- **Autentikasi & Multi-Role:** Registrasi dan login untuk **Pembeli**, **Penjual**, dan **Admin** dengan keamanan password hashing (`password_hash`) serta verifikasi email (`PHPMailer`).
- **Katalog & Promosi Produk Surplus:** Menampilkan daftar makanan surplus dengan diskon khusus, detail produk, dan navigasi responsif.
- **Halaman Transaksi & Checkout Dinamis:** Form data pembeli dengan validasi input, pilihan metode pengiriman (Kurir Instan / Same Day), metode pembayaran (Transfer Bank / E-Wallet), perhitungan biaya layanan & ongkir otomatis secara real-time, serta dukungan kode voucher diskon (`FOODSAVE10` / `FOODSAVE20`).
- **Manajemen Pesanan & Produk:** Dashboard penjual untuk mengelola listing produk, pesanan masuk, serta fitur keranjang dan riwayat pembelian bagi pembeli.
- **Sistem Rating & Ulasan:** Evaluasi setelah transaksi selesai untuk membangun kepercayaan antar pengguna.

## Teknologi yang Digunakan
- **Backend:** PHP Native, PHPMailer
- **Database:** MySQL / phpMyAdmin
- **Frontend:** Tailwind CSS, JavaScript, HTML5

## Tim Pengembang (Kelompok 2)
- **Silvia Aprilita Maulidina** (`V3425017`) — *BPMN & Sequence Diagram (Riwayat Transaksi), Class Diagram (Transaction & Order Processing), UI Design & Implementasi Halaman Transaksi (`HalamanTransaksi.php`)*
- **Sultanil Aimmah Jaya Wijaya** (`V3425018`) — *Requirements Gathering, Use Case, BPMN & Sequence (Pembelian & Pembayaran), UI & Implementasi Dashboard, Database & Koneksi*
- **Syafiq Syadid Al Azmi** (`V3425037`) — *Planning (System Request, Tinjauan Produk, Analisis Kelayakan), BPMN & Sequence (Auth & Rating), UI & Implementasi Login/Register/Logout*
- **Ramadana Brilliant Jaya** (`V3425080`) — *BPMN & Sequence (Kelola Listing & Cari Produk), Class Diagram (Product & Catalog), UI & Implementasi Halaman Promosi*
