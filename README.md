# PowerLink

**An operational management system for private electricity distributors: web dashboards, two Android applications, and a shared Firebase backend.**

PowerLink connects subscriber management, field meter readings, billing, payments, reconciliation and accounting across the people who run an electricity distribution business. It is the current product of **UtiliSys**, the independent umbrella brand I founded.

I independently designed, developed and maintain the system, handle technical support, and work with operational users to turn requirements into software improvements. PowerLink is used by **one electricity distributor serving approximately 500 subscribers**, as reported by me.

[Public product overview](https://utilisys.app/) · [Architecture case study](ARCHITECTURE.md) · [GitHub](https://github.com/mohammedabusaada) · [LinkedIn](https://www.linkedin.com/in/mohammedabusaada/)

This repository is a portfolio showcase; the full production application source is not published here. The [authenticated product entry point](https://powerlink.utilisys.app/) requires an account. Recruiters can use the public overview and this case study without signing in.

## The problem

An electricity distributor needs more than a meter-reading tool. Field staff collect readings and cash; subscribers submit payment evidence; managers review transactions and close billing periods; accountants need records that explain the resulting balances. Connectivity interruptions, corrections and changing prices make the handoffs between these roles important.

PowerLink connects those workflows while keeping their responsibilities distinct: recording a reading does not send an invoice, submitting a transfer notice does not approve a payment, and collecting cash does not mean that cash has reached the company treasury.

## The product surfaces

| Component | Users and responsibilities | Implementation |
| --- | --- | --- |
| **Company web dashboard** | Owners, managers and authorized staff: subscribers, billing cycles, invoice outbox, payment review, cash reconciliation, expenses, accounting books, reports, settings and exports | Vanilla JavaScript ES modules, HTML/CSS, Bootstrap |
| **Employee Android app** | Field staff: meter capture, subscriber lookup, field rounds, cash collection, maintenance and supported offline operations | Java, AndroidX, Room, WorkManager, CameraX, ML Kit |
| **Subscriber Android app — Bawabati** | Subscribers: bills and meter evidence, balances, payment history, transfer submissions, maintenance conversations and notifications | Kotlin, Jetpack Compose, ViewModel, coroutines, Firebase Cloud Messaging |
| **Subscriber web portal** | Browser access to subscriber-facing workflows using the same backend API family as the subscriber app | Vanilla JavaScript ES modules, HTML/CSS, browser caching |
| **Internal HQ web console** | UtiliSys administration: company onboarding, subscription capacity, support access, enquiries and service receipts | Vanilla JavaScript, Bootstrap, Firebase |
| **Shared backend** | Authorization, billing, financial mutations, operational records, notifications and lifecycle jobs | JavaScript / Node.js, Cloud Functions, Firestore, Authentication and Storage |

The **UtiliSys landing page** is a separate public introduction to PowerLink. It is not the authenticated web dashboard or the subscriber portal.

## System architecture

```mermaid
flowchart TB
    Public[UtiliSys public landing page] -->|Demo enquiries| Backend
    Admin[Company web dashboard] -->|Privileged operations| Backend
    HQ[Internal HQ console] -->|Platform administration| Backend
    Employee[Employee Android app] -->|Queued field uploads and operations| Backend
    Subscriber[Subscriber Android app] -->|Subscriber callables| Backend
    Portal[Subscriber web portal] -->|Subscriber callables| Backend
    Backend[Cloud Functions: validation and domain workflows] --> DB[(Cloud Firestore)]
    Admin -->|Rule-governed data access| DB
    HQ -->|Rule-governed data access| DB
    Employee -->|Rule-governed readings and data access| DB
    DB -->|Reading and operational triggers| Backend
    Backend --> Delivery[FCM / in-app inbox / configured SMS provider]
    Storage[Cloud Storage: meter images, payment evidence and exports]
    Backend --- Storage
    Auth[Firebase Authentication] --- Backend
```

This diagram summarizes responsibilities. Clients also use Authentication and authorized Storage uploads; subscriber clients obtain business records through callable APIs rather than unrestricted Firestore access. Firestore rules and backend checks enforce access boundaries. [Read the detailed architecture and workflow map.](ARCHITECTURE.md)

## Engineering work

**A substantial web application.** The company dashboard implements separate screens for subscriber operations, cycle pricing and close, invoice dispatch, transfer review, cash handover, expenses and double-entry books. Shared ES modules handle authentication, sessions, permissions, locale formatting and interface behavior. Chart.js supports reporting; Excel import/export and printable records support existing business processes.

**Offline field operations.** The employee app uses Room for scoped subscriber caches and pending operations, with WorkManager workers for readings, corrections, meter replacements and disconnections. Upload handling distinguishes transient failures, obsolete records and records requiring review. Paginated cache refresh removes stale rows only after a successful refresh. This supports specific field workflows, not offline operation of every product feature.

**Reading evidence and billing lifecycle.** CameraX and ML Kit propose meter-reading values for operator confirmation. Backend processing applies billing rules and produces invoice-outbox records separately from dispatch. Cycle-specific tariffs and rounding rules preserve the context used to calculate a bill. Meter-replacement and stale-cycle handling address delayed field uploads.

**Payments with distinct approval and custody states.** Subscribers upload transfer evidence from the portal or Android app. An authorized reviewer approves or rejects it; corrections retain the original claim. Field cash remains assigned to its collector until a separate handover reconciles it with the company treasury.

**Accounting and financial traceability.** The implementation includes a chart of accounts, balanced journal-entry validation, expenses, reversals, deposits, credits and account statements. Journal entries are connected to business operations rather than presented as an unrelated reporting feature. These mechanisms are implementation evidence, not an external financial audit.

**Shared rules across multiple clients.** The subscriber portal and Kotlin app use corresponding callable operations and durable custom-token authentication. Server billing is authoritative; client estimates duplicate selected calculations for responsiveness. Existing parity tests compare web calculations with the server's rules.

## Additional capabilities

- Regions, streets and distribution panels; scoped staff assignments and permissions.
- Metered billing and implemented ampere-subscription billing, with cycle-specific terms.
- Maintenance requests with threaded conversations and status changes.
- Meter replacement, disconnection/reconnection records and panel-loss reporting.
- Invoice campaigns, app notifications, notification history and configured SMS delivery.
- Tenant-specific currency, phone and terminology settings; configuration support does not imply active customers in every supported market.
- Excel onboarding, import verification, JSON/Excel exports, subscription capacity management and account-deletion workflows.

## Screenshots

The Arabic interfaces below use intentionally fabricated demonstration data, as confirmed by the developer. Names, contact details, readings and financial figures are examples, not real customer records or performance measurements. Select an image to view it at full resolution.

### Company web dashboard

**Operations overview** — reading progress, cycle revenue and account summaries.

![Company web dashboard with demonstration operational and financial summaries](screenshots/dashboard-demo.webp)

**Billing-cycle management** — pricing terms and a preview of proposed changes.

![Company web billing-cycle settings and pricing-change preview](screenshots/cycle_management-demo.webp)

### Employee Android application

| Field round — find subscribers by area, street or meter. | Meter reading — review the photograph and confirm the reading. |
| --- | --- |
| [<img src="screenshots/employee-field-round-demo.png" alt="Employee app field round with subscriber search and demonstration balances" width="300">](screenshots/employee-field-round-demo.png) | [<img src="screenshots/employee-meter-reading-demo.png" alt="Employee app meter photograph and editable reading confirmation" width="300">](screenshots/employee-meter-reading-demo.png) |

### Subscriber Android application — Bawabati

| Account overview — balance, latest reading and invoice history. | Invoice details — readings, consumption, amount and meter photograph. |
| --- | --- |
| [<img src="screenshots/bawabati-account-demo.png" alt="Bawabati account overview with demonstration balance and invoice history" width="300">](screenshots/bawabati-account-demo.png) | [<img src="screenshots/bawabati-invoice-demo.png" alt="Bawabati invoice details with readings and supporting meter photograph" width="300">](screenshots/bawabati-invoice-demo.png) |

These captures come from the existing UtiliSys website assets. Android panels are extracted without resizing or altering the interface; layouts reflect the captured versions. [Screenshot provenance and selection notes.](PORTFOLIO_REVIEW.md#screenshot-review)

## Real-world use and ownership

**Mohammed AbuSaada — founder of UtiliSys and independent developer and maintainer of PowerLink.** UtiliSys is the umbrella brand; PowerLink is its current and only product. This description does not imply a separately registered company or an engineering team beyond the developer described here.

- One operational electricity distributor, serving approximately 500 subscribers.
- Demonstrations to six prospective companies; two participated in extended requirements, improvement and training discussions. These are not six active customers.
- Continued development, maintenance, user support and requirements collaboration.

Usage figures are developer-reported. No quantified accuracy, workload reduction, uptime, losslessness or large-scale deployment benchmark is claimed.

## Verification and status

The case study is based on the available local source across the web applications, both Android applications and backend. On 2026-11-29, six selected existing Node test files passed **102 tests** covering accounting rules, billing, locale handling, cycle statements and web/server calculation parity. This is a limited verification result, not a full-system test or coverage percentage.

Checked-in implementation, historical documentation and deployed software can differ. Integrated payment-provider processing remains a documented design rather than a claimed released capability; current electronic-payment handling is submission and review of evidence. [Architecture details, boundaries and remaining verification.](ARCHITECTURE.md)

© 2026 Mohammed AbuSaada. Production application source is not included in this showcase.
