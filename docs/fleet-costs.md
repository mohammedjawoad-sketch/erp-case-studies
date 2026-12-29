# Fleet costs and sales analysis

Cost centers · Expense distributions · Management reporting

A correct invoice total can mask an allocation error between operating sites.

## Functional requirement

Separate operational evidence from accounting approval and sales reporting.

## My role in this exercise

I would compare the original estimate with approved hours by site and have Finance confirm the basis for reallocating cost.

## Proposed approach

Use approved service records to determine site charges. Investigate each exception before changing accounting. Reconcile site totals independently from sales.

![Illustrative check from Service evidence to Approved split to Site results](../diagrams/fleet-and-sales-apps.svg)

## Acceptance test

For a 1,000 service split estimated at 60/40, equal approved hours at one rate support 500 per site. Move 100 of cost between sites without increasing the supplier liability.

## When the check fails

If the rate differs by vehicle class, equal hours alone cannot support a 50/50 split. Recalculate from approved hours and rates, document the reclassification and check that the supplier open item is unchanged.

## Business value

Support a defensible profitability review without publishing incident records.

[All cases](../README.md)

Independent professional portfolio. SAP, SAP Business One, SAP S/4HANA, SAP HANA and SAP Customer Checkout are trademarks or registered trademarks of SAP SE or its affiliates in Germany and other countries. Oracle, Java, MySQL, and NetSuite are registered trademarks of Oracle and/or its affiliates. Other names may be trademarks of their respective owners. No vendor or customer endorsement is implied.
