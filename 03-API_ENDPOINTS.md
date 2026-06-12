# API ENDPOINTS - Sistem Akademik SMA Negeri 2

## 🔐 BASE URL & HEADERS

```
Base URL: https://api.sma2.id/v1
Base URL (Development): http://localhost:3000/api/v1

Headers:
- Content-Type: application/json
- Authorization: Bearer {access_token}
- X-Request-ID: {uuid} (optional, for tracking)
```

---

## 🔑 1. MODUL AUTENTIKASI (Authentication)

### **POST /auth/login**
Login untuk semua role (Siswa, Guru, Admin, Orang Tua)

**Request:**
```json
{
  "identifier": "string", // NISN/NIP/Email/Username
  "password": "string",
  "remember_me": "boolean (optional)"
}
```

**Response Success (200):**
```json
{
  "success": true,
  "message": "Login berhasil",
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIs...",
    "refresh_token": "eyJhbGciOiJIUzI1NiIs...",
    "user": {
      "id": "uuid",
      "role": "siswa|guru|admin|orang_tua",
      "email": "string",
      "nama_lengkap": "string",
      "profile_picture": "url",
      "status": "active|inactive|suspended",
      "permissions": ["string"]
    },
    "expires_in": 3600, // detik
    "token_type": "Bearer"
  }
}
```

**Response Error (401):**
```json
{
  "success": false,
  "message": "Email atau password salah",
  "error_code": "INVALID_CREDENTIALS"
}
```

---

### **POST /auth/refresh**
Refresh access token menggunakan refresh token

**Request:**
```json
{
  "refresh_token": "string"
}
```

**Response Success (200):**
```json
{
  "success": true,
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIs...",
    "expires_in": 3600
  }
}
```

---

### **POST /auth/logout**
Logout dan invalidate session

**Headers:**
```
Authorization: Bearer {access_token}
```

**Response Success (200):**
```json
{
  "success": true,
  "message": "Logout berhasil"
}
```

---

### **POST /auth/forgot-password**
Request password reset

**Request:**
```json
{
  "email": "string"
}
```

**Response Success (200):**
```json
{
  "success": true,
  "message": "Link reset password telah dikirim ke email Anda"
}
```

---

### **POST /auth/reset-password**
Reset password dengan token

**Request:**
```json
{
  "reset_token": "string",
  "new_password": "string",
  "confirm_password": "string"
}
```

**Response Success (200):**
```json
{
  "success": true,
  "message": "Password berhasil diubah"
}
```

---

### **POST /auth/verify-2fa**
Verifikasi Two-Factor Authentication

**Request:**
```json
{
  "user_id": "uuid",
  "otp_code": "string"
}
```

**Response Success (200):**
```json
{
  "success": true,
  "message": "2FA berhasil diverifikasi",
  "data": {
    "access_token": "string",
    "refresh_token": "string"
  }
}
```

---

## 👥 2. MODUL USER & PROFIL

### **GET /users/me**
Dapatkan profil user yang sedang login

