# Project Proposal: Cuisino — Restaurant Order Management System

- **Submitted By:** Pratham Zodape
- **Program & Batch:** SURE ProEd (SURE Trust) — Salesforce Administration & Development Internship (G3 Salesforce)
- **Assigned By / Trainer:** Sriram, Salesforce Trainer (Anusri Talent Solutions)
- **GitHub Repository:** https://github.com/Rhythmz7/SALESFORCE-DEVELOPMENT-INTERNSHIP
- **Project Folder:** https://github.com/Rhythmz7/SALESFORCE-DEVELOPMENT-INTERNSHIP/tree/main/Restaurant-Order-Management-System
- **Project Allotted Date:** November 26, 2026
- **Proposal Submission Date:** December 22, 2026
- **Target Final Submission:** January 6–7, 2027
- **Status:** Proposal Submitted (Pending Approval) — Ready for Implementation

---

## 1. Problem Statement & Business Objective

Restaurants handling dine-in, takeaway, and online orders often deal with fragmented operations—double-booked tables, delayed payment tracking, inconsistent delivery updates, and limited visibility into daily sales and top-selling items. The objective of this project is to build **Cuisino**, an end-to-end **Restaurant Order Management System** on the Salesforce Platform that centralises Restaurants, Customers, Menu Items, Orders, Tables, Chefs, Payments, and Deliveries with role-based security, declarative automation, custom Apex logic, Lightning Web Components (LWCs), and reporting dashboards.

---

## 2. Detailed Topic-Wise Scope

### A. Data Model & Relationships
Configured in a dedicated Salesforce Developer Edition org using standard and custom objects:

| Object | Type | Key Fields | Primary Relationships |
| :--- | :--- | :--- | :--- |
| **Account** (Restaurant) | Standard | Standard Account fields | Parent to `Menu_Item__c` (1:M) and `Order__c` (1:M) |
| **Contact** (Customer) | Standard | Standard Contact fields | Parent to `Order__c` (1:M) |
| **Chef__c** | Custom | Chef Name, Employee ID, Phone, Specialty *(South Indian, North Indian, Chinese, Continental)* | Parent to `Menu_Item__c` (1:M) |
| **Menu_Item__c** | Custom | Menu Item Name, Category *(Starters, Main Course, Desserts, Beverages)*, Price, Availability Status *(Available, Out of Stock)* | Lookup to `Account` (Restaurant) & `Chef__c` |
| **Table__c** | Custom | Table Number *(Unique)*, Seating Capacity, Table Status *(Available, Occupied, Reserved)* | Parent to `Order__c` (1:M) |
| **Order__c** | Custom | Order Number *(Auto Number)*, Order Date, Order Type *(Dine-In, Takeaway, Online)*, Order Status *(Placed, Preparing, Ready, Delivered, Cancelled)*, Total Amount | Lookup to `Contact` (Customer), `Table__c`, `Account` |
| **Order_Item__c** *(enhancement)* | Custom Junction | Quantity, Unit Price, Subtotal *(Formula)* | Master-Detail to `Order__c`; Lookup to `Menu_Item__c` |
| **Payment__c** | Custom | Payment Date, Payment Method *(Cash, Card, UPI)*, Amount, Payment Status *(Paid, Pending)* | Lookup to `Order__c` |
| **Delivery__c** | Custom | Delivery Partner, Delivery Date, Delivery Status *(Assigned, Out for Delivery, Delivered)* | Lookup to `Order__c` |

### B. Validation Rules & Record Types
- **Validation Rules:**
  - Menu Item Price must be greater than 0.
  - Payment Amount must be greater than 0.
  - Order Date cannot be a future date.
  - Delivery Date cannot be earlier than Order Date.
- **Cross-Record Data Integrity:**
  - Table Number uniqueness enforced via the field-level **Unique** setting.
  - Duplicate active orders for the same table blocked via an Apex Trigger on `Order__c`.
- **Record Types:**
  - `Order__c`: `Dine-In`, `Takeaway`, `Online` (tailored layouts and fields per order channel).
  - `Payment__c`: `Cash Payment`, `Digital Payment` (tailored picklist values for cash vs. card/UPI).

### C. Security Model
- **Organisation-Wide Defaults (OWD):** Set to **Private** on operational custom objects.
- **Role Hierarchy:** `Admin` → `Restaurant Manager` → `Cashier` → `Chef` → `Delivery Executive`.
- **Profiles:** `System Administrator`, `Restaurant Manager`, `Cashier`, `Chef`, and `Delivery User` with object- and field-level permissions scoped to each role.

### D. Declarative Automation (Salesforce Flows)
- **Screen Flows:**
  - *Create Customer Order:* Guided form to capture customer, order channel, table (for Dine-In), and menu items.
  - *Process Payment:* Guided capture of payment method, amount, and payment confirmation.
- **Record-Triggered Flows:**
  - On `Order__c` creation → set `Order_Status__c = 'Placed'`.
  - When Payment is completed → update `Payment_Status__c = 'Paid'`.
  - When `Delivery__c` status changes to `Delivered` → update parent `Order__c.Order_Status__c = 'Delivered'`.
- **Scheduled-Triggered Flows:**
  - Send daily order summary reports.
  - Notify customers about delayed deliveries.
  - Send daily sales reports to the Restaurant Manager.

