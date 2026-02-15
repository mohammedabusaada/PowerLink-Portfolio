# PowerLink ⚡
### Intelligent Energy Management & Analytics System

[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=flat&logo=android)](https://www.android.com/)
[![Language](https://img.shields.io/badge/Language-Java-007396?style=flat&logo=java)](https://www.java.com/)
[![Backend](https://img.shields.io/badge/Backend-Firebase-FFCA28?style=flat&logo=firebase)](https://firebase.google.com/)
[![License](https://img.shields.io/badge/License-Proprietary-red.svg)](LICENSE)

> **Digitizing Private Energy Grids in Gaza: An Offline-First, Data-Driven Solution.**

## 📌 Executive Summary
**PowerLink** is a specialized IoT-enabling software solution designed to address a critical infrastructure challenge in Gaza: the management of private electricity generation networks. In an environment characterized by frequent power outages and unstable internet connectivity, PowerLink transforms fragmented, error-prone paper records into a unified, analytics-ready data infrastructure.

The system automates the entire lifecycle of energy distribution—from optical meter reading using **Computer Vision** to automated financial settlements and cloud synchronization, ensuring **zero data loss** and **99% reading accuracy**.

## 🚀 Key Features

### 🔌 Smart Data Acquisition (Edge Layer)
* **OCR Meter Scanning:** Utilizes Google ML Kit to convert unstructured analog meter imagery into validated numeric integers.
* **Stabilization Algorithm:** A custom logic that filters motion blur and requires **3 consecutive matching frames** before accepting a reading, eliminating manual entry errors.
* **Noise Reduction:** Advanced Regex pattern matching to extract valid data from visual noise.

### 🛠 Robust Offline Architecture
* **Offline-First Design:** Built on the **Room Persistence Library (SQLite)** to guarantee full functionality without internet access.
* **Background Synchronization:** Implements a custom `UploadWorker` (via Android WorkManager) that queues encrypted transactions and syncs them to the cloud automatically once connectivity is restored.
* **Conflict Resolution:** Ensures temporal consistency between local edge storage and the cloud database.

### 📊 Financial Intelligence
* **Automated Settlements:** Batch processing engine handles hundreds of subscriber transactions simultaneously to ensure atomic consistency.
* **Real-time Analytics:** A dynamic dashboard visualizing revenue, diesel costs, debts (e.g., tracking ₪1616 in debts), and net profit forecasting.
* **Risk Management:** Automated identification of high-risk subscriber accounts based on payment history patterns.

### 📄 Reporting & Transparency
* **PDF Generation:** Generates Arabic-localized financial reports and QR codes using the `iText` library.
* **SMS Integration:** Sends silent SMS invoices to subscribers upon data synchronization.

---

## 📸 Project Visuals

| **Executive Dashboard** | **Smart OCR Scanner** | **Financial Analytics** |
|:---:|:---:|:---:|
| <img src="screenshots/dashboard.jpeg" width="250" /> | <img src="screenshots/ocr_scanner.jpeg" width="250" /> | <img src="screenshots/analytics.jpeg" width="250" /> |
| *Real-time financial oversight* | *ML-powered meter reading* | *Weekly profit trends* |

| **Subscribers Management** | **Complex Settlements** | **Risk Management** |
|:---:|:---:|:---:|
| <img src="screenshots/subscribers_list.jpeg" width="250" /> | <img src="screenshots/financial_settlement.jpeg" width="250" /> | <img src="screenshots/risk_management.jpeg" width="250" /> |
| *Unified subscriber profiles* | *Atomic financial calculations* | *Debt tracking & alerts* |

---

## 🏗 Technical Architecture

The system operates as a complete **ETL (Extract, Transform, Load)** pipeline:

1.  **Ingestion (Edge):** Android App captures visual data -> Transforms to Structured Data via OCR.
2.  **Processing (Local):** Data is validated and stored locally in **Room DB**.
3.  **Synchronization:** **WorkManager** orchestrates reliable transmission to the cloud.
4.  **Storage (Cloud):** **Google Cloud Firestore** (NoSQL) for scalable, real-time data storage.
5.  **Presentation:** Android Dashboard + Web Portal for Business Intelligence.

## 🛠 Tech Stack

* **Language:** Java (Android Native)
* **Architecture:** MVVM (Model-View-ViewModel) with Repository Pattern
* **Local Database:** Room Persistence Library (SQLite)
* **Cloud Backend:** Firebase (Firestore, Auth, Hosting)
* **AI/Computer Vision:** Google ML Kit (Text Recognition v2)
* **Background Tasks:** Android WorkManager
* **Visualization:** MPAndroidChart
* **Reporting:** iText PDF Library (Custom Arabic Font Support)

## 💡 Impact & Results
* **Operational Efficiency:** Reduced field workload by approximately **70%** through automated ingestion.
* **Data Accuracy:** Eliminated manual entry inconsistencies via OCR validation.
* **Resilience:** Maintained 100% operational uptime during network blackouts using the offline-first architecture.

---

### 👤 Author
**Mohammed AbuSaada**
* [GitHub Profile](https://github.com/mohammedabusaada)
* [LinkedIn Profile](https://www.linkedin.com/in/mohammedabusaada/)

---
*© 2026 PowerLink Project. All Rights Reserved.*