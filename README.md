# Primed Pharmacy Management System (ICT353)

Multi-branch pharmacy inventory, prescription logging, point-of-sale (POS), and reporting system built with PHP, MySQL (`primed_pharmacy`), and Bootstrap.

## Setup (XAMPP)
1. Copy/clone the project into `htdocs/pharmacy`.
2. Start **Apache** and **MySQL** in XAMPP (configured by default for port `3307` in `includes/db.php`, or override via `DB_PORT` environment variable).
3. Import `database.sql` into MySQL / phpMyAdmin.
4. Open `http://localhost/pharmacy/auth/login.php` and sign in with default admin credentials (`admin` / `admin`) — update password after first login.

## External Service Sandbox (Optional Live Keys)
- Set `PAYSTACK_SECRET_KEY` for live Paystack Test API calls on `MoMo`/`Card` sales.
- Set `SMS_API_KEY` for live Arkesel SMS Sandbox receipt notifications.
- When environment keys are unset, `includes/sandbox_gateway.php` runs in deterministic local sandbox simulation mode and logs references to `sandbox_transactions`.

## Automated Tests
Run the automated test suite from the project root:
```bash
php tests/run_tests.php
```

## Documentation (`docs/`)
- [Gap Analysis & Alignment](docs/ICT353_Gap_Analysis_and_Alignment.md)
- [Process Model Justification](docs/01_Process_Model_Justification.md)
- [Software Requirements Specification (SRS)](docs/02_SRS_Software_Requirements_Specification.md)
- [UML Diagrams & Design Document](docs/03_UML_and_Design_Document.md)
- [Test Plan & Test Cases](docs/04_Test_Plan_and_Test_Cases.md)
- [Maintenance, Refactoring & Tech Debt](docs/05_Maintenance_Refactoring_and_Tech_Debt.md)
- [Risk Register, Estimation & Sprint Plan](docs/06_Risk_Register_Estimation_and_Sprint_Plan.md)
- [Refined ICT353 Course Outline](docs/ICT353_Course_Outline_Refined.md)
