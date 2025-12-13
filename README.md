# 📘 Absensi Cerdas SMAN 3 Banjarmasin (Backend API)

## 📌 Project Overview
Sistem Absensi Cerdas berbasis **Mobile Application (Flutter)** dan **Backend API (Laravel)** yang menerapkan validasi **Geolocation (Geofencing)** dan **Face Capture** untuk mencatat kehadiran siswa.

Aplikasi ini menggunakan konsep **Role-Based Access Control (RBAC)**, di mana **satu aplikasi mobile** digunakan oleh **siswa dan guru** dengan tampilan serta hak akses yang berbeda.  
Backend berfungsi **murni sebagai penyedia API**, tanpa admin panel web.

Fokus sistem adalah **absensi masuk (check-in)** untuk menjaga konsistensi dan kesederhanaan data.

---

## 🛠 Tech Stack
- **Backend Framework:** Laravel 11  
- **Database:** MySQL  
- **Authentication:** Laravel Sanctum (Token Based)  
- **PDF Generator:** `barryvdh/laravel-dompdf`  
- **Excel Generator:** `maatwebsite/excel`  

---

## 🗄 Database Schema (Rancangan Database)

### 1. Table: `pengaturan_sekolah`
*Menyimpan konfigurasi global sistem absensi yang dikelola oleh Guru (Operator).*

| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | BigInt | Primary Key |
| `latitude_kantor` | Decimal(10,8) | Koordinat Latitude Sekolah |
| `longitude_kantor` | Decimal(11,8) | Koordinat Longitude Sekolah |
| `radius_km` | Decimal(5,2) | Radius absensi (contoh: 0.05 = 50 meter) |
| `jam_masuk` | Time | Batas waktu masuk (contoh: 07:30:00) |

---

### 2. Table: `hari_libur`
*Digunakan untuk menentukan tanggal libur nasional/sekolah.*

| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | BigInt | Primary Key |
| `tanggal` | Date | Unique |
| `keterangan` | String | Deskripsi hari libur |

📌 *Jika tanggal terdapat pada tabel ini, maka absensi tidak diwajibkan.*

---

### 3. Table: `kelas`
*Master data kelas siswa.*

| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | BigInt | Primary Key |
| `nama_kelas` | String | Nama kelas (contoh: XII MIPA 1) |
| `slug` | String | Identifier URL-friendly |

---

### 4. Table: `pengguna`
*Menyimpan data akun siswa dan guru.*

| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | BigInt | Primary Key |
| `nama` | String | Nama lengkap |
| `email` | String | Unique |
| `password` | String | Hash |
| `role` | Enum | `'guru'`, `'siswa'` |
| `nisn_nip` | String | Nomor Induk (Unique) NIP untuk guru NISN untuk siswa login |
| `kelas_id` | BigInt | FK ke `kelas.id` (Nullable untuk Guru) |
| `foto_profil` | String | Path foto profil (Nullable) |

---

### 5. Table: `absensi`
*Tabel transaksi utama pencatatan kehadiran siswa.*

| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | BigInt | Primary Key |
| `pengguna_id` | BigInt | FK ke `pengguna.id` |
| `tanggal` | Date | Indexed |
| `jam_masuk` | Time | Waktu absensi |
| `latitude_masuk` | Decimal | Lokasi siswa |
| `longitude_masuk` | Decimal | Lokasi siswa |
| `foto_masuk` | String | Path foto bukti kehadiran |
| `status` | Enum | Hadir/Izin/Sakit/Alpa |
| `terlambat` | Boolean | Status telat |
| `menit_keterlambatan` | Integer | Durasi keterlambatan (menit) |
| `catatan` | Text | Keterangan izin/sakit |
| `bukti_izin` | String | Path foto surat izin/sakit |

---

## 🔗 Core API Endpoints
- `POST /api/login`
- `GET /api/me`
- `POST /api/absensi`
- `GET /api/absensi/riwayat`
- `POST /api/absensi/izin`
- `GET /api/laporan/pdf`
