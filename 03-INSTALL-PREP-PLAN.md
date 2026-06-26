# School Management System — Install & Preparation Plan

> Reference document for Cursor AI. Read this alongside `01-TECH-STACK.md` and `02-ARCHITECTURE-MODULES.md` before generating any code. This document covers environment setup, infrastructure provisioning, repository scaffolding, and the **Phase 0 checklist** that must be complete before Batch 1 (Foundation & Auth) begins.

---

## 1. Application Summary

| Aspect | Description |
|---|---|
| **Product type** | School Management System / ERP for Indian schools |
| **Architecture** | Modular monolith — one ASP.NET Core 9 API, one SQL Server database, one Next.js 15 frontend |
| **User portals** | Admin, Teacher, Parent, Student, Accountant — role-based route groups in a single Next.js app |
| **Core domains** | Identity, admissions, students, staff, attendance, fees, exams, timetable, homework, transport, library, hostel, inventory, accounting, notifications, reports |
| **Market context** | India-first: Razorpay (UPI/fees), WhatsApp parent communication, GST-compliant receipts, configurable board report cards |
| **Tenancy model** | Single-school per deployment first; every table carries nullable `SchoolId`/`TenantId` for future SaaS |
| **First coding batch** | Batch 1 — Foundation & Auth (see `02-ARCHITECTURE-MODULES.md` §5) |

This is a **transactional, reporting-heavy, multi-role system** — not a simple CRUD app. Payment idempotency, audit trails, role-based API authorization, and academic-year data isolation are first-class concerns from day one.

---

## 2. Infrastructure Overview

### 2.1 Runtime Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  Next.js 15 (TypeScript) — Vercel or Azure Static Web Apps  │
│  Portals: Admin │ Teacher │ Parent │ Student │ Accountant   │
└───────────────────────────┬─────────────────────────────────┘
                            │ REST/JSON + SignalR (realtime)
┌───────────────────────────▼─────────────────────────────────┐
│  ASP.NET Core 9 Web API — Azure App Service                 │
│  Identity + JWT │ MediatR │ Hangfire │ SignalR │ Serilog    │
└───────────────────────────┬─────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
  SQL Server          Azure Blob Storage   Azure Key Vault
  (Azure SQL)         (documents/PDFs)   (API secrets)
        │
        └── Reporting views → Power BI (optional, later phase)

