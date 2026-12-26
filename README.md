
# HiveTrace — Forestry & Apiary Integrity System

### Protecting Pollinators. Verifying Provenance. Building Trust in Honey Supply Chains.

[![Live Application](https://img.shields.io/badge/Live_Application-HiveTrace-16a34a?style=for-the-badge)](https://hivetrace.onrender.com/)

## Overview

HiveTrace is a forestry and apiary integrity platform designed to support beehive monitoring, colony health assessment, inspection management, and honey provenance verification.

Developed around the Honeychain concept, the platform explores how digital monitoring, structured inspection records, and product traceability can improve transparency across beekeeping and honey supply chains.

HiveTrace brings together apiary management, biosecurity assessment, laboratory verification, and digital product passports through a centralized interface.

## The Problem

Beekeeping and honey supply chains face several challenges:

- Limited visibility into hive health and colony conditions.
- Difficulty maintaining consistent inspection records.
- Challenges in identifying and documenting colony health risks.
- Limited transparency in honey sourcing and batch provenance.
- Difficulty connecting laboratory verification with product traceability.

HiveTrace explores a unified digital approach to improving monitoring, documentation, and accountability.

## Core Features

### 1. Apiary Management Dashboard

A centralized dashboard for viewing hive information and colony-related indicators.

Features include:

- Hive overview and status indicators.
- Colony health metrics.
- Hive filtering and management.
- Operational dashboard visualizations.

### 2. Digital Hive Inspection

A structured inspection interface for recording hive conditions.

Inspection parameters include:

- Brood occupancy.
- Queen lineage and assessment.
- Super capacity.
- Colony condition.
- Inspection notes and observations.

### 3. Biosecurity Assessment

A dedicated interface for documenting potential hive health threats.

The assessment categories include:

- Varroa mite infestation.
- Small Hive Beetle.
- Foulbrood.
- Other biosecurity observations.

### 4. Inspection Records

The platform provides inspection-related workflows for:

- Creating inspection records.
- Saving inspection drafts.
- Reviewing recorded information.
- Maintaining browser-side inspection data.

### 5. Honey Batch Traceability

A traceability interface designed to connect honey batches with their associated provenance information.

Features include:

- Honey batch selection.
- Batch information.
- Provenance timeline.
- Product verification interface.

### 6. Laboratory Verification

A laboratory-oriented interface for presenting honey analysis and biochemical verification information.

The displayed information is part of the application's demonstration data.

### 7. Digital Product Passport

A product passport interface designed to represent product-level traceability.

The interface demonstrates:

- Product information.
- Batch identification.
- QR-based verification workflows.
- NFC-related demonstration interface.

### 8. Role-Based Interfaces

HiveTrace provides separate interface experiences for:

- Apiarist / Field Ranger.
- Auditor / Lab Partner.

These interfaces demonstrate role-specific navigation and workflows.

### 9. Settings and Data Management

Additional application functionality includes:

- User settings.
- Operational preferences.
- Interface controls.
- Local data persistence.
- JSON data backup.

## How HiveTrace Works

The platform represents an apiary-to-product traceability lifecycle.

1. **Hive Registration:** Hive information is represented within the apiary dashboard.
2. **Colony Inspection:** Beekeepers record hive conditions and colony observations.
3. **Biosecurity Assessment:** Potential pests and health risks are documented.
4. **Inspection Records:** Inspection information is maintained for review.
5. **Honey Batch Tracking:** Honey batches are associated with provenance information.
6. **Laboratory Verification:** Analysis information is presented through the laboratory interface.
7. **Product Passport:** Product-level information is made accessible through the digital passport interface.

## System Workflow

```mermaid
flowchart TD
    A[Apiary Management] --> B[Hive Inspection]
    B --> C[Colony Health Assessment]
    C --> D[Biosecurity Screening]
    D --> E[Inspection Records]
    E --> F[Honey Batch Tracking]
    F --> G[Laboratory Verification]
    G --> H[Digital Product Passport]
    H --> I[Product Provenance Verification]
```

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and responsive interface |
| JavaScript ES6 | Application logic |
| JavaScript Modules | Modular application architecture |
| LocalStorage | Browser-side state persistence |
| SHA-256 | Cryptographic verification concept |
| Hash-Based Routing | Single-page application navigation |
| Render | Static website hosting |

## Project Structure

```text
HiveTrace/
│
├── assets/
│   └── logo.svg
│
├── js/
│   ├── components/
│   │   ├── header.js
│   │   └── toast.js
│   │
│   ├── pages/
│   │   ├── dashboard.js
│   │   ├── inspection.js
│   │   ├── login.js
│   │   ├── settings.js
│   │   └── traceability.js
│   │
│   ├── app.js
│   ├── router.js
│   └── store.js
│
├── .gitignore
├── LICENSE
├── README.md
├── index.html
├── package.json
├── render.yaml
└── styles.css
```

## Getting Started

### Prerequisites

- Node.js
- npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/akshat1509-web/HiveTrace.git
```

### 2. Navigate to the Project

```bash
cd HiveTrace
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start the Development Server

```bash
npm run dev
```

If the project does not define a development script, run it using a local static server:

```bash
npx serve .
```

Open the local URL displayed by the server.

## Deployment

The project includes a Render configuration for static-site deployment.

The application can be hosted as a static website because its current implementation uses browser-side JavaScript and does not require a dedicated backend server.

## Implementation Notes

HiveTrace currently provides an interactive frontend demonstration of an apiary monitoring and honey traceability platform.

Important implementation details:

- Hive and honey records use predefined demonstration data.
- Application state and inspection records are maintained using browser LocalStorage.
- The login and role-based interfaces are frontend demonstrations, not production authentication.
- The inspection hash field currently uses a generated placeholder rather than a verified SHA-256 digest.
- QR and NFC-related workflows are presented as demonstrations.
- No production blockchain backend, live LoRaWAN gateway, or laboratory integration is included in the supplied source.

The platform should therefore be understood as an interactive prototype rather than a production-connected apiary monitoring or blockchain traceability system.

## Project Vision

HiveTrace explores how technology can improve the relationship between biodiversity protection, responsible beekeeping, and transparent honey supply chains.

By connecting hive inspections, biosecurity records, laboratory information, and product provenance, the project aims to demonstrate a more accountable digital ecosystem for apiculture.

## Live Application

**[HiveTrace — Open Application](https://hivetrace.onrender.com/)**
## Project Team

HiveTrace was developed as a collaborative group project focused on improving apiary management, biodiversity protection, and honey supply-chain transparency.

## Copyright

Copyright © 2026 Akshat Kumar Taank. All rights reserved for my original contributions.

No permission is granted to copy, modify, redistribute, or commercially use my original contributions without prior written consent.

Original project materials and contributions from other team members remain subject to their respective ownership rights and applicable licenses.

## License

The original project includes an MIT License. Its terms continue to apply to the material covered by that license.
