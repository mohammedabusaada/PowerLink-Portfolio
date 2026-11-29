# PowerLink — architecture and engineering case study

PowerLink is a product spanning browser applications, two native Android applications and a Firebase backend. UtiliSys is its founder-led umbrella brand. This document describes implementation found in the local source, not a promise that every source revision is deployed.

## 1. Product boundaries

| Surface | Boundary |
| --- | --- |
| Public UtiliSys site | Product explanation, demonstration enquiry form and legal links; public access |
| Company administration | Tenant-facing operational and financial web application; authenticated access |
| Employee Android app | Staff field execution, supported local queues and synchronization |
| Subscriber Android app | Native subscriber self-service, bill evidence and notifications |
| Subscriber web portal | Browser subscriber self-service; shares the subscriber callable API family |
| Internal HQ console | Platform operations across tenants; separate from an electricity company's dashboard |
| Backend and shared data | Domain validation, authorization, triggers, accounting, delivery and lifecycle jobs |

The developer identifies `https://utilisys.app/` as the public overview and `https://powerlink.utilisys.app/` as the authenticated product entry point. These serve different audiences. No other custom-domain mapping is inferred from folder names.

## 2. Web applications

### Company administration

The source contains separate HTML pages with JavaScript ES modules and shared CSS, Bootstrap and Firebase browser SDK imports. It does not require a bundler. It is more accurately described as a modular, multi-page web application than as a single landing page or a blanket single-page application.

| Area | Implemented responsibility |
| --- | --- |
| Dashboard | Cycle progress, financial summaries and role-dependent navigation |
| Subscribers | Search, records, readings, subscriber-specific tariffs, discounts, deposits, credits/charges, meter replacement and service state |
| Cycle management | Current pricing, repricing preview/confirmation, invoice issuance for subscription billing and financial close |
| Invoice outbox | Review and explicitly dispatch invoices; distinguish recorded readings from dispatched notices |
| Payments | Cash entry, transfer-proof review, correction/reversal workflows and collection-related actions |
| Cash handover | Reconcile amounts held by staff with the company treasury |
| Expenses | Expense capture, payment sources, unpaid expenses and settlements; owner drawings and fund operations |
| Accounting books | Account totals, statements, journal records, manual journal entry and reversal |
| Reports | Cycle reports, charts, subscriber statements, exports and panel-loss comparisons |
| Employees | Provisioning, permissions and scope-aware access |
| Maintenance | Requests, conversations, staff handling and status updates |
| Settings | Regions, addresses, panels, watcher meters, tenant settings, templates, import/export and lifecycle actions |
| Backup/export browser | List available export artifacts and request authorized download links |
| Notifications | SMS and in-app notification history and channel-related feedback |

Shared modules handle authentication, session policy, permissions, locale formatting, receipt rendering, escaping, search controls, sorting and loading/error states. Chart.js is used for report charts; client import tooling and backend ExcelJS serve different parts of the spreadsheet workflow.

The service worker caches application pages/assets for interrupted sessions and bypasses live backend requests. This is not equivalent to the Android field queue, nor a guarantee that a new offline session can authenticate.

### Subscriber portal

The portal uses one HTML shell and modules for company selection, authentication/session restoration, bills, payment history, transfer evidence, maintenance threads, notifications, profile and optional app locking.

Its API wrapper calls subscriber Cloud Functions and uploads proof images to Storage. Company/phone/PIN login establishes a durable Firebase custom-token identity through the same login family as the native subscriber app. Cached display records are stamped with company/subscriber ownership; stale cached information is not an offline payment-submission queue.

### Internal HQ console

HQ supports company onboarding and management, subscription expiry/capacity, additional employee seats, operational support access, import verification and enquiry tracking. Its service-receipt subsystem has separate receipt issuance, archive, void/replacement and downloadable rendering workflows for UtiliSys services. These are distinct from receipts for an electricity company's subscribers.

HQ includes an Arabic/English translation dictionary. That does not establish complete English localization of every PowerLink product screen.

### Public website

