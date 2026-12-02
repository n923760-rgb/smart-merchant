# Smart Merchant V7.0

**تجارتك تحت السيطرة.**

كل ما تحتاجه لإدارة تجارتك، في مكان واحد.

V7 is the approved Saudi-first product direction for an independent, subscription-based commerce application. The [engineering roadmap](../../ENGINEERING/MASTER_ROADMAP.md) owns delivery order and live status. The [Phase 0 audit](../../ENGINEERING/REPORTS/SMART_MERCHANT_V7_PHASE_0_AUDIT.md) records the checkpoint and qualification limits.

## Applications and customers

| Surface | Primary users | Day-to-day work |
| --- | --- | --- |
| Smart Merchant Owner, Flutter iOS and Android | Owners, managers, online merchants, service businesses | Business health, operational exceptions, collections, approvals, activity and settings |
| Smart Merchant POS, optional Flutter app | Cashiers and retail managers | Device and shift, fast scanning/search, cart, discount authorization, payments, receipt and returns |
| Smart Merchant Web, Next.js | Accountants, managers and administrators | Journals, reporting, inventory, permissions, organization settings, bulk operations and integrations |

Support online, physical, hybrid, services and wholesale businesses, from one branch to multiple organizations. Onboarding uses a resumable, permission-scoped setup for relevant modules, the organization and first branch, currency, applicable tax settings, and optional import, connector or invitations. Merchants can add modules later within the same account. Core use is independent of messaging platforms. Accounting and collections operate independently of POS, inventory and shifts.

## Daily merchant experience

**نبض تجارتك** shows permitted data for today and selectable daily, weekly, monthly and custom ranges. Sales describe transactions, revenue follows posting and recognition, collections describe cash received according to their evidence, and outstanding amounts reconcile to the subledger. Profit requires qualified cost and expense coverage. Each metric opens the records used to calculate it and displays its date range, source, freshness, coverage and verification basis. Include actionable exceptions for overdue balances, delayed orders, failed synchronization, stock, discounts, pending approvals and unreconciled records when the relevant module has a qualified source.

Owner navigation starts with الرئيسية / العمليات / المالية / المزيد. Managers see branch operations and tasks. Accountants see journals, customer and supplier balances and reconciliation. Cashiers see sales and shifts. Warehouse staff see receiving, counting and fulfillment. Online merchants see channels, orders, shipping and exceptions. The server evaluates tenant, branch, role and capability for every read and write. The [design system](SMART_MERCHANT_DESIGN_SYSTEM_V7.md) defines Arabic, English, dark/light mode, interaction states and accessibility acceptance.

## Core product contracts

| Domain | Required capability | Acceptance boundary |
| --- | --- | --- |
| Financial core | Chart, hierarchy, opening balances, periods, balanced journals, AR/AP, customer and supplier subledgers, internal charges and collections, expenses, purchases, attachments, reconciliation | Exact decimal amounts, immutable posted documents, durable request recovery, attributable corrections and refunds, reconcile to ledger |
| Reporting | Trial balance, GL, statements, receivables/payables aging, balance sheet, P&L, cash flow, expenses and branch performance | Source records, reconciliation checks, filter and date semantics, reliable cost coverage and scoped access |
| Catalog | Products and services, variants and modifiers, stocked/non-stocked items, units, SKU and barcodes, prices, images and tax categories, bundles, recipes, bulk import/export | Import preview and duplicate checks, controlled archival, internal labels and separate official GTIN allocation |
| Inventory | Locations, availability and reservations, receiving, transfers, counts, adjustments, batch/expiry, weighted items, waste, returns, preparation and valuation | Attributable movements, idempotency, concurrency, costing policy and reconciliation before financial posting |
| Optional POS | Employee/device sessions, shift reconciliation, cart, discounts, cash and qualified split/provider payments, hold/return/print, durable offline queue | POS-001–150 remain binding. Qualify POS-148 on physical devices, printers and scanners. Payment-terminal or fiscal claims require separate authorization and evidence |
| Unified orders | Manual, native and imported orders with separate payment, fulfillment, return/refund and cancellation states, picking and delivery | Canonical identity and source references, explicit deduplication and exception review, independently traceable financial/stock effects |
| Integration Hub | Independently activatable storefront, POS, payment, shipping, accounting and import adapters | One read-only storefront first. Scoped authorization, encrypted tokens, verified webhooks, cursors, retries, dead letters, mappings, reconciliations and source health |
| Intelligent assistance | Verified advisor, daily brief, expense/return/discount signals, OCR drafts, what-if simulator and forecasting | Server-scoped deterministic figures with references and limitations, reviewed drafts, no autonomous financial/stock changes, capped cost and usage |
| Workflows | Triggers, conditions, scheduled rules, tasks, alerts, approvals and execution logs | Repeat-safe, bounded execution with permissions and explicit confirmation for sensitive effects |
| Customization | Branding, accessible colors, dashboard widgets, module activation, navigation, roles, fields, notifications, templates, reports and locale | Validated versioned configuration with preview, published revisions, rollback, audit and concurrent-edit protection for high-impact changes |

