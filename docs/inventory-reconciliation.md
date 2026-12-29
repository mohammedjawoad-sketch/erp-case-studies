# Inventory reconciliation

SAP Business One · Inventory and customer receivables

A customer credit can leave the warehouse quantity unchanged.

## Functional requirement

Distinguish a price adjustment from a physical return and prevent duplicate receipts.

## My role in this exercise

I would have customer service identify the reason for the credit and ask the warehouse to trace the physical receipt to the original delivery.

## Proposed approach

Follow the original delivery, return and credit by item, unit and warehouse. Check the movement ledger before any correction.

![Illustrative check from Return reason to Prior receipt to Stock movement](../diagrams/smart-enterprise-workspace.svg)

## Acceptance test

A price allowance adds zero units. For six returned cases, prove six received once, including any earlier return document.

## When the check fails

If the return is already booked, reconcile the financial adjustment against that document. If six cases are still in transit, leave the quantity unresolved until receipt. Separate damaged stock from saleable stock at inspection.

## Business value

Protect receivables and inventory from duplicate corrections.

[All cases](../README.md)

Independent professional portfolio. SAP, SAP Business One, SAP S/4HANA, SAP HANA and SAP Customer Checkout are trademarks or registered trademarks of SAP SE or its affiliates in Germany and other countries. Oracle, Java, MySQL, and NetSuite are registered trademarks of Oracle and/or its affiliates. Other names may be trademarks of their respective owners. No vendor or customer endorsement is implied.
