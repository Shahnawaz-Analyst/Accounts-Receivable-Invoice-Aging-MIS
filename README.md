# Accounts Receivable & Invoice Aging MIS (MS Excel)

An end-to-end **Accounts Receivable (AR) & B2B Invoice Aging Management Information System** built in Microsoft Excel across **300 B2B client invoices**, **10 clients**, **4 regions**, and **4 AR collectors** to track overdue aging buckets, Days Sales Outstanding (`DSO`), disputed/escalated cash, collector yield, and dunning follow-ups.

---

## Dashboard & Workbook Preview

### 1. Executive AR & Collection Risk Dashboard (`AR_Dashboard`)
Features 8 executive decision KPIs (**Total Billed Receivables**, **Cash Realized**, **Outstanding Balance Due**, **Collection Efficiency**, **Total Overdue Exposure >0d**, **Critical Aging Risk >60 Days**, **DSO**, and **Disputed & Escalated Cash**) alongside 6 analytical charts.

![AR Executive Dashboard](AR%20Executive%20Dashboard.png)

---

### 2. Automated AR Summary & Quick Invoice Lookup (`AR_Summary`)
Formula-driven MIS tables (`COUNTIF`, `SUMIF`, `SUMIFS`, `AVERAGEIF`) covering **Aging Buckets**, **Collector Performance**, **B2B Client Exposure**, **Regional AR Risk**, **Follow-Up & Escalation Status**, and **Credit Terms**, plus a live **Quick Invoice Lookup** (`INDEX/MATCH` + Data Validation dropdown).

![AR Summary and Lookup](AR%20Summary%20%26%20Lookup.png)

---

### 3. Centralized Invoice Register & Dunning Playbook (`Invoice_Register` & `Follow_Up_Playbook`)
Structured 300-row invoice register (`INV-2026-1001` to `INV-2026-1300`) with formula-driven `Balance_Due`, `Days_Overdue`, `Aging_Bucket`, and `Payment_Status`, conditional formatting highlights, dropdown validation, follow-up dates, and an escalation playbook tab.

![Invoice Register](Invoice%20Register.png)

---

## Key Excel Features & Decision Metrics
* **Dynamic Aging & Status Engine:** Formula-driven `Days_Overdue` and bucket classification (`Current (Not Due)`, `1–30 Days Overdue`, `31–60 Days Overdue`, `61–90 Days Overdue`, `90+ Days Overdue`, `Paid / Settled`) anchored to a reporting As-Of Date (`$C$2`).
* **Working Capital & Risk KPIs:** Tracks **Total Overdue Exposure (>0d)**, **Critical Aging Risk (>60 Days)**, **DSO**, and **Disputed / Escalated Cash** (`Escalated to Finance` + `Under Dispute / Query`).
* **Interactive Invoice Audit:** Dropdown-validated `INDEX/MATCH` lookup (`A5:G5` on `AR_Summary`) to inspect client name, credit terms, billed amount, collected amount, balance due, and aging bucket by `Invoice_ID`.
* **Governance & Playbook:** Data validation dropdowns, red/amber/green conditional formatting, and a `Follow_Up_Playbook` tab defining dunning cadence and credit hold rules per bucket.

---

## Repository Contents
* [`Accounts_Receivable_Invoice_Aging_MIS.xlsx`](Accounts_Receivable_Invoice_Aging_MIS.xlsx) — Complete 4-tab Excel MIS workbook containing dynamic formulas, lookup tools, charts, and dunning rules.
* [`invoice_register_data.csv`](invoice_register_data.csv) — Clean 300-row CSV export of the `Invoice_Register` dataset so visitors can inspect the underlying invoice records, aging buckets, payment statuses, and follow-up logs directly in GitHub's browser viewer without downloading Excel first.
* `AR Executive Dashboard.png`, `AR Summary & Lookup.png`, `Invoice Register.png` — Visual previews of the workbook tabs.

---

## Author
**Md Shahnawaz Ahmad**  
MIS & Data Reporting | MS Excel, SQL, Power BI  
* GitHub: [@Shahnawaz-Analyst](https://github.com/Shahnawaz-Analyst)
