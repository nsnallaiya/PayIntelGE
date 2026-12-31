# PayCore Lab

Offline-first India Payroll Engine, Multi-ERP Migration Studio, and Automated Payroll Validation Engine.

## Capabilities
- **100% On-Device Privacy:** All master data, payroll runs, statutory rules, and learned ERP mappings stay locally in IndexedDB.
- **Multi-ERP Auto-Detection & Mapping:** Automatically detects and maps SAP Payroll (ECC / S/4HANA / ECP), Workday, Oracle Fusion Cloud, ADP, and India SaaS exports (`CSV`, `TSV`, `;`, `|`, `SAP ALV`, `JSON`, `Excel XML`, and offline `.xlsx`).
- **Canonical Payroll Conversion (`paycore.canonical.v1`):** Normalizes deduction signs, deduplicates SAP `/559` vs `/560` and `/3F5` vs `/3F1`, combines `/3F3 + /3F4`, converts SAP India fiscal `FPPER`, and preserves row-level lineage.
- **Explainable Payroll Engine:** Deterministic India statutory rules (EPF 2026 / Code wages 50% rule, ESI, TN/KA PT, New Regime TDS) stored as versioned JSON data with full calculation traces.
- **Offline PWA:** Installable on iPhone Home Screen (Safari -> Share -> Add to Home Screen) with Service Worker caching.

## Deployment (GitHub Pages)
1. Push all files to the `main` branch.
2. Open **Settings -> Pages** in GitHub.
3. Under **Build and deployment -> Source**, select **GitHub Actions**.
4. The workflow in `.github/workflows/deploy.yml` publishes automatically on every push to `main`.

## Test-Only Tab (`TEST_MODE`)
- The app includes a separate **Test** tab enabled by `const TEST_MODE = true;` at the top of `index.html`.
- Includes **Clear All Employee Data**, **Clear Payroll Run**, **Clear Learned Mappings**, **Factory Reset**, synthetic workforce generators (`6` / `50` / `250` / `1,000` employees), an NF-3 payroll speed benchmark, and an in-browser self-test runner.
- Set `const TEST_MODE = false;` in `index.html` to completely hide the **Test** tab for production builds.
