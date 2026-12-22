# Cuisino — Restaurant Order Management System (Salesforce)

**Developer:** Pratham Zodape  
**Program:** SURE ProEd (SURE Trust) — G3 Salesforce Internship  
**Assigned By:** Sriram, Salesforce Trainer (Anusri Talent Solutions)  
**Project Allotted:** November 26, 2026  
**Target Submission:** January 6–7, 2027  
**Repository:** https://github.com/Rhythmz7/SALESFORCE-DEVELOPMENT-INTERNSHIP  
**Status:** Proposal Submitted (Pending Approval) — Implementation Planned

## Objective
Build **Cuisino**, an end-to-end Salesforce application to manage Restaurants, Customers, Menu Items, Orders, Tables, Chefs, Payments, and Deliveries using declarative configuration, role-based security, Flows, Apex automation, Lightning Web Components, and operational analytics.

## Project Modules & Technical Scope
- **Data Model & Relationships:** Standard objects `Account` (Restaurant) and `Contact` (Customer); custom objects `Chef__c`, `Menu_Item__c`, `Table__c`, `Order__c`, `Order_Item__c` (junction), `Payment__c`, and `Delivery__c` with all required 1:M relationships.
- **Validation Rules & Record Types:** Price > 0, Amount > 0, Order Date not in the future, Delivery Date not earlier than Order Date, unique Table Number flag, Apex duplicate active table order check, `Order__c` Record Types (`Dine-In`, `Takeaway`, `Online`), and `Payment__c` Record Types (`Cash Payment`, `Digital Payment`).
- **Security & Access Control:** OWD set to Private; 5-level Role Hierarchy (`Admin` to `Delivery Executive`); 5 Profiles (`System Administrator`, `Restaurant Manager`, `Cashier`, `Chef`, `Delivery User`).
- **Automation (Flows):** 2 Screen Flows (*Create Customer Order*, *Process Payment*), 3 Record-Triggered Flows (initial status, payment completion, delivery-to-order status sync), and 3 Scheduled-Triggered Flows (daily order summary, delayed delivery alerts, manager sales summary).
- **Apex Development & Testing:** Bulkified `OrderTrigger` and handler class, `DailySalesReportBatch` (Batch Apex), 2 Schedulable Apex classes (order confirmations and delivery reminders), and unit test classes (targeting ≥85% coverage).
- **Lightning Web Components (LWCs):** `restaurantDashboard`, `orderManagement`, `paymentComponent`, and `deliveryComponent`.
- **Reports & Dashboards:** 6 reports (Daily Orders, Sales, Menu Item Sales, Payment, Delivery, Customer Order) and 1 dashboard with 6 widgets (Total Orders, Total Customers, Daily Revenue, Pending Orders, Completed Deliveries, Top Selling Menu Items).

## Key Assumptions
1. API names use Salesforce's standard `__c` suffix and reuse built-in `Name` fields where appropriate.
2. `Order_Item__c` is included as a junction object between `Order__c` and `Menu_Item__c` to support multiple items per order, accurate total roll-ups, and item-level sales reporting.
3. Missing lookup fields (`Table__c` and `Restaurant__c` on `Order__c`; `Chef__c` on `Menu_Item__c`) are added to complete every specified relationship.
4. Table number uniqueness uses the field-level Unique constraint, while duplicate active table order checks run inside the `Order__c` Apex trigger.
5. Scheduled Flows and Batch/Schedulable Apex handle separate notification jobs to avoid duplicate emails.
6. Because Developer Edition orgs typically include 2 active full Salesforce user licences, all 5 roles and profiles will be created and tested by switching assignments on the secondary user.
