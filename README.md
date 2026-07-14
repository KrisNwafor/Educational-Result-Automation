<div align="center">

# 🤖 Educational Result Automation

### Headless Browser Automation for Nigerian Exam Result Checking

[![Node.js](https://img.shields.io/badge/Node.js-18-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org)
[![Puppeteer](https://img.shields.io/badge/Puppeteer-21-40B5A4?style=for-the-badge&logo=puppeteer&logoColor=white)](https://pptr.dev)
[![PM2](https://img.shields.io/badge/PM2-Managed-2B037A?style=for-the-badge&logo=pm2&logoColor=white)](https://pm2.keymetrics.io)
[![Platform](https://img.shields.io/badge/Platform-Linux%20VPS-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://ubuntu.com)
[![Status](https://img.shields.io/badge/Status-Production-00C851?style=for-the-badge)](https://knowittuition.ng)

*Automated result checking for WAEC, NECO, NABTEB, NBAIS and JAMB — eliminating manual lookups for thousands of Nigerian students.*

</div>

---

## 📱 Platform Showcase

### Result Verification Portals (User Interfaces)

<table>
  <tr>
    <td align="center"><b>WAEC Portal Selector</b></td>
    <td align="center"><b>NECO Details Form</b></td>
    <td align="center"><b>WAEC Credentials Check (Dark Mode)</b></td>
  </tr>
  <tr>
    <td><img src="assets/waec-landing.jpg" width="220" alt="WAEC Result Selector"/></td>
    <td><img src="assets/neco-details.jpg" width="220" alt="NECO Details"/></td>
    <td><img src="assets/waec-details-dark.jpg" width="220" alt="WAEC Details Dark"/></td>
  </tr>
</table>

<br/>

### Client Verification History Logs

<table>
  <tr>
    <td align="center"><b>Result Verification History (Light Mode)</b></td>
    <td align="center"><b>Result Verification History (Dark Mode)</b></td>
  </tr>
  <tr>
    <td><img src="assets/check-history-light.jpg" width="220" alt="History Light"/></td>
    <td><img src="assets/check-history-dark.jpg" width="220" alt="History Dark"/></td>
  </tr>
</table>

Students enter their exam number, select their exam body and year — the automation engine handles the rest in seconds, returning structured results directly to the app.

---

## 🚀 What It Does

This service is a **headless browser automation engine** that:

| Capability | Detail |
|---|---|
| 🎓 **WAEC Result Checking** | Navigates the WAEC portal, inputs credentials, extracts subject grades |
| 📋 **NECO Result Checking** | Automates the NECO results portal end-to-end |
| 🏛️ **NABTEB Result Checking** | Handles NABTEB's multi-step verification flow |
| 🏫 **NBAIS Result Checking** | Automates the NBAIS Islamiyya result portal |
| 📝 **JAMB Vending** | Automates JAMB PIN purchases and profile updates |
| 🔄 **Auto/Manual Mode Toggle** | Admin can switch between automated and manual-queue mode in real time |
| 📊 **Queue Management** | Incoming requests are queued, processed in order, results stored in DB |
| 🔁 **Retry Logic** | Failed checks are automatically retried with exponential backoff |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                  CLIENT REQUEST                         │
│         (Mobile App / Web Portal / WhatsApp Bot)        │
└───────────────────────┬─────────────────────────────────┘
                        │  POST /result-check
                        ▼
┌─────────────────────────────────────────────────────────┐
│              SPINAL API  (api.knowittuition.ng)         │
│                                                         │
│   ┌─────────────────────────────────────────────────┐   │
│   │           Result Check Controller               │   │
│   │                                                 │   │
│   │  if (mode === 'auto')  ──────────────────────┐  │   │
│   │  if (mode === 'manual') → queue for admin    │  │   │
│   └─────────────────────────────────────────────┬┘  │   │
└─────────────────────────────────────────────────┼───┘   
                                                  │ HTTP call
                                                  ▼
┌─────────────────────────────────────────────────────────┐
│           KNOWIT SCRAPER  (VPS — PM2 managed)           │
│                                                         │
│   ┌───────────┐   ┌───────────┐   ┌────────────────┐   │
│   │  Express  │   │   Queue   │   │  Session Pool  │   │
│   │  Router   │──▶│  Manager  │──▶│  (Browsers)    │   │
│   └───────────┘   └───────────┘   └───────┬────────┘   │
│                                           │            │
│   ┌───────────────────────────────────────▼──────────┐ │
│   │              Puppeteer Engine                    │ │
│   │                                                  │ │
│   │  ┌──────────┐ ┌──────────┐ ┌──────────────────┐ │ │
│   │  │  WAEC    │ │  NECO    │ │ NABTEB / NBAIS   │ │ │
│   │  │ Scraper  │ │ Scraper  │ │    Scrapers      │ │ │
│   │  └──────────┘ └──────────┘ └──────────────────┘ │ │
│   └──────────────────────────────────────────────────┘ │
└───────────────────────┬─────────────────────────────────┘
                        │  Structured JSON result
                        ▼
              Stored in MySQL DB
              + Returned to student
```

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **Node.js 18** | Runtime |
| **Express.js** | Internal REST API (called by main API server) |
| **Puppeteer 21** | Headless Chromium browser automation |
| **PM2** | Process manager — auto-restart, clustering, log management |
| **MySQL / MariaDB** | Result storage and job queue persistence |
| **Ubuntu VPS** | Dedicated server for CPU-intensive browser processes |

---

## 📁 Project Structure

```
knowit-scraper/
├── server.js                    # Express entry point + queue orchestrator
├── ecosystem.config.js          # PM2 process config
│
├── scrapers/
│   ├── waecScraper.js           # WAEC portal automation
│   ├── necoScraper.js           # NECO portal automation
│   ├── nabtebScraper.js         # NABTEB portal automation
│   ├── nbaisScraper.js          # NBAIS Islamiyya portal automation
│   └── jambScraper.js           # JAMB vending automation
│
├── utils/
│   ├── browserPool.js           # Reusable Chromium instance pool
│   ├── retryHandler.js          # Exponential backoff retry logic
│   ├── queueManager.js          # Job queue with priority support
│   └── resultParser.js          # Normalizes raw HTML → structured JSON
│
└── config/
    └── index.js                 # Environment config
```

---

## 🔌 Internal API — Endpoints

The scraper runs as an **internal microservice** (not public-facing). Only the main Spinal API communicates with it over a private network.

```http
POST /check-result
# Body: { examType, examNumber, examYear, candidateName? }
# Returns: { status, studentName, subjects: [{ name, grade, remarks }] }

POST /jamb/vend
# Body: { profileCode, examYear }
# Returns: { status, pin, transactionRef }

GET  /health
# Returns: { status: "ok", queueDepth, activeBrowsers }

GET  /queue/status
# Returns current job queue depth and processing stats
```

---

## 🧠 Key Engineering Decisions

### Browser Session Pooling
Launching a new Chromium instance per request is expensive (~2s cold start). Instead, the scraper maintains a **warm pool** of pre-launched browser sessions:

```js
// Pseudocode — actual implementation kept private
class BrowserPool {
  constructor(poolSize = 3) {
    this.pool = [];
    this.poolSize = poolSize;
  }

  async acquire() {
    // Return an idle browser from pool, or launch new if below cap
    const idle = this.pool.find(b => !b.inUse);
    if (idle) {
      idle.inUse = true;
      return idle.browser;
    }
    if (this.pool.length < this.poolSize) {
      return await this.launchNew();
    }
    // Queue the request until a browser is free
    return await this.waitForFree();
  }

  release(browser) {
    const entry = this.pool.find(b => b.browser === browser);
    if (entry) entry.inUse = false;
  }
}
```

### Intelligent Retry with Backoff
Exam portals are unreliable — timeouts and CAPTCHAs are common. Failed requests are retried with exponential backoff:

```js
async function withRetry(fn, { maxAttempts = 3, baseDelay = 1500 } = {}) {
  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    try {
      return await fn();
    } catch (err) {
      if (attempt === maxAttempts) throw err;
      const delay = baseDelay * Math.pow(2, attempt - 1); // 1.5s, 3s, 6s
      await sleep(delay);
    }
  }
}
```

### Auto / Manual Mode Toggle
Admins can switch the entire result checking system between `auto` (scraper handles it) and `manual` (admin processes manually) without restarting any server — persisted in the database and hot-reloaded:

```
Admin Portal → Toggle switch → PUT /api/admin/settings/result-check-mode
  → Updates system_settings table
  → Main API reloads mode on next request
  → Scraper continues running (just won't receive jobs in manual mode)
```

### Result Normalisation
Each exam body returns HTML in a different format. A result parser normalises all outputs into a consistent schema:

```js
// Output always looks the same regardless of source:
{
  "studentName": "CHIDERA OKONKWO",
  "examType": "WAEC",
  "examYear": "2024",
  "status": "found",
  "subjects": [
    { "name": "Mathematics",       "grade": "A1", "remarks": "Distinction" },
    { "name": "English Language",  "grade": "B2", "remarks": "Credit"      },
    { "name": "Physics",           "grade": "C4", "remarks": "Credit"      }
  ],
  "checkedAt": "2024-07-14T10:32:00Z"
}
```

---

## ⚙️ Deployment

The scraper runs on a **dedicated Linux VPS** (separate from the web server) to isolate the CPU and memory load of headless browsers from the main API.

```bash
# Install & start
npm install
pm2 start ecosystem.config.js
pm2 save

# Monitor
pm2 monit
pm2 logs knowit-scraper

# Restart after code update
pm2 restart knowit-scraper
```

**PM2 Config:**
```js
// ecosystem.config.js
module.exports = {
  apps: [{
    name: 'knowit-scraper',
    script: 'server.js',
    instances: 1,          // Single instance — browser pool handles concurrency
    autorestart: true,
    watch: false,
    max_memory_restart: '1G',
    env: {
      NODE_ENV: 'production',
      PORT: 4000
    }
  }]
};
```

---

## 📊 Supported Exam Bodies

| Exam Body | Full Name | Results Available |
|---|---|---|
| **WAEC** | West African Examinations Council | WASSCE, GCE |
| **NECO** | National Examinations Council | SSCE, GCE, BECE |
| **NABTEB** | National Business & Technical Examinations Board | NBC, NBE, NABTEB GCE |
| **NBAIS** | National Board for Arabic and Islamic Studies | Islamiyya results |
| **JAMB** | Joint Admissions and Matriculation Board | UTME PIN vending |

---

## 🌍 Integration with Main Platform

```
Student on KnowitTuition app
  → Selects "Check Result"
  → Enters exam number + type
  → Main API checks processing mode:
      ├── AUTO  → Forwards to scraper → result returned in ~8–15 seconds
      └── MANUAL → Queued → Admin processes → Student notified by email/WhatsApp
```

---

## 👨‍💻 About the Developer

Built by **Christopher Nwafor** — powering automated exam result delivery for thousands of Nigerian students.

[![Main Platform](https://img.shields.io/badge/Main%20Platform-KnowitTuition-6C63FF?style=for-the-badge)](https://github.com/KrisNwafor/Bill-Payment-Platform)
[![GitHub](https://img.shields.io/badge/GitHub-KrisNwafor-181717?style=for-the-badge&logo=github)](https://github.com/KrisNwafor)

---

> ⚠️ *This is a public showcase repository. The production scraper source code is kept private to protect automation logic and exam portal integrations.*