**Response Success (200):**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "role": "siswa",
    "email": "siswa@sma2.id",
    "phone": "081234567890",
    "status": "active",
    "profile": {
      "nama_lengkap": "Ahmad Riza",
      "nisn": "0012345678",
      "nis": "001",
      "jenis_kelamin": "L",
      "tempat_lahir": "Jakarta",
      "tanggal_lahir": "2006-05-15",
      "foto_profil": "url"
    }
  }
}
```

---

### **PUT /users/me**
Update profil user

**Request:**
```json
{
  "nama_lengkap": "string",
  "phone": "string",
  "foto_profil": "file (base64|multipart)",
  "alamat": "string"
}
```

**Response Success (200):**
```json
{
  "success": true,
  "message": "Profil berhasil diupdate",
  "data": { /* updated user object */ }
}
```

---

### **PUT /users/me/change-password**
Ubah password

**Request:**
```json
{
  "current_password": "string",
  "new_password": "string",
  "confirm_password": "string"
}
```

**Response Success (200):**
```json
{
  "success": true,
  "message": "Password berhasil diubah"
}
```

---

## 📊 3. DASHBOARD & STATISTIK

### **GET /dashboard**
Dashboard dinamis sesuai role

**Response Success (200) - untuk Siswa:**
```json
{
  "success": true,
  "data": {
    "greeting": "Selamat siang, Ahmad Riza",
    "stats": {
      "kehadiran_hari_ini": 100, // persentase
      "total_tugas_belum_dikerjakan": 3,
      "rata_rata_nilai": 85.5,
      "total_poin_pelanggaran": 5
    },
    "jadwal_hari_ini": [
      {
        "jam_ke": 1,
        "mata_pelajaran": "Matematika",
        "guru": "Budi Santoso, S.Pd",
        "ruangan": "XI-A",
        "jam_mulai": "07:00",
        "jam_selesai": "08:30"
      }
    ],
    "pengumuman_terbaru": [
      {
        "id": "uuid",
        "judul": "Ujian Tengah Semester",
        "konten": "...",
        "tgl_publish": "2024-06-10T10:30:00Z"
      }
    ],
    "tugas_deadline_dekat": [
      {
        "id": "uuid",
        "mata_pelajaran": "Bahasa Inggris",
        "judul_tugas": "Essay Writing",
        "deadline": "2024-06-15",
        "status": "Belum Dikerjakan"
      }
    ]
  }
}
```

**Response Success (200) - untuk Guru:**
```json
{
  "success": true,
  "data": {
    "greeting": "Selamat pagi, Budi Santoso",
    "stats": {
      "total_kelas": 3,
      "total_siswa": 108,
      "persentase_presensi_hari_ini": 95,
      "tugas_belum_dinilai": 12
    },
    "jadwal_hari_ini": [/* ... */],
    "kelas_mengajar": [
      {
        "kelas_id": "uuid",
        "nama_kelas": "XI-A",
        "mata_pelajaran": "Matematika",
        "jam_mulai": "07:00"
      }
    ]
  }
}
```

**Response Success (200) - untuk Admin:**
```json
{
  "success": true,
  "data": {
    "stats": {
      "total_siswa": 500,
      "total_guru": 45,
      "total_admin": 5,
      "persentase_kehadiran_hari_ini": 92,
      "pengumuman_bulan_ini": 8
    },
    "grafik_kehadiran": [/* array data untuk chart */],
    "aktivitas_sistem": [/* recent activities */]
  }
}
```

---

## 🎓 4. MODUL AKADEMIK - MANAJEMEN KELAS & MAPEL

### **GET /akademik/tahun-ajaran**
Daftar tahun ajaran (Admin only)

**Query Params:**
```
?status=aktif|draft|selesai (optional)
?page=1 (optional)
?limit=10 (optional)
```

**Response Success (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "tahun_display": "2024/2025",
      "tahun_mulai": 2024,
      "tahun_selesai": 2025,
      "tgl_mulai": "2024-07-01",
      "tgl_selesai": "2025-06-30",
      "status": "aktif",
      "created_at": "2024-06-01T10:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 5,
    "pages": 1
  }
}
```

---

### **POST /akademik/tahun-ajaran**
Buat tahun ajaran baru (Admin only)

**Request:**
```json
{
  "tahun_mulai": 2024,
  "tahun_selesai": 2025,
  "tgl_mulai": "2024-07-01",
  "tgl_selesai": "2025-06-30"
}
```

**Response Success (201):**
```json
{
  "success": true,
  "message": "Tahun ajaran berhasil dibuat",
  "data": { /* tahun ajaran object */ }
}
```

---

### **GET /akademik/kelas**
Daftar kelas (Admin & Guru)

**Query Params:**
```
?semester_id=uuid (optional)
?wali_kelas_id=uuid (optional - untuk guru)
?page=1
?limit=20
```

