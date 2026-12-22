# Restaurant Order Management System (Salesforce)

**Developer:** Pratham Zodape  
**Program:** SURE ProEd (SURE Trust) — G3 Salesforce Internship  
**Assigned By:** Sriram, Salesforce Trainer (Anusri Talent Solutions)  
**Project Allotted:** November 26, 2026  
**Repository:** https://github.com/Rhythmz7/SALESFORCE-DEVELOPMENT-INTERNSHIP  
**Status:** Phase 1 (Requirements & Design) Complete — Active Build Sprint (Dec 22–31, 2026)

## Objective
End-to-end Salesforce application managing Restaurants, Customers, Menu Items, Orders, Tables, Chefs, Payments, and Deliveries with role-based security, Flows, Apex automation, Lightning Web Components, and operational analytics.

## Planned Architecture
- **Standard Objects:** `Account` (Restaurant), `Contact` (Customer)
- **Custom Objects:** `Chef__c`, `Menu_Item__c`, `Table__c`, `Order__c`, `Order_Item__c` (junction), `Payment__c`, `Delivery__c`
- **Record Types:** `Order__c` (Dine-In, Takeaway, Online); `Payment__c` (Cash Payment, Digital Payment)
- **Validation & Data Integrity:** Price > 0, Amount > 0, Order Date not in future, Delivery Date >= Order Date, Unique Table Number, Trigger check preventing duplicate active table orders
- **Security:** OWD Private; 5-level Role Hierarchy (Admin to Delivery Executive); 5 Profiles
- **Flows:** 2 Screen Flows, 3 Record-Triggered Flows, 3 Scheduled-Triggered Flows
- **Apex:** Bulkified `OrderTrigger` + Handler, `DailySalesReportBatch`, 2 Schedulable classes, Unit Tests (target >=85% coverage)
- **LWC Components:** `restaurantDashboard`, `orderManagement`, `paymentComponent`, `deliveryComponent`
- **Analytics:** 6 Reports and 1 Dashboard (6 KPI/chart widgets)

## Key Assumptions
1. API names use Salesforce `__c` syntax and reuse standard `Name` fields where appropriate.
2. `Order_Item__c` is added as a junction object between `Order__c` and `Menu_Item__c` to enable accurate order totals and item-level sales reports.
3. Missing lookup fields (`Table__c` and `Restaurant__c` on `Order__c`; `Chef__c` on `Menu_Item__c`) are added to complete all specified relationships.
4. Table uniqueness uses the field-level Unique flag, and duplicate active table orders are blocked via Apex Trigger (cross-record logic).
5. Scheduled Flows and Batch/Schedulable Apex handle separate notification jobs to avoid duplicate emails.
6. All 5 roles/profiles are configured and tested by swapping assignments on the secondary Developer Edition user licence.

## Build Schedule & Review Checkpoints
- **Nov 26 – Dec 21:** Requirement analysis, spec-gap review, and proposal preparation (Done)
- **Dec 22 (Day 1):** Developer Org setup, Data Model, relationships, seed data
- **Dec 23 (Day 2):** Validation Rules, Record Types, Page Layouts, Lightning App
- **Dec 24 (Day 3 — Review 1):** Security (OWD, Roles, Profiles) + Schema Builder demo
- **Dec 25 (Day 4):** Screen Flows and Record-Triggered Flows
- **Dec 26 (Day 5):** Email templates and Scheduled Flows
- **Dec 27 (Day 6):** Apex Trigger, Batch Apex, Schedulable Apex, and Test Classes
- **Dec 28 (Day 7 — Review 2):** LWCs Part 1 (`restaurantDashboard`, `orderManagement`) + Automation/Apex demo
- **Dec 29 (Day 8):** LWCs Part 2 (`paymentComponent`, `deliveryComponent`) + App Page
- **Dec 30 (Day 9):** 6 Reports, 6-widget Dashboard, end-to-end QA
- **Dec 31 (Day 10 — Review 3):** Final SFDX sync to GitHub, screenshots, and walkthrough
