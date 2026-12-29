# Supplier payment approval

SAP Business One · Outgoing payments

The right payment total can settle the wrong invoice.

## Functional requirement

Verify approval at invoice level and prevent repeat submission.

## My role in this exercise

I would take the approved invoice list to the payment run and compare each proposed application by supplier, invoice and currency.

## Proposed approach

Retain approved amounts by invoice key. Refresh open items before posting and hold an uncertain result for reconciliation.

![Illustrative check from Approved split to Open invoices to Payment check](../diagrams/ap-payment-approval-portal.svg)

## Acceptance test

With invoices of 700 and 500, apply 700 and 300. Only the second invoice should remain open for 200. An equal split leaves the first open instead.

## When the check fails

If a credit was applied after approval, stop and recalculate the proposed allocation. Obtain any required reapproval. If the payment result is uncertain, check the posting and settlement reference before allowing a retry.

## Business value

Make an allocation error visible before cash settlement.

[All cases](../README.md)

Independent professional portfolio. SAP, SAP Business One, SAP S/4HANA, SAP HANA and SAP Customer Checkout are trademarks or registered trademarks of SAP SE or its affiliates in Germany and other countries. Oracle, Java, MySQL, and NetSuite are registered trademarks of Oracle and/or its affiliates. Other names may be trademarks of their respective owners. No vendor or customer endorsement is implied.
