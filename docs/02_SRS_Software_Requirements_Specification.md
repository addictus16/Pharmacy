# Software Requirements Specification (SRS)
## Primed Pharmacy Management System

**Course:** ICT353 — Software Engineering  
**Version:** 1.0  
**Target Environment:** PHP 8.x / MySQL (MariaDB) on XAMPP (`primed_pharmacy`)

---

## 1. Introduction

### 1.1 Purpose
This SRS specifies the functional, non-functional, domain, and external interface requirements for the **Primed Pharmacy Management System**, a multi-branch pharmacy inventory, prescription logging, and point-of-sale (POS) web application.

### 1.2 Scope
The system enables pharmacy staff across one or more branches to:
1. Authenticate and operate under strict **Role-Based Access Control (RBAC)**.
2. Manage **products, suppliers, product batches (with expiry dates), and shelf stock**.
3. Log **prescriptions** and manage **customer records**.
4. Process **Point-of-Sale (POS) transactions** with atomic stock deduction, invoice generation, and printable receipts.
5. Generate **operational & financial reports** (daily/monthly sales, low stock, expired medicines, customer history) and maintain an **employee activity audit log**.
6. Integrate an **external sandbox service** (Payment Sandbox for `MoMo`/`Card` or SMS Sandbox for receipts/alerts).

### 1.3 User Roles & Access Matrix
Defined in `includes/session.php`:
- **System Administrator:** Manages `pharmacy`, `employee`, and `dashboard`.
- **Manager/Pharmacist:** Full read/write access across all operational modules (`pharmacy`, `employee`, `product`, `supplier`, `batch`, `stock`, `customer`, `prescription`, `sales`, `invoice`, `reports`, `dashboard`).
- **Accountant:** Read/write access to `sales`, `invoice`, `reports`, `supplier`, `dashboard`.
- **Medicine Counter Assistant (MCA):** Read/write access to `sales`, `customer`, `dashboard`; read-only access to `stock`.
- **Auditor:** Read-only access to `sales`, `prescription`, `stock`, `batch`, `supplier`, `reports`, `dashboard`.

---

## 2. Functional Requirements

| ID | Module | Requirement Description |
| :--- | :--- | :--- |
| **FR-01** | Auth & RBAC | The system shall authenticate employees via username and password and store `Emp_Id`, `Emp_Name`, `Access_Level`, and `Pharm_Id` in the session. |
| **FR-02** | Auth & RBAC | The system shall enforce module-level read and write permissions on every request and redirect unauthorized users to the dashboard with an error notice. |
| **FR-03** | Pharmacy & Staff | Authorized users shall create, view, update, and delete pharmacy branches and employee accounts scoped by branch. |
| **FR-04** | Products & Suppliers | Managers/Pharmacists shall maintain a catalog of medicines (`Prod_Name`, `Prod_Strength`, `Prod_Form`) and supplier records (`Supp_Name`, contact details, supply date). |
| **FR-05** | Batch & Stock | The system shall record medicine batches with unique `Batch_Id`, `Mfg_Date`, `Exp_Date`, `Purchase_Price`, `Selling_Price`, and `Batch_Quantity`, automatically incrementing branch `stock`. |
| **FR-06** | Prescriptions | Pharmacists shall log prescriptions (patient/customer, prescriber/doctor, date, clinical notes) scoped to the active pharmacy branch. |
| **FR-07** | POS Sales | Cashiers/MCAs shall select an existing or walk-in customer, add available batches to a cart, validate requested quantities against available batch stock, and complete a sale within a database transaction. |
| **FR-08** | POS Sales | Upon sale completion, the system shall atomically insert `sale`, `sale_item`, and `invoice` records, deduct `Batch_Quantity` and `Stock_Quantity`, log the activity, and display a printable receipt (`INV-XXXXXX`). |
| **FR-09** | Reports & Dashboard | The system shall display expiry and low-stock alerts on the dashboard and generate printable Daily Sales, Monthly Sales, Stock, Low Stock, Expired Medicines, Customer, and Full Reports filtered by branch. |
| **FR-10** | Audit Log | The system shall automatically record key actions (login, sales, inventory/user changes) in `activity_log` with employee, branch, description, and timestamp. |
| **FR-11** | External Service *(Planned Gap Closure)* | When completing a `MoMo`/`Card` sale or triggering a low-stock/receipt event, the system shall invoke an external sandbox API (e.g., Paystack/Hubtel Payment Sandbox or Arkesel/Twilio SMS Sandbox) and persist the external reference/status. |

---

## 3. Non-Functional Requirements (Measurable)

| ID | Category | Requirement | Target / Verification Metric |
| :--- | :--- | :--- | :--- |
| **NFR-01** | Security | Passwords must be stored using salted adaptive hashing (`password_hash` / `bcrypt`). | 0 plaintext or unsalted SHA-256 hashes in production schema. |
| **NFR-02** | Security | All SQL queries accepting user input must use `mysqli` prepared statements, and all HTML output must be escaped with `htmlspecialchars()`. | 100% of dynamic queries parameterized; 0 unescaped XSS sinks. |
| **NFR-03** | Data Integrity | Sale checkout must execute inside an ACID database transaction (`mysqli_begin_transaction` / `commit` / `rollback`) with server-side price and stock verification. | 0 partial sales or negative stock balances on simulated failure. |
| **NFR-04** | Performance | Standard CRUD pages, POS search, and reports under 10,000 records must respond within acceptable interactive thresholds on local XAMPP. | Page load / transaction commit ≤ 2.0 seconds at 95th percentile. |
| **NFR-05** | Usability | The POS interface shall allow completing a 3-item walk-in sale in ≤ 60 seconds with clear validation alerts for invalid/excess quantities. | Verified via UAT walkthrough during Week 10 demo. |
| **NFR-06** | Availability / Backup | Database schema and seed data must be reproducible from `database.sql` in a single import. | Clean import succeeds with 0 SQL errors (`prescription` table included). |

---

## 4. Domain & Regulatory Requirements (Pharmacy Context)
- **DR-01 (Expiry Control):** Expired batches (`Exp_Date < CURDATE()`) must be flagged in the dashboard/Expired Medicines report and **blocked from POS sale selection and server-side checkout**.
- **DR-02 (Batch Traceability):** Every sold unit must trace back to a specific `Batch_Id`, `Supp_Id`, `Emp_Id`, and `Pharm_Id` for recall/audit compliance.
- **DR-03 (Dispensing Accountability):** All sales and prescription entries must be attributed to the authenticated `Emp_Id` and branch `Pharm_Id`.

---

## 5. External Interface Requirements
- **Database Interface:** MySQL/MariaDB via `mysqli` (`localhost:3307`, database `primed_pharmacy`, `utf8mb4`).
- **UI/Browser Interface:** Responsive HTML5/CSS3 (`assets/css/style.css`), Bootstrap 5 / Bootstrap Icons, and vanilla JS (`assets/js/sales.js`) supporting print media queries (`@media print`) for receipts and reports.
- **External API Interface *(Required for Week 10)*:** HTTPS REST JSON call via PHP `cURL` to a sandbox payment or SMS gateway using environment/config API keys (never committed to Git).
