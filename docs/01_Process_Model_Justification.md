# Unit 2 Deliverable: Software Process Model Selection & Justification

**Project:** Primed Pharmacy Management System  
**Course:** ICT353 — Software Engineering  
**Team Size:** 4–5 Members (Role rotation every 3 weeks: Project Manager, Lead Developer, Tester, Documentation Lead)

---

## 1. Selected Process Model: Incremental Model with Scrum Sprints

For the Primed Pharmacy Management System, the team adopts an **Incremental Process Model** executed through **short Agile/Scrum sprints** across the 10-week semester.

---

## 2. Justification

1. **Clear, Modular Functional Increments:**
   - The system naturally decomposes into independent, deliverable increments that build on one another:
     - **Increment 1:** Authentication, Pharmacy Branches, Employees & RBAC (`auth/`, `pharmacy/`, `employee/`, `includes/session.php`).
     - **Increment 2:** Master Inventory — Products, Suppliers, Product Batches & Shelf Stock (`product/`, `supplier/`, `batch/`, `stock/`).
     - **Increment 3:** Clinical & Point-of-Sale Operations — Customers, Prescriptions, POS Cart, Transactions & Receipts (`customer/`, `prescription/`, `sales/`, `invoice/`).
     - **Increment 4:** Analytics, Auditability & External Integration — Dashboard alerts, Reports, Activity Log, and Payment/SMS Sandbox (`dashboard/`, `reports/`).
2. **Fits Fixed 10-Week Academic Timeframe & Rotating Roles:**
   - Unlike **Waterfall**, which delays working software until the end and risks integration failure in Week 9–10, the Incremental model produces a **working, testable increment by Week 6** (matching the Week 6 GitHub milestone) and allows early stakeholder feedback.
   - Unlike pure **XP** (which requires continuous pair programming and on-site customer availability not always feasible across university timetables), Scrum-paced increments align cleanly with weekly 1-hour lab sessions and **3-week role rotations**.
   - Unlike **Reuse-Oriented** or **RUP** (which add heavy phase/ceremony overhead for a 3–5 feature student project), Incremental + Scrum keeps documentation lightweight (SRS, UML, Test Plan, Risk Register) while maintaining structured delivery.
3. **Supports Evolving Requirements & Risk Mitigation:**
   - Integrating an external sandbox (SMS or Mobile Money/Payment gateway) and enforcing strict pharmacy stock/expiry validation carry technical risk. Isolating them into dedicated increments prevents blocking core CRUD and POS workflows.

---

## 3. Increment Delivery Schedule

| Increment | Weeks | Modules Delivered | Verification Gate |
| :--- | :--- | :--- | :--- |
| **Inc 1** | Weeks 1–5 | Requirements, UML, Architecture, Auth/RBAC, Branch/Employee setup | Mid-semester quiz + Design Doc |
| **Inc 2** | Week 6 | Product, Supplier, Batch & Stock CRUD in shared GitHub repo | Working increment PR & code review |
| **Inc 3** | Weeks 7–8 | POS Sales, Receipt, Prescriptions, Reports & Security Refactoring | 15+ Test Cases, Automated Test & Refactoring Log |
| **Inc 4** | Weeks 9–10 | External Sandbox API (Payment/SMS), Risk closure & Polish | Final 10-min Demo & Individual Reflections |
