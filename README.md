# ERP case studies

**Mohammed Jawoad | ERP Consultant**

[Portfolio](https://mohammedjawoad.me/) · [الموقع بالعربية](https://mohammedjawoad.me/ar/) · [English CV](https://mohammedjawoad.me/cv/) · [السيرة الذاتية بالعربية](https://mohammedjawoad.me/ar/cv/) · [LinkedIn](https://www.linkedin.com/in/mohammedjawoad/) · [GitHub](https://github.com/mohammedjawoad-sketch) · [Email](mailto:mohammedjawoad@gmail.com)

I led SAP Business One implementations from process design through data migration, user acceptance testing and the final go-live decision. I contributed to an SAP S/4HANA manufacturing rollout for four months. I now work as a supply chain consultant on an Oracle Fusion Cloud SCM project in oil and gas.

**محمد جواد | استشاري أنظمة تخطيط موارد المؤسسة (ERP)**

قدتُ تطبيق SAP Business One من تصميم إجراءات العمل إلى ترحيل البيانات واختبارات قبول المستخدمين واتخاذ قرار بدء التشغيل. شاركتُ أربعة أشهر في تطبيق SAP S/4HANA في قطاع التصنيع، وأعمل حالياً بصفة استشاري سلاسل الإمداد ضمن مشروع Oracle Fusion Cloud SCM في قطاع النفط والغاز.

تتناول هذه المجموعة سبعة تطبيقات طوّرتُها وربطتُها بنظام SAP Business One، من تخطيط الإنتاج واعتماد الدفعات إلى التقارير المالية. [استعرض الحالات بالعربية](https://mohammedjawoad.me/ar/field-notes/).

## SAP Business One applications

I designed and built seven applications around **SAP Business One on SAP HANA**. As SAP Business One Lead and Systems Administration Manager, I worked with finance and operations teams to define how transactions should be approved, posted and checked. I also managed the on-premises systems that supported these workflows.

I worked with department heads to map processes, assess gaps and write functional specifications. I led configuration, user acceptance testing and cutover. Before handover, I verified migrated data, reconciled opening balances and made the final readiness decision.

For a quick review, start with [month-end reporting](#group-finance-manager-portal), [procure-to-pay controls](#ap-payment-approval-portal) or [fleet accounting](#finance-posting-portal). The application source code and company data remain private.

## Worked checks

[Inventory](docs/inventory-reconciliation.md) · [Invoice allocation](docs/payment-acceptance.md) · [Planning](docs/planning-availability.md) · [Checkout](docs/shift-recovery.md)

## Applications

| Application | For | What it does | Built with |
| --- | --- | --- | --- |
| [Group Finance Manager Portal](#group-finance-manager-portal) | Group finance, seven companies | Group financial reporting and daily sales in IQD and USD | SAP HANA, Node.js, Express, React, TypeScript |
| [Operations and Finance Monitoring Platform](#operations-and-finance-monitoring-platform) | Cashier and POS operations | 20 role-based workspaces in place of 27 legacy reports | SAP Service Layer, SAP Customer Checkout, B1if, PostgreSQL, React |
| [AP Payment Approval Portal](#ap-payment-approval-portal) | Pharmaceutical company | Supplier payment approval on mobile, traced to SAP payments | SAP Service Layer, Node.js, React (PWA), SQL Server, Web Push |
| [Finance Posting Portal](#finance-posting-portal) | Car rental company | Journal entries, payments, transfers and commissions posted to SAP | SAP Service Layer, Hono, tRPC, React, SQL Server |
| [Vehicle Accident Memo Workflow](#vehicle-accident-memo-workflow) | Fleet team | Drivers submit accident memos, managers approve, and each memo is stored with its SAP attachments | SAP Service Layer, SAP API Gateway, Node.js, React |
| [Sales and Invoice Reporting Portal](#sales-and-invoice-reporting-portal) | Sales team | Sales and invoice reports with Crystal Reports, Excel and PDF export | SAP Service Layer, SAP API Gateway, Crystal Reports, Node.js, React |
| [Smart Enterprise Workspace](#smart-enterprise-workspace) | Pharmaceutical company | Planning, production, batch tracing, finance and approvals in one workspace | React, TypeScript, Vitest, Playwright, GitHub Actions |

---

## Group Finance Manager Portal

**Proposed check** · Same invoice identifier in two company databases. Both survive once. Show source, amount, company and cut-off.

**For** the group finance manager

Finance needed to review multiple companies in two currencies and verify the figures against approved statements. I added navigation from reported totals to source records and reviewed company and group aging. I built an Arabic-first portal so the group finance manager could review trial balances, statements of financial position, income statements and daily sales across seven companies in IQD and USD.


![Seven SAP Business One companies, SAP HANA, a consolidation API and the finance manager portal](diagrams/group-finance-manager-portal.svg)

**Results**

- 54 financial reports automated on SAP HANA
- All 23 validation checks matched the approved month-end statements

**Technology** · SAP HANA, Node.js, Express, React, TypeScript

## Operations and Finance Monitoring Platform

**Proposed check** · Distinguish visibility failure, unposted receipt and confirmed posting.

**For** the passenger transport cashier operations and finance teams

I supported cashier operations using SAP Customer Checkout Manager and POS terminals integrated with SAP Business One. I brought checkout and ERP data together so finance and operations could review sales in Arabic or English.


![SAP Business One and Customer Checkout, Service Layer and B1if, PostgreSQL and 20 role-based workspaces](diagrams/operations-finance-monitoring.svg)

**Results**

- 20 role-based workspaces in place of 27 legacy reports
- 10 access roles, audit-logged evidence exports and certificate-validated connections

**Technology** · SAP Service Layer, SAP Customer Checkout, B1if, PostgreSQL, React

## AP Payment Approval Portal

**Proposed check** · Keep the total constant and swap allocations. The test should fail.

**For** the pharmaceutical company

I replaced the paper approval process with a mobile workflow. The finance team submits payment requests against open SAP AP invoices, and the finance manager approves or rejects them on mobile, with push notifications. Staff can install the web app on their phones.


![Open AP invoices in SAP, a payment request, approval on mobile and the SAP outgoing payment](diagrams/ap-payment-approval-portal.svg)

**Results**

- Supplier payment approval moved from paper to mobile
- Finance could compare approvals with posted payments, including partial applications.

**Technology** · SAP Service Layer, Node.js, React (PWA), SQL Server, Web Push

## Finance Posting Portal

**Proposed check** · One external reference with two branch allocations and an outstanding remainder. Describe supported, blocked and unresolved paths separately.

**For** the rental accounting and fleet teams

I integrated a fleet accounting portal with SAP Business One through the Service Layer. Accountants could validate drafts and post payments and journal entries. I also investigated a receipt spanning multiple issuing branches. The portal rejected that combination, so I referred the settlement route to Finance and kept the external payment reference central to the review.


![The finance team, a validated draft, SAP Service Layer and the posted journal entries and payments](diagrams/finance-posting-portal.svg)

**Results**

- Postings go straight to SAP from validated drafts, with no re-typing
- Recoverable drafts and role controls for finance staff
- Fleet profit-center reporting

**Technology** · SAP Service Layer, Hono, tRPC, React, SQL Server

## Fleet and Sales Applications

Two applications for the fleet and sales teams.


![Driver submission, manager approval, SAP attachments, and reports and exports](diagrams/fleet-and-sales-apps.svg)

### Vehicle Accident Memo Workflow

**Proposed check** · Missing attachment, rejected draft, resubmission and authorized viewer test.

**For** the fleet team

Drivers submit accident memos, managers approve them, and each memo is stored in SAP with its attachments.

**Results**

- Accident memos submitted by drivers and approved by managers, stored as SAP attachments

### Sales and Invoice Reporting Portal

**Proposed check** · Compare one known delivery by key across roles and filters.

**For** the sales team

I built a portal that lets sales staff filter SAP Business One transactions and export reports in PDF or Excel. Role-based permissions control who can see each report.

**Results**

- Sales staff can run Crystal Reports directly from the portal.

**Technology** · SAP Service Layer, SAP API Gateway, Crystal Reports, Node.js, React

## Smart Enterprise Workspace

**Proposed check** · Holding all quantities constant, delay a confirmed receipt beyond the material requirement date.

**For** the pharmaceutical company

I built an Arabic-first workspace for planning, batch tracing, inventory and approvals. A shortage view showed the plans reserving stock, the warehouse and expected purchase dates.


![Planning and production, batch tracing and inventory, finance and approvals, and smart notifications](diagrams/smart-enterprise-workspace.svg)

**Results**

- Planning and production connected to finance, inventory and approvals
- Smart notifications that alert the right people when something needs action

**Technology** · React, TypeScript, Vitest, Playwright, GitHub Actions

---

## Contact

Based in Baghdad, Iraq. I work in Arabic and English. See my [ERP portfolio](https://mohammedjawoad.me/) or [contact me on LinkedIn](https://www.linkedin.com/in/mohammedjawoad).