**Response Success (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "nama_kelas": "X-A",
      "tingkat_kelas": 10,
      "phase": "E",
      "jurusan": "Umum",
      "wali_kelas": {
        "id": "uuid",
        "nama_lengkap": "Ani Wijaya, S.Pd"
      },
      "jumlah_siswa": 36,
      "kapasitas": 40,
      "semester_id": "uuid"
    }
  ],
  "pagination": { /* ... */ }
}
```

---

### **GET /akademik/mata-pelajaran**
Daftar mata pelajaran untuk semester tertentu

**Query Params:**
```
?semester_id=uuid (required)
?kelas_id=uuid (optional)
?phase=E|F (optional)
?jenis=Umum|Peminatan|Lokal (optional)
```

**Response Success (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "kode_mapel": "MATH-001",
      "nama_mapel": "Matematika Umum",
      "jenis_mapel": "Umum",
      "phase": "E",
      "tingkat_kelas": 10,
      "jumlah_jam_pelajaran": 4,
      "kkm": 70,
      "bobot_formatif": 30,
      "bobot_sumatif": 60,
      "bobot_proyek_p5": 10
    }
  ]
}
```

---

## 📋 5. MODUL PRESENSI - ABSENSI SISWA

### **GET /presensi/kelas**
Halaman presensi untuk satu kelas (Guru only)

**Query Params:**
```
?kelas_id=uuid (required)
?tanggal=2024-06-12 (required)
?jam_ke=1 (optional - if null, show all)
```

**Response Success (200):**
```json
{
  "success": true,
  "data": {
    "kelas_id": "uuid",
    "nama_kelas": "XI-A",
    "mata_pelajaran": "Matematika",
    "guru": "Budi Santoso",
    "tanggal": "2024-06-12",
    "jam_ke": 1,
    "jam_mulai": "07:00",
    "jam_selesai": "08:30",
    "siswa": [
      {
        "siswa_id": "uuid",
        "urutan_absensi": 1,
        "nis": "001",
        "nama_siswa": "Ahmad Riza",
        "status_presensi": 1, // 0=Alfa, 1=Hadir, 2=Izin, 3=Sakit
        "status_text": "Hadir",
        "catatan": ""
      },
      {
        "siswa_id": "uuid",
        "urutan_absensi": 2,
        "nis": "002",
        "nama_siswa": "Budi Santoso",
        "status_presensi": 3,
        "status_text": "Sakit",
        "catatan": "Demam"
      }
    ]
  }
}
```

---

### **POST /presensi/input**
Input/Update presensi untuk satu jam pelajaran (Guru only)

**Request:**
```json
{
  "kelas_id": "uuid",
  "jadwal_pelajaran_id": "uuid",
  "tanggal_presensi": "2024-06-12",
  "jam_ke": 1,
  "presensi": [
    {
      "siswa_id": "uuid",
      "status": 1, // 0-4
      "catatan": "string (optional)"
    }
  ]
}
```

**Response Success (201):**
```json
{
  "success": true,
  "message": "Presensi berhasil disimpan",
  "data": {
    "total_hadir": 34,
    "total_izin": 1,
    "total_sakit": 1,
    "total_alfa": 0,
    "persentase_kehadiran": 94.4
  }
}
```

---

### **GET /presensi/laporan-siswa**
Laporan presensi individu siswa (Siswa & Orang Tua bisa akses sendiri, Admin/Guru lihat semua)

**Query Params:**
```
?siswa_id=uuid (required for admin/guru, auto for siswa/orang tua)
?semester_id=uuid (required)
?bulan=6 (optional)
?tahun=2024 (optional)
```

**Response Success (200):**
```json
{
  "success": true,
  "data": {
    "siswa": {
      "nisn": "0012345678",
      "nama": "Ahmad Riza",
      "kelas": "XI-A"
    },
    "semester": "Ganjil 2024/2025",
    "ringkasan": {
      "total_hari_belajar": 180,
      "total_hadir": 170,
      "total_izin": 5,
      "total_sakit": 3,
      "total_alfa": 2,
      "persentase_kehadiran": 94.4
    },
    "detail_bulanan": [
      {
        "bulan": "Juni 2024",
        "hadir": 20,
        "izin": 1,
        "sakit": 1,
        "alfa": 0,
        "persentase": 95.2
      }
    ]
  }
}
```

---

## 📝 6. MODUL PENILAIAN - INPUT & LIHAT NILAI

### **POST /nilai/input**
Input nilai untuk siswa (Guru only)

**Request:**
```json
{
  "siswa_id": "uuid",
  "mata_pelajaran_id": "uuid",
  "semester_id": "uuid",
  "nilai_formatif": 85.5,
  "nilai_sumatif": 88.0,
  "nilai_proyek_p5": 92.0,
  "catatan_guru": "Sangat baik dalam hal penalaran"
}
```

