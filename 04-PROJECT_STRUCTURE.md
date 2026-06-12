# STRUKTUR FOLDER PROJECT - Next.js + Express Stack

## 🗂️ STRUKTUR DIRECTORY LENGKAP

```
sma2-akademik/
├── apps/
│   ├── web/                          # Frontend (Next.js)
│   │   ├── app/
│   │   │   ├── api/                  # API Routes (Backend at /apps/web/app/api)
│   │   │   │   ├── auth/
│   │   │   │   │   ├── login/
│   │   │   │   │   │   └── route.ts
│   │   │   │   │   ├── logout/
│   │   │   │   │   │   └── route.ts
│   │   │   │   │   ├── refresh/
│   │   │   │   │   │   └── route.ts
│   │   │   │   │   └── verify-2fa/
│   │   │   │   │       └── route.ts
│   │   │   │   ├── dashboard/
│   │   │   │   │   └── route.ts
│   │   │   │   ├── akademik/
│   │   │   │   │   ├── tahun-ajaran/
│   │   │   │   │   │   ├── route.ts
│   │   │   │   │   │   └── [id]/route.ts
│   │   │   │   │   ├── kelas/
│   │   │   │   │   │   └── route.ts
│   │   │   │   │   └── mata-pelajaran/
│   │   │   │   │       └── route.ts
│   │   │   │   ├── presensi/
│   │   │   │   │   ├── input/route.ts
│   │   │   │   │   ├── laporan-siswa/route.ts
│   │   │   │   │   └── kelas/route.ts
│   │   │   │   ├── nilai/
│   │   │   │   │   ├── input/route.ts
│   │   │   │   │   ├── siswa/route.ts
│   │   │   │   │   └── grafik-perkembangan/route.ts
│   │   │   │   ├── e-learning/
│   │   │   │   │   ├── materi/
│   │   │   │   │   │   ├── route.ts
│   │   │   │   │   │   ├── upload/route.ts
│   │   │   │   │   │   └── [id]/route.ts
│   │   │   │   │   └── tugas/
│   │   │   │   │       ├── route.ts
│   │   │   │   │       ├── buat/route.ts
│   │   │   │   │       ├── [id]/
│   │   │   │   │       │   ├── route.ts
│   │   │   │   │       │   ├── kumpul/route.ts
│   │   │   │   │       │   ├── nilai/route.ts
│   │   │   │   │       │   └── pengumpulan/route.ts
│   │   │   │   │       └── saya/route.ts
│   │   │   │   ├── bk/
│   │   │   │   │   ├── poin-input/route.ts
│   │   │   │   │   └── laporan-siswa/route.ts
│   │   │   │   ├── rapor/
│   │   │   │   │   ├── semester/route.ts
│   │   │   │   │   ├── [id]/download/route.ts
│   │   │   │   │   └── generate/route.ts
│   │   │   │   ├── ekstrakurikuler/
│   │   │   │   │   ├── route.ts
│   │   │   │   │   ├── [id]/
│   │   │   │   │   │   ├── daftar/route.ts
│   │   │   │   │   │   └── route.ts
│   │   │   │   │   └── saya/route.ts
│   │   │   │   ├── pengumuman/
│   │   │   │   │   ├── route.ts
│   │   │   │   │   └── buat/route.ts
│   │   │   │   ├── admin/
│   │   │   │   │   ├── siswa/import/route.ts
│   │   │   │   │   ├── guru/import/route.ts
│   │   │   │   │   ├── user/
│   │   │   │   │   │   ├── route.ts
│   │   │   │   │   │   └── deactivate/route.ts
│   │   │   │   │   └── audit-log/route.ts
│   │   │   │   └── users/
│   │   │   │       ├── me/route.ts
│   │   │   │       └── [id]/route.ts
│   │   │   │
│   │   │   ├── (dashboard)/              # Protected Routes (Layouts + Pages)
│   │   │   │   ├── layout.tsx            # Shared dashboard layout
│   │   │   │   ├── page.tsx              # Dashboard home
│   │   │   │   ├── admin/
│   │   │   │   │   ├── layout.tsx
│   │   │   │   │   ├── page.tsx
│   │   │   │   │   ├── siswa/
│   │   │   │   │   │   ├── page.tsx
│   │   │   │   │   │   ├── [id]/page.tsx
│   │   │   │   │   │   └── import/page.tsx
│   │   │   │   │   ├── guru/
│   │   │   │   │   │   ├── page.tsx
│   │   │   │   │   │   └── [id]/page.tsx
│   │   │   │   │   ├── akademik/
│   │   │   │   │   │   ├── tahun-ajaran/page.tsx
│   │   │   │   │   │   ├── kelas/page.tsx
│   │   │   │   │   │   ├── mata-pelajaran/page.tsx
│   │   │   │   │   │   └── plotting/page.tsx
│   │   │   │   │   ├── pengumuman/
│   │   │   │   │   │   ├── page.tsx
│   │   │   │   │   │   └── [id]/page.tsx
│   │   │   │   │   └── audit-log/page.tsx
│   │   │   │   │
│   │   │   │   ├── guru/
│   │   │   │   │   ├── layout.tsx
│   │   │   │   │   ├── page.tsx
│   │   │   │   │   ├── presensi/
│   │   │   │   │   │   ├── page.tsx
│   │   │   │   │   │   └── [kelas_id]/page.tsx
│   │   │   │   │   ├── nilai/
│   │   │   │   │   │   ├── page.tsx
│   │   │   │   │   │   └── input/page.tsx
│   │   │   │   │   ├── e-learning/
│   │   │   │   │   │   ├── page.tsx
│   │   │   │   │   │   ├── materi/page.tsx
│   │   │   │   │   │   └── tugas/page.tsx
│   │   │   │   │   ├── bk/
│   │   │   │   │   │   ├── page.tsx
│   │   │   │   │   │   └── input-catatan/page.tsx
│   │   │   │   │   └── rapor/page.tsx
│   │   │   │   │
│   │   │   │   ├── siswa/
│   │   │   │   │   ├── layout.tsx
│   │   │   │   │   ├── page.tsx
│   │   │   │   │   ├── jadwal/page.tsx
│   │   │   │   │   ├── presensi/page.tsx
│   │   │   │   │   ├── tugas/page.tsx
│   │   │   │   │   ├── nilai/page.tsx
│   │   │   │   │   ├── rapor/page.tsx
│   │   │   │   │   ├── bk/page.tsx
│   │   │   │   │   └── ekstrakurikuler/page.tsx
│   │   │   │   │
│   │   │   │   └── orang-tua/
│   │   │   │       ├── layout.tsx
│   │   │   │       ├── page.tsx
│   │   │   │       ├── pantau-kehadiran/page.tsx
│   │   │   │       ├── pantau-nilai/page.tsx
│   │   │   │       ├── pantau-bk/page.tsx
│   │   │   │       └── kontak-wali/page.tsx
│   │   │   │
│   │   │   ├── (auth)/                  # Public Auth Routes
│   │   │   │   ├── login/page.tsx
│   │   │   │   ├── register/page.tsx
│   │   │   │   ├── forgot-password/page.tsx
│   │   │   │   └── reset-password/page.tsx
│   │   │   │
│   │   │   └── page.tsx                 # Home / Landing Page
│   │   │
│   │   ├── components/
│   │   │   ├── common/
│   │   │   │   ├── Header.tsx
│   │   │   │   ├── Sidebar.tsx
│   │   │   │   ├── Footer.tsx
│   │   │   │   ├── Navbar.tsx
│   │   │   │   └── Breadcrumb.tsx
│   │   │   │
│   │   │   ├── auth/
│   │   │   │   ├── LoginForm.tsx
│   │   │   │   ├── RegisterForm.tsx
│   │   │   │   └── ProtectedRoute.tsx
│   │   │   │
│   │   │   ├── dashboard/
│   │   │   │   ├── StatisticsCard.tsx
│   │   │   │   ├── ChartWidget.tsx
│   │   │   │   ├── RecentActivity.tsx
│   │   │   │   └── QuickAccess.tsx
│   │   │   │
│   │   │   ├── akademik/
│   │   │   │   ├── KelasTable.tsx
│   │   │   │   ├── MataPelajaranForm.tsx
│   │   │   │   └── PlottingModal.tsx
│   │   │   │
│   │   │   ├── presensi/
│   │   │   │   ├── PresensiTable.tsx
│   │   │   │   ├── PresensiForm.tsx
│   │   │   │   └── PresensiChart.tsx
│   │   │   │
│   │   │   ├── nilai/
│   │   │   │   ├── NilaiTable.tsx
│   │   │   │   ├── NilaiForm.tsx
│   │   │   │   ├── RaporCard.tsx
│   │   │   │   └── GrafikPerkembangan.tsx
│   │   │   │
│   │   │   ├── elearning/
│   │   │   │   ├── MateriUpload.tsx
│   │   │   │   ├── MateriList.tsx
│   │   │   │   ├── TugasForm.tsx
│   │   │   │   ├── TugasCard.tsx
│   │   │   │   └── KumpulTugasModal.tsx
│   │   │   │
│   │   │   ├── bk/
│   │   │   │   ├── PoinBKForm.tsx
│   │   │   │   ├── PoinBKTable.tsx
│   │   │   │   └── LaporanBKCard.tsx
│   │   │   │
│   │   │   ├── ekstrakurikuler/
│   │   │   │   ├── EkskulList.tsx
│   │   │   │   ├── DaftarEkskulModal.tsx
│   │   │   │   └── EkskulCard.tsx
│   │   │   │
│   │   │   ├── pengumuman/
│   │   │   │   ├── PengumumanList.tsx
│   │   │   │   ├── PengumumanForm.tsx
│   │   │   │   └── PengumumanCard.tsx
│   │   │   │
│   │   │   ├── admin/
│   │   │   │   ├── ImportModal.tsx
│   │   │   │   ├── UserManagementTable.tsx
│   │   │   │   └── AuditLogTable.tsx
│   │   │   │
│   │   │   └── shared/
│   │   │       ├── Button.tsx
│   │   │       ├── Input.tsx
│   │   │       ├── Modal.tsx
│   │   │       ├── Pagination.tsx
│   │   │       ├── Loading.tsx
│   │   │       ├── ErrorBoundary.tsx
│   │   │       └── Toast.tsx
│   │   │
│   │   ├── hooks/
│   │   │   ├── useAuth.ts
│   │   │   ├── useFetch.ts
│   │   │   ├── useForm.ts
│   │   │   ├── useQueryParams.ts
│   │   │   ├── useRole.ts
│   │   │   ├── useDebounce.ts
│   │   │   └── useLocalStorage.ts
│   │   │
│   │   ├── utils/
│   │   │   ├── api.ts                  # Axios client + interceptors
│   │   │   ├── auth.ts                 # Auth utilities
│   │   │   ├── validators.ts           # Form validators
│   │   │   ├── formatters.ts           # Data formatters (date, number, etc)
│   │   │   ├── constants.ts            # App constants
│   │   │   ├── errors.ts               # Error handler
│   │   │   └── permissions.ts          # Permission checker
│   │   │
│   │   ├── store/
│   │   │   ├── authStore.ts            # Zustand auth store
│   │   │   ├── dashboardStore.ts       # Dashboard state
│   │   │   └── uiStore.ts              # UI state (modals, etc)
│   │   │
│   │   ├── styles/
│   │   │   ├── globals.css
│   │   │   ├── tailwind.config.ts
│   │   │   └── themes/
│   │   │       ├── light.css
│   │   │       └── dark.css
│   │   │
│   │   ├── types/
│   │   │   ├── index.ts                # Export all types
│   │   │   ├── auth.ts
│   │   │   ├── user.ts
│   │   │   ├── akademik.ts
│   │   │   ├── presensi.ts
│   │   │   ├── nilai.ts
│   │   │   ├── api.ts
│   │   │   └── common.ts
│   │   │
│   │   ├── middleware/
│   │   │   ├── auth.ts                 # NextAuth middleware
│   │   │   └── errorHandler.ts
│   │   │
│   │   ├── public/
│   │   │   ├── images/
│   │   │   │   ├── logo.png
│   │   │   │   ├── favicon.ico
│   │   │   │   └── hero-banner.jpg
│   │   │   ├── icons/
│   │   │   └── fonts/
│   │   │
│   │   ├── .env.local                  # Environment variables (local)
│   │   ├── .env.example                # Template .env
│   │   ├── .eslintrc.json
│   │   ├── .prettierrc.json
│   │   ├── tailwind.config.js
│   │   ├── next.config.js
│   │   ├── tsconfig.json
│   │   ├── package.json
│   │   └── README.md
│   │
│   └── backend/                        # Backend (Express.js) - Alternative
│       ├── src/
│       │   ├── controllers/
│       │   │   ├── authController.ts
│       │   │   ├── userController.ts
│       │   │   ├── akademikController.ts
│       │   │   ├── presensiController.ts
│       │   │   ├── nilaiController.ts
│       │   │   ├── elearningController.ts
│       │   │   ├── bkController.ts
│       │   │   ├── ekstrakurikulerController.ts
│       │   │   └── adminController.ts
│       │   │
│       │   ├── services/
│       │   │   ├── AuthService.ts
│       │   │   ├── UserService.ts
│       │   │   ├── AkademikService.ts
│       │   │   ├── PresensiService.ts
│       │   │   ├── NilaiService.ts
│       │   │   ├── ElearningService.ts
│       │   │   ├── BKService.ts
│       │   │   ├── RaporService.ts
│       │   │   └── NotificationService.ts
│       │   │
│       │   ├── middleware/
│       │   │   ├── authMiddleware.ts
│       │   │   ├── roleMiddleware.ts
│       │   │   ├── errorHandler.ts
│       │   │   ├── requestLogger.ts
│       │   │   └── rateLimiter.ts
│       │   │
│       │   ├── routes/
│       │   │   ├── authRoutes.ts
│       │   │   ├── userRoutes.ts
│       │   │   ├── akademikRoutes.ts
│       │   │   ├── presensiRoutes.ts
│       │   │   ├── nilaiRoutes.ts
│       │   │   ├── elearningRoutes.ts
│       │   │   ├── bkRoutes.ts
│       │   │   ├── ekstrakurikulerRoutes.ts
│       │   │   └── adminRoutes.ts
│       │   │
│       │   ├── models/                 # Prisma/TypeORM models (or .ts definitions)
│       │   │   ├── User.ts
│       │   │   ├── Siswa.ts
│       │   │   ├── Guru.ts
│       │   │   ├── Kelas.ts
│       │   │   ├── Presensi.ts
│       │   │   ├── Nilai.ts
│       │   │   └── others...
│       │   │
│       │   ├── utils/
│       │   │   ├── jwt.ts
│       │   │   ├── bcrypt.ts
│       │   │   ├── validators.ts
│       │   │   ├── errorHandler.ts
│       │   │   ├── logger.ts
│       │   │   ├── emailService.ts
│       │   │   ├── fileUpload.ts
│       │   │   └── constants.ts
│       │   │
│       │   ├── config/
│       │   │   ├── database.ts         # DB connection
│       │   │   ├── redis.ts            # Redis connection
│       │   │   ├── env.ts              # Environment config
│       │   │   └── cors.ts
│       │   │
│       │   ├── types/
│       │   │   └── index.ts
│       │   │
│       │   ├── cron/
│       │   │   ├── generateRapor.ts    # Scheduled task
│       │   │   ├── backupDatabase.ts
│       │   │   └── cleanupFiles.ts
│       │   │
│       │   └── app.ts                  # Express app setup
│       │
│       ├── prisma/
│       │   ├── schema.prisma           # Prisma schema
│       │   ├── migrations/
│       │   └── seed.ts                 # Database seeding
│       │
│       ├── tests/
│       │   ├── unit/
│       │   ├── integration/
│       │   └── e2e/
│       │
│       ├── .env
│       ├── .env.example
│       ├── tsconfig.json
│       ├── package.json
│       ├── nodemon.json
│       └── README.md
│
├── shared/
│   ├── types/
│   │   ├── index.ts
│   │   ├── auth.ts
│   │   ├── user.ts
│   │   ├── api.ts
│   │   └── common.ts
│   │
│   ├── utils/
│   │   ├── validation.ts
│   │   ├── formatting.ts
│   │   └── constants.ts
│   │
│   └── package.json
│
├── docs/
│   ├── ARCHITECTURE.md
│   ├── DATABASE_SCHEMA.md
│   ├── API_ENDPOINTS.md
│   ├── PROJECT_STRUCTURE.md
│   ├── CODE_SNIPPETS.md
│   ├── DEPLOYMENT.md
│   └── CONTRIBUTING.md
│
├── docker/
│   ├── Dockerfile.web
│   ├── Dockerfile.backend
│   └── docker-compose.yml
│
├── scripts/
│   ├── setup.sh
│   ├── dev.sh
│   ├── build.sh
│   ├── deploy.sh
│   └── seed-db.ts
│
├── .github/
│   └── workflows/
│       ├── ci.yml              # GitHub Actions CI
│       ├── test.yml
│       └── deploy.yml
│
├── .gitignore
├── .env.example
├── package.json               # Root monorepo package.json
├── README.md
├── tsconfig.json              # Root tsconfig
└── pnpm-workspace.yaml        # Monorepo config (using pnpm)
```

