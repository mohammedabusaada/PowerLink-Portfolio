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

On 2026-11-29, the developer confirmed that the previously discussed screenshots contain intentionally fabricated demonstration data, not real customer records. This supersedes the earlier unconfirmed-provenance concerns and recommendation to remove those images. Realistic-looking names, numbers and balances alone are not a reason to exclude or delete them. All eight pre-existing screenshot files remain unchanged.

The README now presents two screens for each of the three principal applications, using existing UtiliSys website assets under `PowerLinkRoot/public/assets/img/` in the separate system checkout:

| Portfolio file | Source / selection |
| --- | --- |
| `screenshots/dashboard-demo.webp` | Existing byte-identical copy of `dashboard.webp`; company operations overview |
| `screenshots/cycle_management-demo.webp` | Existing byte-identical copy of `cycle_management.webp`; cycle pricing and preview |
| `screenshots/employee-field-round-demo.png` | `apps-employee.webp`; third phone panel, field round |
| `screenshots/employee-meter-reading-demo.png` | `apps-employee.webp`; fourth phone panel, meter photograph and reading confirmation |
| `screenshots/bawabati-account-demo.png` | `apps-subscriber.webp`; first phone panel, account overview |
| `screenshots/bawabati-invoice-demo.png` | `apps-subscriber.webp`; second phone panel, invoice details and meter evidence |

The four Android panels retain the full phone frames and their original pixels, with surrounding montage background cropped away. They are saved as lossless PNGs, with no resampling, recompression loss, redaction or interface alteration. Each is 380 x 795 pixels. README display widths preserve their aspect ratios and link to the full-resolution files. Both source montages are 1684 x 902 pixels. Existing source and portfolio images were not modified.

The website markup and screenshot-refresh notes identify these assets as product captures. The selected employee workflows are also present in `activity_field_tour.xml` and `dialog_quick_reading.xml`; the subscriber overview and invoice detail are present in `ui/Screens.kt`. This supports their relevance but does not certify pixel-for-pixel parity with the current deployed apps. No new capture or live application session was performed.

### Retained images excluded from the README

- `screenshots/dashboard.jpeg`
- `screenshots/analytics.jpeg`
- `screenshots/financial_settlement.jpeg`
- `screenshots/ocr_scanner.jpeg`
- `screenshots/subscribers_list.jpeg`
- `screenshots/risk_management.jpeg`

These six original JPEGs are retained. The gallery favors the website's selected assets for consistent presentation and balanced coverage of all three applications, not because the demonstration fields are private customer data. Their filenames do not establish additional features such as predictive risk scoring.

Other website captures (`payments.webp`, `expenses.webp`, `panel_loss.webp`) and the remaining Android montage panels are omitted to keep the gallery to two screens per application. No screenshots were deleted.

## Recommended GitHub settings (apply manually)

Open the repository in GitHub and edit the About section using its gear icon:

- Description: `PowerLink by UtiliSys: electricity distribution management with web dashboards, two Android apps, and a Firebase backend. Technical case study.`
- Website: `https://utilisys.app/` (use `https://utilisys.app/en` after manually deploying and verifying the English page).
- Topics: `javascript`, `bootstrap`, `android`, `java`, `kotlin`, `jetpack-compose`, `firebase`, `cloud-functions`, `room`, `workmanager`, `billing`, `case-study`.

Pin this repository on the developer profile. A suitable profile line is: “Founder of UtiliSys and independent developer of PowerLink, a web and Android electricity distribution management system used by one distributor serving approximately 500 subscribers.” Link this case study from your CV without implying the production source is public.

## Sharing readiness

The rewritten case study is suitable in tone and scope for junior software, backend and Android applications. The developer has confirmed the screenshot data is fabricated for demonstration. The production implementation was inspected selectively, not exhaustively audited or rebuilt, and GitHub rendering still requires a manual preview after your chosen publication workflow.

## Deeper review results

The revised presentation separates the public product overview from the authenticated product entry point, gives the web dashboard first-class treatment, and documents both Android stacks. The linked architecture case study maps all major product surfaces and supporting subsystems, including operational workflows, exports, notifications, lifecycle tooling and testing boundaries.

Six selected existing Node test files passed 102 tests on 2026-11-29: accounting, ampere billing, cycle tariffs, locale rules, cycle statements and web/server calculation parity. No full-system or production test claim follows from that result. Current implementation takes precedence over stale documentation, including expanded/delegable export support and journal-posting behavior.

The repository About description and profile sentence above supersede the earlier Android-led wording. Keep the public UtiliSys overview as the primary website link; the authenticated dashboard is an explicitly labeled secondary link, not a recruiter demo.