**Response Success (201):**
```json
{
  "success": true,
  "message": "Nilai berhasil diinput",
  "data": {
    "id": "uuid",
    "siswa_id": "uuid",
    "mata_pelajaran": "Matematika",
    "nilai_formatif": 85.5,
    "nilai_sumatif": 88.0,
    "nilai_proyek_p5": 92.0,
    "nilai_akhir": 88.15,
    "predikat": "A",
    "keterangan": "Tuntas"
  }
}
```

---

### **GET /nilai/siswa**
Lihat nilai siswa (Siswa bisa lihat sendiri, Orang Tua lihat anak, Admin/Guru lihat semua)

**Query Params:**
```
?siswa_id=uuid (required for admin/guru)
?semester_id=uuid (required)
```

**Response Success (200):**
```json
{
  "success": true,
  "data": {
    "siswa": {
      "nisn": "0012345678",
      "nama": "Ahmad Riza",
      "kelas": "XI-A"
    },
    "semester": "Ganjil 2024/2025",
    "nilai": [
      {
        "id": "uuid",
        "mata_pelajaran": "Matematika",
        "guru": "Budi Santoso",
        "kkm": 70,
        "nilai_formatif": 85.5,
        "nilai_sumatif": 88.0,
        "nilai_proyek_p5": 92.0,
        "nilai_akhir": 88.15,
        "predikat": "A",
        "keterangan": "Tuntas",
        "catatan_guru": "..."
      }
    ],
    "ringkasan": {
      "rata_rata_nilai": 86.2,
      "jumlah_tuntas": 10,
      "jumlah_belum_tuntas": 0
    }
  }
}
```

---

### **GET /nilai/grafik-perkembangan**
Grafik perkembangan nilai (Siswa & Orang Tua)

**Query Params:**
```
?siswa_id=uuid (optional - auto untuk siswa, default untuk orang tua)
?mata_pelajaran_id=uuid (optional - jika kosong, show all)
```

**Response Success (200):**
```json
{
  "success": true,
  "data": {
    "labels": ["Semester 1", "Semester 2"],
    "datasets": [
      {
        "label": "Matematika",
        "data": [85.5, 88.15],
        "borderColor": "#FF6384"
      }
    ]
  }
}
```

---

## 📄 7. MODUL E-LEARNING - MATERI & TUGAS

### **POST /e-learning/materi/upload**
Upload materi pelajaran (Guru only)

**Request (Multipart):**
```
mata_pelajaran_id: uuid
judul_materi: string
deskripsi: string (optional)
tipe_materi: enum (PDF|PowerPoint|Video|Link|Dokumen)
file: file (binary)
link_eksternal: string (if tipe=Video/Link)
urutan: integer (optional)
```

**Response Success (201):**
```json
{
  "success": true,
  "message": "Materi berhasil diupload",
  "data": {
    "id": "uuid",
    "judul_materi": "Bab 1: Fungsi Kuadrat",
    "file_path": "s3://sma2/materi/...",
    "tipe_materi": "PDF",
    "status": "publish",
    "created_at": "2024-06-12T10:00:00Z"
  }
}
```

---

### **GET /e-learning/materi**
Daftar materi pelajaran (Guru & Siswa)

**Query Params:**
```
?mata_pelajaran_id=uuid (required)
?urutan=asc|desc (optional)
```

