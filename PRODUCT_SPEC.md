# Sanad ERP initial product specification

**Status:** Draft for review

Noor Al Sanad Cold Stores uses Zone Soft – For Trading for inventory, purchasing, sales, accounting, and HR and payroll. The captured session shows Hail, Warehouse, and the 2026 financial year. This draft describes the observed capabilities and proposes workflows to validate with operators before treating them as implementation requirements. [Production screenshots and menu reference](README.md) · [PostgreSQL schema dump](sanad_only_schemas.sql)

## Product goals and users

The ERP should let staff follow goods from purchasing and receiving through warehouse movements and customer delivery, then reconcile the resulting stock, costs, and financial entries. It should also support payroll operations and let administrators control access by role and location.

| User group to validate | Main work |
| --- | --- |
| Warehouse staff | Maintain items and barcodes, receive and dispatch goods, transfer stock, count inventory, and investigate differences by location. |
| Purchasing staff | Maintain supplier records, prepare requisitions and RFQs, issue orders, and handle invoices and returns. |
| Sales staff | Maintain customers and prices, prepare quotations and orders, and handle invoices and returns. |
| Finance staff | Enter journals, settle customer and supplier balances, reconcile the ledger, and close financial periods. |
| HR and payroll staff | Maintain employee and contract records, enter payroll adjustments, generate payables, and record payments. |
| Administrators | Manage users, roles, location access, document numbering, settings, and transaction locks. |

These groups describe working responsibilities. The production role names and permission assignments still need confirmation.

## Functional scope

| Area | Initial capability | Database anchors |
| --- | --- | --- |
| Inventory | Maintain items, units, barcodes and groups. Record receipts, deliveries, transfers, opening stock, adjustments, counts, and production consumption. Review stock by location and movement history. | `inventory.ic_item`, `inventory.ic_item_units_bc`, `inventory.ic_item_batch`, `inventory.vw_tran_details` |
| Purchasing | Maintain suppliers and support requisitions, local and international RFQs, orders, cash and credit invoices, and returns. Retain references and quantities across linked document lines. | `purchase.ic_tran_purch_doc_links`, `purchase.ic_tran_purch_ord_hd`, `inventory.ic_tran_grn_hd`, `purchase.ic_tran_purch_inv_hd` |
| Sales | Maintain customers, price lists, and margins. Support quotations, orders, delivery, invoices, and returns. Provide sales, ageing, and profit reporting. | `sales.ic_item_price_list_hd`, `sales.ic_tran_sales_doc_links`, `inventory.ic_tran_dnote_hd`, `sales.ic_tran_sales_inv_hd` |
| Financial accounting | Maintain the chart of accounts. Record journals, receipts, payments, adjustments, and openings. Provide the general ledger, party statements, trial balance, profit and loss, and balance sheet. | `accounts.gl_accmaster`, `accounts.gl_journal_hd`, `accounts.gl_daybook`, `accounts.gl_post_queue` |
| HR and payroll | Maintain employee and contract records. Support attendance-related inputs, allowances, deductions, loans, leave, termination, payroll payables, and payments. | `hr.ps_emp`, `hr.ps_contract`, `hr.ps_payroll_payable_hd`, `hr.ps_payroll_payment_hd` |
| Administration and utilities | Manage users and permissions, companies, branches, locations, fiscal years, document series, and transaction locks. Menus also show price analysis, a phone book, data import, serial activation, and messaging. | `general.gn_roles_menus`, `general.gn_users_location`, `general.gn_serials_def`, `accounts.gl_finyear` |

The database anchors identify relevant objects. The exact tables and queries used by each desktop screen need confirmation. [Menu evidence](README.md) · [Schema definitions](sanad_only_schemas.sql)

The schema also includes fixed assets, projects, school fee management, and ZATCA e-invoicing objects. Their use by Noor Al Sanad and their inclusion in the implementation scope remain open. [Schema definitions](sanad_only_schemas.sql)

## Inventory File

The observed path is **Inventory → Definitions → Inventory File**. The General tab shows item code, names, short name, primary unit, active status, item behaviour, group, supplier, shelf, movement type, and manufacturer. The form includes barcode search and tabs for units and barcodes, pricing, purchase history, sales history, and photos. The location grid shows **Good Stock**, **Damage**, and **Total**. The schema separately contains item batch and expiry fields. Confirm when batches are required and how the grid calculates each quantity. [Inventory File screenshot](prod-screeshots/02-inventory-file.png) · [Schema definitions](sanad_only_schemas.sql)

## Proposed workflows and acceptance checks

| Workflow to validate | Evidence and acceptance check |
| --- | --- |
| Purchase to payment | Trace a purchase order through receipt, supplier invoice, and payment. The purchase link table stores quantities and line references for requisitions, RFQs, orders, receipts, invoices, and returns. Test a partial receipt and confirm what remains open and how it can be invoiced. |
| Sale to collection | Trace a sales order through delivery, invoice, and customer receipt, with a return where applicable. The sales link table stores quantities and line references for quotations, orders, deliveries, invoices, and returns. Confirm how the linked documents affect stock and the customer balance. |
| Warehouse reconciliation | Trace an item movement by location and batch, then record a count or adjustment. Confirm the resulting balances against the Stock Reports and Inventory File, including how damaged stock is handled. |
| Costing and ledger posting | The schema contains FIFO layers, moving-average state, recosting and posting queues, posting errors, and procedures for posting inventory and general transactions. Trace a representative document to its cost and ledger entries. Verify posting timing, retry behavior, corrections, and the effect of financial or transaction locks. |
| Payroll and access | Trace a payroll payable through payment and reconcile the period totals. Verify which HR, finance, and warehouse actions are permitted by role and location. |

## Open decisions

1. Which workflows and reports are required for the first release, and which are used today?
2. Which approvals, statuses, required fields, and edit or reversal rules apply to each document type?
3. Which costing methods are configured, when is posting initiated, and who handles errors and closed-period corrections?
4. Which location, batch, expiry, and damaged-stock rules apply in the warehouse?
5. Which exact screens, reports, and permissions should serve as acceptance references?

## Database reference

[Data model and relationships](DATA_MODEL.md)
