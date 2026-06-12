# CETAK BIRU ARSITEKTUR - Sistem Informasi Akademik SMA Negeri 2

## 📋 Ringkasan Eksekutif

Sistem Informasi Akademik SMA Negeri 2 adalah aplikasi web terintegrasi yang mendukung manajemen akademik berbasis **Kurikulum Merdeka** dengan 4 role utama: **Admin/TU, Guru, Siswa, dan Orang Tua**.

---

## 1️⃣ REKOMENDASI TECH STACK

### **Stack Utama (Direkomendasikan)**
```
Frontend:    Next.js 14+ | React 18+ | TypeScript | Tailwind CSS 3 | Zustand/Redux
Backend:     Node.js 20+ | Express.js / Next.js API Routes | TypeScript
Database:    PostgreSQL 15+ | Redis (Cache/Session)
Auth:        JWT + Refresh Token | Bcrypt | NextAuth.js
Deployment:  Docker | Vercel/Railway | AWS/GCP/DigitalOcean
Monitoring:  Sentry (Error) | LogRocket (UX) | Prometheus (Metrics)
```

### **Stack Alternatif (Laravel)**
```
Frontend:    Laravel 11 | Vue.js 3 | Tailwind CSS 3 | Inertia.js
Backend:     PHP 8.3+ | Laravel 11 | PostgreSQL 15+
Auth:        Laravel Sanctum | Bcrypt
Deployment:  Docker | Shared Hosting / VPS
```

---

## 2️⃣ ARSITEKTUR SISTEM

### **System Architecture Diagram**
```
┌─────────────────────────────────────────────────────────────┐
│                      CLIENT LAYER                            │
├──────────────────┬──────────────────┬──────────────────┐    │
│   Admin Panel    │   Guru Panel     │   Siswa/     │    │
│   (Dashboard)    │   (E-Learning)   │   Orang Tua      │    │
│                  │                  │   (Dashboard)    │    │
└──────────────────┴──────────────────┴──────────────────┘    │
         │                  │                  │
         └──────────────────┼──────────────────┘
                            │
         ┌──────────────────▼──────────────────┐
         │   API GATEWAY & MIDDLEWARE          │
         │  (Auth, CORS, Rate Limit, Logging)  │
         └──────────────────┬──────────────────┘
                            │
         ┌──────────────────▼──────────────────┐
         │       BUSINESS LOGIC LAYER          │
         │  ┌──────────┐  ┌──────────┐        │
         │  │Auth Svc  │  │Admin Svc │        │
         │  ├──────────┤  ├──────────┤        │
         │  │Akademik  │  │Presensi  │        │
         │  │Svc       │  │Svc       │        │
         │  ├──────────┤  ├──────────┤        │
         │  │BK Svc    │  │Nilai Svc │        │
         │  └──────────┘  └──────────┘        │
         └──────────────────┬──────────────────┘
                            │
         ┌──────────────────▼──────────────────┐
         │    DATA ACCESS LAYER (ORM)          │
         │  Prisma / TypeORM / Eloquent        │
         └──────────────────┬──────────────────┘
                            │
         ┌──────────────────▼──────────────────┐
         │       DATABASE LAYER                 │
         │  ┌────────────────────────────────┐ │
         │  │  PostgreSQL (Data Master)      │ │
         │  │  Redis (Cache/Session/Queue)   │ │
         │  │  File Storage (PDF, Excel)     │ │
         │  └────────────────────────────────┘ │
         └─────────────────────────────────────┘
```

---

## 3️⃣ DIAGRAM FLOW AUTENTIKASI