**Response Success (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "judul_materi": "Bab 1: Fungsi Kuadrat",
      "deskripsi": "...",
      "tipe_materi": "PDF",
      "file_path": "s3://sma2/materi/...",
      "guru": {
        "nama": "Budi Santoso",
        "email": "budi@sma2.id"
      },
      "urutan": 1,
      "created_at": "2024-06-12T10:00:00Z"
    }
  ]
}
```

---

### **POST /e-learning/tugas/buat**
Buat tugas baru (Guru only)

**Request:**
```json
{
  "jadwal_pelajaran_id": "uuid",
  "judul_tugas": "Essay: Pengaruh Fungsi Kuadrat dalam Kehidupan",
  "deskripsi": "Tulislah essay...",
  "tipe_tugas": "Individu|Kelompok",
  "format_tugas": "Text|File|Link",
  "deadline": "2024-06-20",
  "waktu_deadline": "23:59",
  "nilai_maksimal": 100,
  "file_template": "s3://sma2/templates/..." (optional),
  "catatan_guru": "..."
}
```

**Response Success (201):**
```json
{
  "success": true,
  "message": "Tugas berhasil dibuat",
  "data": {
    "id": "uuid",
    "judul_tugas": "Essay: Pengaruh Fungsi Kuadrat dalam Kehidupan",
    "deadline": "2024-06-20T23:59:00Z",
    "status": "publish"
  }
}
```

---

### **POST /e-learning/tugas/:id/kumpul**
Kumpulkan tugas (Siswa only)

**Request (Multipart or JSON):**
```json
{
  "file_submission": "file (binary) atau base64",
  "link_submission": "string (optional - jika format_tugas=Link)"
}
```

**Response Success (201):**
```json
{
  "success": true,
  "message": "Tugas berhasil dikumpulkan",
  "data": {
    "id": "uuid",
    "tugas_id": "uuid",
    "siswa_id": "uuid",
    "waktu_kumpul": "2024-06-15T10:30:00Z",
    "status": "Tepat Waktu"
  }
}
```

---

### **GET /e-learning/tugas-saya**
Daftar tugas untuk siswa (Siswa only)

**Query Params:**
```
?status=Belum|Tepat Waktu|Terlambat (optional)
?page=1
```

**Response Success (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "mata_pelajaran": "Matematika",
      "guru": "Budi Santoso",
      "judul_tugas": "Essay: Fungsi Kuadrat",
      "deadline": "2024-06-20",
      "sisa_hari": 3,
      "status_pengumpulan": "Belum", // atau "Tepat Waktu" / "Terlambat"
      "waktu_kumpul": null,
      "nilai": null
    }
  ]
}
```

---

### **GET /e-learning/tugas/:id/pengumpulan**
Daftar pengumpulan tugas (Guru only)

**Query Params:**
```
?tugas_id=uuid (required)
?status_review=Belum Dinilai|Dinilai (optional)
?page=1
```

