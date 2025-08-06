# Deliverable 1: Project definition and Software Requirements Specification
## 1. Introduction

## 2. References

## 3. Specific requirements
### 3.1. Functions
- FR-01: IF a new user wants to access the system, the system SHALL allow the user to register by providing an username, and password.
- FR-02: IN CASE a product is discontinued, the system SHALL allow users to deactivate it without deleting historical data.
- FR-03: IN CASE an user needs to update stock, the system SHALL allow creation, editing, and deletion of products in the inventory.
- FR-04: The system SHALL provide smart filters to search products by name, category, and stock level.
- FR-05: IF an user needs to organize their product catalog, the system SHALL allow the creation and assignment of categories and subcategories to products.
- FR-06: The system SHALL let the user record each sales transaction including date, products, and payment method.
- FR-07: AFTER a sale is completed, the system SHALL automatically update the stock level of the sold products.
- FR-08: The system SHALL allow users to generate sales reports.
- FR-09: IN CASE stock of a product reaches the minimum defined level, the system SHALL send a notification to the user.
- FR-10: BEFORE finalizing a report, the user SHALL be able to filter data by date, product category, or customer.
- FR-11: The system SHALL provide a dashboard displaying KPIs such as total sales and low-stock items.
- FR-12: The system SHALL provide the ability to track business expenses and classify them by category.
- FR-13: The system SHALL allow users to register suppliers and associate them with specific products.
- FR-14: AFTER a sales report is generated, the system SHALL allow users to download it.
- FR-15: The system SHALL let the user record each expense transaction including date, products, and payment method.
- FR-16: IN CASE an user needs to analyze their business performance, the system SHALL provide comparative reports of sales and expenses by period.
- FR-17: IF a user needs to process a product return, the system SHALL allow the registration of return transactions linked to previous sales.
- FR-18: The system SHALL let users record additional business income sources apart from product sales, including date, description, and amount.
- FR-19: The system SHALL automatically log out users after a configurable period of inactivity for security purposes.
- FR-20: The system SHALL maintain an activity log that records all critical user actions such as login, logout, product updates, sales, and deletions.
### 3.2. Usability requirements
- UR-01: The system SHALL guarantee that all audit logs (user activity, sales, inventory changes) are immutable and securely stored.
- UR-02: The system SHALL provide a user interface that is simple and intuitive for non-technical users.
- UR-03: WHILE under normal load, the system SHALL respond to user actions in less than 2 seconds.
- UR-04: The system SHALL allow a new user to complete the entire registration process in no more than three (3) clicks from the initial registration screen.
- UR-05: The system SHALL allow users to complete common sales registration tasks with an error rate lower than 5%.
### 3.3. Logical database requirements
- LDR-01: The database SHALL store information about products, including name, description, stock level, category, supplier, and status (active/inactive).
- LDR-02: Sales transaction data SHALL be accessible for reporting and dashboard purposes in real-time.
- LDR-03: Each sale record in the database SHALL be linked to one or more product entries and one customer (if registered), maintaining referential integrity.
- LDR-04: The system SHALL enforce that stock levels cannot drop below zero during any transaction or inventory update.
- LDR-05: The system SHALL retain all generated sales and expense reports for a minimum of 1 month, including the filters and parameters used for each report.
### 3.4. Constraints
- DCR-01: The system shall be stored in the same GitHub repository.
- DCR-02: The system shall be developed with Python and Django.
- DCR-03: The system should use open-source software to avoid license costs.

