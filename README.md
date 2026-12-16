# EasyPrint — Sistem Informasi Pemesanan & Manajemen Pesanan Percetakan

> **Proyek PBL Terintegrasi TI Semester 3 — Milestone 3 (Final)**  
> **Mitra UMKM:** Restu Ibu Print & Fotocopy (Malang)  
> **Institusi:** Program Studi D4 Teknik Informatika, Jurusan Teknologi Informasi, Politeknik Negeri Malang  
> **Tahun Akademik:** 2026/2027 (Desember 2026)

---

## 1. Tentang Proyek

**EasyPrint** adalah aplikasi web pemesanan dan manajemen pesanan percetakan yang dirancang untuk menggantikan pencatatan pesanan manual via WhatsApp dan pemantauan stok tanpa kartu stok di **UMKM Restu Ibu Print & Fotocopy**. Sistem mengintegrasikan alur pemesanan pelanggan, verifikasi dan pemotongan stok otomatis berbasis *Bill of Materials* (`bahan_layanan`), pelacakan status 6 tahapan, peringatan dini *Reorder Point* (`Aman`/`Kritis`), nota digital siap cetak, hingga dashboard eksekutif pemilik usaha.

---

## 2. Identitas Tim & Mata Kuliah Terintegrasi

- **Kelas / Kelompok:** `TI-2D` / Kelompok 2
- **Nama Tim:** `cilok poltek gak pakai kecap putihan aja`

| No | Nama Lengkap | NIM | Peran |
| :---: | :--- | :---: | :--- |
| 1 | Mohammad Daanii Althaaf Reivan Fadhlillah | `254107020123` | Project Manager & Dokumentator |
| 2 | Rajendra Putra Maheswara | `254107020090` | UI/UX Designer |
| 3 | Fawas Saqif Abdullohil Wali | `254107020037` | Backend Developer (Core API, Auth & Verifikasi) |
| 4 | Daniel Ramadhani Zulkarnain | `254107020255` | Backend Developer (Database, Inventaris ROP & Laporan) |
| 5 | Najwa Adha Khairunissa Giarno | `254107020191` | Frontend Developer |

**Mata Kuliah Terintegrasi & Dosen Pengampu:**
- **Manajemen Proyek** — Ahmadi Yuli Ananta, S.T., M.M. *(Dosen Rujukan Kelas TI-2D)*
- **Desain & Pemrograman Web** — Dimas Wahyu Wibowo, S.T., M.T.
- **Basis Data Lanjut** — Candra Bella Vista, S.Kom., M.T.
- **Sistem Informasi Manajemen** — Ariadi Retno Tri Hayati Ririd, S.Kom., M.Kom.

---

## 3. Fitur Utama Berdasarkan Peran

1. **Pelanggan (`pelanggan`):**
   - Registrasi & login multi-role berbasis token Bearer (`auth_tokens`).
   - Katalog layanan percetakan dan kalkulasi estimasi biaya otomatis.
   - Pengajuan pesanan cetak disertai unggah dokumen PDF/DOCX hingga **10 MB**.
   - Pelacakan status pesanan 6 tahapan (*Pending, Diverifikasi, Diproses, Tertunda - Stok Tidak Tersedia, Selesai, Diambil*).
   - Pusat notifikasi kendala stok/status serta cetak **Digital Invoice**.
2. **Admin / Operator Kasir (`admin`):**
   - Dashboard antrean pesanan masuk lengkap dengan filter status dan pencarian kode unik.
   - Verifikasi berkas & pengecekan kecukupan bahan baku otomatis berbasis *Bill of Materials* (`bahan_layanan`).
   - Pemotongan stok atomik (transaksi ACID PDO) saat diproses, atau pemicu status *Tertunda - Stok Tidak Tersedia* & notifikasi pelanggan saat bahan kurang.
   - Konfirmasi pengambilan/pembayaran di kasir dan cetak nota transaksi (*print-friendly*).
3. **Pemilik Usaha (`owner`):**
   - Dashboard eksekutif: total pendapatan, grafik tren 7 hari, layanan terlaris, dan daftar stok kritis.
   - Manajemen master layanan, harga dasar, komposisi *Bill of Materials*, serta penyesuaian stok (*Stock Adjustment*).
   - Peringatan dini otomatis **Reorder Point** (`Aman` vs `Kritis`) dan pencatatan jejak audit pada `riwayat_stok` & `riwayat_status`.

---

## 4. Arsitektur 100% Pure Native & Struktur Direktori

Aplikasi dibangun secara penuh tanpa ketergantungan framework eksternal:
- **Frontend:** HTML5, PHP Templates modular (25 halaman di `Frontend/public/` & `Frontend/pages/`), Vanilla CSS3 (13 stylesheet), dan Vanilla JavaScript ES6+ (`fetch()` API, 15 skrip).
- **Backend:** PHP 8.3 Native PDO (*Prepared Statements*) berarsitektur REST API JSON (7 controller & 23 rute di `backend/public/index.php`).
- **Database:** PostgreSQL 16 dengan **11 tabel relasional** (`users`, `auth_tokens`, `layanan`, `bahan_baku`, `bahan_layanan`, `pesanan`, `detail_pesanan`, `notifikasi`, `notifikasi_users`, `riwayat_stok`, `riwayat_status`).
- **Container:** Docker (`php:8.3-apache`, `upload_max_filesize = 10M`, `post_max_size = 12M`).

