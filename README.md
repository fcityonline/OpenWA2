# 🚀 OpenWA2

<div align="center">

<img src="https://img.shields.io/badge/Node.js-22%20LTS-339933?style=for-the-badge&logo=node.js&logoColor=white" />

<img src="https://img.shields.io/badge/NestJS-Backend-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" />

<img src="https://img.shields.io/badge/WhatsApp-API-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" />

<img src="https://img.shields.io/badge/Dashboard-Web_UI-4F46E5?style=for-the-badge" />

### Modern WhatsApp API Gateway with Dashboard, Sessions, Webhooks, Messaging, Groups & Automation

</div>

---

# ✨ Requirements

Before starting, install the following software:

| Requirement       | Version    |
| ----------------- | ---------- |
| 🟢 Node.js        | **22 LTS** |
| 🔧 Git            | Latest     |
| 🐳 Docker Desktop | Optional   |

---

# 📦 Fresh Installation

## 1️⃣ Install Prerequisites

### Windows

Install:

* Node.js **22 LTS**
* Git
* Docker Desktop *(optional for container deployments)*

Verify installation:

```bash
node -v
npm -v
git --version
```

---

## 2️⃣ Clone Repository & Install Dependencies

```bash
cd C:\path\to\your\projects

git clone https://github.com/your-user/OpenWA.git

cd OpenWA

npm install
```

This installs:

* Backend dependencies
* Dashboard dependencies
* Development tooling

---

## 3️⃣ Create Environment File

Copy the example environment:

```powershell
Copy-Item .env.example .env
```

Edit `.env` and configure your deployment.

### Minimum Production Configuration

```env
NODE_ENV=production

API_PORT=2785
DASHBOARD_PORT=2886

DOMAIN=yourdomain.com

BASE_URL=https://api.yourdomain.com
DASHBOARD_URL=https://dashboard.yourdomain.com

API_MASTER_KEY=your-very-strong-random-key

CORS_ORIGINS=https://yourdomain.com

DATABASE_TYPE=sqlite

# PostgreSQL (recommended for business deployments)
# DATABASE_TYPE=postgres
# DATABASE_HOST=localhost
# DATABASE_PORT=5432
# DATABASE_NAME=openwa
# DATABASE_USERNAME=username
# DATABASE_PASSWORD=password

STORAGE_TYPE=local

# Alternative storage providers:
# STORAGE_TYPE=s3
# STORAGE_TYPE=minio
```

> ⚠️ Security Notice
>
> Never use the default development API key in production.
>
> Generate a strong random key and use it for all API authentication.

---

## 4️⃣ Build Application

```bash
npm run build
```

A successful build will generate the production-ready files inside:

```text
dist/
```

---

# ▶️ Start OpenWA

```bash
npx -y node@22 dist/main
```

You should see output similar to:

```text
Dashboard: http://localhost:2886
API Docs: http://localhost:2785/api/docs
```

---

# 🌐 Default Services

| Service      | URL                              |
| ------------ | -------------------------------- |
| Dashboard    | http://localhost:2886            |
| API Docs     | http://localhost:2785/api/docs   |
| Health Check | http://localhost:2785/api/health |

---

# 🔐 Production Recommendations

### Use HTTPS

```text
https://api.yourdomain.com
https://dashboard.yourdomain.com
```

### Use PostgreSQL

Recommended for:

* Large deployments
* Multiple sessions
* High message volume
* Business environments

### Use External Storage

Recommended options:

* Amazon S3
* MinIO

for media and file persistence.

---

# 🛠 Troubleshooting

### Port Already In Use

```text
Error: listen EADDRINUSE
```

Find the process:

```powershell
netstat -ano | findstr :2785
```

Terminate it:

```powershell
taskkill /PID <PID> /F
```

Then restart OpenWA.

---

# ❤️ Built With

* Node.js 22 LTS
* NestJS
* TypeORM
* WhatsApp Web.js
* SQLite / PostgreSQL

---

<div align="center">

### 🚀 Ready to launch WhatsApp API infrastructure

</div>
