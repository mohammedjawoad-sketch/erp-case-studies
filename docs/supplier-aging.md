# Supplier aging

SAP HANA® · Management reporting

A current supplier balance cannot reproduce a prior close.

## Functional requirement

Retain company identity, currency and effective date through drill-down.

## My role in this exercise

I would choose a prior close, trace an invoice that was paid later and compare the reconstructed open amount with the ledger for that date.

## Proposed approach

Map vendors explicitly and reconcile each company to its control account before aggregation. Consolidation requires separate elimination and translation work.

![Illustrative check from Supplier total to Company ledger to Invoice detail](../diagrams/group-finance-manager-portal.svg)

## Acceptance test

An open balance of 100 followed by a payment of 40 next period stays 100 at close and becomes 60 when the payment takes effect.

## When the check fails

If the historical total still differs, separate unmatched credits, payments on account and backdated postings. Use the agreed aging basis and reconcile each currency before translating totals. Keep the original close snapshot for comparison.

## Business value

Give reviewers a path from a management total to its open items.

[All cases](../README.md)

Independent professional portfolio. SAP, SAP Business One, SAP S/4HANA, SAP HANA and SAP Customer Checkout are trademarks or registered trademarks of SAP SE or its affiliates in Germany and other countries. Oracle, Java, MySQL, and NetSuite are registered trademarks of Oracle and/or its affiliates. Other names may be trademarks of their respective owners. No vendor or customer endorsement is implied.
