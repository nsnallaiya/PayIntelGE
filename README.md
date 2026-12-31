# PayCore Lab

Offline-first India Payroll Engine, Universal Multi-ERP Migration Studio, and Automated Payroll Validation Engine.

## Capabilities
- **100% On-Device Privacy:** All master data, payroll runs, statutory rules, and learned ERP mappings stay locally in IndexedDB.
- **Universal Format Ingestion (Migrate & Validate):** Natively parses **SAP** (SE16N CSV, `PA0000`–`PA2001` multi-table JSON & `.xlsx`, `PA0008` `LGAxx`/`BETxx` wage-type pairs, `WPBP`+`RT` cluster JSON & `.xlsx`, ALV pipe tables), **Workday** (CSV/JSON/XML), **Oracle Fusion** (CSV/JSON/`ROWSET` XML), **ADP**, **India SaaS**, **JSON / NDJSON**, **PayCore Canonical JSON**, **offline `.xlsx`**, **Excel XML**, **CSV/TSV/;/|**, and **fixed-width** text reports.
- **Canonical Payroll Conversion (`paycore.canonical.v1`):** Auto-maps columns & pay elements, deduplicates scalar fields (`WERKS` vs `BTRTL`, `REGION` vs `STATX`), normalizes deduction signs, deduplicates SAP `/559` vs `/560`, `/3F5` vs `/3F1`, and `/3F6` vs `/3F3+/3F4`, converts SAP India fiscal `FPPER`, and preserves row-level lineage.
- **Granular Validation & Attribution:** Detects inactive/separated employees accidentally paid, separates fixed-pay drift (`BASIC`, `HRA`, `SPL`) from variable allowances (`OTHER_EARN` like Shift Allowance), honors `PA0587` voluntary higher-PF and `PA0588` Old/New tax regime flags, and classifies every variance into `Calculation`, `Data`, `Arithmetic`, or `Review`.
- **Offline PWA:** Installable on iPhone Home Screen (Safari -> Share -> Add to Home Screen) with Service Worker caching (`paycore-lab-v4`).

## Deployment (GitHub Pages)
1. Push all files to the `main` branch.
2. Open **Settings -> Pages** in GitHub.
3. Under **Build and deployment -> Source**, select **GitHub Actions**.
4. The workflow in `.github/workflows/deploy.yml` publishes automatically on every push to `main`.

## Test-Only Tab (`TEST_MODE`)
- Enabled by `const TEST_MODE = true;` at the top of `index.html`.
- Includes **Clear All Employee Data**, **Clear Payroll Run**, **Clear Learned Mappings**, **Factory Reset**, synthetic workforce generators (`6` / `50` / `250` / `1,000`), an NF-3 speed benchmark, and an in-browser self-test runner.
- Set `const TEST_MODE = false;` in `index.html` to completely hide the **Test** tab in production builds.
