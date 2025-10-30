# 🌐 Finally Web - Tugas Akhir SMP Pancasila Krian
Proyek ini merupakan aplikasi web berbasis **Laravel** yang dibuat sebagai **Tugas Akhir SMP Pancasila Krian**. Aplikasi dikembangkan menggunakan **Laragon** sebagai local environment dan menggunakan **npm** untuk mengelola asset front-end.

---

## ⚙️ Fitur Utama
- CRUD Data Guru & Staff  
- Manajemen Berita / Informasi Sekolah  
- Autentikasi Admin (Login & Logout)  
- Responsive Design dengan Tailwind CSS  
- Dashboard Admin Modern  

---

## 🧰 Teknologi yang Digunakan
- **Laravel 10+**
- **PHP 8+**
- **Composer**
- **MySQL / MariaDB**
- **Node.js & npm**
- **Tailwind CSS**
- **Laragon**

---

## 🖥️ Cara Instalasi (Menggunakan Laragon)

### 1️⃣ Clone Repository
```bash
git clone https://github.com/Raff-lyy/Finally-Web-Tugas-Akhir-Smp_pancasila_krian.git
```
2️⃣ Masuk ke Folder Project
```bash
cd Finally-Web-Tugas-Akhir-Smp_pancasila_krian
```
3️⃣ Install Dependency Laravel
```bash
composer install
```
4️⃣ Install Dependency Frontend (npm)
```bash
npm install
npm run dev
```
5️⃣ Salin File .env
```bash
cp .env.example .env
```
6️⃣ Generate Application Key
```bash
php artisan key:generate
```
7️⃣ Buat Database di Laragon (MySQL)


Buka Laragon → Menu → MySQL → phpMyAdmin


Buat database baru, misalnya: finally_web


8️⃣ Atur Konfigurasi Database di .env
```bash
DB_DATABASE=finally_web
DB_USERNAME=root
DB_PASSWORD=
```
9️⃣ Jalankan Migrasi Database
```bash
php artisan migrate
```
dan juga isi db itu
```bash
php artisan db:seed
```
🔟 Jalankan Server Laravel
```bash
php artisan serve
```
Atau bisa langsung buka via Laragon → www → Open project.

🚀 Build untuk Produksi
```bash
npm run build
```

💡 Catatan Tambahan


Pastikan versi PHP, Composer, dan Node.js kamu sudah terbaru agar tidak ada error saat instalasi.


Jika muncul error npm run dev tidak jalan, coba jalankan:
```bash
npm install --force
```


Untuk reset database:
```bash
php artisan migrate:fresh --seed
```



🧑‍💻 Developer
Raff-lyy
📍 SMP Pancasila Krian
✨ Project Tugas Akhir

📜 Lisensi
Proyek ini bersifat open-source di bawah lisensi MIT.

Selamat ngoding 🎉
Jika project ini bermanfaat, jangan lupa kasih ⭐ di repo GitHub ya!

---