---

## 📦 PACKAGE.JSON - Root

```json
{
  "name": "sma2-akademik",
  "version": "1.0.0",
  "description": "Sistem Informasi Akademik SMA Negeri 2",
  "private": true,
  "scripts": {
    "dev": "pnpm --parallel -r dev",
    "build": "pnpm --parallel -r build",
    "start": "pnpm --filter=./apps/web start",
    "lint": "pnpm --parallel -r lint",
    "type-check": "pnpm --parallel -r type-check",
    "test": "pnpm --parallel -r test",
    "db:generate": "pnpm --filter=./apps/backend prisma generate",
    "db:migrate": "pnpm --filter=./apps/backend prisma migrate dev",
    "db:seed": "pnpm --filter=./apps/backend tsx prisma/seed.ts",
    "docker:build": "docker-compose -f docker/docker-compose.yml build",
    "docker:up": "docker-compose -f docker/docker-compose.yml up -d",
    "docker:down": "docker-compose -f docker/docker-compose.yml down"
  },
  "workspaces": [
    "apps/web",
    "apps/backend",
    "shared"
  ]
}
```

---

## 🎨 FILE PENTING

### **tailwind.config.ts** (Branding Warna Sekolah)
```javascript
import type { Config } from "tailwindcss"

const config: Config = {
  content: [
    "./app/**/*.{js,ts,jsx,tsx}",
    "./components/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        primary: {
          50: "#e8f0f9",
          100: "#c7d5f0",
          200: "#a3b8e5",
          300: "#7e99d9",
          400: "#6385d1",
          500: "#4870c8",  // Primary Blue (Identitas SMAN)
          600: "#3f64bd",
          700: "#3654ae",
          800: "#2d45a0",
          900: "#1f2e7f",
        },
        secondary: {
          500: "#10b981", // Secondary Green (accent)
        },
      },
    },
  },
  plugins: [],
}

export default config
```

