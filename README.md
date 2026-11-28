<div align="center">

# 📊 BPAP

### Blistering Production Analytics Platform

**JOSWE Pharmaceutical Company**

![Node.js](https://img.shields.io/badge/Node.js-API_on_port_5000-339933?logo=nodedotjs&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-database-CC2927?logo=microsoftsqlserver&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT_+_roles-orange)
![Frontend](https://img.shields.io/badge/Frontend-HTML_pages-E34F26?logo=html5&logoColor=white)

[Structure](#-project-structure) • [Quick start](#-quick-start) • [Default login](#-default-login) • [API](#-api-base-url)

</div>

---

## ✨ Overview

The frontend (HTML pages) and the backend (Node.js API server) of BPAP, the production data entry and analytics platform for the Blistering department.

```mermaid
flowchart LR
    H["🖥️ HTML pages<br/>Dashboard · Activity Log · Batch Info ·<br/>Delay & Notes · Summary"] -->|"fetch()"| A["⚙️ Node.js API<br/>localhost:5000/api"]
    A --> D[("🗄️ SQL Server")]
```

<!--
📸 Add screenshots here (recommended!). Example:

<p align="center">
  <img src="docs/screenshots/dashboard.png" width="48%" alt="Dashboard">
  <img src="docs/screenshots/activity-log.png" width="48%" alt="Activity Log">
</p>
-->

---

## 🖥️ Frontend pages

| Page | File | Purpose |
| --- | --- | --- |
| 🔑 **Login / session entry** | `JOSWE_Production_Line-UI-Front.html` | Main login / session entry page |
| 📊 **Dashboard** | `Dashboard.html` | KPI dashboard |
| 📝 **Activity Log** | `Activity Log.html` | Production records log |
| 📦 **Batch Info** | `Batch Info.html` | Batch information |
| ⏱️ **Delay & Notes** | `Delay & Notes.html` | Delay / downtime entry |
| 📋 **Summary** | `Summary.html` | Summary & export page |

---

## 📁 Project structure

<details open>
<summary><b>Click to collapse</b></summary>

<br>

```
JOSWE-UI/                              ← Root project folder
│
├── 📄 JOSWE_Production_Line-UI-Front.html   ← Main login / session entry page
├── 📄 Dashboard.html                        ← KPI dashboard
├── 📄 Activity Log.html                     ← Production records log
├── 📄 Batch Info.html                       ← Batch information
├── 📄 Delay & Notes.html                    ← Delay / downtime entry
├── 📄 Summary.html                          ← Summary & export page
│
└── backend/                           ← Node.js API server
    ├── server.js                      ← Entry point (port 5000)
    ├── package.json
    ├── .env                           ← Your config (create from .env.example)
    ├── .env.example
    ├── SETUP.md                       ← Detailed setup guide
    ├── POSTMAN_COLLECTION.json        ← API test collection
    │
    ├── config/
    │   ├── db.js                      ← SQL Server connection
    │   └── schema.sql                 ← Run this first in SQL Server
    │
    ├── controllers/
    │   ├── authController.js
    │   ├── productionController.js
    │   ├── dashboardController.js
    │   └── exportController.js
    │
    ├── middleware/
    │   ├── auth.js                    ← JWT verification
    │   ├── roles.js                   ← Role-based access
    │   ├── errorHandler.js
    │   ├── requestLogger.js
    │   └── validate.js
    │
    ├── routes/
    │   ├── auth.js
    │   ├── production.js
    │   ├── dashboard.js
    │   ├── audit.js
    │   └── export.js
    │
    ├── services/
    │   ├── auditService.js            ← Append-only audit trail
    │   ├── kpiService.js              ← OEE, efficiency, defect rate
    │   └── validationEngine.js        ← Logical validation + exceptions
    │
    └── utils/
        ├── logger.js
        ├── response.js
        ├── seedAdmin.js               ← Run once to create admin user
        └── frontendIntegration.js     ← fetch() examples for HTML pages
```

</details>

---

## ⚡ Quick start

### 1. Set up the database

Open SQL Server Management Studio and run:

```
backend/config/schema.sql
```

### 2. Configure the environment

```bash
cd backend
cp .env.example .env
# Edit .env with your SQL Server IP, password, and JWT secret
```

### 3. Install and run

```bash
cd backend
npm install
node utils/seedAdmin.js    # creates admin user (run once)
npm run dev                # starts API on http://localhost:5000
```

### 4. Open the frontend

Open `JOSWE_Production_Line-UI-Front.html` in your browser 🎉
The HTML pages call the backend at `http://localhost:5000/api`.

---

## 🔑 Default login

| Field | Value |
| --- | --- |
| Username | `admin` |
| Password | `Admin@2025` |
| Role | Analyst |

> ⚠️ **Change the password after first login.**

---

## 🔌 API base URL

```
http://localhost:5000/api
```

📘 See `backend/SETUP.md` for the full API route table and role permissions.
🧪 Import `backend/POSTMAN_COLLECTION.json` into Postman to test the API.
