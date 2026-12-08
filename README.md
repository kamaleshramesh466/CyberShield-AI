# CyberShield AI

**Tagline:** *Your Digital Bodyguard, Before You Click.*

CyberShield AI is a full-stack cybersecurity awareness and fraud-detection web application designed for students, senior citizens, online banking users, families, working professionals, small businesses, and educational institutions.

---

## Core Features

- **AI Message Scanner (`/scanner/message`)**: Inspects WhatsApp, SMS, email, social media, and payment messages for OTP/password requests, urgent payment traps, fake prizes, impersonation, shortened URLs, and embedded phishing links.
- **SSRF-Safe Website & URL Scanner (`/scanner/url`)**: Analyzes URL structure, HTTPS status, lookalike/typosquatted domains, Punycode (`xn--`), shortened links, and optional Google Safe Browsing reputation feeds without blindly fetching arbitrary URLs or exposing internal network addresses.
- **Screenshot OCR Scanner (`/scanner/screenshot`)**: Accepts JPG, JPEG, and PNG screenshots (max 5 MB), verifies file magic bytes, extracts text strictly in memory with `tesseract.js` (never storing uploaded images permanently on disk), and generates a threat report.
- **Threat Analysis Reports (`/reports`, `/reports/:id`)**: Formal reports with Scan ID, date, risk score (0–100), risk level (`LOW`, `MEDIUM`, `HIGH`), `AI_ASSISTED` vs. `RULE_BASED` transparency badge, detected findings, recommendations, limitations, TXT export, Print/PDF, and user feedback.
- **Cyber Awareness Academy (`/academy`, `/academy/:id`)**: 9 seeded interactive lessons with real-world scam examples, step-by-step safety guides, personalized recommended learning paths, and PostgreSQL-backed completion history.
- **User Dashboard & Scan History (`/dashboard`, `/history`)**: Real PostgreSQL statistics, interactive Recharts trend graphs, filterable scan history, and strict per-user isolation (IDOR protection).
- **Profile, Privacy Settings & Admin Console (`/profile`, `/settings`, `/admin`)**: Manage profile details, opt in/out of external AI analysis, change passwords, and view platform-wide telemetry and `SecurityAuditLog` entries (Admin role only).

---

## Technology Stack

- **Frontend**: React 19, TypeScript, Vite, Tailwind CSS, Lucide Icons, Recharts
- **Backend**: Node.js, Express.js, TypeScript, Zod, Multer v2, Tesseract.js
- **Database**: PostgreSQL + Prisma ORM (`@prisma/client`)
- **Security**: `bcryptjs` password hashing, HTTP-only JWT cookies, Helmet headers, CORS, `express-rate-limit`, SSRF guard, magic-byte upload validation, and audit logging

---

## Project Structure

```text
c:\Cybershield AI\
├── .env.example              # Environment variable template
├── package.json              # Root scripts for server and client
├── server\                   # Express + TypeScript + Prisma backend
│   ├── prisma\
│   │   ├── schema.prisma     # 7 PostgreSQL models
│   │   └── seed.ts           # 9 Cyber Awareness Academy lessons
│   ├── src\
│   │   ├── ai\               # Modular analyzers, risk scorer, AI provider & fallback
│   │   ├── config\           # Env validation
│   │   ├── middleware\       # Auth, RBAC, rate limits, validation, error handler
│   │   ├── modules\          # auth, scans, reports, academy, dashboard, admin
│   │   └── utils\            # SSRF guard, image magic-byte check, audit log
│   └── tests\                # Vitest + Supertest unit & integration tests
└── client\                   # React + Vite + Tailwind frontend
    └── src\
        ├── api\              # Typed REST API client
        ├── components\       # Layout, ProtectedRoute, RiskBadge, ScanResultCard
        ├── context\          # AuthContext
        └── pages\            # All 13 application pages
```

---

## Beginner Setup Guide (Local Windows / PowerShell)

