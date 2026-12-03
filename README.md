# Zone Soft ERP production reference

Zone Soft – For Trading is the desktop ERP shown in use by Noor Al Sanad Cold Stores. The status bar shows **Hail**, **Warehouse**, and a financial year of **1 January through 31 December 2026**. The top menu and left navigation tree provide access to the ERP modules. [Main menu](prod-screeshots/01-main-menu.png)

## Modules and visible menu options

| Module | Definitions and setup | Transactions, reports, and other actions | Screenshot |
| --- | --- | --- | --- |
| Inventory | Inventory File, groups, units, shelves, production recipes, PS Terms, manufacturers | MRR, delivery notes, stock transfers, work orders, inventory opening, production consumption, stock adjustments, inventory audits, incentives, expected shipment details, and reports including stock, GRN, deliveries, and item lists | [Inventory File](prod-screeshots/02-inventory-file.png) |
| Purchase | Supplier File | Purchase requisitions and orders, cash and credit purchase invoices and returns, local and international RFQs, purchase order reports, and purchase and return reports | [Purchase menu](prod-screeshots/03-purchase-menu.png) |
| Sales | Customer File, customer groups, price lists, price margin settings | Sales quotations, orders, invoices, returns, and executive visits. Reports include the Sales Register, DSR-Sales, ageing, and profit | [Sales menu](prod-screeshots/04-sales-menu.png) |
| HR and Payroll | Employee File, departments, trades, positions, contracts, documents, grades and steps, payroll types, and other lookups | Attendance, bonuses and allowances, deductions, loans, payroll payable creation, payroll payments, vacations, termination, and HR and payroll reports | [HR and Payroll menu](prod-screeshots/05-hr-and-payroll-menu.png) |
| Financial Accounting | Accounts File | Journal vouchers, receipts and payments, adjustments, and account openings. Reports include the general ledger, customer, supplier, and employee statements, trial balance, trading report, profit and loss, balance sheet, and chart of accounts | [Financial Accounting menu](prod-screeshots/06-financial-accounting-menu.png) |
| Security Management | Users and Permissions | Change Password | [Security Management menu](prod-screeshots/07-security-management-menu.png) |
| Settings | Financial and system settings | Create a financial year, close a financial period, configure core and general settings, define transaction series, and create locations | [Settings menu](prod-screeshots/08-settings-menu.png) |
| Utilities | | Phone Book, sales and purchase price analysis, data import, transaction locking, serial number activation, and messaging | [Utilities menu](prod-screeshots/09-utilities-menu.png) |

## Inventory File

Open **Inventory → Definitions → Inventory File**. The form has six tabs: **General**, **Units & Bar Code**, **Price List**, **Purchase History**, **Sales History**, and **Photo**. The screenshot shows the General tab with a blank item record. [Inventory File screenshot](prod-screeshots/02-inventory-file.png)

- **Item details** include code, two name fields, short name, primary unit, five parameter fields, and Active and Name Editable checkboxes.
- **Classification** includes Behaviour, group, supplier, shelf, movement type, and manufacturer. The form shows **Purchase Item** in the Behaviour field.
- **Stock by location** appears in a grid with **Location**, **Good Stock**, **Damage**, and **Total** columns.
- **Record controls** include barcode search, record navigation, Change Code, Save, Delete, List, and Cancel. Delete is disabled in the captured state.

## Workflow questions to verify

- Which fields are required, what validations apply, and which permissions control each action?
- How do purchase and sales documents link across transaction steps?
- Which transactions update stock or post accounting entries, and when do those updates happen?

## Product specification

[Initial product specification](PRODUCT_SPEC.md)

## Database reference

[Data model and relationships](DATA_MODEL.md)

[Database design review](DATABASE_REVIEW.md)
