# A stalled shift

| State | Check | Decision |
|---|---|---|
| Confirmed rejection | No posting by receipt key | Correct and authorize a controlled retry |
| Unknown response | Search the destination and batch membership | Suspend retry until resolved |
| Posted, print failed | Match SAP reference and amount | Reprint only |
| Missing dependent journal | Confirm original posting and audit trail | Review only the dependent entry |

Reconcile receipt keys, business date and tender totals before sign-off.

Synthetic test proposal. Execution is pending.
