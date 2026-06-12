# 🚀 PANDUAN SETUP & MENJALANKAN APLIKASI

## Prerequisites (Sebelum Memulai)

Pastikan Anda sudah menginstall:

- **Node.js 18+** → [https://nodejs.org](https://nodejs.org)
- **Git** → [https://git-scm.com](https://git-scm.com)
- **PostgreSQL 15+** → [https://www.postgresql.org](https://www.postgresql.org)
- **Redis** (optional) → [https://redis.io](https://redis.io)
- **Docker & Docker Compose** (optional, untuk quick start) → [https://docker.com](https://docker.com)

---

## ⚡ QUICK START (Tercepat - Dengan Docker)

Jika Anda sudah install Docker, setup bisa dilakukan dalam 5 menit:

```bash
# 1. Clone repository
git clone https://github.com/syafeifeyy94-byte/WEB-SEKOLAH-SMA.git
cd WEB-SEKOLAH-SMA

# 2. Copy environment file
cp .env.example .env.local

# 3. Start dengan Docker Compose
docker-compose up -d

# 4. Setup database
docker-compose exec web npx prisma migrate dev
docker-compose exec web npx prisma db seed

# 5. Buka browser
# Frontend: http://localhost:3000
# API: http://localhost:3000/api/v1
```

---

## 📋 SETUP MANUAL (Lengkap - Tanpa Docker)

### **Step 1: Clone Repository**

```bash
git clone https://github.com/syafeifeyy94-byte/WEB-SEKOLAH-SMA.git
cd WEB-SEKOLAH-SMA
```

---

### **Step 2: Install Dependencies**

```bash
# Install dependencies root project
npm install
# atau jika gunakan pnpm
pnpm install
```

---

### **Step 3: Setup Database PostgreSQL**

#### **3.1 Create Database**

```bash
# Login ke PostgreSQL
psql -U postgres

# Di dalam psql shell:
CREATE DATABASE sma2_akademik;
CREATE USER sma2_dev WITH PASSWORD 'your_secure_password';
ALTER ROLE sma2_dev SET client_encoding TO 'utf8';
ALTER ROLE sma2_dev SET default_transaction_isolation TO 'read committed';
ALTER ROLE sma2_dev SET default_transaction_deferrable TO on;
ALTER ROLE sma2_dev SET default_time_zone TO 'UTC';
GRANT ALL PRIVILEGES ON DATABASE sma2_akademik TO sma2_dev;
\q  # Exit psql
```

#### **3.2 Setup Environment Variables**

```bash
# Copy template .env
cp .env.example .env.local

# Edit .env.local dengan text editor
nano .env.local
# atau gunakan VS Code
code .env.local
```

**Isi .env.local seperti ini:**

```bash
# Database
DATABASE_URL="postgresql://sma2_dev:your_secure_password@localhost:5432/sma2_akademik"

# NextAuth
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="$(openssl rand -base64 32)"

# JWT
JWT_SECRET="$(openssl rand -base64 32)"
REFRESH_TOKEN_SECRET="$(openssl rand -base64 32)"

# API
NEXT_PUBLIC_API_URL="http://localhost:3000/api/v1"

# Environment
NODE_ENV="development"

# Redis (optional)
REDIS_URL="redis://localhost:6379"

# Email (Nodemailer)
SMTP_HOST="smtp.gmail.com"
SMTP_PORT=587
SMTP_USER="your-email@gmail.com"
SMTP_PASS="your-app-password"

# AWS S3 (optional, untuk file upload)
AWS_ACCESS_KEY_ID="your_access_key"
AWS_SECRET_ACCESS_KEY="your_secret_key"
AWS_S3_BUCKET="sma2-akademik"
AWS_S3_REGION="ap-southeast-1"
```

---

### **Step 4: Setup Frontend (Next.js)**

```bash
# Go to frontend directory
cd apps/web

# Install dependencies
npm install

# Generate Prisma Client
npx prisma generate

# Run database migration
npx prisma migrate dev --name init

# Seed database (opsional - untuk test data)
npx prisma db seed

# Start development server
npm run dev
```

**Output:**
```
> ready - started server on 0.0.0.0:3000, url: http://localhost:3000
```

Buka browser → **http://localhost:3000** ✅

---

### **Step 5: Setup Backend (Optional - Jika Menggunakan Express.js)**

```bash
# Go to backend directory
cd apps/backend

# Install dependencies
npm install

# Setup environment
cp .env.example .env

# Start server
npm run dev
```

**Output:**
```
Server running on http://localhost:5000/api/v1
```

---

## 🔐 DEFAULT LOGIN CREDENTIALS

Setelah seed database, gunakan credentials berikut untuk login:

| Role | Identifier | Password | Username |
|------|-----------|----------|----------|
| **Admin** | admin@sma2.id | Admin@123456 | Operator |
| **Guru** | guru001@sma2.id | Guru@123456 | Budi Santoso |
| **Siswa** | 0012345678 (NISN) | Siswa@123456 | Ahmad Riza |
| **Orang Tua** | orangtua@sma2.id | OrangTua@123456 | Orang Tua Ahmad |

> **Catatan:** Ubah password ini setelah login pertama kali untuk production!

---

## ✅ VERIFY SETUP BERHASIL

### **Check Services Running**

```bash
# Check Frontend
curl http://localhost:3000
# Should return HTML

# Check API
curl http://localhost:3000/api/v1/auth/login
# Should return API response

# Check Database
psql -U sma2_dev -d sma2_akademik -c "SELECT version();"
# Should show PostgreSQL version

# Check Redis (if using)
redis-cli ping
# Should return PONG
```

### **Visual Check**

- [ ] Buka http://localhost:3000 → Tampil halaman login
- [ ] Login dengan credentials di atas
- [ ] Lihat dashboard sesuai role
- [ ] Cek browser console (F12) → tidak ada error
- [ ] Check network tab → API responses 200-201 status

---

## 📊 DATABASE MIGRATIONS

### **Apply Migrations**

```bash
# Auto-apply migration (create jika belum ada)
npx prisma migrate dev

# Generate migration file tanpa apply
npx prisma migrate dev --create-only

# Reset database (delete all data!)
npx prisma migrate reset

# Check migration status
npx prisma migrate status
```

### **Seed Database (Insert Test Data)**

```bash
# Seed dengan predefined data
npx prisma db seed

# Atau edit file seed di:
# apps/web/prisma/seed.ts
```

---

## 🐳 DOCKER COMMANDS

Jika menggunakan Docker Compose:

```bash
# Start services (background)
docker-compose up -d

# Stop services
docker-compose down

# View logs
docker-compose logs -f

# Execute command di container
docker-compose exec web npm run dev

# Rebuild images
docker-compose build --no-cache

# Remove volumes (hapus data!)
docker-compose down -v
```

---

## 🧪 TESTING

### **Run Tests**

```bash
# Unit tests
npm run test

# Integration tests
npm run test:integration

# E2E tests
npm run test:e2e

# Test coverage
npm run test:coverage
```

---

## 📚 DEVELOPMENT COMMANDS

```bash
# Start dev server dengan hot reload
npm run dev

# Build untuk production
npm run build

# Run production build
npm run start

# Lint & format code
npm run lint
npm run format

# Type check
npm run type-check

# Generate API documentation
npm run docs
```

---

## 🔌 IMPORTANT PORTS

| Service | Port | URL |
|---------|------|-----|
| **Frontend (Next.js)** | 3000 | http://localhost:3000 |
| **Backend API (Express)** | 5000 | http://localhost:5000/api/v1 |
| **PostgreSQL** | 5432 | localhost:5432 |
| **Redis** | 6379 | localhost:6379 |
| **pgAdmin** | 5050 | http://localhost:5050 (if Docker) |
| **Adminer** | 8080 | http://localhost:8080 (if Docker) |

---

## 🐛 TROUBLESHOOTING

### **Port Already in Use**

```bash
# Find process using port 3000
lsof -i :3000

# Kill process
kill -9 <PID>

# Or use different port
npm run dev -- -p 3001
```

### **Database Connection Failed**

```bash
# Check PostgreSQL status
sudo service postgresql status

# Start PostgreSQL (Linux)
sudo service postgresql start

# Check connection
psql -U sma2_dev -d sma2_akademik -c "\dt"

# Verify DATABASE_URL di .env.local
echo $DATABASE_URL
```

### **Prisma Migration Error**

```bash
# Clear Prisma cache
rm -rf node_modules/.prisma

# Regenerate
npx prisma generate

# Try migrate again
npx prisma migrate dev
```

### **Module Not Found**

```bash
# Clear node_modules & reinstall
rm -rf node_modules package-lock.json
npm install

# Clear npm cache
npm cache clean --force
```

### **NextAuth Login Not Working**

```bash
# Check NEXTAUTH_SECRET
echo $NEXTAUTH_SECRET

# Generate new secret
openssl rand -base64 32

# Update .env.local
NEXTAUTH_SECRET="<generated-secret>"
```

---

## 📁 FILE STRUCTURE SETELAH SETUP

```
WEB-SEKOLAH-SMA/
├── .env.local                  ✅ Environment variables
├── .env.example                📋 Template .env
├── package.json
├── README.md
├── SETUP.md (file ini)
│
├── apps/
│   ├── web/
│   │   ├── .next/              🚀 Build output (auto-generated)
│   │   ├── node_modules/       📦 Dependencies
│   │   ├── app/
│   │   ├── components/
│   │   ├── .env.local
│   │   ├── package.json
│   │   └── next.config.js
│   │
│   └── backend/ (optional)
│       ├── node_modules/
│       ├── src/
│       ├── .env
│       └── package.json
│
├── prisma/
│   ├── schema.prisma           🗄️ Database schema
│   └── migrations/             📜 Migration files
│
└── docs/
    ├── 01-ARCHITECTURE.md
    ├── 02-DATABASE_SCHEMA.md
    ├── 03-API_ENDPOINTS.md
    ├── 04-PROJECT_STRUCTURE.md
    ├── 05-CODE_SNIPPETS.md
    └── 06-IMPLEMENTATION_GUIDE.md
```

---

## 🚢 DEPLOYMENT

### **Deploy to Vercel (Recommended for Next.js)**

```bash
# 1. Push ke GitHub
git add .
git commit -m "Ready for deployment"
git push origin main

# 2. Connect ke Vercel
# Visit: https://vercel.com/new

# 3. Select project → Import

# 4. Set Environment Variables di Vercel dashboard
# DATABASE_URL, NEXTAUTH_SECRET, JWT_SECRET, etc.

# 5. Deploy!
```

### **Deploy to Railway / Render**

Similar process:
1. Connect GitHub repo
2. Set environment variables
3. Deploy

---

## 📞 FREQUENTLY ASKED QUESTIONS

**Q: Aplikasi berjalan lambat?**
- A: Cek indexing di database, clear .next cache, enable Redis caching

**Q: Login gagal?**
- A: Check .env variables, verify database connection, check credentials

**Q: Berapa minimum resources yang dibutuhkan?**
- A: CPU 2-core, RAM 2GB, Storage 20GB untuk development. 4GB+ untuk production

**Q: Bisa dihost di shared hosting?**
- A: Tidak recommended (perlu Node.js). Gunakan VPS, Railway, atau Vercel

**Q: Bagaimana backup database?**
- A: `pg_dump -U sma2_dev sma2_akademik > backup.sql`

---

## 🎉 SELAMAT!

Setup selesai! Aplikasi siap untuk development. 

**Next Steps:**
1. Familiarize dengan codebase (baca blueprint docs)
2. Customize branding & warna sesuai sekolah
3. Setup user accounts
4. Mulai development fitur tambahan

---

## 📞 SUPPORT

- **GitHub Issues:** https://github.com/syafeifeyy94-byte/WEB-SEKOLAH-SMA/issues
- **Documentation:** Lihat folder `/docs`
- **Questions:** Buat discussion di GitHub

**Last Updated:** 2024-06-12
