# Unit 7 Deliverable: Software Test Plan & Test Cases
## Primed Pharmacy Management System

**Course:** ICT353 — Software Engineering  
**Minimum Requirement:** Test plan with ≥ 15 test cases + ≥ 1 automated test with results.

---

## 1. SQA & Testing Strategy
- **Black-Box Techniques:** Equivalence Partitioning (valid/invalid login, quantity ranges, payment methods), Boundary Value Analysis (`qty = 0, 1, available, available + 1`), Decision Table Testing (RBAC role × module × read/write action).
- **White-Box Techniques:** Branch/Statement coverage on `auth/login_process.php`, `includes/session.php`, and `sales/save_sale.php` (transaction commit vs. rollback).
- **Automated Testing:** PHPUnit (or standalone PHP CLI assertion runner in `tests/`) executed before merging PRs.

---

## 2. Test Cases (18 Cases)

| ID | Technique | Target Module | Precondition & Input | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-01** | Black-Box (EP) | `auth/login_process.php` | Valid username `admin` & valid password | Redirects to `dashboard/index.php`; session populated; `Login` logged in `activity_log` | Pending Run |
| **TC-02** | Black-Box (EP) | `auth/login_process.php` | Valid username `admin` & wrong password | Redirects to `auth/login.php`; `$_SESSION['error'] = "Invalid password."` | Pending Run |
| **TC-03** | Black-Box (EP) | `auth/login_process.php` | Non-existent username `ghost_user` | Redirects to `auth/login.php`; `$_SESSION['error'] = "Username not found."` | Pending Run |
| **TC-04** | Decision Table | `includes/session.php` | Unauthenticated user requests `sales/add.php` | Redirects to `../auth/login.php` | Pending Run |
| **TC-05** | Decision Table | `includes/session.php` | `Auditor` requests `product/index.php` | Redirects to `dashboard/index.php?error=Access Denied...` | **PASS (Unit)** |
| **TC-06** | Decision Table | `includes/session.php` | `Auditor` requests `sales/add.php` (write action on allowed read module) | Redirects with `"Your role has read-only access to this module."` | **PASS (Unit)** |
| **TC-07** | Decision Table | `includes/session.php` | `MCA` requests `stock/index.php` vs `stock/add.php` | `index.php` allowed; `add.php` blocked (`read_only_modules`) | **PASS (Unit)** |
| **TC-08** | Decision Table | `includes/session.php` | `MCA` requests `sales/quick_insert_customer.php` | Enforced via `is_write_action_file()` in `includes/rbac.php` | **PASS (Unit)** |
| **TC-09** | Black-Box (EP) | `batch/insert.php` | Unique `Batch_Id = B-101`, `Batch_Quantity = 50` | Inserts `productbatch` and increments `stock.Stock_Quantity` by 50 | Pending Run |
| **TC-10** | Black-Box (EP) | `batch/insert.php` | Duplicate `Batch_Id = B-101` | Rejects duplicate with `"Error: Batch ID B-101 already exists."` | Pending Run |
| **TC-11** | BVA | `assets/js/sales.js` / `pos_helpers.php` | Quantity `0` or `-1` in POS cart | Rejected (`InvalidArgumentException` server-side / JS alert) | **PASS (Unit)** |
| **TC-12** | BVA | `assets/js/sales.js` / `pos_helpers.php` | Batch has `available = 10`; user enters `10` | Item added/validated successfully; cart total = `10 * price` | **PASS (Unit)** |
| **TC-13** | BVA | `assets/js/sales.js` / `pos_helpers.php` | Batch has `available = 10`; user adds `6` then `5` (`11 > 10`) | Rejected (`Insufficient stock` / JS alert) | **PASS (Unit)** |
| **TC-14** | White-Box (Branch) | `sales/save_sale.php` / `pos_helpers.php` | Empty `cartData` POSTed | Rejected (`"Shopping cart is empty."`); no `sale` row created | **PASS (Unit)** |
| **TC-15** | White-Box (Branch) | `sales/save_sale.php` / `pos_helpers.php` | Cart contains duplicate `Batch_Id` entries (`qty=2` and `qty=3`) | Merged to single `sale_item` (`Quantity = 5`) preventing PK collision | **PASS (Unit)** |
| **TC-16** | White-Box (Transaction) | `sales/save_sale.php` | Walk-in customer (empty `Cust_Id`, empty name) + valid cart + `Cash` | Creates/reuses `'Walk-in Customer'`, inserts `sale`, `sale_item`, `invoice`, deducts batch & stock, redirects to `receipt.php` | Pending DB UAT |
| **TC-17** | Security / Integrity | `sales/save_sale.php` / `pos_helpers.php` | Tampered POST `cartData` with modified `price = 0.01` | Server ignores client price and uses `productbatch.Selling_Price` | **PASS (Unit)** |
| **TC-18** | Domain / Expiry | `sales/add.php` & `save_sale.php` | Batch with `Exp_Date < CURDATE()` and `Batch_Quantity > 0` | Expired batch excluded from dropdown & blocked server-side | **PASS (Unit)** |

---

## 3. Automated Test Suite & Observed Results (Week 7 & Week 10 Requirement)
- **Test File:** `tests/run_tests.php` (zero-dependency PHP CLI test suite)
- **CI Integration:** `.github/workflows/ci.yml`
- **Executed Command:** `php tests/run_tests.php`
- **Observed Result:** **25 passed, 0 failed** (covering duplicate-batch cart merging, empty/zero-quantity rejection, server-side price override, expiry & stock boundary enforcement, cross-branch isolation, 5-role RBAC decision table, `password_hash()` verification, and Payment/SMS sandbox payload & fallback generation).