Background jobs: Hangfire (in-process, same API host)
Realtime: SignalR (same API host)
CI/CD: GitHub Actions
Monitoring: Application Insights
```

### 2.2 Azure Resources (Production Target)

| Resource | Purpose | Starting tier |
|---|---|---|
| **Azure SQL Database** | OLTP + Hangfire job storage | General Purpose, small |
| **Azure App Service** | ASP.NET Core API hosting | B1 Linux or native .NET |
| **Azure Blob Storage** | Student documents, homework attachments, receipt PDFs | Standard LRS |
| **Azure Key Vault** | JWT signing key, Razorpay keys, WhatsApp/SMS tokens | Standard |
| **Azure Static Web Apps** or **Vercel** | Next.js frontend hosting | Free/starter tier for dev |
| **Application Insights** | APM, error tracking, performance | Free tier sufficient |

### 2.3 Third-Party Integrations (Staggered by Batch)

| Service | Required from | Purpose |
|---|---|---|
| SQL Server | Batch 1 | Core database, EF Core migrations |
| Azure Blob Storage | Batch 2 | Student document uploads |
| Razorpay (test mode) | Batch 6 | Online fee collection (UPI/cards/netbanking) |
| WhatsApp Business API (Gupshup/Interakt) | Batch 9 | Primary parent notification channel |
| MSG91 or Twilio SMS | Batch 9 | Fallback notifications, OTP |
| Brevo SMTP | Batch 9 | Email (report cards, formal notices) |
| Google Maps / Mapbox | Batch 10+ | GPS bus tracking UI |
| Power BI | Batch 13 (optional) | BI-grade reporting |

> **Start WhatsApp template approval early** — Meta Business template review often takes 1–3 weeks. Submit drafts for absence alert, fee reminder, and result published before Batch 9 even if dispatch is not wired yet.

---

## 3. Open Decisions — Lock Before Batch 1

These decisions from `01-TECH-STACK.md` §6 affect schema design and must be confirmed in writing before scaffolding:

| # | Decision | Options | Recommended default | Schema impact |
|---|---|---|---|---|
| 1 | **Deployment model** | Single-school per DB vs multi-tenant SaaS | Single-school per deployment | Tenant column present but not enforced until SaaS |
| 2 | **Board support scope** | CBSE only vs CBSE + ICSE + State | CBSE only in Phase 1 | Report card template engine complexity |
| 3 | **Mobile strategy** | Responsive web only vs future React Native/PWA | Responsive web; API mobile-ready | No separate mobile repo needed |
| 4 | **Hosting budget** | Azure-only vs Azure API + Vercel frontend | Azure API + Vercel for Next.js (or SWA) | CORS origins, deploy pipeline split |
| 5 | **Multi-branch support** | Single campus vs multiple branches per school | Confirm with first client | `Branches` table active vs dormant |

**Record the chosen answers here before coding:**

```
[ ] Decision 1 — Deployment model: _______________
[ ] Decision 2 — Board scope: _______________
[ ] Decision 3 — Mobile strategy: _______________
[ ] Decision 4 — Hosting: _______________
[ ] Decision 5 — Multi-branch: _______________
```

---

## 4. Developer Machine Setup (Windows)

### 4.1 Required Tools

| Tool | Version | Install | Verify |
|---|---|---|---|
| **Git** | Latest | https://git-scm.com | `git --version` |
| **Node.js** | 20 LTS or 22 LTS | https://nodejs.org | `node -v` / `npm -v` |
| **.NET SDK** | 9.0.x | https://dotnet.microsoft.com | `dotnet --version` |
| **SQL Server** | 2022 Developer or Express | Native installer or Docker | Connect via SSMS/ADS |
| **SSMS** or **Azure Data Studio** | Latest | Microsoft download | Open query window |
| **EF Core CLI** | Latest | `dotnet tool install --global dotnet-ef` | `dotnet ef --version` |

### 4.2 Optional but Recommended

| Tool | Purpose |
|---|---|
| **Docker Desktop** | SQL Server + Azurite (Blob emulator) in containers |
| **Azure CLI** (`az`) | Provision and manage Azure resources |
| **GitHub CLI** (`gh`) | Repo creation, PRs, Actions |
| **Visual Studio 2022** or **Rider** | C# debugging alongside VS Code/Cursor |

### 4.3 Verify Full Toolchain

Run this checklist on the dev machine before proceeding:

```powershell
git --version
node -v
npm -v
dotnet --version
dotnet ef --version
```

All commands must succeed. .NET must report **9.x**.

---

## 5. Local Development Environment

### 5.1 Database

**Option A — Native SQL Server (simplest on Windows)**

1. Install SQL Server 2022 Developer Edition (free).
2. Enable mixed-mode or Windows auth as preferred.
3. Create database: `SchoolErp_Dev`.
4. Create a dedicated SQL login with `db_owner` on `SchoolErp_Dev` only.

**Option B — Docker (portable, closer to Linux production)**

```powershell
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=<StrongPassword123!>" `
  -p 1433:1433 --name school-erp-sql `
  -d mcr.microsoft.com/mssql/server:2022-latest
```

Connection string pattern (store in user secrets, never commit):

```
Server=localhost,1433;Database=SchoolErp_Dev;User Id=sa;Password=<password>;TrustServerCertificate=True;
```

### 5.2 Blob Storage (Batch 2 onwards)

**Local emulation with Azurite:**

```powershell
npm install -g azurite
azurite --silent --location c:\azurite --debug c:\azurite\debug.log
```

Default connection string for Azurite:

```
DefaultEndpointsProtocol=http;AccountName=devstoreaccount1;AccountKey=Eby8vdM02xNOcqFlqUwJPLlmEtlCDXJ1OUzFT50uSRZ6IFsuFq2UVErCz4I6tq/K1SZFPTOtr/KBHBeksoGMGw==;BlobEndpoint=http://127.0.0.1:10000/devstoreaccount1;
```