**Response Success (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "siswa": {
        "nis": "001",
        "nama": "Ahmad Riza"
      },
      "file_path": "s3://sma2/submissions/...",
      "waktu_kumpul": "2024-06-15T10:30:00Z",
      "status": "Tepat Waktu",
      "status_review": "Belum Dinilai",
      "nilai": null,
      "catatan_guru": null
    }
  ]
}
```

---

### **POST /e-learning/tugas/:id/nilai**
Nilai pengumpulan tugas (Guru only)

**Request:**
```json
{
  "pengumpulan_id": "uuid",
  "nilai": 85,
  "catatan_guru": "Bagus! Tinggal perlu disempurna bagian analisis."
}
```

**Response Success (200):**
```json
{
  "success": true,
  "message": "Nilai berhasil disimpan"
}
```

---

## 🎯 8. MODUL BIMBINGAN KONSELING (BK)

### **POST /bk/poin-input**
Input catatan pelanggaran/prestasi (Guru BK & Wali Kelas only)

**Request:**
```json
{
  "siswa_id": "uuid",
  "tipe_catatan": "Pelanggaran|Prestasi",
  "kategori": "Datang Terlambat|Seragam|Kejuaraan|dll",
  "poin": 5,
  "deskripsi": "Siswa datang terlambat selama 3 hari berturut-turut",
  "bukti_file": "file (optional)",
  "tindak_lanjut": "Dipanggil orang tua"
}
```

**Response Success (201):**
```json
{
  "success": true,
  "message": "Catatan BK berhasil dicatat",
  "data": {
    "id": "uuid",
    "siswa": "Ahmad Riza",
    "tipe_catatan": "Pelanggaran",
    "poin": 5,
    "tgl_input": "2024-06-12"
  }
}
```

---

### **GET /bk/laporan-siswa**
Laporan poin BK siswa (Siswa & Orang Tua bisa lihat sendiri, Admin/Guru lihat semua)

**Query Params:**
```
?siswa_id=uuid (required for admin/guru, auto untuk siswa/orang tua)
?semester_id=uuid (optional)
```

**Response Success (200):**
```json
{
  "success": true,
  "data": {
    "siswa": {
      "nisn": "0012345678",
      "nama": "Ahmad Riza",
      "kelas": "XI-A"
    },
    "ringkasan": {
      "total_poin_pelanggaran": 15,
      "total_poin_prestasi": 20,
      "saldo_poin": 5,
      "status_kedisiplinan": "Baik"
    },
    "catatan": [
      {
        "id": "uuid",
        "tipe_catatan": "Pelanggaran",
        "kategori": "Datang Terlambat",
        "poin": 5,
        "deskripsi": "...",
        "tgl_input": "2024-06-01",
        "guru_bk": "Siti Nurhaliza"
      }
    ]
  }
}
```

---

## 🎓 9. MODUL RAPOR DIGITAL

### **GET /rapor/semester**
Lihat rapor (Siswa & Orang Tua akses sendiri, Admin/Guru lihat semua)

**Query Params:**
```
?siswa_id=uuid (required for admin/guru)
?semester_id=uuid (required)
```

**Response Success (200):**
```json
{
  "success": true,
  "data": {
    "siswa": {
      "nisn": "0012345678",
      "nama": "Ahmad Riza",
      "kelas": "XI-A"
    },
    "semester": "Ganjil 2024/2025",
    "akademik": {
      "rata_rata_nilai": 86.2,
      "jumlah_tuntas": 10,
      "jumlah_belum_tuntas": 0,
      "predikat_keseluruhan": "A"
    },
    "non_akademik": {
      "poin_pelanggaran": 5,
      "poin_prestasi": 10,
      "prestasi_tertulis": "Juara 1 Lomba Cerdas Cermat"
    },
    "catatan_wali_kelas": "Ahmad adalah siswa yang rajin dan aktif dalam kegiatan sekolah...",
    "status_naik_kelas": "Naik",
    "file_rapor_path": "s3://sma2/rapor/...",
    "tgl_generate": "2024-12-10T10:00:00Z",
    "tgl_tanda_tangan": "2024-12-10T14:00:00Z"
  }
}
```

---

### **GET /rapor/download/:id**
Download rapor dalam format PDF (Siswa & Orang Tua akses sendiri, Admin/Guru lihat semua)

**Response Success (200):**
```
File download (application/pdf)
```

---

### **POST /rapor/generate**
Generate rapor untuk satu siswa/semester (Admin & Guru BK only - automated usually)

**Request:**
```json
{
  "siswa_id": "uuid",
  "semester_id": "uuid",
  "catatan_wali_kelas": "string (optional)"
}
```

**Response Success (201):**
```json
{
  "success": true,
  "message": "Rapor berhasil di-generate",
  "data": {
    "rapor_id": "uuid",
    "file_path": "s3://sma2/rapor/...",
    "status": "ready_for_sign"
  }
}
```

---

## 🎭 10. MODUL EKSTRAKURIKULER

### **GET /ekstrakurikuler**
Daftar ekstrakurikuler (All roles)

**Query Params:**
```
?semester_id=uuid (required)
?jenis=Olahraga|Seni|Akademik|Sosial (optional)
```

**Response Success (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "nama_ekskul": "Basket",
      "deskripsi": "Kegiatan bermain basket dan latihan...",
      "jenis_ekskul": "Olahraga",
      "pembina": {
        "nama": "Ahmad Zaenudin",
        "email": "ahmad@sma2.id"
      },
      "hari_pelaksanaan": "Selasa",
      "jam_mulai": "15:00",
      "jam_selesai": "17:00",
      "kapasitas": 30,
      "pendaftar_saat_ini": 25,
      "status": "aktif"
    }
  ]
}
```

---

### **POST /ekstrakurikuler/:id/daftar**
Daftar ekstrakurikuler (Siswa only)

**Request:**
```json
{
  "ekstrakurikuler_id": "uuid"
}
```

**Response Success (201):**
```json
{
  "success": true,
  "message": "Pendaftaran ekstrakurikuler berhasil",
  "data": {
    "id": "uuid",
    "ekstrakurikuler": "Basket",
    "status": "Pending"
  }
}
```

---

### **GET /ekstrakurikuler-saya**
Daftar ekstrakurikuler yang diikuti siswa (Siswa only)