> **Windows PowerShell Tip:** On systems where PowerShell blocks `.ps1` scripts, use `npm.cmd` instead of `npm` (for example, `npm.cmd run test`).

### 1. Install Dependencies
From `c:\Cybershield AI`:
```powershell
npm.cmd --prefix server install
npm.cmd --prefix client install
```

### 2. Set Up PostgreSQL Database
1. Open **pgAdmin 4** (installed with PostgreSQL).
2. Expand **Servers → PostgreSQL → Databases**, right-click **Databases → Create → Database…**, name it `cybershield_ai`, and click **Save**.
3. Copy `.env.example` to `server\.env` and update `DATABASE_URL` with your PostgreSQL username and password, plus a long random `JWT_SECRET`:
   ```env
   DATABASE_URL="postgresql://postgres:YOUR_PASSWORD@localhost:5432/cybershield_ai?schema=public"
   JWT_SECRET="replace-with-a-long-random-secret-key-at-least-32-chars"
   ```

### 3. Generate Prisma Client, Run Migrations & Seed Lessons
```powershell
npm.cmd --prefix server run prisma:generate
npm.cmd --prefix server run prisma:migrate -- --name init
npm.cmd --prefix server run prisma:seed
```

### 4. Start the Application (2 Terminals)
- **Terminal 1 (Backend API on port 4000):**
  ```powershell
  npm.cmd run dev:server
  ```
- **Terminal 2 (Frontend UI on port 5173):**
  ```powershell
  npm.cmd run dev:client
  ```
- Open your browser to **`http://localhost:5173`**.
- You can verify the backend health endpoint at **`http://localhost:4000/api/health`**.

---

## Optional: Enabling External AI & URL Reputation

By default, `AI_PROVIDER="none"` runs 100% locally using CyberShield AI's deterministic rule-based engine.

To enable AI-assisted explanations (optional):
1. In `server/.env`, set:
   ```env
   AI_PROVIDER="openai"   # or "gemini"
   AI_API_KEY="your-secret-api-key"
   AI_MODEL="gpt-4o-mini" # or "gemini-2.0-flash"
   ```
2. Restart the backend server (`npm.cmd run dev:server`).
3. In the app, go to **Settings (`/settings`)** and enable **Allow AI-Assisted Analysis** for your account. If the AI provider is ever unreachable or disabled, CyberShield AI automatically falls back to rule-based analysis.

---

## Optional: Creating an Admin User for `/admin`

For security, public registration (`POST /api/auth/register`) always creates standard `USER` accounts. To test the **Admin Security Console (`/admin`)**:
1. Register a normal account in the app.
2. In **pgAdmin 4** (Query Tool on `cybershield_ai`), run:
   ```sql
   UPDATE "User" SET role = 'ADMIN' WHERE email = 'your-email@example.com';
   ```
3. Refresh the page—**Admin Console** will appear in your sidebar.

---

## Testing & Verification Commands

Run all checks from `c:\Cybershield AI`:

```powershell
# TypeScript checks (server + client)
npm.cmd run typecheck

# ESLint checks (server + client)
npm.cmd run lint

# Automated unit & PostgreSQL integration tests (server + client)
npm.cmd run test

# Production builds (server/dist + client/dist)
npm.cmd run build
```

---

## Production Deployment Checklist

1. **Environment Variables**:
   - Set `NODE_ENV=production`.
   - Set `CLIENT_URL` to your exact HTTPS frontend origin (e.g., `https://app.cybershield.example`).
   - Use a strong 32+ character `JWT_SECRET` and managed PostgreSQL `DATABASE_URL` with SSL (`?sslmode=require` if required by your host).
2. **Database Migrations & Seeding**:
   ```bash
   npx prisma migrate deploy
   npm --prefix server run prisma:seed
   ```
3. **Build & Run**:
   ```bash
   npm run build
   node server/dist/index.js
   ```
   Serve `client/dist` via Nginx, Cloudflare Pages, Vercel, or Express static hosting behind HTTPS (required for `Secure` HTTP-only cookies in production).
