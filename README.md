# StudioSync

A studio management platform for dance studios, built on Firebase. It handles students and families, classes and calendars, instructors, recitals and costumes, communication, a studio store, and automated billing with card payments.

Developed by Kodandarao Chellapilli for StudioSync, a product owned by Kaden Crowther.

![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-20-339933?logo=nodedotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Firestore](https://img.shields.io/badge/Cloud_Firestore-FF6F00?logo=firebase&logoColor=white)

## What it does

| Area | Pages and features |
|---|---|
| Studio operations | Dashboard, students, families, instructors, classes, class calendar, recital, reports, settings, studio setup and onboarding |
| Billing | Charges and payments, automated monthly charge posting, scheduled autopay, registration payments with promo codes and discounts |
| Community | Student and parent portal with login, communication tools, costumes, studio store |
| Data | Import tool for existing student and family records |

## Architecture

```mermaid
flowchart LR
  B[Browser: static HTML + JavaScript] --> H[Firebase Hosting]
  B --> FS[(Cloud Firestore)]
  B --> CF[Cloud Functions, Node 20]
  CF --> FS
  CF --> PA[Payarc payments API]
  SCH[Cloud Scheduler] --> CF
```

- **Front end:** static pages in `public/` served by Firebase Hosting, with environments for production and development.
- **Cloud Functions (`functions/`):** family charge calculation (`calculateCharges`), scheduled monthly charge posting (`postMonthlyCharges`), scheduled autopay (`processAutoPay`), registration payments, and Payarc customer, token and subscription helpers in `src/payarc/`.
- **Data:** Firestore collections for families, students, classes, instructors, charges and payments, protected by `firestore.rules` and `storage.rules`.
- **`server.js`:** a small Express service that proxies customer creation to Payarc.

## Setup

Prerequisites: Node.js 20 and the Firebase CLI.

```bash
npm install
cd functions && npm install
cp .env.example .env     # set PAYARC_BASE_URL, PAYARC_KEY, PAYARC_MERCHANT_CODE
firebase emulators:start --only functions,firestore,hosting
```

Deploy with `firebase deploy` after selecting your own Firebase project. Use sandbox payment credentials for development.

## Documentation

- [`CHARGES_AND_PAYMENTS_TECHNICAL_DOC.md`](CHARGES_AND_PAYMENTS_TECHNICAL_DOC.md) describes the billing engine.
- [`CHARGES_AND_PAYMENTS_MODULARIZATION_PLAN.md`](CHARGES_AND_PAYMENTS_MODULARIZATION_PLAN.md) and the week-1 plan describe the refactor of billing into modules.
- [`COLLABORATION_GUIDE.md`](COLLABORATION_GUIDE.md) explains the development environments and review workflow.

## Security

- Payment credentials are read from environment variables. A `functions/.env.*` file was previously committed with a payment API key. It is no longer tracked on this branch, but it remains in git history, so **that key must be rotated** by whoever owns the Payarc account.
- The Firebase web `apiKey` values in the HTML pages are public client identifiers by design. Protect the project with Firestore security rules and API key restrictions.

## Known issues

- `public/` and `functions/` contain many backup and experimental copies of files (for example `*backup*`, `*old*`, `*working*`). They should be archived or removed once the working versions are confirmed.
- Billing logic is large and being split into modules. There are no automated tests in the repository yet.