The landing page presents the product without requiring an account. The demo form submits to a dedicated lead callable; it does not create an operational tenant or grant product access. Arabic and English public pages are separate from the authenticated product's localization.

## 3. The two Android applications

### Employee application: Java

The employee application uses Android activities/adapters and XML resources, AndroidX/Material UI, Firebase SDKs, CameraX and ML Kit. Its source includes subscriber lists/details, field tours, reading capture, cash collection, expenses, maintenance, handover history, reports, employee management, settings and session/update handling. Availability depends on role and permissions; screen presence is not evidence that every field employee can perform every action.

Room holds scoped subscriber caches and separate pending records for readings, reading corrections, meter replacements and disconnections. Dedicated WorkManager workers process these records. Some operations use Firestore transactions; others call backend functions. Therefore “all Android writes go through callables” would be inaccurate.

Cache synchronization is paginated and generation-stamped. Stale rows are removed only after a complete successful refresh. Reading uploads distinguish success, obsolete records, stale cycles, transient failures and quarantined failures. Corrections and replacements have their own sequencing and refusal conditions. These are concrete reliability mechanisms, not proof of zero data loss.

OCR is assistance: the analyzer proposes a plausible value using available meter context and repeated observations; the operator confirms it. A photograph accompanies the record. Receipt PDF generation uses Android's `PdfDocument`; the earlier iText attribution was unsupported.

### Subscriber application: Kotlin and Jetpack Compose

The native subscriber application uses Compose/Material 3, an Android ViewModel with UI state, coroutines and a typed callable API wrapper. It includes company selection/login, bill list/detail, meter photographs, balance and payment history, transfer submission/withdrawal, maintenance reports/conversations, notifications, profile and settings.

Firebase Authentication establishes the session; business operations use callable APIs, while payment evidence is uploaded to Storage. FCM provides push delivery, with a separate in-app inbox. Display caches are scoped to the active subscriber. Optional local PIN locking is distinct from server authorization. A ViewModel exists here; that does not establish a uniform MVVM architecture across all product surfaces.

Both Android projects declare separate direct-distribution and Play Store build flavors, update behavior and debug application IDs. Build configuration alone does not prove current store publication or version adoption. Crashlytics dependencies/initialization provide implementation evidence for telemetry, not measured reliability.

## 4. Backend and data ownership

The backend uses JavaScript on Node.js with Firebase Admin SDK and Cloud Functions. Most callable and event handlers are exported by `functions/index.js`; the HQ receipt module also registers callable handlers. Pure domain helpers cover billing, ampere subscriptions, accounting, addresses, locale rules and cycle statements.

The repository uses one shared Firebase project rather than one independent backend per client. A multi-tenant data model uses company ownership, role, scope and permissions. Multi-tenant architecture must not be confused with the number of active customers.

| Data family | Responsibility |
| --- | --- |
| Companies, users and tenant configuration | Company identity, staff access, subscription capacity and operating settings |
| Regions, addresses and panels | Physical organization of field work, including panel monitoring meters |
| Subscribers and reading history | Subscriber state, meter/billing records and evidence references |
| Cycles and snapshots | Period-specific terms and financial close records |
| Transfers, receipts and handovers | Submitted evidence, approved payments and cash custody |
| Accounts, journal entries and balances | Double-entry records and accounting views |
| Expenses, drawings, deposits, charges, vouchers and adjustments | Distinct financial operations with their own semantics |
| Maintenance requests and messages | Service reports and conversation history |
| Pending invoices, campaigns, notification/SMS logs and push registrations | Dispatch state and delivery mechanisms |
| Operational/audit records | Imports, tariff revisions, service changes, meter replacements and tenant lifecycle actions |
| HQ enquiries and service receipts | UtiliSys-level operations separate from tenant financial records |

Firestore rules protect direct client access; callable handlers perform their own checks because the Admin SDK bypasses client rules. Some client writes are permitted by rules, while privileged financial mutations are handled server-side. Storage holds images, evidence and export artifacts with separate rules. The presence of controls is not a completed security audit.

