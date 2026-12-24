# Payment acceptance

Amounts in thousands of IQD.

| Invoice | Open | Approved allocation | Deliberately incorrect allocation | Expected open after correct posting |
|---|---:|---:|---:|---:|
| DEMO-1 | 700 | 700 | 500 | 0 |
| DEMO-2 | 500 | 300 | 500 | 200 |
| Total | 1,200 | 1,000 | 1,000 | 200 |

Both totals pass. Check the partner, currency, invoice key and approved rows separately. Repeat with an intervening payment and a lost response. Reverse the correct payment with no intervening transactions. Expect 700 and 500 open again. Verify the reversal reference.

Synthetic test proposal. Execution is pending.
