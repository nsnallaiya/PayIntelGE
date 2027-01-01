# PayCore Lab (v8.2)

Offline-first India Payroll Engine featuring Complete Statutory Personal Income Tax (**Income-tax Act, 2025 & Income-tax Rules, 2026** for Tax Year 2026–27), Bi-Temporal Retroactive Accounting (`For-Period / In-Period`), Payroll Control Record (`PA03`), Time Management Interfaces (Kronos / SAP / Workday / ADP / Biometric), Universal Multi-ERP Migration Studio, Automated Validation Engine, and Statutory/Enterprise Reporting Suite.

## Capabilities
- **100% On-Device Privacy:** All employee master slices, Form 124 IT declarations, time data, immutable `For-Period / In-Period` payroll ledger, Control Record logs, statutory rules, custom report templates, and learned ERP mappings stay locally in browser IndexedDB (`paycore` / `kv` / `'s'`).
- **Complete India Statutory Personal Income Tax Engine (`Tax` Tab — Tax Year 2026–27, Sec 392 / Form 124 / Form 130):**
  - **New Tax Regime (Default):** Tax Year 2026–27 slabs (`0–4L` 0% to `>24L` 30%), ₹75,000 Standard Deduction, **Section 156 (87A) Rebate** (`₹60,000` up to `₹12L`) + Marginal Relief, Employer NPS u/s 80CCD(2) up to 14% of Basic, **Meal Vouchers (₹200/meal) exempt in both regimes**, Rule 15 Taxable Perquisites, Surcharge (10%/15%/25% cap) with Marginal Relief, and 4% Cess.
  - **Old Tax Regime (Opt-In):** Age-based slabs (`<60`, Senior `60–79`, Super Senior `80+`), ₹50,000 Standard Deduction, **Expanded 8-City 50% HRA Exemption (Rule 279: Mumbai, Delhi, Chennai, Kolkata, Bengaluru, Hyderabad, Pune, Ahmedabad)** with Form 124 Landlord PAN (>₹1L) & Relationship tracking, **2026 Revised Allowances** (Children Education ₹3,000/mo/child & Hostel ₹9,000/mo/child up to 2 children), PT u/s 16(iii), Section 24(b) Home Loan Interest (cap ₹2L), Chapter VI-A (`80C` cap ₹1.5L with auto-EPF option, `80CCD(1B)` cap ₹50k, `80CCD(2)` 10%, `80D` cap ₹1L, Other), Rebate (₹12,500 up to ₹5L), Surcharge (10%/15%/25%/37%) with Marginal Relief, and 4% Cess.
  - **YTD Cumulative Projection (Sec 392), Form 122 (12B), Sec 206AA & Sec 89(1):** Smooths annual tax minus YTD TDS across remaining months of the Tax Year (handling mid-year hires and prior-employer Form 122 income/TDS), enforces Section 206AA 20% floor on missing/invalid PAN, and calculates Section 89(1) relief on cross-FY retro arrears.
  - **Live Old vs. New Comparator & PDF Worksheet:** Side-by-side comparison per employee with optimal regime recommendation, Tax Computation Sheet PDF, and Bulk IT Declarations CSV import/export.
- **Bi-Temporal Retroactive Payroll Accounting (`PA0003` + `/551`–`/553`–`/552`–`/561`):** Effective-dated master history, late time triggers, multi-retro safe `/553` incremental clearing, ESIC Contribution-Period Lock, `/561` overpayment recovery cap, Pre-Run Retro Radar, and Dual-View (`In-Period` vs. `For-Period`) reporting.
- **Single-Period & Multi-Period Execution (`Run` Tab):** Execute Single Period, Month Range, Quarter (3 Mo), Full FY (12 Mo), or Custom Non-Contiguous Periods, protected by the 4-stage Payroll Control Record (`PA03`).
- **Time Management Interfaces (`Time` Tab):** Native auto-detection for UKG/Kronos, SAP Time (`PA2001`/`PA2010`), Workday, ADP, and Biometric/India HRMS exports with configurable OT & shift allowance rules.
- **Statutory Filings, Enterprise Reports & Executive PDF Payslips (`Reports` Tab):** EPFO ECR (`#~#` `.txt`), ESIC CSV, Professional Tax, Challan 281, Form 138 / 24Q e-Filing CSV (with exact Surcharge & 206AA), itemized **Form 130 (Form 16) Part B** PDFs, Retroactive Arrears Register, Payroll Register, CWTR, Bank NEFT/RTGS, Balanced GL, Custom Report Builder, and Executive Portrait A4 Payslips with Amount in Words & Retro Breakdown.
- **Instant-Update Offline PWA:** Network-first Service Worker (`paycore-lab-v8.2`) ensures GitHub Pages updates load immediately on a single refresh while remaining fully functional offline.

## Deployment (GitHub Pages)
1. Push all files to the `main` branch.
2. Open **Settings -> Pages** -> Source: **GitHub Actions**.
3. The workflow in `.github/workflows/deploy.yml` publishes automatically on every push.

## Test-Only Tab (`TEST_MODE`)
- Set `const TEST_MODE = false;` at the top of `index.html` to hide the **Test** tab in production builds.
