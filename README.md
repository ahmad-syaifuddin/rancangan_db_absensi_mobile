# Absensi Cerdas SMAN 3 Banjarmasin (Backend API)

## 📌 Project Overview
Sistem absensi berbasis Mobile (Flutter) dan Web API (Laravel) yang menggunakan validasi Geolocation dan Face Capture. Sistem ini dirancang untuk mencatat kehadiran siswa, menghitung keterlambatan otomatis, dan menghasilkan laporan akademik standar sekolah.

## 🛠 Tech Stack
- **Backend Framework:** Laravel 10
- **Database:** MySQL
- **PDF Generator:** `barryvdh/laravel-dompdf`
- **Excel Generator:** `maatwebsite/excel`
- **Authentication:** Laravel Sanctum (Token Based)

---

## 🗄 Database Schema (Rancangan Database)

### 1. Table: `school_settings`
*Digunakan untuk menyimpan konfigurasi dinamis jam masuk dan lokasi pusat sekolah.*

| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | BigInt | Primary Key |
| `office_lat` | Decimal(10,8) | Koordinat Latitude Sekolah |
| `office_lng` | Decimal(11,8) | Koordinat Longitude Sekolah |
| `radius_km` | Decimal(5,2) | Toleransi jarak (e.g., 0.05 untuk 50m) |
| `start_time` | Time | Jam Masuk (e.g., 07:30:00) |
| `end_time` | Time | Jam Pulang (e.g., 15:00:00) |

### 2. Table: `classes`
*Master data kelas.*

| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | BigInt | Primary Key |
| `name` | String | Nama Kelas (e.g., "XII MIPA 1") |
| `slug` | String | URL Friendly name |

### 3. Table: `users`
*Menampung data Siswa, Guru, dan Admin.*

| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | BigInt | Primary Key |
| `name` | String | Nama Lengkap |
| `email` | String | Unique (Credential Login) |
| `password` | String | Hash |
| `role` | Enum | `'admin'`, `'guru'`, `'siswa'` |
| `nisn_nip` | String | Nomor Induk (Unique) |
| `class_id` | BigInt | FK ke `classes.id` (Nullable untuk Guru) |
| `avatar` | String | Path Foto Profil (Nullable) |

### 4. Table: `attendances`
*Tabel transaksi utama pencatatan kehadiran.*

| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | BigInt | Primary Key |
| `user_id` | BigInt | FK ke `users.id` |
| `date` | Date | **Indexed** (Penting untuk filter laporan) |
| `check_in_time` | Time | Waktu server menerima data |
| `lat_in` | Decimal | Koordinat HP Siswa |
| `long_in` | Decimal | Koordinat HP Siswa |
| `photo_in` | String | Path foto bukti kehadiran |
| `status` | Enum | `'H'` (Hadir), `'I'` (Izin), `'S'` (Sakit), `'A'` (Alpa) |
| `is_late` | Boolean | `true` jika `check_in_time` > `school_settings.start_time` |
| `late_duration` | Integer | Durasi telat dalam menit (e.g., 15) |
| `notes` | Text | Keterangan untuk Izin/Sakit |
| `attachment` | String | Path foto surat dokter (Khusus I/S) |

---

## 🧠 Business Logic Notes

1.  **Late Detection Logic (Backend):**
    Saat API Absen dipanggil, sistem akan membandingkan `jam_sekarang` dengan `school_settings.start_time`.
    - Jika `jam_sekarang > jam_masuk`: Set `is_late = true` dan hitung selisih menitnya.
    - Simpan ke DB.

2.  **Report Generation:**
    Semua logic PDF dilakukan di Backend. Client (Flutter) hanya mengirim request dengan parameter tanggal, dan menerima file stream/download link.

---

## 🔗 Rencana API Endpoints (Core)

- `POST /api/login` : Login user
- `GET /api/user` : Get user profile (include class info)
- `POST /api/attendance` : Submit absensi (Upload Foto + Lokasi)
- `GET /api/attendance/history` : List riwayat absensi user login
- `POST /api/attendance/permit` : Submit Izin/Sakit (Upload Surat)
- `GET /api/report/download` : Endpoint download PDF (Khusus Guru)
