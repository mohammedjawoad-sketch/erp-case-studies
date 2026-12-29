# Rental collections

SAP Business One Service Layer · Proposed integration control

A receipt covers invoices from two operating stations.

## Functional requirement

Preserve one inflow and both station assignments.

## My role in this exercise

I would have the cashier identify the remittance and ask Finance to verify the customer, currency and invoice balance at each station.

## Proposed approach

For a single legal entity, check supported payment options and branch permissions first. Hold an unallocated receipt by external reference until resolved.

![Illustrative check from Bank receipt to Invoice split to Open balance](../diagrams/finance-posting-portal.svg)

## Acceptance test

Apply 600 and 300 to balances of 600 and 400. Verify one inflow of 900 and a residual 100 at the second station. Replay the reference in a test environment and verify no extra receipt.

## When the check fails

If a single payment cannot be applied across those branches, use the approved clearing process and reconcile it back to the one receipt. Do not record the same cash at each station. A second submission of the same reference must go to review.

## Business value

Preserve the link between customer allocation and station reporting.

[All cases](../README.md)

Independent professional portfolio. SAP, SAP Business One, SAP S/4HANA, SAP HANA and SAP Customer Checkout are trademarks or registered trademarks of SAP SE or its affiliates in Germany and other countries. Oracle, Java, MySQL, and NetSuite are registered trademarks of Oracle and/or its affiliates. Other names may be trademarks of their respective owners. No vendor or customer endorsement is implied.
