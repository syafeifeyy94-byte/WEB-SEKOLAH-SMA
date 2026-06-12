# SKEMA DATABASE & ERD - Sistem Akademik SMA Negeri 2

## 📊 Entity Relationship Diagram (ERD) - Text Format

```
┌─────────────────────────────────────────────────────────────────────┐
│                        CORE ENTITIES                                │
├─────────────────────────────────────────────────────────────────────┤

                            ┌──────────────┐
                            │    USERS     │
                            ├──────────────┤
                            │ id (PK)      │
                            │ role         │◄────────────┐
                            │ email        │             │
                            │ password     │             │
                            │ status       │             │
                            │ created_at   │             │
                            └──────┬───────┘             │
                                   │                     │
                   ┌───────────────┼───────────────┐    │
                   │               │               │    │
            ┌──────▼─────┐  ┌──────▼─────┐  ┌────▼────┐│
            │   SISWA    │  │    GURU    │  │ ADMIN   ││
            ├────────────┤  ├────────────┤  ├─────────┤│
            │ user_id(FK)│  │ user_id(FK)│  │user_id()││
            │ nisn(unique)   │ nip(unique)   │nip      ││
            │ nis        │  │ nuptk      │  │        ││
            │ nama       │  │ nama       │  │nama     ││
            │ jk         │  │ jk         │  │        ││
            │ tempat_lhr │  │ spesialisasi  │       ││
            │ tgl_lhr    │  │ status     │  │        ││
            │ alamat     │  │ tgl_mulai  │  │        ││
            │ no_hp      │  │ gelar      │  │        ││
            │ orang_tua_id  │ created_at │  │        ││
            │ created_at │  │            │  │        ││
            └────────────┘  └────────────┘  └────────┘│
                   │                                    │
                   │ (1:N)                              │
                   │                                    │
            ┌──────▼──────────────────────┐            │
            │   ORANG_TUA                  │            │
            ├──────────────────────────────┤            │
            │ id (PK)                      │            │
            │ user_id (FK) [nullable]      │◄───────────┘
            │ nama_ayah / nama_ibu         │
            │ no_hp_ayah / no_hp_ibu       │
            │ pekerjaan_ayah / pekerjaan   │
            │ email                        │
            │ alamat                       │
            │ created_at                   │
            └──────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                   ACADEMIC STRUCTURE                                │
├─────────────────────────────────────────────────────────────────────┤

    ┌──────────────────┐         ┌──────────────────┐
    │  TAHUN_AJARAN    │         │   SEMESTER       │
    ├──────────────────┤         ├──────────────────┤
    │ id (PK)          │◄─(1:N)─►│ id (PK)          │
    │ tahun_mulai      │         │ tahun_ajaran_id  │
    │ tahun_selesai    │         │ no_semester      │
    │ status (Aktif)   │         │ tgl_mulai        │
    │ created_at       │         │ tgl_selesai      │
    └──────────────────┘         │ status           │
                                 └────────┬─────────┘
                                          │
                    ┌─────────────────────┼─────────────────────┐
                    │ (1:N)               │ (1:N)               │
                    │                     │                     │
            ┌───────▼────────┐   ┌────────▼───────┐   ┌────────▼───────┐
            │   KELAS        │   │  MATA_PELAJARAN│   │ JADWAL_PELAJARAN
            ├────────────────┤   ├────────────────┤   ├─────────────────┤
            │ id (PK)        │   │ id (PK)        │   │ id (PK)         │
            │ semester_id(FK)│   │ semester_id(FK)│   │ kelas_id (FK)   │
            │ nama_kelas     │◄──┤ nama_mapel     │   │ mapel_id (FK)   │
            │ phase (E/F)    │(1:N)│ jenis         │   │ guru_id (FK)    │
            │ wali_kelas_id  │   │ (Umum/Pilihan) │   │ hari_pelajaran  │
            │(FK-GURU)[NULL] │   │ kkm            │   │ jam_mulai       │
            │ kapasitas      │   │ bobot_formatif │   │ jam_selesai     │
            │ created_at     │   │ bobot_sumatif  │   │ ruangan         │
            └────────────────┘   │ bobot_proyek   │   │ created_at      │
                    ▲             │ created_at     │   └─────────────────┘
                    │             └────────────────┘
                    │ (1:N)
                    │
            ┌───────┴──────────┐
            │   KELAS_SISWA    │
            ├──────────────────┤
            │ id (PK)          │
            │ kelas_id (FK)    │
            │ siswa_id (FK)    │
            │ tgl_masuk        │
            │ tgl_keluar       │
            │ status (Aktif)   │
            │ created_at       │
            └──────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                   ACADEMIC PROCESS                                  │
├─────────────────────────────────────────────────────────────────────┤

    ┌──────────────────┐
    │    PRESENSI      │
    ├──────────────────┤
    │ id (PK)          │
    │ siswa_id (FK)    │◄───────────────┐
    │ jadwal_id (FK)   │ (1:N)          │
    │ tgl_presensi     │                │
    │ status           │ (Hadir/Izin/   │
    │ (0=Alfa,         │  Sakit/Pulang) │
    │  1=Hadir,        │                │
    │  2=Izin,         │           ┌────┴──────────────┐
    │  3=Sakit)        │           │                   │
    │ catatan          │     ┌─────▼──────┐    ┌──────▼────────┐
    │ created_at       │     │ TUGAS       │    │ PENGUMPULAN   │
    └──────────────────┘     ├────────────┤    │ TUGAS         │
                             │ id (PK)    │    ├───────────────┤
                             │ mapel_id   │◄───│ id (PK)       │
                             │(FK)        │(1:N)│ tugas_id (FK) │
                             │ guru_id    │    │ siswa_id (FK) │
                             │(FK)        │    │ file_path     │
                             │ judul      │    │ tgl_kumpul    │
                             │ deskripsi  │    │ status        │
                             │ deadline   │    │ (Belum/Tepat  │
                             │ tipe       │    │  /Terlambat)  │
                             │ (Quiz/    │    │ nilai         │
                             │  Essay)   │    │ catatan_guru  │
                             │ file_path │    │ created_at    │
                             │ created_at│    └───────────────┘
                             └────────────┘

    ┌──────────────────┐         ┌─────────────────────┐
    │   NILAI          │         │  RAPOR_SISWA        │
    ├──────────────────┤         ├─────────────────────┤
    │ id (PK)          │         │ id (PK)             │
    │ siswa_id (FK)    │◄─(1:N)─►│ siswa_id (FK)       │
    │ mapel_id (FK)    │         │ semester_id (FK)    │
    │ semester_id (FK) │         │ tgl_generate        │
    │ nilai_formatif   │         │ rata_rata_nilai     │
    │ nilai_sumatif    │         │ catatan_wali_kelas  │
    │ nilai_proyek_p5  │         │ status_naik_kelas   │
    │ nilai_akhir      │         │ file_path (PDF)     │
    │ created_at       │         │ created_at          │
    └──────────────────┘         └─────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│              BEHAVIORAL & EXTRACURRICULAR                           │
├─────────────────────────────────────────────────────────────────────┤

    ┌──────────────────┐         ┌─────────────────────┐
    │   POIN_BK        │         │ EKSTRAKURIKULER     │
    ├──────────────────┤         ├─────────────────────┤
    │ id (PK)          │         │ id (PK)             │
    │ siswa_id (FK)    │◄─(1:N)─►│ semester_id (FK)    │
    │ tipe             │         │ nama_ekskul         │
    │ (Pelanggaran/    │         │ pembina_id (FK)     │
    │  Prestasi)       │         │ deskripsi           │
    │ poin             │         │ kapasitas           │
    │ catatan          │         │ status              │
    │ guru_bk_id (FK)  │         │ created_at          │
    │ tgl_input        │         └─────────────────────┘
    │ created_at       │                │
    └──────────────────┘                │ (1:N)
                                        │
                        ┌───────────────┼───────────────┐
                        │               │               │
                    ┌───▼──────┐    ┌──▼─────────┐
                    │PENDAFTARAN│    │ PRESENSI   │
                    │EKSKUL     │    │ EKSKUL     │
                    ├───────────┤    ├────────────┤
                    │ id (PK)   │    │ id (PK)    │
                    │ekskul_id  │    │ekskul_id   │
                    │(FK)       │    │(FK)        │
                    │siswa_id   │    │siswa_id    │
                    │(FK)       │    │(FK)        │
                    │status     │    │tgl_presensi│
                    │tgl_daftar │    │status      │
                    │created_at │    │created_at  │
                    └───────────┘    └────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                      COMMUNICATION                                  │
├─────────────────────────────────────────────────────────────────────┤

    ┌──────────────────┐         ┌─────────────────────┐
    │  PENGUMUMAN      │         │ PENGUMUMAN_TARGET   │
    ├──────────────────┤         ├─────────────────────┤
    │ id (PK)          │◄─(1:N)─►│ id (PK)             │
    │ judul            │         │ pengumuman_id (FK)  │
    │ konten           │         │ target_role         │
    │ author_id (FK)   │         │ read_at             │
    │ target_audience  │         │ created_at          │
    │(Admin/Guru/      │         └─────────────────────┘
    │ Siswa/OrangTua)  │
    │ file_attachment  │         ┌─────────────────────┐
    │ tgl_publish      │         │ MATERI_PELAJARAN    │
    │ tgl_berlaku      │         ├─────────────────────┤
    │ created_at       │         │ id (PK)             │
    └──────────────────┘         │ mapel_id (FK)       │
                                 │ guru_id (FK)        │
                                 │ judul               │
                                 │ file_path           │
                                 │ tipe_file           │
                                 │ (PDF/PPT/Video)     │
                                 │ url_video           │
                                 │ created_at          │
                                 └─────────────────────┘
```

