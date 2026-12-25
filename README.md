# ERP case studies

**Mohammed Jawoad | ERP Consultant**

[Portfolio](https://mohammedjawoad.me/) · [English CV](https://mohammedjawoad.me/cv/) · [LinkedIn](https://www.linkedin.com/in/mohammedjawoad/) · [GitHub](https://github.com/mohammedjawoad-sketch) · [Contact](https://mohammedjawoad.me/#contact)

I lead ERP implementations across manufacturing, supply chain and finance. I led functional and technical teams through SAP Business One process design, configuration, data migration, user acceptance testing and go-live. I also led an ERPNext implementation in construction.

I spent four months as a functional consultant on an SAP S/4HANA rollout for a perfume manufacturer. I now participate in supply chain workshops as a consultant on an Oracle Fusion Cloud SCM project in oil and gas.

## Implementation case studies

| Platform | Case study |
| --- | --- |
| SAP Business One | [Production planning at a pharmaceutical factory](https://mohammedjawoad.me/field-notes/pharmaceutical-production-planning/) |
| SAP Business One on SAP HANA | [Validating 54 financial reports across seven companies](https://mohammedjawoad.me/field-notes/group-financial-reporting/) |
| SAP Customer Checkout | [Passenger transport reporting across 20 bilingual workspaces](https://mohammedjawoad.me/field-notes/checkout-finance-operations/) |

## SAP Business One applications

These seven projects include applications integrated with **SAP Business One** and work on a separate fleet review process. The project names below describe my custom applications. As SAP Business One Lead and Systems Administration Manager, I worked with finance and operations teams to define how transactions should be approved, posted and checked. I also managed the on-premises systems that supported these workflows.

I worked with department heads to map processes, assess gaps and write functional specifications. I led configuration, user acceptance testing and cutover. Before handover, I verified migrated data, reconciled opening balances and made the final readiness decision.

For a quick review, start with [production planning](#smart-enterprise-workspace), [month-end reporting](#group-finance-manager-portal) or [cashier operations](#operations-and-finance-monitoring-platform). The application source code and company data remain private.

## Worked checks

[Inventory](docs/inventory-reconciliation.md) · [Invoice allocation](docs/payment-acceptance.md) · [Planning](docs/planning-availability.md) · [Checkout](docs/shift-recovery.md)

## Applications

| Application | For | What it does | Built with |
| --- | --- | --- | --- |
| [Smart Enterprise Workspace](#smart-enterprise-workspace) | Pharmaceutical company | Planning, production, batch tracing, finance and approvals in one workspace | React, TypeScript, Vitest, Playwright, GitHub Actions |
| [Group Finance Manager Portal](#group-finance-manager-portal) | Group finance, seven companies | Group financial reporting and daily sales in IQD and USD | SAP HANA, Node.js, Express, React, TypeScript |
| [Operations and Finance Monitoring Platform](#operations-and-finance-monitoring-platform) | Cashier and POS operations | 20 role-based workspaces in place of 27 legacy reports | SAP Business One Service Layer, SAP Customer Checkout, B1if, PostgreSQL, React |
| [AP Payment Approval Portal](#ap-payment-approval-portal) | Pharmaceutical company | Supplier payment approval on mobile, traced to SAP payments | SAP Business One Service Layer, Node.js, React (PWA), SQL Server, Web Push |
| [Finance Posting Portal](#finance-posting-portal) | Car rental company | Draft validation, journal entries and payments in SAP | SAP Business One Service Layer, Hono, tRPC, React, SQL Server |
| [Vehicle Accident Memo Workflow](#vehicle-accident-memo-workflow) | Fleet team | Incident entry and separate review by Finance | Fleet application |
| [Sales and Invoice Reporting Portal](#sales-and-invoice-reporting-portal) | Sales team | Sales and invoice reports with Crystal Reports, Excel and PDF export | SAP Business One Service Layer, SAP API Gateway, Crystal Reports, Node.js, React |

---

## Smart Enterprise Workspace

**For** the pharmaceutical company

I built an Arabic-first workspace for planning, batch tracing, inventory and approvals. A shortage view showed the plans reserving stock, the warehouse and expected purchase dates.

![Planning and production, batch tracing and inventory, finance and approvals, and smart notifications](diagrams/smart-enterprise-workspace.svg)

**Results**

- Planning and production connected to finance, inventory and approvals
- Notifications for users responsible for pending actions

**Technology** · React, TypeScript, Vitest, Playwright, GitHub Actions

**Proposed check** · Holding all quantities constant, delay a confirmed receipt beyond the material requirement date.

## Group Finance Manager Portal

**For** the group finance manager

Finance needed to review multiple companies in two currencies and verify the figures against approved statements. I added navigation from reported totals to source records and reviewed company and group aging. I built an Arabic-first portal so the group finance manager could review trial balances, statements of financial position, income statements and daily sales across seven companies in IQD and USD.

![Seven SAP Business One companies, SAP HANA, a consolidation API and the finance manager portal](diagrams/group-finance-manager-portal.svg)

**Results**

- 54 financial reports automated on SAP HANA
- All 23 validation checks matched the approved month-end statements

**Technology** · SAP HANA, Node.js, Express, React, TypeScript

**Proposed check** · Use the same invoice number in two company databases. Confirm each appears once under the correct company, amount and reporting period.

## Operations and Finance Monitoring Platform

**For** the passenger transport cashier operations and finance teams

I supported cashier operations using SAP Customer Checkout Manager and POS terminals integrated with SAP Business One. I brought checkout and ERP data together so finance and operations could review sales in Arabic or English.

![SAP Business One and Customer Checkout, Service Layer and B1if, PostgreSQL and 20 role-based workspaces](diagrams/operations-finance-monitoring.svg)

**Results**

- 20 role-based workspaces in place of 27 legacy reports
- 10 access roles and an audit log of exports

**Technology** · SAP Business One Service Layer, SAP Customer Checkout, B1if, PostgreSQL, React

**Proposed check** · Distinguish visibility failure, unposted receipt and confirmed posting.

## AP Payment Approval Portal

**For** the pharmaceutical company

I replaced the paper approval process with a mobile workflow. The finance team submits payment requests against open SAP Business One A/P invoices, and the finance manager approves or rejects them on mobile, with push notifications. Staff can install the web app on their phones.

![Open AP invoices in SAP, a payment request, approval on mobile and the SAP outgoing payment](diagrams/ap-payment-approval-portal.svg)

**Results**

- Supplier payment approval moved from paper to mobile
- Finance could compare approvals with posted payments, including partial applications.

**Technology** · SAP Business One Service Layer, Node.js, React (PWA), SQL Server, Web Push

**Proposed check** · Keep the total constant and swap allocations. The test should fail.

## Finance Posting Portal

**For** the rental accounting and fleet teams

I integrated a fleet accounting portal with SAP Business One through the Service Layer. Accountants could validate drafts and post payments and journal entries. I also investigated a receipt spanning multiple issuing branches. The portal rejected that combination, so I referred the settlement route to Finance and kept the external payment reference central to the review.

![The finance team, a validated draft, SAP Business One Service Layer and the posted journal entries and payments](diagrams/finance-posting-portal.svg)

**Results**

- Postings go straight to SAP from validated drafts, with no re-typing
- Recoverable drafts and role controls for finance staff
- Fleet profit-center reporting

**Technology** · SAP Business One Service Layer, Hono, tRPC, React, SQL Server

**Proposed check** · One external reference with two branch allocations and an outstanding remainder. Describe supported, blocked and unresolved paths separately.

## Fleet and Sales Applications

Fleet incident entry and sales reporting serve different teams. Each has its own review process.

![Fleet entry and Finance review, alongside sales reporting and exports](diagrams/fleet-and-sales-apps.svg)

### Vehicle Accident Memo Workflow

I worked on recording vehicle incidents and a separate screen for Finance to review them. The proposed SAP Business One Service Layer extension was still in development.

### Sales and Invoice Reporting Portal

**For** the sales team

I built a portal that lets sales staff filter SAP Business One transactions and export reports in PDF or Excel. Role-based permissions control who can see each report.

**Results**

- Sales staff can run Crystal Reports directly from the portal.

**Technology** · SAP Business One Service Layer, SAP API Gateway, Crystal Reports, Node.js, React

**Proposed check** · Compare one known delivery by key across roles and filters.

---

## Contact

Based in Baghdad, Iraq. I work in Arabic and English. See my [ERP portfolio](https://mohammedjawoad.me/) or [contact me on LinkedIn](https://www.linkedin.com/in/mohammedjawoad).
