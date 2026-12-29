# Shift recovery

SAP® Customer Checkout · Integration control

A checkout receipt has no confirmed response after reconnection.

## Functional requirement

Separate a missing acknowledgement from a rejected posting.

## My role in this exercise

I would reconcile the till sequence with the integration queue and posted documents, then identify who can authorize recovery of an unresolved receipt.

## Proposed approach

Trace the unique receipt through the transfer record to a document or posting group. Check pending work before authorizing recovery.

![Illustrative check from Till reference to Transfer status to Posted total](../diagrams/operations-finance-monitoring.svg)

## Acceptance test

For 48 receipts with 47 confirmations, locate the unresolved key. If posted, reconcile its status. Only use supported recovery after confirmed failure and absence of a posting. Tie refunds and tenders to the business date.

## When the check fails

If the receipt is still queued, leave it pending and assign an owner. If it posted in a batch, retain the batch reference and confirm its contribution to the total. Reconcile each payment means after recovery.

## Business value

Reduce duplicate posting risk and give Finance a reproducible close test.

[All cases](../README.md)

Independent professional portfolio. SAP, SAP Business One, SAP S/4HANA, SAP HANA and SAP Customer Checkout are trademarks or registered trademarks of SAP SE or its affiliates in Germany and other countries. Oracle, Java, MySQL, and NetSuite are registered trademarks of Oracle and/or its affiliates. Other names may be trademarks of their respective owners. No vendor or customer endorsement is implied.
