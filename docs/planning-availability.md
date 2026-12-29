# Material availability

SAP Business One · Production planning

A full week’s supply can conceal a shortage on the issue date.

## Functional requirement

Show the material usable at the required time and any competing order.

## My role in this exercise

I would review the issue schedule with Production and ask the warehouse which lots are physically present, released and available to this order.

## Proposed approach

Use a dated component view. Match each reservation to its source demand. Quality release and capacity are separate decisions.

## Acceptance test

From 1,000 usable cartons, reserve 250 for another order. A requirement of 900 leaves 150 short. Adding 200 before issue leaves 50. A later receipt leaves the original gap.

## When the check fails

A truck due in the morning is insufficient evidence for an afternoon issue. If the 200 cartons are still held for inspection, report the 150-carton gap. Confirm an earlier release or reschedule the affected order and recheck the other commitments.

## Business value

Identify the order at risk before changing the plan.

[All cases](../README.md)

Independent professional portfolio. SAP, SAP Business One, SAP S/4HANA, SAP HANA and SAP Customer Checkout are trademarks or registered trademarks of SAP SE or its affiliates in Germany and other countries. Oracle, Java, MySQL, and NetSuite are registered trademarks of Oracle and/or its affiliates. Other names may be trademarks of their respective owners. No vendor or customer endorsement is implied.