```
┌─────────────────────────────────────────────────────────┐
│                   LOGIN PROCESS FLOW                     │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  1. User Input (NISN/NIP/Email + Password)             │
│     │                                                   │
│  2. Validate Input Format                              │
│     │                                                   │
│  3. Query Database (Identifikasi Role)                 │
│     ├─ NISN? → Siswa                                   │
│     ├─ NIP/NUPTK? → Guru                               │
│     └─ Email? → Admin/OrangTua                         │
│     │                                                   │
│  4. Verify Password (Bcrypt)                           │
│     │                                                   │
│  5. Check Status (Aktif/Nonaktif/Suspend)             │
│     │                                                   │
│  6. Generate JWT Token + Refresh Token                 │
│     │ (Payload: id, role, permissions, exp)           │
│     │                                                   │
│  7. Set Secure HttpOnly Cookie (Refresh Token)         │
│     │                                                   │
│  8. Return Access Token + User Profile                 │
│     │                                                   │
│  9. Redirect to Role-based Dashboard                   │
│     │                                                   │
│  ✓ LOGIN SUCCESS                                       │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

---

## 4️⃣ ROLE-BASED ACCESS CONTROL (RBAC) MATRIX

| Fitur | Admin | Guru | Siswa | Orang Tua | Akses |
|-------|:-----:|:----:|:-----:|:---------:|-------|
| **DASHBOARD** |
| Dashboard Dinamis | ✓ | ✓ | ✓ | ✓ | Public |
| Statistik Sistem | ✓ | - | - | - | Admin Only |
| **MANAJEMEN USER** |
| CRUD Siswa | ✓ | - | - | - | Admin |
| CRUD Guru | ✓ | - | - | - | Admin |
| CRUD Staff | ✓ | - | - | - | Admin |
| Import/Export Excel | ✓ | - | - | - | Admin |
| **AKADEMIK** |
| Kelola Tahun Ajaran | ✓ | - | - | - | Admin |
| Kelola Fase/Kelas | ✓ | - | - | - | Admin |
| Plotting Kelas | ✓ | - | - | - | Admin |
| Lihat Kelas | ✓ | ✓ | - | - | Admin+Guru |
| **PRESENSI** |
| Input Presensi | ✓ | ✓ | - | - | Admin+Guru |
| Laporan Presensi | ✓ | ✓ | ✓ | ✓ | All |
| **PENILAIAN** |
| Input Nilai | ✓ | ✓ | - | - | Admin+Guru |
| Lihat Nilai | ✓ | ✓ | ✓ | ✓ | All |
| Download Rapor | ✓ | ✓ | ✓ | ✓ | All |
| **E-LEARNING** |
| Upload Materi | ✓ | ✓ | - | - | Admin+Guru |
| Lihat Materi | ✓ | ✓ | ✓ | - | Admin+Guru+Siswa |
| Input Tugas | ✓ | ✓ | - | - | Admin+Guru |
| Kumpul Tugas | - | - | ✓ | - | Siswa |
| **BK KONSELING** |
| Input Catatan BK | ✓ | ✓ | - | - | Admin+Guru |
| Lihat Catatan BK | ✓ | ✓ | ✓ | ✓ | All |
| **EKSTRAKURIKULER** |
| Kelola Ekskul | ✓ | ✓ | - | - | Admin+Guru |
| Daftar Ekskul | - | - | ✓ | - | Siswa |
| Lihat Ekskul | ✓ | ✓ | ✓ | ✓ | All |
| **KOMUNIKASI** |
| Kirim Pengumuman | ✓ | ✓ | - | - | Admin+Guru |
| Terima Pengumuman | ✓ | ✓ | ✓ | ✓ | All |
| Kontak Wali Kelas | - | - | ✓ | ✓ | Siswa+OrangTua |

---

## 5️⃣ SECURITY & COMPLIANCE

### **A. Enkripsi & Hashing**
- Password: **Bcrypt** (rounds: 12)
- Sensitive Data: **AES-256** (API keys, kontrak)
- JWT Secret: **256-bit random** (rotate setiap 3 bulan)

### **B. Proteksi Keamanan**
- **CSRF Protection**: Token di setiap form submission
- **SQL Injection**: Parameterized queries (ORM auto-handle)
- **XSS Prevention**: Sanitize input, helmet.js middleware
- **Rate Limiting**: 100 req/min per IP (auth: 5 req/min)
- **CORS**: Whitelist domain sekolah only
- **HTTPS/TLS**: Mandatory (SSL certificate)

### **C. Audit & Logging**
- Semua transaksi admin: log di `audit_logs`
- Login/logout: track IP, timestamp, device
- Error critical: alert via email/Sentry

---

## 6️⃣ SKALABILITAS & PERFORMA

| Aspek | Strategi |
|-------|----------|
| **Database** | Connection pooling (max 50), Index pada FK, Query optimization |
| **Caching** | Redis: Cache dashboard (TTL 5min), session (TTL 24h) |
| **API** | Response pagination (limit 50/page), lazy loading images |
| **Frontend** | Code splitting, SSR/SSG, image optimization (next/image) |
| **File Upload** | Limit 50MB, virus scan, stored di cloud (AWS S3/GCP) |
| **Session** | Redis store, 24h expiry, auto-refresh |

---

## 7️⃣ DEPLOYMENT ARCHITECTURE

```
┌─────────────────────────────────────┐
│         Domain: sma2.id             │
│   (DNS -> CloudFlare / Namecheap)   │
└────────────────┬────────────────────┘
                 │
┌────────────────▼────────────────────┐
│   Load Balancer (NGINX/CloudFlare)  │
└────────────────┬────────────────────┘
                 │
    ┌────────────┼────────────┐
    │            │            │
┌───▼──┐    ┌───▼──┐    ┌───▼──┐
│ App1 │    │ App2 │    │ App3 │  (Docker Containers, K8s)
│ :3001│    │ :3002│    │ :3003│
└──┬───┘    └──┬───┘    └──┬───┘
   └───────────┼────────────┘
               │
    ┌──────────▼──────────┐
    │   PostgreSQL 15+    │
    │  (Master-Replica)   │
    └──────────┬──────────┘
               │
    ┌──────────▼──────────┐
    │  Redis Cluster      │
    │  (Session/Cache)    │
    └─────────────────────┘
```

---

## 8️⃣ MONITORING & MAINTENANCE

| Tool | Fungsi |
|------|--------|
| **Sentry** | Error tracking & reporting |
| **Prometheus** | Metrics collection (response time, CPU, RAM) |
| **Grafana** | Visualization dashboard |
| **pg_dump** | Daily database backup (encrypted, S3) |
| **New Relic** | APM & performance monitoring |

---

## ✅ KESIMPULAN

Arsitektur ini didesain untuk:
- ✓ **Modular & Scalable**: Mudah ditambah fitur baru
- ✓ **Secure**: Multi-layer authentication & encryption
- ✓ **High Performance**: Caching, database optimization
- ✓ **Reliable**: Backup, monitoring, error tracking
- ✓ **Maintainable**: Code splitting, clear separation of concerns
- ✓ **User-Friendly**: Responsive design, intuitive UX

Dokumen selanjutnya: **DATABASE_SCHEMA.md** → Skema database lengkap dengan ERD
