# Portfolio review and publication notes

Reviewed against local source on 2026-11-29, then expanded into a whole-system architecture review covering the company dashboard, internal HQ console, subscriber portal, both Android applications, public site and backend. See [the architecture case study](ARCHITECTURE.md). No Git commands, repository API operations, production writes or deployment were performed.

## Evidence and corrected claims

Source paths below are relative to the separate private `PowerLink_System` checkout. Do not copy that source, production configuration or operational logs into this showcase.

| Topic | Evidence / decision |
| --- | --- |
| Java, Room, WorkManager, ML Kit, CameraX | `PowerLink_Android/app/build.gradle`; implementation in `app/src/main/java/com/powerlink/powerlink/database/AppDatabase.java`, `workers/UploadWorker.java` and `utils/MultiAnalyzer.java` |
| OCR | Analyzer uses contextual plausibility filtering and a vote buffer with confidence threshold 3. Removed the unsupported claim of three consecutive matching frames and any guaranteed accuracy. |
| Offline uploads | Worker has retry, stale-cycle and quarantine handling. Removed full-offline-functionality, encrypted-queue, generic conflict-resolution and zero-data-loss guarantees. |
| Backend | `functions/package.json`, `functions/index.js`: JavaScript Cloud Functions, Node.js 22 declaration, Firebase Admin SDK and callable operations |
| Accounting | `functions/lib/accounting.js`: journal-entry construction and balance validation. No claim of audited correctness or atomic processing of every subscriber in one batch. |
| Web / hosting | Company Admin is a substantial multi-page application using vanilla JavaScript ES modules and Bootstrap; HQ, the subscriber portal and the public landing page are separate surfaces. Four Firebase Hosting targets are configured. |
| Subscriber Android | `PowerLink_SubscriberApp/app/build.gradle.kts`, `ui/AppViewModel.kt`, `ui/Screens.kt`, `data/PowerLinkApi.kt`: Kotlin, Jetpack Compose, ViewModel, coroutines and subscriber callables, with FCM notifications. |
| MVVM / repository pattern | Not established across the application; removed the blanket architecture claim. |
| PDF / iText | iText is not in the inspected Android dependency declaration; removed this stack claim. `utils/ReceiptPdf.java` confirms Android `PdfDocument` for employee-app receipt PDFs. |
| SMS | Source supports notification routing and explicit invoice dispatch. Removed the obsolete blanket claim that readings silently send SMS on synchronization. Delivery is not guaranteed. |
| Analytics / risk / IoT | Removed predictive risk, profit forecasting and IoT/ETL framing unsupported by the reviewed evidence. |
| Metrics | Removed 99% accuracy, 70% workload reduction, 100% outage uptime and zero data loss. No measurements were supplied. |
| Adoption | One operational distributor, approximately 500 subscribers; six demonstrations and two extended discussions remain prospective activity. Counts are developer-reported. |
| Brand and license | UtiliSys is the umbrella brand founded by Mohammed AbuSaada; PowerLink is its current and only product. No registered-company or invented team claim. Removed the broken `LICENSE` badge; this is a showcase, not a production source release. |

## Screenshot review

All six original JPEG paths existed and decoded locally. Their main problems were privacy, outdated presentation and unsupported captions, not missing files.

| Existing file | Concern |
| --- | --- |
| `screenshots/dashboard.jpeg` | Financial totals with unconfirmed provenance |
| `screenshots/analytics.jpeg` | Dated revenue, expense and profit figures with unconfirmed provenance |
| `screenshots/financial_settlement.jpeg` | Operational fuel and pricing values; older workflow |
| `screenshots/ocr_scanner.jpeg` | Subscriber identity, readable QR code and meter/financial information |
| `screenshots/subscribers_list.jpeg` | Names and telephone numbers |
| `screenshots/risk_management.jpeg` | Names and individual balances; not evidence of predictive risk scoring |

The README now uses two unmodified existing WebP captures from the website's assets: `dashboard-demo.webp` and `cycle_management-demo.webp`. Both were visually reviewed; neither shows subscriber names, phone numbers, bank details or authentication tokens. Their source documentation (`PowerLinkRoot/SCREENSHOT_REFRESH.md`) identifies test-tenant provenance. The README labels the visible totals as demonstration data.

**Before sharing:** remove or safely replace the six original JPEGs after your review. They remain in the working tree; removing an embed does not remove a file from a public repository or its history. If these were published with real data, assess the existing exposure and handle any history cleanup yourself. No destructive cleanup or Git operation was performed here.

For replacement Android captures, use a synthetic dataset and remove personal names, phone numbers, meter/QR identifiers, balances and photographic background identifiers. Do not assume that blurring text also makes a QR code unreadable.

## Recommended GitHub settings (apply manually)

Open the repository in GitHub and edit the About section using its gear icon:

- Description: `PowerLink by UtiliSys: electricity distribution management with web dashboards, two Android apps, and a Firebase backend. Technical case study.`
- Website: `https://utilisys.app/` (use `https://utilisys.app/en` after manually deploying and verifying the English page).
- Topics: `javascript`, `bootstrap`, `android`, `java`, `kotlin`, `jetpack-compose`, `firebase`, `cloud-functions`, `room`, `workmanager`, `billing`, `case-study`.

Pin this repository on the developer profile. A suitable profile line is: “Founder of UtiliSys and independent developer of PowerLink, a web and Android electricity distribution management system used by one distributor serving approximately 500 subscribers.” Link this case study from your CV without implying the production source is public.

## Sharing readiness

The rewritten case study is suitable in tone and scope for junior software, backend and Android applications. Resolve the original screenshot exposure before sharing the repository. The production implementation was inspected selectively, not exhaustively audited or rebuilt, and GitHub rendering still requires a manual preview after your chosen publication workflow.

## Deeper review results

The revised presentation separates the public product overview from the authenticated product entry point, gives the web dashboard first-class treatment, and documents both Android stacks. The linked architecture case study maps all major product surfaces and supporting subsystems, including operational workflows, exports, notifications, lifecycle tooling and testing boundaries.

Six selected existing Node test files passed 102 tests on 2026-11-29: accounting, ampere billing, cycle tariffs, locale rules, cycle statements and web/server calculation parity. No full-system or production test claim follows from that result. Current implementation takes precedence over stale documentation, including expanded/delegable export support and journal-posting behavior.

The repository About description and profile sentence above supersede the earlier Android-led wording. Keep the public UtiliSys overview as the primary website link; the authenticated dashboard is an explicitly labeled secondary link, not a recruiter demo.
