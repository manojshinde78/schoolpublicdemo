# School Management System — Technology Stack

> Reference document for Cursor AI. Read this alongside `02-ARCHITECTURE-MODULES.md` before generating any code. Do not deviate from these choices without updating this file first — consistency across sessions matters more than any local optimization.

---

## 1. Stack Decision Summary

| Layer | Choice | Why |
|---|---|---|
| Frontend | Next.js 15 (App Router) + TypeScript | SSR for fast dashboard loads, file-based routing maps cleanly to role-based portals, your existing skill set |
| UI Components | shadcn/ui + Tailwind CSS | Headless, no licensing cost, fully ownable code (no black-box component lib) |
| State/data fetching | TanStack Query + Zustand | Server cache + light client state, avoids Redux boilerplate |
| Backend API | ASP.NET Core 9 Web API (C#) | Your strongest stack, mature ORM/auth ecosystem, easy to hire/extend later |
| ORM | EF Core 9 | First-class SQL Server support, migrations, LINQ |
| Database | SQL Server (Azure SQL or on-prem) | Your existing expertise, strong reporting/BI tooling fit (Power BI) |
| Auth | ASP.NET Core Identity + JWT + Refresh Tokens | Self-hosted, no per-user SaaS auth fees, full control over multi-role logic |
| File storage | Azure Blob Storage (or AWS S3 — you already use both) | Cheap, durable, signed URL pattern for documents/photos |
| Background jobs | Hangfire (in .NET) | Recurring fee reminders, report generation, attendance digesting — no separate infra needed |
| Realtime | SignalR | Live notifications (fee paid, attendance marked, exam published) |
| Payments | Razorpay (primary) | UPI/cards/netbanking, dominant in Indian school fee collection, GST-compliant receipts |
| SMS/WhatsApp | WhatsApp Business API (via Gupshup/Interakt) + MSG91/Twilio fallback SMS | WhatsApp-first is now the norm for Indian parent communication |
| Email | Brevo (SMTP) | You already use this for Crave Invoice — reuse pipeline knowledge |
| Hosting | Azure App Service (API) + Vercel or Azure Static Web Apps (Next.js) | CSES/App Service is your comfort zone; Vercel is simplest for Next.js if budget allows |
| CI/CD | GitHub Actions | Free tier sufficient at this scale, you already run two GitHub accounts |
| Monitoring | Application Insights | Built into Azure, no separate vendor |

---

## 2. Why This Stack (Architect's Reasoning)

### 2.1 Why not a single full-stack framework (e.g. Next.js + Prisma + Postgres only)?
A school ERP is fundamentally a **transactional, reporting-heavy, multi-role system** — fees, attendance, exams, accounting. SQL Server + EF Core gives you:
- Stored procedure fallback for genuinely complex reports (year-end ledgers, board-format report cards) without fighting an ORM.
- Direct Power BI connectivity — you already have this pipeline (`PowerBIResultsRefresh` pattern from your AWS work). Same idea applies here: nightly/real-time extract into a reporting schema or Power BI direct query.
- Your own 30 years of SQL Server depth as the senior technical asset, not a liability.

Next.js stays the frontend because:
- Parent/Student/Teacher portals need to be fast, mobile-first, and SEO-irrelevant (it's a logged-in app, not a marketing site) — so App Router's main value here is React Server Components for fast first paint of dashboards, not SEO.
- You can ship one Next.js codebase with role-based route groups instead of separate apps per role.

### 2.2 Why not microservices on day one?
A school ERP for a single institution or small multi-branch group does not need microservices. Premature service-splitting adds deployment and debugging overhead with no real benefit until you cross ~50+ schools as a true multi-tenant SaaS. Build a **modular monolith**: one ASP.NET Core solution, cleanly separated into module projects (Students, Fees, Attendance, etc.), so it can be split into services later if and only if scale demands it.

### 2.3 Multi-tenancy decision
Two real scenarios — pick based on your actual go-to-market:

- **Single-school deployment (custom project per client):** Single-tenant database per school. Simplest, matches your "fixed-price, no scope creep" client model. No tenant_id complexity anywhere.
- **SaaS product (sell to many schools):** Shared database, row-level isolation via `TenantId` (school_id) on every table, enforced through an EF Core global query filter — never trust the API layer alone to scope tenants. This is the industry-standard "shared DB, shared schema, tenant column" pattern, the best cost/complexity tradeoff for many small-to-mid tenants.

**Recommendation:** Build for single-tenant first (your current client model), but architect every table with a nullable `SchoolId`/`TenantId` column and a tenant-scoping middleware from day one. This is the cheap insurance that lets you flip to SaaS multi-tenant later without a rewrite — retrofitting tenant isolation after the fact is one of the most expensive mistakes in SaaS architecture.

### 2.4 Why Razorpay over Stripe/PayPal for fees
Indian schools overwhelmingly collect fees via UPI, net banking, and cards together — Razorpay's UPI-first checkout and native GST-compliant invoice generation match this. Stripe has weak UPI support; PayPal is irrelevant for domestic INR fee collection. Keep Wise/Skydo (your existing tools) entirely separate — those are for your own consulting receivables, not this product's fee collection.

### 2.5 Why WhatsApp Business API as primary channel, not just SMS
Indian parent communication has shifted to WhatsApp-first; competitive ERPs (eSchool ERP, CampusCare, Schoollog) now treat WhatsApp delivery as a default, not an add-on, for fee reminders, attendance alerts, and homework notices. SMS becomes the fallback for delivery failures or feature-phone households, not the primary channel.

---

## 3. Detailed Component Choices

### 3.1 Frontend
```
Next.js 15 (App Router, TypeScript strict mode)
├── shadcn/ui (Radix primitives + Tailwind) — forms, tables, dialogs
├── TanStack Table — data grids (student lists, fee ledgers, attendance sheets)
├── TanStack Query — server state, caching, optimistic updates
├── Zustand — light global UI state (sidebar, active role context)
├── React Hook Form + Zod — form state + schema validation (shared validation logic, mirrors backend DTOs)
├── Recharts — dashboards/analytics (fee collection trend, attendance %, exam performance)
├── date-fns — date handling (timetable, attendance, fee due dates)
├── next-intl — only if multi-language UI is required (Hindi/regional + English)
```

**Why Zod + React Hook Form:** validation rules defined once in TypeScript, mirrored by FluentValidation rules in .NET. Two separate definitions, same logic — duplication is acceptable here because frontend and backend validation serve different purposes (UX vs. integrity) and must not depend on a network round trip to catch basic errors.

### 3.2 Backend
```
ASP.NET Core 9 Web API
├── EF Core 9 (Code-First, Migrations)
├── ASP.NET Core Identity (Users, Roles, Claims)
├── JWT Bearer + Refresh Token rotation
├── FluentValidation — request validation
├── MediatR — CQRS-lite command/query separation per module
├── AutoMapper — DTO <-> Entity mapping
├── Hangfire — background jobs (recurring fee reminders, report card batch generation, attendance digest emails)
├── SignalR — real-time push (fee paid confirmation, new notice, exam result published)
├── Serilog — structured logging, sink to file + Application Insights
```

**Why MediatR/CQRS-lite, not full CQRS with separate read/write stores:** A school ERP's read load (dashboards, reports) is heavy but not at a scale that needs CQRS's full complexity (event sourcing, separate read DB). MediatR gives you the **organizational benefit** — one handler per use case, easy to test, easy for Cursor AI to generate consistently — without the operational cost of two databases.

### 3.3 Database
```
SQL Server (Azure SQL Database — General Purpose tier to start)
├── Core OLTP schema (normalized, 3NF for transactional tables)
├── Reporting schema / views for Power BI direct connect
├── Row-level security option reserved for SaaS multi-tenant phase
├── Temporal tables for: FeeTransactions, AttendanceRecords, ExamResults (audit trail without manual history tables)
```

**Why temporal tables over manual audit columns:** SQL Server's built-in system-versioned temporal tables give you point-in-time history (e.g., "what was this student's attendance record as of March 1") without writing your own shadow tables or triggers. Directly useful for fee dispute resolution and exam result correction audits.

### 3.4 Infrastructure & DevOps
```
Azure App Service (API) — Linux container or native .NET hosting
Azure Static Web Apps or Vercel (Next.js frontend)
Azure SQL Database
Azure Blob Storage (documents: TC certificates, ID proofs, fee receipts PDF, library book covers)
Azure Key Vault (secrets: Razorpay keys, WhatsApp API tokens, JWT signing key)
GitHub Actions (build, test, deploy pipelines — separate pipelines per environment)
Application Insights (APM, error tracking, performance)
```

### 3.5 Third-Party Integrations (India-specific, confirmed by competitive research)
| Integration | Purpose | Notes |
|---|---|---|
| Razorpay | Fee collection (UPI/cards/netbanking) | GST-compliant receipt generation is a hard requirement, not optional |
| WhatsApp Business API (Gupshup/Interakt/Twilio) | Primary parent notification channel | Template message approval needed in advance from Meta |
| MSG91 or Twilio SMS | Fallback notification channel | For OTP and WhatsApp-delivery-failure fallback |
| Brevo SMTP | Email notifications, report card delivery | Reuse your existing Crave Invoice integration pattern |
| Google Maps / Mapbox | GPS bus tracking (Transport module) | Live tracking is now a baseline expectation, not a differentiator |
| Aadhaar-based eKYC (optional, govt schools) | RTE admission verification | Only required if targeting government/RTE-quota-heavy schools |

---

## 4. Repository Structure (Cursor AI Reference)

```
/school-erp
├── /apps
│   ├── /web                     → Next.js frontend (all portals)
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
│       │   ├── /SchoolErp.Api          → controllers, Program.cs, middleware
│       │   ├── /SchoolErp.Application  → MediatR handlers, DTOs, validators per module
│       │   ├── /SchoolErp.Domain       → entities, enums, domain logic
│       │   ├── /SchoolErp.Infrastructure → EF Core, repositories, external services (Razorpay, WhatsApp)
│       │   └── /SchoolErp.Jobs         → Hangfire job definitions
│       └── /tests
├── /docs                        → this file + architecture file + ADRs
└── /scripts                     → DB seed scripts, migration helpers
```

**Module folder pattern inside Application/Domain layers** (one per business module from the architecture doc):
```
/Application/Students/
/Application/Admissions/
/Application/Fees/
/Application/Attendance/
... (mirrors the 18 modules — see 02-ARCHITECTURE-MODULES.md)
```

This keeps Cursor AI's context window focused — when working on Fees, only the Fees folder and its direct dependencies (Students, Accounting) need to be open.

---

## 5. Non-Negotiable Technical Standards

1. **Every monetary value** stored as `decimal(18,2)`, never `float`/`double`. GST and fee calculations must never have floating-point rounding errors.
2. **All dates stored in UTC** in the database; convert to IST (`Asia/Kolkata`) only at the presentation layer. (Same lesson as your Power BI timezone fix — append `Z`/store UTC consistently.)
3. **Soft delete by default** (`IsDeleted` flag + global query filter) on all entities with financial or academic record implications — never hard-delete a fee transaction, attendance record, or exam result.
4. **Every API mutation logged** to an `AuditLog` table: who, what, when, before/after value — required for fee disputes, result corrections, and Indian education board compliance audits.
5. **Role-based authorization at the API layer, not just UI hiding** — every endpoint explicitly declares which roles can call it. A hidden button is not security.
6. **Idempotent payment webhooks** — Razorpay webhook handler must be safe to receive the same event twice without double-crediting a fee payment.
7. **GST-compliant invoice numbering** — sequential, non-reusable invoice numbers per financial year, matching Indian invoicing rules (same discipline as your Crave Invoice project).

---

## 6. Open Decisions to Confirm Before Batch 1

Use the `ask_user_input_v0`-style decision points below as a checklist — these affect schema design and must be locked before coding starts:

- [ ] **Deployment model:** Single school per deployment, or multi-tenant SaaS from the start?
- [ ] **Board support scope:** CBSE only, or CBSE + ICSE + State Board (affects report card template engine complexity)?
- [ ] **Mobile strategy:** Responsive web only (as stated in brief), or is a future React Native/PWA wrapper expected? (Affects whether API is designed mobile-first from day one — recommended regardless.)
- [ ] **Hosting budget:** Azure-only (matches your existing CSES experience) or mixed Azure+Vercel?
- [ ] **Multi-branch support:** Will any client run multiple campuses under one login? (Affects whether "Branch" sits above or alongside "School" in the schema.)

---

*Next document: `02-ARCHITECTURE-MODULES.md` — software architecture, module breakdown, database schema direction, and the batched build plan.*