```text
PBL_EasyPrint/
├── Dockerfile                  # Image produksi php:8.3-apache (upload 10 MB, / & /api)
├── backend/
│   ├── config/
│   │   ├── database.php        # Koneksi PDO PostgreSQL (.env / env.php / DATABASE_URL)
│   │   └── env.example.php     # Contoh konfigurasi kredensial lokal (tanpa rahasia)
│   ├── controllers/            # Auth, Dashboard, Inventory, Layanan, Notifikasi, Order, Stok
│   ├── core/                   # auth.php & http.php (JSON response, CORS, Bearer middleware)
│   ├── database/
│   │   ├── easyprint_db.sql    # DDL lengkap 11 tabel relasional PostgreSQL
│   │   └── 002_data_uji.sql    # Data uji layanan, bahan baku, BOM, dan transaksi simulasi
│   ├── models/                 # StokModel.php
│   └── public/index.php        # Router utama 23 endpoint REST API
└── Frontend/
    ├── components/             # Komponen navbar, sidebar, topbar, stepper, footer
    ├── includes/               # Bootstrap, auth guard, api_client, helpers
    ├── pages/                  # 25 halaman modul Pelanggan, Admin, dan Owner
    └── public/                 # Entry point publik, api-proxy.php, & assets (CSS/JS/Images)
```

---

## 5. Cara Instalasi & Menjalankan Aplikasi

> **Keamanan:** Repositori ini **tidak memuat berkas `.env`, kata sandi basis data, maupun kunci API**. Gunakan variabel lingkungan atau salin `backend/config/env.example.php` secara lokal.

### Opsi A — Menggunakan Docker (Direkomendasikan)
```bash
# 1. Buat database PostgreSQL dan impor skema 11 tabel + data uji
psql -U postgres -c "CREATE DATABASE easyprint_db;"
psql -U postgres -d easyprint_db -f backend/database/easyprint_db.sql
psql -U postgres -d easyprint_db -f backend/database/002_data_uji.sql

# 2. Jalankan kontainer dari Docker Hub (atau build lokal dengan docker build -t easyprint .)
docker pull nyxoraa/easyprint:latest
docker run -d --name easyprint-web -p 8080:8080 \
  -e DB_HOST=host.docker.internal \
  -e DB_PORT=5432 \
  -e DB_NAME=easyprint_db \
  -e DB_USER=postgres \
  -e DB_PASS=<password_postgres_lokal> \
  nyxoraa/easyprint:latest
```
Akses aplikasi di `http://localhost:8080` dan health-check API di `http://localhost:8080/api/health`.

### Opsi B — Menjalankan Secara Lokal (PHP 8.2/8.3 + PostgreSQL 16)
```bash
# 1. Salin contoh konfigurasi environment lokal
cp backend/config/env.example.php backend/config/env.php
# Lalu sesuaikan DB_HOST, DB_PORT, DB_NAME, DB_USER, dan DB_PASS pada backend/config/env.php

# 2. Jalankan Backend REST API (Terminal 1)
php -S 127.0.0.1:8000 -t backend/public

# 3. Jalankan Frontend Web (Terminal 2)
php -S 127.0.0.1:8080 -t Frontend/public
```

---

## 6. Pengujian & Hasil Verifikasi

- **Black-Box Testing (TC-01 s.d. TC-11):** **11/11 Lulus (100%)** pasca-perbaikan `BUG-01` (batas unggah dokumen dinaikkan menjadi `10 MB` pada `.user.ini` dan `Dockerfile`).
- **Uji Performa Basis Data (`EXPLAIN ANALYZE` pada 10.048 baris):**
  - Pelacakan pesanan `Q1` (`idx_pesanan_kode`): **0,058 ms** (Index Scan, ~54× lebih cepat dibanding Seq Scan 3,142 ms).
  - Rekapitulasi omzet bulanan Owner `Q3`: **18,420 ms** (jauh di bawah target 100 ms).
- **Uji Beban Endpoint API:** 437 request berturut-turut dengan latensi rata-rata **1,133 ms** dan **0% error**.

---

## 7. Tautan Rujukan Proyek

- **Repositori GitHub (Tag Milestone 3):** https://github.com/althaafreivan/PBL_EasyPrint/tree/milestone-3
- **Docker Hub Image:** https://hub.docker.com/r/nyxoraa/easyprint
- **Workspace Notion Manajemen Proyek (M01–M15):** https://app.notion.com/p/Sistem-Informasi-Pemesanan-Manajemen-Pesanan-Percetakan-3d08e9595dc5809196c6f1619fc43ca9