Maintain the FastAPI/PostgreSQL/SQLAlchemy/Alembic modular monolith, Redis, Next.js/TypeScript, Flutter and GitHub Actions. Preserve [the V6 authority matrix](../architecture/hybrid-commerce-boundaries.md) and the applicable ADRs. New cross-module effects use durable identities and transactional outbox/inbox where needed, with bounded retries and tenant reconciliation. Each provider adapter starts with official scopes, contracts, availability and sandbox evidence. Salla is a candidate for the read-only discovery spike based on its published merchant APIs. No provider account or data has been connected. [Salla developer documentation](https://docs.salla.dev/)

## Financial, fiscal and privacy boundaries

The [V2 accounting requirements](SMART_MERCHANT_MASTER_PROMPT_V2.md) and accepted accounting ADRs retain their financial safeguards. [V6](SMART_MERCHANT_HYBRID_COMMERCE_MASTER_V6.md) remains the integration and data authority reference. V7 expands the product experience and role coverage. The [POS rules](POS_TRANSACTION_FLOW_V1.md) and [acceptance matrix](POS_ACCEPTANCE_V1.md) continue to govern the optional cashier app. Report a conflict and record an ADR before changing an accepted financial or engineering invariant.

Keep the internal service draft, tax assessment, posted charge, operator-recorded receipt and provider-confirmed settlement distinct in APIs, UI and reports. An approved correction design must bind the original document, authorized actor, reason, positive remaining refundable/correctable amount, direction of cash and AR effect, period policy, balanced journal, audit and durable request ID. Preserve original records and block generic reversals where they break subledger reconciliation.

Saudi fiscal qualification needs a separately verified applicability matrix for VAT, invoice/credit/debit-note type, required fields, tax category, QR and retention, and Phase 2 clearance/reporting as applicable. Validate against official requirements and tooling for the merchant's scope before enabling issuance. [ZATCA e-invoicing](https://zatca.gov.sa/en/E-Invoicing/Pages/default.aspx) · [ZATCA technical guideline](https://zatca.gov.sa/en/E-Invoicing/Introduction/Guidelines/Documents/E-invoicing-Detailed-Technical-Guideline.pdf)

Establish a tenant data inventory, controller/processor responsibilities, purpose and access controls, data rights, retention and deletion exceptions, incident procedures and transfer assessment before using merchant personal data or sending it to OCR, AI or integration providers. Use synthetic pilot data until readiness and separate authorization. [Saudi Personal Data Protection Law](https://misa.gov.sa/app/uploads/2025/08/PersonalDataProtectionLaw.pdf) · [SDAIA controller/processor guidance](https://dgp.sdaia.gov.sa/wps/portal/pdp/knowledgecenter/details/PDPLCP/)

## Commercial value and release

Prioritize reconciled collections and operational exceptions, then daily closing, true product profitability, unified commerce inbox and explainable replenishment after their data dependencies qualify. Compare multi-branch operations and alerts against current public competitor capabilities and validate actual use with merchants. Track time to first reconciled workflow, correction rates, recurring owner use, and cost of service. [Foodics multi-branch product](https://www.foodics.com/enterprise/)

Basic 49 SAR, Merchant 99 SAR, Professional 199 SAR and Business by quotation are research hypotheses. Validate willingness to pay, provider/infrastructure/support/AI costs, applicable tax and app-store billing policy. Entitlements cover modules and user/branch/device/provider/AI limits. Support trial, plan changes, grace, billing history, cancellation and continued legitimate export without deleting financial records.

Prepare isolated Leaf reef (recipes, batch/expiry, waste, packaging and profitability) and Monopink (catalog, discounts, returns, channel orders and margin) fixtures. No production connections are necessary to run these scenarios.

Release evidence covers exact source and artifacts, real PostgreSQL invariants and migration, tenant and permission denial, real-browser BFF on Arabic/English layouts, Android/iOS builds and physical acceptance, load measurements, independently reviewed accounting and security, fiscal/provider scope, staged backup/restore and rollback, monitoring, and merchant pilot. The existing VPS is a candidate subject to measured capacity and isolation. Use live production only after qualification and separate approval.
