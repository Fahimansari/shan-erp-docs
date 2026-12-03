# Sanad ERP database review

This review covers the schema-only PostgreSQL dump. The findings describe what the schema permits or leaves to application and posting logic. Production data and client write paths still need verification. See the [data model reference](DATA_MODEL.md) for table definitions and relationships.

## Integrity and posting

| Finding | Evidence and impact | What to verify |
| --- | --- | --- |
| Document links allow incomplete endpoints | The purchase and sales link tables each have ten nullable document-line reference columns and a required linked quantity. Their declared constraints allow a row with no endpoints. The costing triggers consume link changes. | Confirm permitted parent and child combinations, item and unit compatibility, and cumulative quantities across partial receipts, invoices, and returns. |
| Batch and item references can disagree | A goods receipt line references an item and a batch independently. The batch also references an item. The foreign keys do not enforce that the two item IDs agree. | Check receipt, import, and correction paths for mismatched item and batch IDs. |
| Journal and account fiscal years can disagree | The journal header and account master each reference a fiscal year. The journal line's account foreign key references the account ID alone. | Confirm that posting rejects journal lines using accounts from a different fiscal year. |
| Journal totals can drift | The journal header stores total debit and credit amounts separately from the line amounts. The table definitions do not enforce balance or agreement with the line sums. | Confirm that posting recalculates or validates totals, including after edits and imports. |
| Fiscal-year ranges can overlap | The fiscal-year table has no declared date-order check or exclusion constraint. Some database routines resolve a fiscal year from a date. | Confirm how setup handles reversed and overlapping ranges and how posting selects a year. |
| Posting retries depend on procedure behavior | Posted documents have a unique transaction type and header ID pair. The queue index on that pair is non-unique. | Trace concurrent queue processing, retries, and source edits to verify a single correct set of ledger entries. |
| Some historical references remain unvalidated | The dump declares 30 foreign keys as `NOT VALID`, including three batch-to-source references. | Check existing rows before planning constraint validation. |

## Schema simplification candidates

- `purchase.ic_tran_purchinvtr` resembles an older purchase invoice line table. It stores business codes directly and uses floating point for several amounts and quantities. Verify historical reports, imports, and application references before retiring it.
- `accounts.gn_menus` nearly duplicates `general.gn_menus`. Check whether clients still read the accounting copy. The general table participates in the permissions model.
- `accounts.gl_cs_linkacc` has three equivalent explicit indexes on each of `fsr_user_id` and `lsh_user_id`. Review index usage and dependencies before consolidation.
- School fees and fixed assets are distinct scope decisions for Sanad. Projects already have references from HR and from purchase and sales invoices. Confirm production usage before excluding any module.

The first end-to-end verification should follow a partial purchase receipt through invoicing, a return, and a posting retry. Compare linked quantities, batch attribution, inventory value, and ledger totals after each step.
