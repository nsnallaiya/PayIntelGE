# PayCore Lab

Offline-first India Payroll Engine, Bi-Temporal Retroactive Accounting Engine (`For-Period / In-Period`), Universal Multi-ERP Migration Studio, Time Management Interface, Payroll Control Record (`PA03`), Automated Validation Engine, and Statutory/Enterprise Reporting Suite.

## Capabilities
- **100% On-Device Privacy:** All bi-temporal master history, time data, immutable `For-Period / In-Period` payroll ledger, Control Record logs, statutory rules, custom report templates, and learned ERP mappings stay locally in IndexedDB.
- **Bi-Temporal Retroactive Payroll Accounting (SAP `PA0003` + `/551`–`/553`–`/552`–`/561` + India Statutory Rules):**
  - **Effective-Dated Master History (`S.empHistory`):** Enter backdated salary/grade/state revisions with an `Effective From` date (or migrate multi-slice SAP `PA0008` history). Changes effective on or before an employee's `Accounted To` period automatically queue a `PA0003` retro trigger.
  - **Late Time Management Retro Triggers:** Importing or editing Kronos/SAP/Workday/Biometric/Manual time data for an already accounted period automatically queues `earliestTimeChange` without mutating sealed past runs.
  - **Multi-Retro Safe Delta Pipeline:** Computes both `/551` (cumulative diff vs original payroll) and `/553` (incremental diff vs immediately preceding run) per `For-Period`, rolling exact component arrears (`BASIC_ARR`, `HRA_ARR`, `SPL_ARR`, `PF_EE_ARR`, `ESI_EE_ARR`, `PT_ARR`, and `/552` Net Arrears) into the current `In-Period`.
  - **India Statutory Arrears Compliance:** Evaluates EPF against each `For-Period`'s statutory wage ceiling, enforces ESIC Contribution-Period Lock (`Apr–Sep` / `Oct–Mar`), taxes gross arrears on receipt in the `In-Period` (never restating closed Challan 281/Form 24Q), flags cross-FY arrears for **Section 89(1) / Form 10E**, and caps negative retro / overpayment recoveries at a configurable `%` of gross (default `50%` per Payment of Wages Act) with automatic `/561` claim carryforward (`S.claims`).
  - **Pre-Run Retro Radar:** Preview every triggered employee's `For-Periods`, trigger cause, arrears breakdown, statutory flags, and `/561` claim impact before committing Live Payroll.
- **Single-Period & Multi-Period Execution (`Run` Tab):** Execute payroll for a **Single Period**, **Month Range**, **Quarter (3 Mo)**, **Full FY (12 Mo)**, or **Custom Periods** (arbitrary non-contiguous months), with Live vs. Simulation modes and optional **Forced Statutory Retro From** date.
- **Payroll Control Record (`PA03`) & Time Interfaces (`Time` Tab):** Full 4-stage lifecycle locking (`Open -> Released for Payroll -> Correction -> Check Results -> Exit & Finalize`), plus native Kronos, SAP Time (`PA2001`/`PA2010`), Workday, ADP, and Biometric time interfaces with configurable valuation rules.
- **Dual-View Reports & Executive Formatted PDF Payslips (`Reports` Tab):** Switch any report between **`In-Period` (Cash / Filing View)** and **`For-Period` (Restated Accrual View)**; generate **Retroactive Arrears Register (`/551`/`/552`/`/553`/`/561`)**, all India statutory returns & e-Filings (`EPFO ECR #~#`, `ESIC CSV`, `PT`, `Challan 281`, `Form 24Q`, `Form 16 Part B`), standard SAP benchmark reports, custom end-user reports, and **Executive Portrait A4 PDF Payslips** with side-by-side Earnings/Deductions, Amount in Words, and Retro Arrears Breakdown.
- **Offline PWA:** Installable on iPhone Home Screen (Safari -> Share -> Add to Home Screen) with Service Worker caching (`paycore-lab-v7`).

## Deployment (GitHub Pages)
1. Push all files to the `main` branch.
2. Open **Settings -> Pages** -> Source: **GitHub Actions**.
3. The workflow in `.github/workflows/deploy.yml` publishes automatically on every push.

## Test-Only Tab (`TEST_MODE`)
- Set `const TEST_MODE = false;` at the top of `index.html` to hide the **Test** tab in production builds.