### 5.3 Local Port Conventions

| Service | URL | Notes |
|---|---|---|
| Next.js frontend | `http://localhost:3000` | Default create-next-app port |
| ASP.NET Core API | `http://localhost:5000` or `https://localhost:5001` | Configure in `launchSettings.json` |
| Azurite Blob | `http://127.0.0.1:10000` | Batch 2+ |
| SQL Server | `localhost,1433` | All batches |

---

## 6. Azure Provisioning (Dev/Staging Skeleton)

Provision before first cloud deploy. Local SQL is sufficient for Batch 1; Azure resources below are needed by Batch 2 at the latest.

### 6.1 Minimum Azure Footprint

| Step | Resource | Name pattern | Notes |
|---|---|---|---|
| 1 | Resource group | `rg-school-erp-dev` | Region: Central India (or nearest) |
| 2 | Storage account | `stschoolerpdev<unique>` | Create blob container: `documents` |
| 3 | Key Vault | `kv-school-erp-dev` | Store secrets from Batch 6 onward |
| 4 | Azure SQL Server + DB | `sql-school-erp-dev` / `SchoolErp_Dev` | General Purpose, 2 vCore or serverless |
| 5 | App Service plan + Web App | `app-school-erp-api-dev` | Linux, .NET 9 — can defer until first API deploy |
| 6 | Application Insights | `ai-school-erp-dev` | Link to App Service when created |

### 6.2 What to Defer

| Resource | Defer until |
|---|---|
| Production App Service + custom domain | Pre-production (Batch 14) |
| Vercel / Static Web Apps production project | First frontend deploy |
| Razorpay live keys | Production go-live |
| WhatsApp production templates | Batch 9 |
| Power BI workspace | Batch 13 |

---

## 7. Source Control & Repository Setup

### 7.1 Repository

1. Create private GitHub repository: `school-erp`.
2. Initialize with `main` (stable) and `develop` (integration) branches.
3. Feature branches per batch: `feature/batch-01-foundation-auth`.

### 7.2 Monorepo Structure

Scaffold to match `01-TECH-STACK.md` §4:

```
/school-erp
├── /apps
│   ├── /web                     → Next.js 15 frontend (all portals)
│   │   ├── /app
│   │   │   ├── /(admin)
│   │   │   ├── /(teacher)
│   │   │   ├── /(parent)
│   │   │   ├── /(student)
│   │   │   └── /(accountant)
│   │   ├── /components
│   │   ├── /lib
│   │   └── /styles
│   └── /api                     → ASP.NET Core solution
│       ├── /src
│       │   ├── /SchoolErp.Api
│       │   ├── /SchoolErp.Application
│       │   ├── /SchoolErp.Domain
│       │   ├── /SchoolErp.Infrastructure
│       │   └── /SchoolErp.Jobs
│       └── /tests
├── /docs
│   ├── 01-TECH-STACK.md
│   ├── 02-ARCHITECTURE-MODULES.md
│   └── 03-INSTALL-PREP-PLAN.md
└── /scripts
    ├── seed-dev.sql
    └── migration-helpers/
```

### 7.3 `.gitignore` Essentials

Must exclude:

- `node_modules/`, `.next/`, `dist/`, `bin/`, `obj/`
- `appsettings.Development.json` if it contains secrets (prefer user secrets instead)
- `.env`, `.env.local`, `.env.*.local`
- `*.user`, `.vs/`
- Azurite debug logs, local upload folders

### 7.4 CI/CD Placeholder (GitHub Actions)

Create two workflow stubs before Batch 1 ends:

| Workflow | Trigger | Steps |
|---|---|---|
| `api-ci.yml` | PR to `develop` | `dotnet restore` → `dotnet build` → `dotnet test` |
| `web-ci.yml` | PR to `develop` | `npm ci` → `npm run lint` → `npm run build` |

Deploy workflows added when Azure App Service and frontend host are ready.

---

## 8. Backend Scaffolding Plan (Batch 1 Prep)

### 8.1 Solution Projects