## 5. End-to-end workflows

### Reading → billing → dispatch

1. Staff select a subscriber and capture/confirm a reading with photographic evidence.
2. Supported offline records enter a local queue and are uploaded when possible.
3. Backend reading handlers validate context, calculate the bill and maintain financial/outbox state. Stale-cycle and replaced-meter cases need explicit handling.
4. Staff review and dispatch invoices through the outbox/campaign workflow.
5. Delivery uses configured SMS and/or app notification paths; dispatch records and device-token handling are separate concerns from billing.

Capturing a reading is not permission to send an invoice. Neither a dispatch state nor a provider response proves that a person read the message.

### Transfer evidence → reviewed payment

1. A subscriber submits an amount and evidence through the portal or native app.
2. A pending transfer is created; submission alone does not reduce the balance.
3. An authorized staff member reviews the evidence and approves or rejects it.
4. An approved payment produces a receipt and financial updates. Corrected amounts are recorded without overwriting the original claim.

This is a reconciliation workflow for externally made transfers. An integrated money-moving payment gateway is a separate design, not an implemented capability claimed here.

### Cash collection → treasury

Cash collected by field staff is attributed to the collector. Handover is a separate operation that reconciles custody. Administrative cash entry has a different context from field collection. Receipt reversals and historical-period effects are explicit workflows rather than deletion of financial history.

### Pricing → close → historical interpretation

Cycle terms include rates, minimum-charge behavior and rounding. Subscriber overrides participate in a defined calculation order. Metered and ampere-based subscription billing use distinct calculations but feed shared billing/financial workflows. Repricing exposes its effect before confirmation and records revisions.

Closing a cycle creates saved period records and prepares the next cycle. Expense handling distinguishes journal-derived expenses from the older manual cost-entry path. These mechanisms support explainability; they do not prove unlimited transaction size or that every historical record can be reconstructed perfectly.

## 6. Operational engineering

- **Tenant onboarding:** company/user setup, capacity controls, subscriber import and verification against source records.
- **Geographic organization:** flat address identities, regional assignments, panels and relocation/merge workflows; administrative changes affect field filtering and scope.
- **Exports:** streamed/paginated JSON and Excel paths. JSON includes accounting and nested history; Excel provides selected business worksheets. Owners can delegate export permission to authorized global managers. Secrets and transient delivery/session records are intentionally excluded.
- **Recovery:** local documents describe infrastructure backups and point-in-time recovery. Current cloud configuration and restoration were not verified in this review. Manual exports are not a substitute for tested recovery.
- **Lifecycle:** subscription status, staff suspension, delayed tenant deletion, cleanup jobs and retention configuration.
- **Delivery:** invoice campaigns, notification routing, provider integration, retries/deduplication and token maintenance. No guaranteed delivery claim.
- **Localization:** tenant currency/phone/time-zone/terminology support; primarily Arabic product UI, HQ translation resources and bilingual public landing pages. These are different layers.
- **Release:** separate hosting targets, no-bundler web assets, Android build flavors and update policies. Deployment helpers and APK assets are release tooling, not extra user-facing products.

## 7. Verification and boundaries

The repository includes pure Node tests, Firestore-emulator integration tests, Java unit tests and a subscriber-portal browser render harness. Test-file presence does not mean those tests passed in this review.

On 2026-11-29, these existing files were executed with Node's test runner: `accounting.test.js`, `ampere.test.js`, `cycleTariff.test.js`, `locale.test.js`, `cycleStatement.test.js` and `webLadderParity.test.js`. **102 tests passed; none failed or were skipped.** They cover selected domain rules and web/server parity, not Android parity, production services or complete end-to-end operation.

No production records, credentials, operational dumps or live user sessions were used to demonstrate features. No Git operations or deployment were performed. Android builds, full emulator tests, live domain routing, store status and infrastructure recovery remain outside the verified results.

The review maps every major product surface and supporting subsystem found in this checkout. It is not a line-by-line certification of every source file. Performance targets, plan capacities and historical design documents must not be presented as measured production achievements.
