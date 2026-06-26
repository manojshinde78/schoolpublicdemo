# School Management System — Software Architecture & Modules

> Reference document for Cursor AI. Companion to `01-TECH-STACK.md`. This document defines module boundaries, data ownership, cross-module dependencies, and the **batched build sequence** with audit gates. Cursor AI should treat each batch as a complete, verifiable unit of work — do not start Batch N+1 until Batch N's audit checklist is signed off.

---

## 1. Architecture Style

**Modular Monolith** — one ASP.NET Core solution, one SQL Server database, internally separated into bounded modules that mirror the business domains below. Each module owns its own tables, its own MediatR handlers, and exposes a narrow internal interface to other modules (never raw direct table access across module boundaries except through documented contracts).

```
┌─────────────────────────────────────────────────────────────┐
│                      Next.js Frontend                        │
│   Admin Portal │ Teacher Portal │ Parent/Student │ Accounts   │
└───────────────────────────┬───────────────────────────────────┘
                            │ REST/JSON + SignalR (realtime)
┌───────────────────────────▼───────────────────────────────────┐
│                  ASP.NET Core Web API (Gateway)                │
│         Auth Middleware │ Tenant Scoping │ Rate Limiting        │
└───────────────────────────┬───────────────────────────────────┘
                            │
┌───────────────────────────▼───────────────────────────────────┐
│                    Application Layer (MediatR)                 │
│   Commands/Queries per module, FluentValidation, AutoMapper     │
└───────────────────────────┬───────────────────────────────────┘
                            │
┌───────────────────────────▼───────────────────────────────────┐
│                       Domain Layer                             │
│        Entities, Value Objects, Domain Events, Enums            │
└───────────────────────────┬───────────────────────────────────┘
                            │
┌───────────────────────────▼───────────────────────────────────┐
│                   Infrastructure Layer                         │
│  EF Core/SQL Server │ Razorpay │ WhatsApp │ Blob Storage │ Hangfire │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. Module Map (18 Modules from Brief, Grouped by Dependency Tier)

Modules are grouped into **tiers** based on what they depend on. Lower tiers must be built first because higher tiers reference their data.

### Tier 0 — Foundation (everything depends on this)
1. **Identity & Access Control** — Users, Roles, Permissions, multi-role support (a person can be both Teacher and Parent)
2. **School/Tenant Setup** — School profile, academic year, branches (if multi-branch), system settings

### Tier 1 — Core Academic Entities
3. **Classes & Subjects** — Grade/Section/Subject structure, subject-teacher mapping
4. **Student Management** — Student master record, guardians, documents
5. **Teachers & Staff Management** — Staff master record, departments, designations

### Tier 2 — Process Modules (depend on Tier 0+1)
6. **Admission Management** — Inquiry → Application → Admission workflow, feeds into Student Management
7. **Attendance Tracking** — Student + staff attendance, depends on Classes and Student/Staff masters
8. **Fees & Payments** — Fee structure, invoicing, Razorpay integration, depends on Student + Classes
9. **Timetable Management** — Depends on Classes, Subjects, Teachers
10. **Homework & Assignments** — Depends on Classes, Subjects, Teachers, Students

### Tier 3 — Dependent Process Modules
11. **Exams & Results** — Depends on Classes, Subjects, Students, Timetable (exam scheduling)
12. **Accounting & Expenses** — Depends on Fees module (income side) + standalone expense tracking
13. **Transport Management** — Depends on Student Management (route assignment), standalone vehicle/route data
14. **Library Management** — Depends on Student/Staff Management (borrower records), standalone catalog
15. **Hostel Management** — Depends on Student Management, standalone room/block data
16. **Inventory Management** — Mostly standalone, links to Accounting (asset value) and Hostel (room furnishing) optionally

### Tier 4 — Cross-Cutting / Consumer Modules
17. **Notifications (SMS/WhatsApp/Email)** — Consumed by nearly every module (fee reminder, attendance alert, exam result, homework notice) — built as a shared service, not a feature with its own UI-first workflow
18. **Parent/Student Portal** — Not a separate data domain; it is a **read+limited-write view composition** across Fees, Attendance, Exams, Homework, Library, Transport
19. **Reports & Analytics** — Cross-cutting read layer over all modules; built incrementally per module, consolidated at the end
20. **User Roles & Security** — Folded into Tier 0 Identity module; listed separately in the brief but architecturally is the same module

> Note: the brief lists 18 items; "User Roles & Security" and "Identity & Access Control" are the same module, and "Parent/Student Portal", "Notifications", and "Reports & Analytics" are cross-cutting layers rather than standalone data domains. This regrouping is intentional and prevents duplicate schema work.

---

## 3. Module Detail

### 3.1 Identity & Access Control
**Owns:** `Users`, `Roles`, `UserRoles`, `Permissions`, `RolePermissions`, `RefreshTokens`, `AuditLog`
**Roles (minimum set):** SuperAdmin, SchoolAdmin, Principal, Accountant, Teacher, Librarian, TransportManager, HostelWarden, Parent, Student
**Key design decision:** A single `User` can hold multiple roles (a Teacher who is also a Parent at the same school must not need two logins). Role-permission mapping is data-driven, not hardcoded, so SchoolAdmin can adjust permissions without a code deploy.
**Cross-cutting concern:** Every module's authorization attribute references this module's permission constants.

### 3.2 School/Tenant Setup
**Owns:** `Schools`, `Branches` (optional), `AcademicYears`, `SystemSettings`
**Key design decision:** `AcademicYear` is a first-class entity — almost every transactional table (Fees, Attendance, Exams) carries an `AcademicYearId` foreign key, because Indian schools operate on strict annual cycles and "promote to next year" is a real, frequent operation that must not corrupt historical data.

### 3.3 Classes & Subjects
**Owns:** `Grades`, `Sections`, `Subjects`, `ClassSubjectMapping`, `SubjectTeacherMapping`
**Key design decision:** Separate `Grade` (e.g., "Class 8") from `Section` (e.g., "8-A") — many reports need grade-level rollups (fee defaulters across all of Class 8) independent of section.

### 3.4 Student Management
**Owns:** `Students`, `Guardians`, `StudentGuardianRelation`, `StudentDocuments`, `StudentHealthRecords`, `StudentDisciplineRecords`
**Key design decision:** A student can have multiple guardians with different permission levels (e.g., father = primary contact + fee payer, mother = secondary contact, no fee access). Model this as a join table with a `RelationType` and `PermissionFlags`, not a flat `FatherName`/`MotherName` pair on the student row — flat fields are exactly the kind of schema decision that blocks features later (split families, legal guardians, fee-paying sponsors).
**Indian-context fields:** Aadhaar number (encrypted at rest), RTE quota flag, caste category (for govt reporting, access-restricted field), previous school TC details.

### 3.5 Teachers & Staff Management
**Owns:** `Staff`, `Departments`, `Designations`, `StaffDocuments`, `StaffLeaveRecords`, `StaffPayroll` (basic — full payroll can be a later phase or external integration)
**Key design decision:** Keep payroll computation minimal in-house (salary structure, basic payslip generation) rather than building a full payroll engine — that's a specialized domain (PF, ESI, TDS compliance) better handled by integration with a dedicated payroll tool if the client needs it. Don't over-build this in Phase 1.

### 3.6 Admission Management
**Owns:** `AdmissionInquiries`, `AdmissionApplications`, `AdmissionDocuments`, `AdmissionFeeAssignment`
**Workflow:** Inquiry (lead) → Application (form + documents submitted) → Entrance/Interview (optional) → Offer → Admission Confirmed → auto-creates `Student` record in Tier 1.
**Key design decision:** Model this as a pipeline with explicit status transitions (not a free-text status field) so conversion-rate reporting (inquiries → confirmed admissions) is queryable, a feature competitive products market as "enrollment funnel analytics."

### 3.7 Attendance Tracking
**Owns:** `StudentAttendance`, `StaffAttendance`, `AttendanceDevices` (biometric/RFID integration metadata)
**Key design decision:** Design the attendance-marking API to accept input from three sources from day one — manual teacher entry, RFID/biometric device webhook, and bulk import — even if only manual entry ships in Phase 1. Competitive Indian ERPs treat RFID-based "reached school" parent notifications as a baseline safety feature, not a premium add-on, so the schema should not need rework when this is added.
**Notification trigger:** Absence marking fires a Notification module event (WhatsApp/SMS to parent) — this is one of the highest-value, most-expected features in the Indian market.

### 3.8 Fees & Payments
**Owns:** `FeeStructures`, `FeeHeads` (tuition, transport, library, exam fee as separate line items), `FeeInstallmentPlans`, `StudentFeeAssignment`, `FeeTransactions`, `Discounts`, `Scholarships`, `LateFeeRules`
**Key design decision:** Fee structure is **head-wise and class-wise**, not a single lump amount — schools need to break tuition, transport, lab, library fees into separate accounting lines (this also feeds Accounting module's income categorization). Late fee calculation is rule-based (days overdue × rate, capped) and computed server-side at invoice generation, never client-calculated.
**Payment flow:** Student/Parent Portal → Razorpay Checkout → Webhook confirms payment → `FeeTransaction` created → GST-compliant receipt PDF generated → WhatsApp/Email notification sent → Accounting module's income ledger updated.
**Non-negotiable:** Razorpay webhook handler must be idempotent (check `razorpay_payment_id` uniqueness before crediting) — duplicate webhook delivery is common and must never double-credit.

### 3.9 Timetable Management
**Owns:** `TimetableSlots`, `PeriodDefinitions`, `TeacherAvailability`, `RoomAllocation`
**Key design decision:** Phase 1 ships **manual timetable builder** (drag-and-drop grid, conflict detection — same teacher/room double-booked). Full constraint-solver auto-generation (a feature flagged by competitive research as reducing "weeks of manual work to hours") is a Phase 2 enhancement — don't block Phase 1 on building a scheduling algorithm.

### 3.10 Homework & Assignments
**Owns:** `Assignments`, `AssignmentSubmissions`, `AssignmentAttachments`
**Key design decision:** File attachments go to Blob Storage, not the database. Submission status (assigned/submitted/late/graded) drives Parent Portal visibility and Notification triggers (new homework posted, submission deadline approaching).

### 3.11 Exams & Results
**Owns:** `ExamTypes` (unit test, mid-term, final), `ExamSchedules`, `Marks`, `GradingScales`, `ReportCardTemplates`
**Key design decision:** Grading scale is **configurable per school** (percentage, GPA, CBSE-style grade bands) — don't hardcode one grading model. Report card template engine should support board-specific formats (CBSE/ICSE/State) as a template selection, not separate code paths, matching the competitive requirement that report cards "match board-prescribed formats."
**Result publishing:** Triggers Notification module to alert parents; Parent Portal shows results only after explicit "publish" action by admin (never auto-visible the moment marks are entered — prevents incomplete/unverified results reaching parents).

### 3.12 Accounting & Expenses
**Owns:** `ChartOfAccounts`, `ExpenseEntries`, `ExpenseCategories`, `Vendors`, `Ledger` (consolidated income from Fees + manual expense entries)
**Key design decision:** This module **consumes** Fees module's transaction data as its income side rather than duplicating fee logic — a single source of truth for "money in" (Fees module) and "money out" (this module's expense entries), reconciled into one ledger view for reporting.

### 3.13 Transport Management
**Owns:** `Vehicles`, `Routes`, `RouteStops`, `StudentTransportAssignment`, `DriverDetails`
**Key design decision:** GPS tracking integration point designed as a pluggable webhook receiver (vehicle device or driver app posts location) feeding a `VehicleLocationLog` table, polled by Parent Portal — live bus tracking is now a baseline competitive expectation in the Indian market, flagged repeatedly as a parent-facing safety differentiator. Build the data model in Phase 1 even if the live map UI ships in Phase 2.

### 3.14 Library Management
**Owns:** `Books`, `BookCopies` (for multi-copy tracking), `BookIssueRecords`, `BookReservations`, `Fines`
**Key design decision:** Separate `Book` (catalog metadata — title, author, ISBN) from `BookCopy` (physical inventory unit with barcode/accession number) — standard library science modeling, needed because schools often have multiple physical copies of one title.

### 3.15 Hostel Management
**Owns:** `HostelBlocks`, `Rooms`, `RoomAllocations`, `HostelAttendance` (night roll-call), `MessMenus` (optional)
**Key design decision:** Room allocation has capacity constraints (bed count) enforced at the application layer, not just UI — prevent overbooking via a domain validation rule, not a soft UI warning.

### 3.16 Inventory Management
**Owns:** `InventoryItems`, `StockTransactions` (in/out), `Suppliers`, `PurchaseOrders`, `AssetRegister` (for non-consumable items like furniture, lab equipment)
**Key design decision:** Split consumables (stationery, lab chemicals — stock quantity tracking) from fixed assets (furniture, computers — depreciation/asset tagging) as two sub-types of the same module, since their lifecycle and reporting needs differ.

### 3.17 Notifications (Shared Service)
**Owns:** `NotificationTemplates`, `NotificationLog`, `NotificationPreferences` (per-user channel opt-in/out)
**Architecture:** This is a **shared service consumed via an internal event bus pattern** (in-process MediatR notifications, not a separate message queue at this scale) — any module raises a domain event (`FeeOverdueEvent`, `AttendanceMarkedAbsentEvent`, `ExamResultPublishedEvent`), and this module's handlers decide channel (WhatsApp primary, SMS fallback, Email for formal documents) and dispatch.
**Key design decision:** Template-driven, not hardcoded message strings — WhatsApp Business API requires pre-approved message templates, so the system must store approved template IDs and map them to events, with admin-configurable trigger rules (e.g., "send fee reminder 3 days before due date" — a feature explicitly called out as standard in competitive Indian ERPs).

### 3.18 Parent/Student Portal
**Not a data owner.** This is a composed read view (+ limited writes: fee payment, homework submission, leave application) across: Attendance, Fees, Exams, Homework, Timetable, Library (own borrow history), Transport (own route/bus location), Notifications (inbox).
**Key design decision:** Build this as the **last** module per tier, after the underlying data modules are stable — it is pure composition and will otherwise force premature API contracts on modules still being designed.

### 3.19 Reports & Analytics
**Not a single data owner.** Built incrementally: each module ships its own basic list/export reports first (Phase 1 minimum), then a consolidated dashboard (fee collection trend, attendance %, exam performance, enrollment funnel) is layered on top using either SQL views/reporting schema or Power BI direct connect — reusing your existing `PowerBIResultsRefresh`-style pipeline pattern if Power BI is the client's preferred reporting surface.

---

## 4. Core Database Schema Direction (Key Tables Only)

This is not the full DDL — it is the **shape** Cursor AI should follow when generating EF Core entities, to keep relationships consistent across modules.

```
Schools (Id, Name, Address, Board, ContactInfo, ...)
AcademicYears (Id, SchoolId, StartDate, EndDate, IsActive)
Grades (Id, SchoolId, Name, SortOrder)
Sections (Id, GradeId, Name, ClassTeacherStaffId)
Subjects (Id, SchoolId, Name, Code)
Students (Id, SchoolId, AdmissionNo, FirstName, LastName, DOB, Gender, CurrentSectionId, AdmissionDate, Status [Active/Inactive/Alumni/TC-Issued], AadhaarEncrypted, ...)
Guardians (Id, FirstName, LastName, Phone, Email, Occupation, ...)
StudentGuardianRelation (StudentId, GuardianId, RelationType, IsPrimaryContact, CanPayFees, CanViewAcademics)
Staff (Id, SchoolId, EmployeeCode, Name, DepartmentId, DesignationId, JoiningDate, Status, ...)
FeeHeads (Id, SchoolId, Name [Tuition/Transport/Library/Exam], IsRecurring)
FeeStructures (Id, SchoolId, AcademicYearId, GradeId, FeeHeadId, Amount, DueDate)
StudentFeeAssignment (Id, StudentId, FeeStructureId, DiscountAmount, NetPayable)
FeeTransactions (Id, StudentId, AcademicYearId, Amount, PaymentMode, RazorpayPaymentId, ReceiptNo, TransactionDate, Status) [Temporal Table]
StudentAttendance (Id, StudentId, Date, Status [Present/Absent/Late/HalfDay], MarkedBy, Source [Manual/RFID/Biometric]) [Temporal Table]
ExamTypes (Id, SchoolId, Name, AcademicYearId)
ExamSchedules (Id, ExamTypeId, SectionId, SubjectId, ExamDate, MaxMarks)
Marks (Id, ExamScheduleId, StudentId, MarksObtained, Grade) [Temporal Table]
AuditLog (Id, UserId, Action, EntityName, EntityId, OldValue, NewValue, Timestamp)
```

**Cross-module foreign key discipline:** Every transactional table that is academic-year-bound carries `AcademicYearId`. Every student-bound table carries `StudentId` with `ON DELETE RESTRICT` (never cascade-delete a student — soft delete only, per the non-negotiable standards in the tech stack doc).

---

## 5. Batched Development Plan

Each batch is sized to be a coherent, demoable, auditable unit. **Do not begin a new batch until the previous batch's audit checklist is fully checked and verified against the running application** — not just code review, but actual functional verification (manual test or automated test run).

### Batch 1 — Foundation & Auth
**Build:**
- Solution scaffolding (folder structure per `01-TECH-STACK.md` §4)
- Database: Schools, AcademicYears, Users, Roles, Permissions, RefreshTokens, AuditLog
- Auth: register/login/refresh-token flow, JWT issuance, role-based authorization middleware
- Frontend: login page, role-based route guarding, base layout shells per role

**Audit checklist before Batch 2:**
- [ ] Can create a SchoolAdmin user and log in, receive valid JWT
- [ ] Can create a Teacher and Parent role and confirm role-based route access blocks unauthorized roles
- [ ] AuditLog correctly records a test mutation (e.g., user creation) with before/after state
- [ ] Refresh token rotation works (old token invalidated after use)
- [ ] All passwords hashed (never logged or stored plaintext) — verify in DB directly
- [ ] Multi-role user (one login, two roles) tested end to end

---

### Batch 2 — Academic Foundation (Classes, Subjects, Students, Staff)
**Build:**
- Grades, Sections, Subjects, ClassSubjectMapping, SubjectTeacherMapping CRUD
- Student Management: full student CRUD, guardian linkage, document upload to Blob Storage
- Staff Management: full staff CRUD, department/designation setup
- Frontend: Admin screens for all of the above with TanStack Table grids, React Hook Form + Zod forms

**Audit checklist before Batch 3:**
- [ ] Create full Grade → Section → Subject hierarchy for a sample school year and verify in DB
- [ ] Create 5 sample students with multiple guardians each, verify `CanPayFees`/`CanViewAcademics` flags behave correctly when queried
- [ ] Upload a student document, confirm it lands in Blob Storage and the DB stores only the reference URL, not the file
- [ ] Verify soft delete on a student record (`IsDeleted` flag, record excluded from default queries but recoverable)
- [ ] Bulk import (Excel) of at least 20 sample students works without duplicate admission numbers
- [ ] Role permission check: Teacher cannot edit fee-related guardian flags; only Admin can

---

### Batch 3 — Admission Management
**Build:**
- Admission pipeline: Inquiry → Application → Document upload → Offer → Confirmed-to-Student conversion
- Status transition enforcement (cannot skip stages)
- Frontend: admission funnel kanban-style view for Admin

**Audit checklist before Batch 4:**
- [ ] Full pipeline tested end to end: inquiry created → converted to application → documents attached → confirmed → verify a real `Student` record is auto-created with correct linkage back to the admission record
- [ ] Conversion funnel report (inquiries vs confirmed) returns correct counts against test data
- [ ] Cannot transition an inquiry directly to "Confirmed" without passing through required intermediate stages (test the guard rail)
- [ ] RTE quota flag and category fields save and are access-restricted to Admin role only

---

### Batch 4 — Attendance Tracking
**Build:**
- Manual attendance marking UI (teacher-facing, class-wise grid)
- Staff attendance (self-marking + admin override)
- Attendance source field designed for future RFID/biometric ingestion (webhook endpoint stubbed, not necessarily wired to real hardware yet)
- Notification event hook: absence triggers a `StudentMarkedAbsentEvent` (actual WhatsApp/SMS dispatch wired in Batch 9, but the event must fire and be logged now)

**Audit checklist before Batch 5:**
- [ ] Mark attendance for a full class for 5 consecutive days, verify temporal table history is queryable (point-in-time check)
- [ ] Attempt to mark attendance twice for the same student/date — verify the system either blocks duplicate or correctly updates (decide and confirm intended behavior, then test it)
- [ ] Staff attendance self-marking restricted to own record only; Admin can mark/override any staff record
- [ ] `StudentMarkedAbsentEvent` confirmed firing and logged (even if not yet dispatched to WhatsApp) — check event log table
- [ ] Attendance percentage calculation (for a date range) returns mathematically correct results against manually verified test data

---

### Batch 5 — Fees & Payments (Core, No Online Gateway Yet)
**Build:**
- FeeHeads, FeeStructures (class-wise, head-wise), StudentFeeAssignment, Discounts/Scholarships
- Manual fee collection (cash/cheque entry by Accountant role) producing `FeeTransactions`
- GST-compliant receipt PDF generation
- Late fee rule engine (server-side calculation only, no UI yet beyond display)

**Audit checklist before Batch 6:**
- [ ] Create a full fee structure for one grade across 3 fee heads (tuition, transport, library), assign to 10 test students with at least one discount applied, verify net payable calculates correctly
- [ ] Record a manual cash payment, verify `FeeTransaction` created and GST-compliant receipt PDF generates with correct sequential invoice number for the financial year
- [ ] Verify invoice numbers never repeat or skip within a financial year (test by generating 20 receipts and checking sequence)
- [ ] Late fee calculation tested against a deliberately overdue test fee assignment, verify amount matches the configured rule
- [ ] All monetary fields confirmed as `decimal(18,2)` in DB schema (not float) — direct schema check
- [ ] Accountant role can record payments; Teacher role cannot access this module at all

---

### Batch 6 — Razorpay Integration & Online Payments
**Build:**
- Razorpay checkout integration on Parent Portal (basic shell portal acceptable here, full portal composition comes later)
- Webhook handler (idempotent) for payment confirmation
- Auto-trigger receipt generation + Accounting ledger entry on successful payment

**Audit checklist before Batch 7:**
- [ ] Complete a real test transaction in Razorpay test mode end to end: portal → checkout → webhook → `FeeTransaction` created → receipt generated
- [ ] Deliberately replay the same webhook payload twice — verify no duplicate `FeeTransaction` is created (idempotency check, this is non-negotiable)
- [ ] Test a failed/declined payment — verify no `FeeTransaction` is created and the student record shows no false "paid" status
- [ ] Verify webhook signature validation rejects a tampered/forged payload (security test, not just happy path)
- [ ] Confirm Razorpay API keys are stored in Key Vault / environment secrets, never hardcoded or committed to git — check git history if any test keys were ever committed

---

### Batch 7 — Timetable Management
**Build:**
- Manual timetable builder (drag-and-drop or form-based grid), period definitions
- Conflict detection: same teacher or room double-booked in overlapping slots

**Audit checklist before Batch 8:**
- [ ] Build a full week's timetable for 2 sections, verify no conflicts exist when checked programmatically
- [ ] Deliberately create a conflicting assignment (same teacher, two sections, same period) — verify the system blocks or flags it, not silently allows
- [ ] Timetable correctly displays per-section (for students) and per-teacher (for staff) views from the same underlying data — no duplicated entry

---

### Batch 8 — Homework, Exams & Results
**Build:**
- Homework/Assignment CRUD, submission tracking, Blob Storage attachments
- Exam types, exam schedules, marks entry, configurable grading scale, report card generation (at least one board template)
- Result "publish" gate (marks entered ≠ visible to parent until explicitly published)

**Audit checklist before Batch 9:**
- [ ] Teacher posts homework with an attachment, verify file lands in Blob Storage and downloads correctly
- [ ] Full exam cycle tested: schedule created → marks entered for a full section → grading scale applied correctly → report card PDF generated matches the chosen board template
- [ ] Verify marks are NOT visible anywhere on a parent-facing query until the explicit publish action is taken — this is a hard gate, test it by querying before and after publish
- [ ] Grading scale configuration tested with at least two different scales (percentage and grade-band) on two different test classes to confirm it's genuinely configurable, not hardcoded

---

### Batch 9 — Notifications (WhatsApp/SMS/Email) Wiring
**Build:**
- Wire the Notification module to real WhatsApp Business API (Gupshup/Interakt) and SMS fallback (MSG91/Twilio)
- Connect previously-stubbed events from Batches 4, 5, 8 (absence, fee reminder, result published) to real dispatch
- Notification preference management (per-guardian channel opt-in)
- Admin-configurable trigger rules (e.g., "fee reminder N days before due date" via Hangfire recurring job)

**Audit checklist before Batch 10:**
- [ ] Trigger a real test absence event, confirm WhatsApp message delivered to a test number using an approved template
- [ ] Trigger a fee-due reminder via the Hangfire scheduled job, confirm it fires at the configured time, not just on manual trigger
- [ ] Confirm SMS fallback fires when WhatsApp delivery fails (simulate by using an invalid/unreachable WhatsApp-registered number)
- [ ] Verify `NotificationLog` correctly records delivery status (sent/delivered/failed) for audit purposes
- [ ] Confirm a guardian who opts out of WhatsApp for a given event type stops receiving that specific notification type while still receiving others

---

### Batch 10 — Transport, Library, Hostel, Inventory
**Build (can be parallelized across these four since they have minimal interdependency, but audit each independently):**
- Transport: Vehicles, Routes, Stops, Student assignment, location log table (live map UI optional/Phase 2)
- Library: Book catalog, copies, issue/return, fines
- Hostel: Blocks, rooms, allocation with capacity enforcement, night attendance
- Inventory: Items, stock transactions, supplier/PO basics, asset register

**Audit checklist before Batch 11:**
- [ ] Transport: assign a student to a route/stop, verify Parent Portal data composition (Batch 11) will have a clean source to read from
- [ ] Library: issue a book, attempt to issue the same physical copy to a second borrower before return — verify the system blocks this (capacity/availability check)
- [ ] Hostel: attempt to over-allocate a room beyond bed capacity — verify the domain rule blocks it, not just a UI warning
- [ ] Inventory: record a stock-out transaction exceeding available quantity — verify it's blocked or flagged, not silently allowed to go negative without an explicit backorder flag

---

### Batch 11 — Parent/Student Portal (Composition Layer)
**Build:**
- Full Parent/Student-facing portal composing: Attendance, Fees (+ pay now), Exams/Results, Homework, Timetable, Library (own history), Transport (own route), Notifications inbox
- Mobile-responsive layout finalized across all of the above (brief explicitly requires responsive UI)

**Audit checklist before Batch 12:**
- [ ] Log in as a test Parent account, verify every linked child's data displays correctly with no cross-student data leakage (critical security test — verify a parent cannot see another family's student data by manipulating IDs in network requests)
- [ ] Responsive layout tested on at least 3 breakpoints (mobile, tablet, desktop) for every portal screen
- [ ] Fee payment flow accessible and functional directly from this portal (not just Admin-side)
- [ ] Result visibility respects the publish gate from Batch 8 when viewed through this portal too (re-verify, don't assume Batch 8's gate is portal-agnostic without checking)

---

### Batch 12 — Accounting & Expenses Consolidation
**Build:**
- Expense entry, vendor management, chart of accounts
- Consolidated ledger view pulling Fees income + manual expenses
- Basic P&L / cash flow style report

**Audit checklist before Batch 13:**
- [ ] Record manual expenses across at least 3 categories, verify ledger correctly nets against Fees income for a test period
- [ ] Confirm the ledger never double-counts or misses a Fees transaction (cross-check total against Batch 5/6 transaction sum directly in DB)
- [ ] Verify Accountant-only access; Teacher/Parent roles return 403 on these endpoints

---

### Batch 13 — Reports & Analytics Consolidation
**Build:**
- Cross-module dashboards: fee collection trend, attendance %, exam performance, enrollment funnel, library/transport/hostel utilization
- Export functionality (PDF/Excel) for key reports
- Optional: Power BI direct-connect reporting schema/views if client wants BI-grade reporting

**Audit checklist before Batch 14:**
- [ ] Every dashboard number independently cross-verified against a manual SQL query on the same underlying tables (not just "the chart renders")
- [ ] Export functions produce files that open correctly and match on-screen data exactly
- [ ] Dashboard performance tested with a realistic data volume (simulate at least 500 students, 1 academic year of attendance/fees) to confirm no unacceptable load times before calling this batch done

---

### Batch 14 — Security Hardening & Final Audit
**Build:**
- Full penetration-style review: role permission matrix re-verified across every module, not just spot-checked
- Rate limiting on auth endpoints, input sanitization review, SQL injection check (parameterized queries verified, not string-concatenated anywhere)
- AuditLog completeness review — confirm every financially/academically sensitive mutation across all 18 modules is captured
- Backup/restore drill on the actual database
- Load test on key endpoints (login, fee payment, attendance marking) under concurrent simulated users

**Audit checklist (final sign-off before production):**
- [ ] Full role-permission matrix tested for all roles × all modules combination — not sampled, exhaustive
- [ ] No secrets in source control (final git history scan)
- [ ] AuditLog confirmed complete by cross-referencing a sample of mutations from each module against expected log entries
- [ ] Successful backup taken and successfully restored to a separate test environment
- [ ] All payment and notification webhooks re-verified for idempotency and signature validation one final time
- [ ] Responsive UI re-verified across modules end to end on real devices, not just browser dev tools emulation

---

## 6. Why This Batch Order

The sequence is deliberately built **bottom-up through the dependency tiers from §2**: Identity and School setup first (nothing works without them), then the entities everything else references (Classes, Students, Staff), then the high-value process modules in the order Indian schools actually use them seasonally (Admissions and Attendance run constantly, Fees is the highest-stakes module so it gets a dedicated batch plus a separate integration batch for the payment gateway specifically because payment idempotency bugs are the single most damaging class of defect in this entire system). Notifications are wired late deliberately — building the event hooks early (Batches 4, 5, 8) but deferring actual external dispatch to Batch 9 avoids burning WhatsApp template approval cycles and API costs while the underlying modules are still changing shape. Portal composition (Batch 11) comes after its source modules are stable, not before, to avoid building against contracts that are still moving. Reporting and security hardening are last because they need real data and a feature-complete system to meaningfully verify.

---

## 7. Cursor AI Working Instructions

When generating code from this document:
1. Always confirm which **Batch** the current request belongs to before generating code — flag it if a request seems to jump ahead of the dependency tier (e.g., asking for Parent Portal fee display before Fees module exists).
2. Generate one module's Domain → Application → Infrastructure → API layers together as a coherent slice, not the whole solution's domain layer first and application layer later.
3. Every new entity must include: `Id` (GUID), `CreatedAt`, `CreatedBy`, `IsDeleted` (soft delete), and `AcademicYearId` if academic-year-scoped — check this list before finalizing any entity.
4. Never hardcode a grading scale, fee structure, or board-specific report format — these are documented as configurable in §3.11 and §3.8 for a reason.
5. Re-read the relevant section of this document before starting a new module — do not rely on memory of an earlier conversation about the schema; this file is the source of truth and may have been updated.