| Project | Responsibility |
|---|---|
| `SchoolErp.Api` | Controllers, `Program.cs`, middleware, SignalR hubs |
| `SchoolErp.Application` | MediatR handlers, DTOs, FluentValidation per module |
| `SchoolErp.Domain` | Entities, enums, domain logic, domain events |
| `SchoolErp.Infrastructure` | EF Core, repositories, external services (Razorpay, WhatsApp) |
| `SchoolErp.Jobs` | Hangfire job definitions |
| `SchoolErp.Tests` | Unit + integration tests |

### 8.2 NuGet Packages (install at scaffold time)

**SchoolErp.Api:**
- `Microsoft.AspNetCore.Authentication.JwtBearer`
- `Serilog.AspNetCore`
- `Microsoft.ApplicationInsights.AspNetCore`

**SchoolErp.Infrastructure:**
- `Microsoft.EntityFrameworkCore.SqlServer`
- `Microsoft.EntityFrameworkCore.Tools`
- `Microsoft.AspNetCore.Identity.EntityFrameworkCore`
- `Hangfire.AspNetCore` + `Hangfire.SqlServer`

**SchoolErp.Application:**
- `MediatR`
- `FluentValidation`
- `FluentValidation.DependencyInjectionExtensions`
- `AutoMapper`

### 8.3 Configure from Day One

| Concern | Implementation |
|---|---|
| Secrets | .NET user secrets locally; Key Vault in Azure |
| CORS | Allow `http://localhost:3000` in development |
| Dates | Store UTC in DB; convert to `Asia/Kolkata` at presentation only |
| Money | `decimal(18,2)` on all monetary columns — never float/double |
| Soft delete | `IsDeleted` flag + EF global query filter on all academic/financial entities |
| Audit | `AuditLog` table + middleware/handler to log every mutation |
| Auth | ASP.NET Core Identity + JWT Bearer + refresh token rotation |
| Tenancy | `SchoolId` on entities + scoping middleware (enforced when SaaS mode enabled) |

### 8.4 EF Core Migrations Pipeline

```powershell
# From apps/api/src/SchoolErp.Api (or Infrastructure project)
dotnet ef migrations add InitialCreate --project ../SchoolErp.Infrastructure --startup-project .
dotnet ef database update --project ../SchoolErp.Infrastructure --startup-project .
```

Verify: migration runs cleanly against `SchoolErp_Dev` before any feature entities are added.

---

## 9. Frontend Scaffolding Plan (Batch 1 Prep)

### 9.1 Create Next.js App

```powershell
cd apps
npx create-next-app@latest web --typescript --tailwind --eslint --app --no-src-dir
```

### 9.2 Add Dependencies

```powershell
cd web
npx shadcn@latest init
npm install @tanstack/react-query @tanstack/react-table zustand
npm install react-hook-form @hookform/resolvers zod
npm install date-fns recharts
```

### 9.3 Environment Variables

Create `apps/web/.env.local` (gitignored):

```
NEXT_PUBLIC_API_URL=http://localhost:5000
```

### 9.4 Route Groups (create empty shells)

| Route group | Purpose | Guard role |
|---|---|---|
| `app/(admin)/` | School administration | SchoolAdmin, Principal, SuperAdmin |
| `app/(teacher)/` | Teacher portal | Teacher |
| `app/(parent)/` | Parent portal | Parent |
| `app/(student)/` | Student portal | Student |
| `app/(accountant)/` | Fee/accounting | Accountant |
| `app/(auth)/` | Login, forgot password | Public |

### 9.5 Auth Client Shell

Implement before Batch 1 feature work:

- Login form → POST to API `/api/auth/login`
- Store access token (memory or httpOnly cookie strategy — decide and document)
- Refresh token rotation handler
- Next.js middleware for route guarding by role
- TanStack Query provider wrapping the app

---

## 10. Secrets & Environment Matrix