---

## 📋 STRUKTUR TABEL DETAIL

### **1. USERS** (Tabel Master Pengguna)
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    role ENUM('admin', 'guru', 'siswa', 'orang_tua') NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL, -- bcrypt hash
    phone VARCHAR(20),
    status ENUM('active', 'inactive', 'suspended') DEFAULT 'active',
    last_login TIMESTAMP,
    login_attempt INT DEFAULT 0,
    locked_until TIMESTAMP,
    two_factor_enabled BOOLEAN DEFAULT false,
    two_factor_secret VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP, -- Soft delete
    
    INDEX idx_role_status (role, status),
    INDEX idx_email (email),
    INDEX idx_created_at (created_at)
);
```

### **2. SISWA** (Data Siswa)
```sql
CREATE TABLE siswa (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID UNIQUE NOT NULL REFERENCES users(id),
    nisn VARCHAR(10) UNIQUE NOT NULL,
    nis VARCHAR(10) UNIQUE NOT NULL,
    nama_lengkap VARCHAR(255) NOT NULL,
    jenis_kelamin ENUM('L', 'P') NOT NULL,
    tempat_lahir VARCHAR(100),
    tanggal_lahir DATE,
    agama VARCHAR(50),
    alamat TEXT,
    no_hp VARCHAR(20),
    email_alternatif VARCHAR(255),
    nama_wali VARCHAR(255),
    hubungan_wali VARCHAR(50),
    no_hp_wali VARCHAR(20),
    orang_tua_id UUID REFERENCES orang_tua(id),
    status ENUM('aktif', 'lulus', 'keluar', 'cuti') DEFAULT 'aktif',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_nisn (nisn),
    INDEX idx_nama_lengkap (nama_lengkap)
);
```

### **3. GURU** (Data Guru/Pendidik)
```sql
CREATE TABLE guru (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID UNIQUE NOT NULL REFERENCES users(id),
    nip VARCHAR(20) UNIQUE NOT NULL,
    nuptk VARCHAR(16) UNIQUE,
    nama_lengkap VARCHAR(255) NOT NULL,
    jenis_kelamin ENUM('L', 'P') NOT NULL,
    tempat_lahir VARCHAR(100),
    tanggal_lahir DATE,
    agama VARCHAR(50),
    alamat TEXT,
    no_hp VARCHAR(20),
    spesialisasi VARCHAR(100), -- Mata Pelajaran
    gelar_akademik VARCHAR(100),
    status_pegawai ENUM('PNS', 'PPPK', 'GTT', 'GKY') DEFAULT 'GTT',
    status_aktif ENUM('aktif', 'nonaktif', 'pensiun') DEFAULT 'aktif',
    tanggal_mulai DATE,
    tanggal_berakhir DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_nip (nip),
    INDEX idx_nuptk (nuptk),
    INDEX idx_spesialisasi (spesialisasi)
);
```

### **4. ADMIN** (Data Administrator/TU)
```sql
CREATE TABLE admin (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID UNIQUE NOT NULL REFERENCES users(id),
    nip VARCHAR(20),
    nama_lengkap VARCHAR(255) NOT NULL,
    jabatan VARCHAR(100), -- TU, Operator, Kepala Sekolah, dll
    bagian VARCHAR(100),
    status_aktif ENUM('aktif', 'nonaktif') DEFAULT 'aktif',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### **5. ORANG_TUA** (Data Orang Tua/Wali Siswa)
```sql
CREATE TABLE orang_tua (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID UNIQUE REFERENCES users(id), -- Nullable jika belum aktivasi
    nama_ayah VARCHAR(255),
    nama_ibu VARCHAR(255),
    pekerjaan_ayah VARCHAR(100),
    pekerjaan_ibu VARCHAR(100),
    no_hp_ayah VARCHAR(20),
    no_hp_ibu VARCHAR(20),
    email_ayah VARCHAR(255),
    email_ibu VARCHAR(255),
    alamat TEXT,
    status_hubungan ENUM('Kawin', 'Cerai', 'Cerai Mati') DEFAULT 'Kawin',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_no_hp_ayah (no_hp_ayah),
    INDEX idx_no_hp_ibu (no_hp_ibu)
);
```

### **6. TAHUN_AJARAN** (Manajemen Tahun Akademik)
```sql
CREATE TABLE tahun_ajaran (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tahun_mulai INT NOT NULL,
    tahun_selesai INT NOT NULL,
    tahun_display VARCHAR(20) NOT NULL, -- "2024/2025"
    status ENUM('draft', 'aktif', 'selesai') DEFAULT 'draft',
    tgl_mulai DATE NOT NULL,
    tgl_selesai DATE NOT NULL,
    catatan TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE (tahun_mulai, tahun_selesai),
    INDEX idx_tahun_display (tahun_display)
);
```

### **7. SEMESTER** (Manajemen Semester)
```sql
CREATE TABLE semester (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tahun_ajaran_id UUID NOT NULL REFERENCES tahun_ajaran(id),
    no_semester INT NOT NULL CHECK (no_semester IN (1, 2)),
    nama_semester VARCHAR(50) NOT NULL, -- "Ganjil" atau "Genap"
    tgl_mulai DATE NOT NULL,
    tgl_selesai DATE NOT NULL,
    status ENUM('draft', 'aktif', 'selesai') DEFAULT 'draft',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE (tahun_ajaran_id, no_semester),
    INDEX idx_tahun_ajaran_id (tahun_ajaran_id)
);
```

### **8. KELAS** (Manajemen Kelas)
```sql
CREATE TABLE kelas (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    semester_id UUID NOT NULL REFERENCES semester(id),
    nama_kelas VARCHAR(50) NOT NULL, -- "X-A", "XI-B", "XII-IPA-1"
    tingkat_kelas INT NOT NULL CHECK (tingkat_kelas IN (10, 11, 12)),
    phase VARCHAR(10) NOT NULL ENUM('E', 'F'), -- Kurikulum Merdeka (E=Kelas 10, F=Kelas 11-12)
    jurusan VARCHAR(50), -- "IPA", "IPS", "Umum"
    wali_kelas_id UUID REFERENCES guru(id),
    kapasitas_maksimal INT DEFAULT 36,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_semester_id (semester_id),
    INDEX idx_wali_kelas_id (wali_kelas_id),
    INDEX idx_nama_kelas (nama_kelas)
);
```

### **9. KELAS_SISWA** (Penempatan Siswa di Kelas)
```sql
CREATE TABLE kelas_siswa (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    kelas_id UUID NOT NULL REFERENCES kelas(id),
    siswa_id UUID NOT NULL REFERENCES siswa(id),
    urutan_absensi INT,
    tgl_masuk DATE NOT NULL DEFAULT CURRENT_DATE,
    tgl_keluar DATE,
    status ENUM('aktif', 'pindah', 'keluar') DEFAULT 'aktif',
    catatan TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE (kelas_id, siswa_id),
    INDEX idx_siswa_id (siswa_id),
    INDEX idx_kelas_id (kelas_id),
    INDEX idx_status (status)
);
```

### **10. MATA_PELAJARAN** (Kurikulum Merdeka)
```sql
CREATE TABLE mata_pelajaran (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    semester_id UUID NOT NULL REFERENCES semester(id),
    kode_mapel VARCHAR(20) UNIQUE NOT NULL,
    nama_mapel VARCHAR(255) NOT NULL,
    jenis_mapel ENUM('Umum', 'Peminatan', 'Lokal') DEFAULT 'Umum',
    phase VARCHAR(10) NOT NULL ENUM('E', 'F'),
    tingkat_kelas INT CHECK (tingkat_kelas IN (10, 11, 12)),
    jumlah_jam_pelajaran INT, -- Jam per minggu
    kkm INT DEFAULT 70,
    bobot_formatif DECIMAL(5,2) DEFAULT 30.00, -- Persentase
    bobot_sumatif DECIMAL(5,2) DEFAULT 60.00,
    bobot_proyek_p5 DECIMAL(5,2) DEFAULT 10.00,
    deskripsi TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_semester_id (semester_id),
    INDEX idx_nama_mapel (nama_mapel),
    INDEX idx_kode_mapel (kode_mapel)
);
```

### **11. JADWAL_PELAJARAN** (Jadwal Kelas)
```sql
CREATE TABLE jadwal_pelajaran (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    kelas_id UUID NOT NULL REFERENCES kelas(id),
    mata_pelajaran_id UUID NOT NULL REFERENCES mata_pelajaran(id),
    guru_id UUID NOT NULL REFERENCES guru(id),
    hari_pelajaran ENUM('Senin', 'Selasa', 'Rabu', 'Kamis', 'Jumat', 'Sabtu') NOT NULL,
    no_jam INT NOT NULL CHECK (no_jam BETWEEN 1 AND 12), -- Jam ke-1 hingga 12
    jam_mulai TIME NOT NULL,
    jam_selesai TIME NOT NULL,
    ruangan VARCHAR(50),
    catatan TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_kelas_id (kelas_id),
    INDEX idx_guru_id (guru_id),
    INDEX idx_mata_pelajaran_id (mata_pelajaran_id),
    UNIQUE (kelas_id, hari_pelajaran, no_jam) -- Tidak boleh bentrok
);
```

### **12. PRESENSI** (Absensi Siswa)
```sql
CREATE TABLE presensi (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    siswa_id UUID NOT NULL REFERENCES siswa(id),
    jadwal_pelajaran_id UUID NOT NULL REFERENCES jadwal_pelajaran(id),
    tanggal_presensi DATE NOT NULL,
    jam_ke INT NOT NULL,
    status INT NOT NULL, -- 0=Alfa, 1=Hadir, 2=Izin, 3=Sakit, 4=Terlambat
    status_text VARCHAR(20) GENERATED ALWAYS AS (
        CASE status
            WHEN 0 THEN 'Alfa'
            WHEN 1 THEN 'Hadir'
            WHEN 2 THEN 'Izin'
            WHEN 3 THEN 'Sakit'
            WHEN 4 THEN 'Terlambat'
            ELSE 'Unknown'
        END
    ) STORED,
    catatan TEXT,
    guru_input_id UUID REFERENCES guru(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE (siswa_id, jadwal_pelajaran_id, tanggal_presensi),
    INDEX idx_siswa_id (siswa_id),
    INDEX idx_tanggal_presensi (tanggal_presensi),
    INDEX idx_status (status)
);
```

### **13. TUGAS** (Assignment/Homework)
```sql
CREATE TABLE tugas (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    jadwal_pelajaran_id UUID NOT NULL REFERENCES jadwal_pelajaran(id),
    guru_id UUID NOT NULL REFERENCES guru(id),
    judul_tugas VARCHAR(255) NOT NULL,
    deskripsi TEXT,
    tipe_tugas ENUM('Individu', 'Kelompok') DEFAULT 'Individu',
    format_tugas ENUM('Text', 'File', 'Link') DEFAULT 'File',
    deadline DATE NOT NULL,
    waktu_deadline TIME,
    file_template VARCHAR(255),
    nilai_maksimal INT DEFAULT 100,
    catatan_guru TEXT,
    status ENUM('draft', 'publish', 'selesai', 'ditutup') DEFAULT 'draft',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_guru_id (guru_id),
    INDEX idx_deadline (deadline),
    INDEX idx_jadwal_pelajaran_id (jadwal_pelajaran_id)
);
```

### **14. PENGUMPULAN_TUGAS** (Assignment Submission)
```sql
CREATE TABLE pengumpulan_tugas (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tugas_id UUID NOT NULL REFERENCES tugas(id),
    siswa_id UUID NOT NULL REFERENCES siswa(id),
    file_path VARCHAR(255),
    link_submission VARCHAR(500),
    waktu_kumpul TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    status ENUM('Belum', 'Tepat Waktu', 'Terlambat') DEFAULT 'Belum',
    status_review ENUM('Belum Dinilai', 'Dinilai') DEFAULT 'Belum Dinilai',
    nilai INT,
    catatan_guru TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE (tugas_id, siswa_id),
    INDEX idx_siswa_id (siswa_id),
    INDEX idx_status (status),
    INDEX idx_waktu_kumpul (waktu_kumpul)
);
```

### **15. NILAI** (Nilai/Grading)
```sql
CREATE TABLE nilai (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    siswa_id UUID NOT NULL REFERENCES siswa(id),
    mata_pelajaran_id UUID NOT NULL REFERENCES mata_pelajaran(id),
    semester_id UUID NOT NULL REFERENCES semester(id),
    
    -- Penilaian Formatif (Proses: UH, Quiz, Tugas)
    nilai_formatif DECIMAL(5,2), -- Rata-rata formatif
    
    -- Penilaian Sumatif (Akhir: UTS, UAS)
    nilai_sumatif DECIMAL(5,2),
    
    -- Penilaian Proyek P5 (Profil Pelajar Pancasila)
    nilai_proyek_p5 DECIMAL(5,2),
    
    -- Nilai Akhir (Kalkulasi: formatif 30% + sumatif 60% + p5 10%)
    nilai_akhir DECIMAL(5,2) GENERATED ALWAYS AS (
        ROUND((COALESCE(nilai_formatif, 0) * 0.30) +
              (COALESCE(nilai_sumatif, 0) * 0.60) +
              (COALESCE(nilai_proyek_p5, 0) * 0.10), 2)
    ) STORED,
    
    predikat VARCHAR(5), -- A, B, C, D
    keterangan VARCHAR(50), -- Tuntas, Belum Tuntas
    catatan_guru TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE (siswa_id, mata_pelajaran_id, semester_id),
    INDEX idx_siswa_id (siswa_id),
    INDEX idx_semester_id (semester_id),
    INDEX idx_mata_pelajaran_id (mata_pelajaran_id)
);
```

### **16. RAPOR_SISWA** (Laporan Raport/Report Card)
```sql
CREATE TABLE rapor_siswa (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    siswa_id UUID NOT NULL REFERENCES siswa(id),
    semester_id UUID NOT NULL REFERENCES semester(id),
    
    -- Akademik
    rata_rata_nilai DECIMAL(5,2),
    jumlah_tuntas INT, -- Jumlah mapel tuntas
    jumlah_belum_tuntas INT,
    
    -- Non-Akademik
    jumlah_poin_pelanggaran INT DEFAULT 0,
    prestasi TEXT,
    
    -- Catatan Wali Kelas
    catatan_wali_kelas TEXT,
    saran_wali_kelas TEXT,
    
    -- Status Naik/Tinggal
    status_naik_kelas ENUM('Naik', 'Tinggal', 'Diputuskan Naik') DEFAULT 'Naik',
    alasan_tinggal TEXT,
    
    -- PDF Rapor
    file_rapor_path VARCHAR(255), -- Path ke file PDF yang sudah di-generate
    tgl_generate TIMESTAMP,
    tgl_tanda_tangan TIMESTAMP,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE (siswa_id, semester_id),
    INDEX idx_siswa_id (siswa_id),
    INDEX idx_semester_id (semester_id),
    INDEX idx_status_naik_kelas (status_naik_kelas)
);
```

### **17. POIN_BK** (Catatan Pelanggaran & Prestasi)
```sql
CREATE TABLE poin_bk (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    siswa_id UUID NOT NULL REFERENCES siswa(id),
    guru_bk_id UUID REFERENCES guru(id),
    
    tipe_catatan ENUM('Pelanggaran', 'Prestasi') NOT NULL,
    kategori VARCHAR(100), -- Contoh: "Datang Terlambat", "Seragam", "Kejuaraan", etc.
    poin INT DEFAULT 0,
    deskripsi TEXT,
    
    bukti_file VARCHAR(255), -- Lampiran foto/dokumen
    tgl_input DATE NOT NULL DEFAULT CURRENT_DATE,
    
    status ENUM('Dicatat', 'Diverifikasi', 'Ditindaklanjuti') DEFAULT 'Dicatat',
    tindak_lanjut TEXT,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_siswa_id (siswa_id),
    INDEX idx_tipe_catatan (tipe_catatan),
    INDEX idx_tgl_input (tgl_input)
);
```

### **18. EKSTRAKURIKULER** (Kegiatan Ekstrakurikuler)
```sql
CREATE TABLE ekstrakurikuler (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    semester_id UUID NOT NULL REFERENCES semester(id),
    nama_ekskul VARCHAR(255) NOT NULL,
    deskripsi TEXT,
    pembina_id UUID NOT NULL REFERENCES guru(id),
    jenis_ekskul ENUM('Olahraga', 'Seni', 'Akademik', 'Sosial', 'Lainnya') DEFAULT 'Lainnya',
    hari_pelaksanaan ENUM('Senin', 'Selasa', 'Rabu', 'Kamis', 'Jumat', 'Sabtu'),
    jam_mulai TIME,
    jam_selesai TIME,
    lokasi VARCHAR(255),
    kapasitas_maksimal INT,
    biaya_pendaftaran INT DEFAULT 0,
    status ENUM('draft', 'aktif', 'selesai', 'batal') DEFAULT 'draft',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_semester_id (semester_id),
    INDEX idx_pembina_id (pembina_id)
);
```

### **19. PENDAFTARAN_EKSKUL** (Pendaftaran Siswa di Ekstrakurikuler)
```sql
CREATE TABLE pendaftaran_ekskul (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    ekskul_id UUID NOT NULL REFERENCES ekstrakurikuler(id),
    siswa_id UUID NOT NULL REFERENCES siswa(id),
    
    tgl_daftar DATE NOT NULL DEFAULT CURRENT_DATE,
    status ENUM('Pending', 'Diterima', 'Ditolak', 'Keluar') DEFAULT 'Pending',
    catatan TEXT,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE (ekskul_id, siswa_id),
    INDEX idx_siswa_id (siswa_id),
    INDEX idx_status (status)
);
```

### **20. PENGUMUMAN** (Announcements)
```sql
CREATE TABLE pengumuman (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    judul VARCHAR(255) NOT NULL,
    konten TEXT NOT NULL,
    
    author_id UUID NOT NULL REFERENCES users(id), -- Bisa Admin atau Guru
    
    target_audience ENUM('Admin', 'Guru', 'Siswa', 'OrangTua', 'Semua') DEFAULT 'Semua',
    file_lampiran VARCHAR(255),
    
    tgl_publish TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    tgl_berakhir TIMESTAMP,
    
    status ENUM('draft', 'published', 'archived') DEFAULT 'draft',
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_author_id (author_id),
    INDEX idx_tgl_publish (tgl_publish),
    INDEX idx_status (status)
);
```

### **21. MATERI_PELAJARAN** (Learning Materials)
```sql
CREATE TABLE materi_pelajaran (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    mata_pelajaran_id UUID NOT NULL REFERENCES mata_pelajaran(id),
    guru_id UUID NOT NULL REFERENCES guru(id),
    
    judul_materi VARCHAR(255) NOT NULL,
    deskripsi TEXT,
    
    tipe_materi ENUM('PDF', 'PowerPoint', 'Video', 'Link', 'Dokumen') DEFAULT 'PDF',
    file_path VARCHAR(255),
    link_eksternal VARCHAR(500), -- Untuk video YouTube, dll
    
    urutan INT, -- Urutan penyajian materi
    status ENUM('draft', 'publish') DEFAULT 'draft',
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_mata_pelajaran_id (mata_pelajaran_id),
    INDEX idx_guru_id (guru_id)
);
```

### **22. AUDIT_LOGS** (Sistem Logging untuk Keamanan)
```sql
CREATE TABLE audit_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    action VARCHAR(100) NOT NULL, -- "LOGIN", "CREATE", "UPDATE", "DELETE", "EXPORT"
    entity_type VARCHAR(100), -- Nama tabel yang dimodifikasi
    entity_id UUID, -- ID dari entity yang dimodifikasi
    old_value JSON, -- Nilai lama (untuk UPDATE)
    new_value JSON, -- Nilai baru (untuk UPDATE)
    ip_address VARCHAR(50),
    user_agent VARCHAR(500),
    status ENUM('success', 'failure') DEFAULT 'success',
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_user_id (user_id),
    INDEX idx_created_at (created_at),
    INDEX idx_action (action)
);
```

### **23. SESSIONS** (Session Management - Redis backup)
```sql
CREATE TABLE sessions (
    id VARCHAR(255) PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(id),
    refresh_token VARCHAR(500) NOT NULL,
    ip_address VARCHAR(50),
    user_agent VARCHAR(500),
    expires_at TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_user_id (user_id),
    INDEX idx_expires_at (expires_at)
);
```

---

## 📊 RELATIONSHIP MAPPING

```
USERS (1:1) → SISWA
USERS (1:1) → GURU
USERS (1:1) → ADMIN
USERS (1:1) → ORANG_TUA

SISWA (N:1) → ORANG_TUA

TAHUN_AJARAN (1:N) → SEMESTER
SEMESTER (1:N) → KELAS
SEMESTER (1:N) → MATA_PELAJARAN

KELAS (1:N) → KELAS_SISWA → SISWA
KELAS (1:N) → JADWAL_PELAJARAN

MATA_PELAJARAN (1:N) → JADWAL_PELAJARAN
GURU (1:N) → JADWAL_PELAJARAN
GURU (1:N) → MATERI_PELAJARAN

JADWAL_PELAJARAN (1:N) → PRESENSI → SISWA
JADWAL_PELAJARAN (1:N) → TUGAS

TUGAS (1:N) → PENGUMPULAN_TUGAS → SISWA

MATA_PELAJARAN (1:N) → NILAI
SISWA (1:N) → NILAI
SEMESTER (1:N) → NILAI

SISWA (1:N) → RAPOR_SISWA
SEMESTER (1:N) → RAPOR_SISWA

SISWA (1:N) → POIN_BK
GURU (1:N) → POIN_BK (Guru BK)

SEMESTER (1:N) → EKSTRAKURIKULER
GURU (1:N) → EKSTRAKURIKULER (Pembina)
EKSTRAKURIKULER (1:N) → PENDAFTARAN_EKSKUL → SISWA

USERS (1:N) → PENGUMUMAN
USERS (1:N) → MATERI_PELAJARAN
USERS (1:N) → AUDIT_LOGS
```

---

## 📈 INDEKS PENTING UNTUK PERFORMA

```sql
-- Authentication & Security
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role_status ON users(role, status);
CREATE INDEX idx_sessions_user_id ON sessions(user_id);
CREATE INDEX idx_sessions_expires_at ON sessions(expires_at);

-- Academic Structure
CREATE INDEX idx_kelas_semester ON kelas(semester_id);
CREATE INDEX idx_jadwal_guru ON jadwal_pelajaran(guru_id);
CREATE INDEX idx_mapel_semester ON mata_pelajaran(semester_id);

-- Learning Process
CREATE INDEX idx_presensi_siswa_tanggal ON presensi(siswa_id, tanggal_presensi);
CREATE INDEX idx_presensi_status ON presensi(status);
CREATE INDEX idx_nilai_siswa_semester ON nilai(siswa_id, semester_id);
CREATE INDEX idx_pengumpulan_waktu ON pengumpulan_tugas(waktu_kumpul);

-- Behavioral
CREATE INDEX idx_poin_bk_siswa ON poin_bk(siswa_id);
CREATE INDEX idx_pendaftaran_ekskul_siswa ON pendaftaran_ekskul(siswa_id);

-- Audit
CREATE INDEX idx_audit_logs_user_action ON audit_logs(user_id, action);
CREATE INDEX idx_audit_logs_timestamp ON audit_logs(created_at DESC);
```

---

Dokumen selanjutnya: **API_ENDPOINTS.md** → Daftar lengkap API endpoints dengan metode dan response format.