**Response Success (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "nama_ekskul": "Basket",
      "pembina": "Ahmad Zaenudin",
      "status": "Diterima",
      "tgl_daftar": "2024-06-01"
    }
  ]
}
```

---

## 📢 11. MODUL PENGUMUMAN & KOMUNIKASI

### **POST /pengumuman/buat**
Buat pengumuman (Admin & Guru only)

**Request:**
```json
{
  "judul": "Pengumuman Ujian Tengah Semester",
  "konten": "Ujian akan dilaksanakan pada...",
  "target_audience": "Semua|Admin|Guru|Siswa|OrangTua",
  "file_lampiran": "file (optional)",
  "tgl_berakhir": "2024-06-20T23:59:00Z",
  "status": "draft|published"
}
```

**Response Success (201):**
```json
{
  "success": true,
  "message": "Pengumuman berhasil dibuat",
  "data": {
    "id": "uuid",
    "judul": "Pengumuman Ujian Tengah Semester",
    "status": "published"
  }
}
```

---

### **GET /pengumuman**
Daftar pengumuman (All roles - sesuai target audience)

**Query Params:**
```
?page=1
?limit=10
?search=keyword (optional)
```

**Response Success (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "judul": "Pengumuman Ujian Tengah Semester",
      "konten": "...",
      "author": {
        "nama": "Kepala Sekolah",
        "jabatan": "Kepala Sekolah"
      },
      "tgl_publish": "2024-06-10T10:00:00Z",
      "tgl_berakhir": "2024-06-20T23:59:00Z"
    }
  ]
}
```

---

## 📊 12. MODUL ADMIN - MANAJEMEN USER

### **POST /admin/siswa/import**
Import data siswa via Excel (Admin only)

**Request (Multipart):**
```
file: file (.xlsx, .xls, .csv)
```

**Response Success (200):**
```json
{
  "success": true,
  "message": "Import berhasil",
  "data": {
    "total_terima": 450,
    "total_tolak": 5,
    "error_detail": [
      {
        "baris": 3,
        "error": "NISN sudah terdaftar"
      }
    ]
  }
}
```

---

### **POST /admin/guru/import**
Import data guru via Excel (Admin only)

**Request & Response:** Similar to import siswa

---

### **GET /admin/user**
Daftar user dengan filter (Admin only)

**Query Params:**
```
?role=siswa|guru|admin|orang_tua (optional)
?status=active|inactive|suspended (optional)
?search=keyword (optional)
?page=1
?limit=20
```

**Response Success (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "nama": "Ahmad Riza",
      "email": "ahmad@sma2.id",
      "role": "siswa",
      "status": "active",
      "created_at": "2024-06-01"
    }
  ],
  "pagination": { /* ... */ }
}
```

---

### **POST /admin/user/deactivate/:id**
Deaktifkan user (Admin only)

**Response Success (200):**
```json
{
  "success": true,
  "message": "User berhasil dinonaktifkan"
}
```

---

### **GET /admin/audit-log**
Laporan audit (Admin only)

**Query Params:**
```
?user_id=uuid (optional)
?action=LOGIN|CREATE|UPDATE|DELETE (optional)
?start_date=2024-06-01 (optional)
?end_date=2024-06-30 (optional)
?page=1
```

**Response Success (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "user": "Budi Santoso",
      "action": "CREATE",
      "entity_type": "nilai",
      "entity_id": "uuid",
      "ip_address": "192.168.1.1",
      "status": "success",
      "created_at": "2024-06-12T10:30:00Z"
    }
  ]
}
```

---

## ✅ ERROR RESPONSES (Standard Format)

```json
{
  "success": false,
  "message": "Deskripsi error",
  "error_code": "ERROR_CODE",
  "data": null,
  "timestamp": "2024-06-12T10:30:00Z"
}
```

**Common Error Codes:**
- `INVALID_CREDENTIALS` (401)
- `UNAUTHORIZED` (403)
- `NOT_FOUND` (404)
- `VALIDATION_ERROR` (422)
- `SERVER_ERROR` (500)
- `RATE_LIMITED` (429)

---

Dokumen selanjutnya: **PROJECT_STRUCTURE.md** → Struktur folder project
