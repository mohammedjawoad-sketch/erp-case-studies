# Inventory reconciliation

At one cut-off, compare each item in the same warehouse, bin and unit. Retain the union of keys.

| Synthetic item | Export quantity | Proposed count | Expected action |
|---|---:|---:|---|
| DEMO-A | 12 | 10 | Inspect shortage of two |
| DEMO-B | 8 | absent | Confirm why omitted. Do not infer a zero count. |
| DEMO-C | absent | 3 | Verify scope, omitted zero balances and recount before any gain |

There are two codes on each list. One code is shared, one appears only in the export and one only on the count. Both lists have two rows. The quantities shown sum to 20 and 13. A row-count check misses the unmatched keys. Missing quantities remain unknown.

Synthetic test proposal. Execution is pending.