### E. Programmatic Development (Apex & Testing)
- **Order Trigger & Handler:** Bulkified `before insert` / `before update` trigger on `Order__c` preventing duplicate active orders (statuses other than `Delivered` or `Cancelled`) for the same table across both existing records and records in the current batch.
- **Batch Apex:** `DailySalesReportBatch` to aggregate daily order counts and revenue for the Restaurant Manager's daily sales summary.
- **Schedulable Apex:** Scheduled jobs to dispatch daily order confirmation emails and delivery reminder notifications.
- **Unit Testing:** Apex test classes covering positive, negative, and bulk scenarios, targeting ≥85% code coverage.

### F. User Interface (Lightning Web Components)
- **Restaurant Dashboard (`restaurantDashboard`):** KPI overview showing Today's Orders and Daily Revenue.
- **Order Management (`orderManagement`):** Interface to place new orders and view current order statuses.
- **Payment Component (`paymentComponent`):** Interface to process payments and view payment history.
- **Delivery Component (`deliveryComponent`):** Interface to assign delivery partners and track delivery status updates.

### G. Reporting & Analytics
- **6 Reports:**
  - Daily Orders Report
  - Sales Report
  - Menu Item Sales Report
  - Payment Report
  - Delivery Report
  - Customer Order Report
- **Restaurant Analytics Dashboard (6 Widgets):**
  - Total Orders
  - Total Customers
  - Daily Revenue
  - Pending Orders
  - Completed Deliveries
  - Top Selling Menu Items

---

## 3. Implementation Modules & Deliverables Summary

| Module / Topic | Key Deliverables |
| :--- | :--- |
| **1. Requirement Analysis & Setup** | Clean Developer Edition org, email deliverability setup, assumptions documentation, and GitHub repository initialisation |
| **2. Data Model & Schema** | Standard object mapping (`Account`, `Contact`), 7 custom objects (including `Order_Item__c`), lookups/master-detail relationships, and sample seed data |
| **3. Data Quality & UX** | 4 Validation Rules, Unique Table Number constraint, Record Types (`Order__c`, `Payment__c`), page layouts, and custom Lightning App |
| **4. Security Configuration** | OWD Private, 5-level Role Hierarchy, 4 custom Profiles, and role-wise access testing |
| **5. Flow Automation** | 2 Screen Flows, 3 Record-Triggered Flows, email templates, and 3 Scheduled-Triggered Flows |
| **6. Apex & Test Classes** | Bulkified `OrderTrigger` + Handler, `DailySalesReportBatch`, 2 Schedulable Apex classes, and unit tests |
| **7. Lightning Web Components** | `RestaurantController` Apex class plus 4 LWCs assembled on a unified Lightning App Page |
| **8. Reports, Dashboard & QA** | 6 Reports, 6-widget Analytics Dashboard, and end-to-end testing across Dine-In, Takeaway, and Online orders |
| **9. Documentation & Final Submission** | SFDX metadata pushed to GitHub, `README.md` with Schema Builder ERD and screenshots, and final walkthrough presentation |

---

## 4. Key Assumptions & Architectural Decisions

1. **API Naming Standardisation:** Specification shorthand (`_c`) is implemented using Salesforce's standard `__c` suffix, reusing built-in `Name` fields where appropriate to avoid duplicate fields.
2. **Order Line-Item Junction Object:** `Order_Item__c` is introduced between `Order__c` and `Menu_Item__c` so multiple dishes can belong to a single order, `Total_Amount__c` rolls up accurately, and item-level sales reporting works cleanly.
3. **Additional Lookup Fields:** `Table__c` and `Restaurant__c` lookups on `Order__c`, and `Chef__c` lookup on `Menu_Item__c`, are included to fulfil all listed relationships.
4. **Validation Mechanism Split:** Because standard validation rules evaluate one record at a time, table uniqueness uses the field-level **Unique** flag, and duplicate active table order prevention runs in the `Order__c` Apex trigger.
5. **Email Non-Duplication & Delay Criteria:** Scheduled Flows and Batch/Schedulable Apex own distinct email responsibilities to prevent duplicate notifications. A delivery is flagged as delayed when `Order_Date__c < TODAY()` and `Delivery_Status__c` is not `Delivered`.
6. **Developer Edition Licence Scope:** Because standard Developer Edition orgs typically provide 2 active full Salesforce user licences, all 5 roles and profiles will be created and verified by switching assignments on the secondary user account.

---

## 5. Technology Stack & Tools

- **Platform:** Salesforce Developer Edition (Lightning Experience)
- **Declarative:** Object Manager, Schema Builder, Validation Rules, Record Types, Flow Builder, Lightning App Builder, Reports & Dashboards
- **Programmatic:** Apex (Triggers, Batch, Schedulable, Test Classes), SOQL, Lightning Web Components (HTML, JavaScript, SLDS)
- **Dev & Version Control:** Visual Studio Code, Salesforce CLI (SFDX), Git & GitHub (`Rhythmz7`)

---

## 6. Expected Final Deliverables

- Working Salesforce Developer Edition org containing the complete data model, security model, Flows, Apex classes/tests, 4 LWCs, 6 Reports, and 6-widget Dashboard.
- Version-controlled SFDX repository at `https://github.com/Rhythmz7/SALESFORCE-DEVELOPMENT-INTERNSHIP/tree/main/Restaurant-Order-Management-System`.
- Technical documentation including Schema Builder ERD, assumptions log, Apex test coverage screenshot, and end-to-end feature screenshots.