---

## 📝 .ENV TEMPLATE

```bash
# Frontend (.env.local)
NEXT_PUBLIC_API_URL=http://localhost:3000/api/v1
NEXT_PUBLIC_APP_NAME=SMA Negeri 2
NEXT_PUBLIC_APP_LOGO=https://cdn.sma2.id/logo.png

# Backend API Routes
API_SECRET=your_secret_key_here_min_32_chars

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/sma2_akademik

# Redis
REDIS_URL=redis://localhost:6379

# JWT
JWT_SECRET=your_jwt_secret_min_32_chars
JWT_EXPIRE=3600
REFRESH_TOKEN_EXPIRE=86400

# Email (Nodemailer)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=noreply@sma2.id
SMTP_PASS=app_password_here
EMAIL_FROM=noreply@sma2.id

# File Upload (AWS S3)
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
AWS_S3_BUCKET=sma2-akademik
AWS_S3_REGION=ap-southeast-1

# Monitoring
SENTRY_DSN=https://...@sentry.io/...

# Environment
NODE_ENV=development
LOG_LEVEL=debug
```

---

## 🔄 Monorepo Architecture Benefits

✅ **Shared Code**: Tipe data & utilities diantara web & backend
✅ **Single Repository**: Lebih mudah manage versioning
✅ **Faster Development**: No context switching antar repo
✅ **Unified Testing & Linting**
✅ **Easier Deployment**: Single docker-compose untuk semua

---

Dokumen selanjutnya: **CODE_SNIPPETS.md** → Code snippets middleware, route guards, dan implementasi utama
