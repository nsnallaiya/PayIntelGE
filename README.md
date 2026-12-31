# PayCore Lab

Offline-first India Payroll Engine, Universal Multi-ERP Migration Studio, Automated Payroll Validation Engine, and Statutory/Enterprise Reporting Suite.

## Capabilities
- **100% On-Device Privacy:** All master data, payroll runs, statutory rules, custom report templates, and learned ERP mappings stay locally in IndexedDB.
- **Universal Format Ingestion (Migrate & Validate):** Natively parses **SAP** (`PC00_M99_CWTR` CSV, `SE16N` CSV, `PA0000`–`PA2001` multi-table JSON/`.xlsx`/`.zip`, `PA0008` `LGAxx`/`BETxx` wage-type pairs, `WPBP`+`RT` cluster JSON/`.xlsx`, ALV pipe tables), **Workday**, **Oracle Fusion**, **ADP**, **India SaaS**, **JSON / NDJSON**, **PayCore Canonical JSON**, **offline `.xlsx`**, **`.zip` bundles**, **XML**, **CSV/TSV/;/|**, and **fixed-width** reports.
- **Payroll Reports Tab (`Reports`):**
  1. **Statutory Reports (Monthly, Quarterly, Annual & Electronic Filings):** EPF Monthly Return & **EPFO ECR (`#~#` `.txt`)**, ESIC Monthly Return & **ESIC Portal CSV**, Professional Tax (TN Half-Yearly & KA Form 5A), Monthly TDS Register & Challan 281, **Form 24Q** Quarterly/Annual e-Filing CSV, **Form 16 (Part B)** Annual Certificates, and **12-Month Annual Statutory Reconciliation Ledger**.
  2. **Standard Enterprise ERP Reports (SAP Benchmarks):** Payroll Register (`PC00_M99_CLJN`), Wage Type Reporter (`PC00_M99_CWTR`), Employee Payslips (`PC00_M40_CEDT`), Bank Transfer NEFT/RTGS Advice (`PC00_M99_CDTA`), Balanced Finance GL & Cost Centre Posting (`PC00_M99_CIPE`), Period / Parallel-Run ERP Variance Report, and Headcount/LOP/Data Quality Audit.
  3. **Generic Custom Report Builder:** End-user selectable fields, safe calculated formula columns, Group By with subtotals, Sort By, and reusable saved templates.
  4. **Standard Selection & Filter Criteria + Formatted PDF:** Filter every report by Data Source (PayCore Engine or Validated ERP File), Period / Quarter / Annual FY / Custom Range, State, Plant, Status, Tax Regime, Statutory Eligibility, Gross Range, and Employee ID/Name/Range. Download any report as a **native formatted `.pdf`** (100% offline zero-dependency PDF 1.4 generator), Print/Rich PDF, CSV, JSON, or e-Filing file.
- **Offline PWA:** Installable on iPhone Home Screen (Safari -> Share -> Add to Home Screen) with Service Worker caching (`paycore-lab-v5`).

## Deployment (GitHub Pages)
1. Push all files to the `main` branch.
2. Open **Settings -> Pages** in GitHub.
3. Under **Build and deployment -> Source**, select **GitHub Actions**.
4. The workflow in `.github/workflows/deploy.yml` publishes automatically on every push to `main`.

## Test-Only Tab (`TEST_MODE`)
- Controlled by `const TEST_MODE = true;` at the top of `index.html`.
- Includes **Clear All Employee Data**, **Clear Payroll Run**, **Clear Learned Mappings**, **Factory Reset**, synthetic workforce generators (`6` / `50` / `250` / `1,000`), an NF-3 speed benchmark, and 7 automated in-browser self-tests.
- Set `const TEST_MODE = false;` in `index.html` to hide the **Test** tab in production builds.
