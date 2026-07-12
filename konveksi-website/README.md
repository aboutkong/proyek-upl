# Konveksi Pro - Website Documentation

## 📁 Struktur Folder

```
konveksi-website/
├── index.html              # Halaman utama (Homepage)
├── css/
│   └── style.css          # Semua styling website
├── images/
│   ├── portfolio/         # Foto-foto portofolio produksi
│   └── products/          # Foto-foto produk
└── admin/
    ├── login.html         # Halaman login admin
    └── dashboard.html     # Dashboard admin untuk manage konten
```

## 🚀 Cara Menggunakan

### Untuk Pengunjung Website
1. Buka `index.html` di browser
2. Navigasi melalui menu: Home, Produk, Portofolio, Cara Order, Kontak
3. Klik tombol "Konsultasi Desain & Harga via WA" untuk chat WhatsApp

### Untuk Admin

#### Login
1. Buka `admin/login.html` di browser
2. Gunakan kredensial default:
   - **Username:** `admin`
   - **Password:** `admin123`
3. Setelah login, akan diarahkan ke dashboard

#### Dashboard Admin
Dashboard admin memungkinkan Anda untuk mengubah:

1. **📞 Informasi Kontak**
   - Nomor WhatsApp
   - Email bisnis
   - Alamat workshop
   - Link Google Maps

2. **👕 Detail Produk**
   - MOQ (Minimum Order Quantity)
   - Deskripsi Kaos & Polo Shirt
   - Deskripsi Kemeja Kerja & PDL
   - Deskripsi Jaket & Hoodie

3. **🏠 Hero Section**
   - Nama kota
   - Headline utama
   - Sub-headline

4. **📸 Upload Foto Portofolio**
   - Upload foto proyek baru
   - Tambah judul dan deskripsi proyek

5. **⭐ Keunggulan (Why Choose Us)**
   - Edit 3 keunggulan utama
   - Judul dan deskripsi masing-masing fitur

6. **📋 Cara Order (Steps)**
   - Edit 4 langkah proses order
   - Deskripsi setiap langkah

#### Logout
- Klik tombol "Logout" di pojok kanan atas dashboard
- Session akan dihapus dan kembali ke halaman login

## 🎨 Customization

### Mengganti Warna Tema
Edit file `css/style.css` pada bagian `:root`:

```css
:root {
    --primary-color: #2563eb;      /* Warna utama (biru) */
    --primary-dark: #1d4ed8;       /* Warna utama gelap */
    --secondary-color: #f59e0b;    /* Warna tombol CTA (kuning/orange) */
    --text-dark: #1f2937;          /* Warna teks gelap */
    --text-light: #6b7280;         /* Warna teks terang */
    --bg-light: #f9fafb;           /* Warna background terang */
    --success: #10b981;            /* Warna success (hijau) */
}
```

### Menambahkan Foto Asli
1. Simpan foto produk di folder `images/products/`
2. Simpan foto portofolio di folder `images/portfolio/`
3. Update referensi gambar di HTML atau melalui dashboard admin

### Mengganti Nomor WhatsApp
- Default: `+62 812-3456-7890`
- Format link: `https://wa.me/6281234567890`
- Ganti angka setelah `wa.me/` dengan nomor Anda (gunakan kode negara 62 untuk Indonesia)

## 🔒 Keamanan

### Catatan Penting
Implementasi saat ini menggunakan **client-side authentication** dengan localStorage untuk tujuan demonstrasi. 

**Untuk production, disarankan:**
1. Implementasi server-side authentication (PHP, Node.js, Python, dll)
2. Gunakan database (MySQL, PostgreSQL, MongoDB) untuk menyimpan data
3. Tambahkan HTTPS untuk enkripsi data
4. Implementasi password hashing (bcrypt, argon2)
5. Tambahkan CSRF protection
6. Rate limiting untuk mencegah brute force

## 📱 Responsive Design

Website sudah responsive untuk:
- 📱 Mobile (≤ 768px)
- 💻 Tablet (769px - 1024px)
- 🖥️ Desktop (≥ 1025px)

## ✨ Fitur Utama

### Homepage
- ✅ Hero section dengan headline menarik
- ✅ Tombol CTA kontras untuk WhatsApp
- ✅ 3 keunggulan utama (Why Choose Us)
- ✅ Grid produk dengan deskripsi detail
- ✅ Portofolio dengan foto real pict
- ✅ Social proof (logo klien)
- ✅ 4 langkah cara order yang jelas
- ✅ Informasi kontak lengkap

### Admin Dashboard
- ✅ Login dengan autentikasi
- ✅ Halaman tersembunyi dari navigasi publik
- ✅ Form untuk edit semua konten website
- ✅ Upload foto portofolio
- ✅ Preview perubahan sebelum save
- ✅ Logout functionality

## 🛠️ Teknologi yang Digunakan

- **HTML5** - Struktur halaman
- **CSS3** - Styling dan responsive design
- **JavaScript (Vanilla)** - Interaktivitas dan autentikasi sederhana
- **LocalStorage** - Penyimpanan data sementara (demo)

## 📝 Next Steps untuk Production

1. **Backend Development**
   - Setup server (Node.js/Express, PHP/Laravel, Python/Django)
   - Buat API endpoints untuk CRUD operations
   - Implementasi database schema

2. **Database Schema (Contoh)**
   ```sql
   - users (id, username, password_hash, role)
   - contacts (id, whatsapp, email, address, maps_link)
   - products (id, name, description, moq, image_path)
   - portfolios (id, title, description, image_path, created_at)
   - features (id, title, description, order)
   - steps (id, step_number, description)
   ```

3. **File Upload Handler**
   - Setup multer (Node.js) atau equivalent
   - Validasi file type dan size
   - Generate unique filenames
   - Store paths di database

4. **Security Enhancements**
   - JWT tokens untuk session management
   - Input sanitization
   - SQL injection prevention
   - XSS protection

## 📞 Support

Untuk pertanyaan atau bantuan lebih lanjut, silakan hubungi tim development.

---

**© 2024 Konveksi Pro. All rights reserved.**