| Secret | Local storage | Azure storage | First needed |
|---|---|---|---|
| SQL connection string | .NET user secrets | App Service config + Key Vault ref | Batch 1 |
| JWT signing key (256-bit) | User secrets | Key Vault | Batch 1 |
| JWT refresh token pepper | User secrets | Key Vault | Batch 1 |
| Blob storage connection | User secrets / Azurite default | Storage account connection string | Batch 2 |
| Razorpay Key ID + Secret | User secrets (test keys) | Key Vault | Batch 6 |
| Razorpay webhook secret | User secrets | Key Vault | Batch 6 |
| WhatsApp API token | — | Key Vault | Batch 9 |
| MSG91/Twilio credentials | — | Key Vault | Batch 9 |
| Brevo SMTP credentials | User secrets | Key Vault | Batch 9 |
| Google Maps API key | User secrets | Key Vault | Batch 10+ |

**Non-negotiable:** No secrets in source control. Run a final `git log` scan before Batch 6 (Razorpay) and again at Batch 14.

---

## 11. Third-Party Account Registration

Register accounts early even if integration is deferred:

| Account | Action now | Integrate in |
|---|---|---|
| **GitHub** | Create repo, enable Actions | Immediately |
| **Azure** | Create subscription, resource group | Before Batch 2 cloud testing |
| **Razorpay** | Create account, enable test mode | Batch 6 |
| **Meta Business + Gupshup/Interakt** | Create business account, submit WhatsApp templates | Batch 9 (templates approved weeks earlier) |
| **MSG91** or **Twilio** | Create account, note sender ID requirements | Batch 9 |
| **Brevo** | Reuse existing account from Crave Invoice | Batch 9 |
| **Google Cloud** | Enable Maps JavaScript API (if transport tracking planned) | Batch 10 |

### WhatsApp Templates to Submit Early

| Template name | Trigger event | Example content direction |
|---|---|---|
| `absence_alert` | Student marked absent | "{student_name} was marked absent on {date}." |
| `fee_reminder` | Fee due in N days | "Fee of ₹{amount} due on {due_date} for {student_name}." |
| `result_published` | Exam results published | "Results for {exam_name} are now available for {student_name}." |

---

## 12. Seed Data & Dev Scripts

Create in `/scripts` before Batch 1 audit:

### 12.1 Minimum Seed Data

| Entity | Count | Purpose |
|---|---|---|
| School | 1 | "Demo Public School" |
| AcademicYear | 1 | Current year, `IsActive = true` |
| Roles | 10 | SuperAdmin, SchoolAdmin, Principal, Accountant, Teacher, Librarian, TransportManager, HostelWarden, Parent, Student |
| Permissions | ~20 | CRUD per module (start with Identity + School setup) |
| Users | 4 | SchoolAdmin, Teacher, Parent, MultiRole (Teacher+Parent) |
| RolePermissions | — | SchoolAdmin gets all; others get module-appropriate subset |

### 12.2 Seed Script Options

- **EF Core `HasData` seed** in `OnModelCreating` for roles/permissions (version-controlled, repeatable)
- **SQL script** `scripts/seed-dev.sql` for sample school/year/users (run after migrations)
- **CLI command** `dotnet run -- seed` (optional, add in Batch 1)

---

## 13. Phase 0 Completion Checklist

**Do not start Batch 1 feature code until every item below is checked.**

### 13.1 Decisions

- [ ] All 5 open decisions (§3) recorded with chosen answers
- [ ] Batch 1 scope confirmed: Identity, Schools, AcademicYears, Auth, login UI, AuditLog

### 13.2 Developer Machine

- [ ] Git, Node 20+, .NET 9 SDK installed and verified
- [ ] `dotnet ef` global tool installed
- [ ] SQL Server running; `SchoolErp_Dev` database created
- [ ] SSMS or Azure Data Studio connected successfully

### 13.3 Repository

- [ ] GitHub repo created (private)
- [ ] Monorepo folder structure scaffolded per §7.2
- [ ] `.gitignore` in place; no secrets committed
- [ ] `main` and `develop` branches created

### 13.4 Backend Scaffold

- [ ] ASP.NET solution with 5 projects + test project created
- [ ] NuGet packages restored without errors
- [ ] API starts locally and returns a health check response
- [ ] Connection string in user secrets (not in committed files)
- [ ] CORS allows `http://localhost:3000`
- [ ] EF Core migrations pipeline verified (baseline migration applied)

### 13.5 Frontend Scaffold

- [ ] Next.js 15 app created under `apps/web`
- [ ] shadcn/ui initialized; Tailwind working
- [ ] TanStack Query provider configured
- [ ] `.env.local` with `NEXT_PUBLIC_API_URL` set
- [ ] Route group folders created (empty layouts acceptable)
- [ ] App runs at `http://localhost:3000`

### 13.6 Azure (Minimum)

- [ ] Resource group created
- [ ] Storage account + `documents` blob container created
- [ ] Key Vault created (secrets added as integrations arrive)

### 13.7 CI/CD

- [ ] GitHub Actions: API build workflow stub
- [ ] GitHub Actions: Web build workflow stub

### 13.8 Seed & Docs

- [ ] Dev seed script or EF seed for roles + test users prepared
- [ ] README with local run instructions (API + web + migrations)

---

## 14. Suggested Prep Timeline

| Day | Tasks | Outcome |
|---|---|---|
| **Day 1** | Install tools (§4); lock open decisions (§3); create GitHub repo | Toolchain verified, decisions recorded |
| **Day 2** | SQL Server setup (§5.1); Azure RG + storage + Key Vault (§6) | Database reachable; cloud skeleton ready |
| **Day 3** | Scaffold ASP.NET solution (§8); verify API health endpoint | Backend runs locally |
| **Day 4** | Scaffold Next.js + shadcn (§9); CORS wired; EF baseline migration | Full stack runs locally |
| **Day 5** | Seed data (§12); CI stubs (§7.4); complete Phase 0 checklist (§13) | **Ready to start Batch 1** |

---

## 15. What NOT to Build During Prep

Keep Phase 0 scoped to scaffolding and infrastructure only. Defer these to their designated batches:

| Item | Batch |
|---|---|
| Business module entities (Students, Fees, etc.) | Batch 2+ |
| Razorpay checkout and webhooks | Batch 6 |
| WhatsApp/SMS/Email dispatch | Batch 9 |
| Hangfire recurring jobs (beyond storage schema) | Batch 9 |
| SignalR notification hubs | Batch 4+ (events stubbed first) |
| Report card PDF generation | Batch 8 |
| Power BI reporting schema | Batch 13 |
| Production deployment and custom domain | Batch 14 |

---

## 16. Batch 1 Entry Criteria

When Phase 0 is complete, begin Batch 1 (`02-ARCHITECTURE-MODULES.md` §5) with:

**Build:**
- Solution scaffolding (folder structure per `01-TECH-STACK.md` §4)
- Database: Schools, AcademicYears, Users, Roles, Permissions, RefreshTokens, AuditLog
- Auth: register/login/refresh-token flow, JWT issuance, role-based authorization middleware
- Frontend: login page, role-based route guarding, base layout shells per role

**Exit criteria (Batch 1 audit before Batch 2):**
- [ ] SchoolAdmin can log in and receive a valid JWT
- [ ] Teacher and Parent roles confirmed; unauthorized routes blocked
- [ ] AuditLog records a test mutation with before/after state
- [ ] Refresh token rotation works (old token invalidated after use)
- [ ] Passwords hashed in DB (never plaintext)
- [ ] Multi-role user (Teacher + Parent) works end to end

---

## 17. Cursor AI Working Instructions

When executing this plan:

1. Complete §13 (Phase 0 checklist) sequentially — do not skip to Batch 1 entities.
2. Scaffold backend and frontend in the same session so CORS and auth can be verified immediately.
3. Never commit connection strings, JWT keys, or API tokens — use user secrets locally.
4. Match naming, folder structure, and conventions in `01-TECH-STACK.md` and `02-ARCHITECTURE-MODULES.md` exactly.
5. After Phase 0, announce "Starting Batch 1" and follow the batch audit gates in `02-ARCHITECTURE-MODULES.md` §5.

---

*Previous: `02-ARCHITECTURE-MODULES.md` — module breakdown and batched build plan.*
*Next step after this document: execute Phase 0 checklist, then begin Batch 1 — Foundation & Auth.*
