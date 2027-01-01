<div align="center">

# e-Māpan
### Digital Legal Metrology & Instrument Verification

**A Smart India Hackathon prototype for traceable measurement compliance.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-eMapan-2563EB?style=for-the-badge&logo=vercel&logoColor=white)](https://emapan.vercel.app/)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Architecture](https://img.shields.io/badge/Architecture-Client--Side-334155?style=for-the-badge)

**[Explore the live application →](https://emapan.vercel.app/)**

</div>

---

## Overview

Accurate weighing and fuel dispensing directly affect consumers, businesses and regulatory authorities. Verification records, expiry tracking, physical seal checks and enforcement actions are difficult to coordinate when they are handled separately.

e-Māpan models a unified digital verification workflow: register a measuring instrument, evaluate its measurements against configured tolerances, issue a demonstration certificate, and monitor compliance throughout its lifecycle.

The prototype brings public verification, business applications, field inspections and enforcement monitoring into one browser-based workspace.

## Core modules

| Module | Implementation |
| --- | --- |
| **Instrument registry** | Persistent Unique Measurement Identifier (UMI), serial number, instrument details, verification history and certificate status |
| **Business portal** | Five-step verification application, duplicate serial validation, scheduling, application tracking and demo fee records |
| **Field inspection** | Multi-step inspection workflow, measurement readings, seal validation, simulated photo/location evidence and certificate issuance |
| **Verification engine** | Configurable maximum permissible error (MPE) calculations for non-automatic weighing instruments (NAWI) and three-run fuel dispenser tests |
| **Digital certificates** | Instrument-linked printable certificates, QR generation, validity dates and downloadable verification payloads |
| **Enforcement dashboard** | District-wise compliance, expiring certificates, anomaly review and chronological audit records |
| **FDU controller simulation** | Critical compliance events, simulated nozzle locking, officer-authorized unlocking and electronic totalizer discrepancy checks |

## Multi-role workspace

| User | Responsibilities |
| --- | --- |
| **Trader / Business** | Register instruments, request verification, track applications and manage certificates |
| **Legal Metrology Officer (LMO)** | Evaluate readings, inspect seals, record evidence and issue demonstration certificates |
| **GATC Auditor** | Review test-centre verification statistics and anomaly signals |
| **Central Enforcement Admin** | Monitor district compliance, review exceptions, inspect the registry and export audit data |

A separate public interface supports certificate lookup by UMI, serial number or certificate ID. Roles are simulated locally, not authenticated production identities.

## Verification lifecycle

```mermaid
flowchart LR
    A[Instrument registration] --> B[Verification application]
    B --> C[Field inspection]
    C --> D{Measurement and seal checks}
    D -->|Pass| E[Issue demonstration certificate]
    D -->|Fail| F[Flag for review]
    E --> G[Track validity and expiry]
    F --> H[Enforcement review]
    G -->|Expired or critical event| H
    H --> I[Simulated FDU nozzle lock]
    I --> J[Officer validation and authorization]
    J -->|Approved| K[Simulated unlock]
```

## Engineering details

### Deterministic rule evaluation

The weighing engine validates the scale interval and input readings, selects the appropriate accuracy-class load range, computes the signed measurement error, and checks it against the configured MPE.

The fuel dispenser engine evaluates **three separate deliveries against a 5,000 mL reference**. A passing average alone is not enough: every reading must fall within the configured tolerance.

| Example input | Expected result |
| --- | --- |
| NAWI Class III, interval 1 g, load 500 g, indicated 500.5 g | Pass |
| Same instrument, indicated 500.6 g | Fail |
| Fuel deliveries 4,975 / 5,000 / 5,025 mL at ±25 mL | Pass |
| Fuel deliveries 4,974 / 5,000 / 5,026 mL at ±25 mL | Fail |

These examples were checked against the recovered calculation functions, alongside invalid-input cases (6/6 assertions passed). Rule values are configurable demonstration parameters; the prototype references OIML R 76-1 for its weighing calculation model, not a statutory certification decision.

### Event-driven compliance simulation

The browser maintains a simulated forecourt controller state and records compliance, webhook-dispatch and lock-request events. Unlocking requires an officer role, an accepted verification record and explicit signature authorization within the simulation.

The event log records reasons, identifiers, timestamps and outcomes. Anomaly indicators are review signals, not automated findings of misconduct.

### Data persistence and exports

- Browser-local persistence for the instrument registry, certificates, applications, inspections and audit history.
- CSV exports for registry, compliance, inspection signals and audit records.
- Downloadable JSON verification payloads and workspace backups.
- Printable certificates and receipts.
- Simulated offline inspection drafts and reconnection flows.

## Technical architecture

| Layer | Technology |
| --- | --- |
| Interface | Semantic HTML5, CSS3, responsive role-based navigation |
| Application logic | Vanilla JavaScript (ES6+) and deterministic state transitions |
| Local data | Web Storage API (`localStorage`) with seeded demonstration data |
| Visuals | Lucide icons, SVG-rendered QR codes and custom dashboard visualizations |
| Exports | Browser Blob and download APIs, CSV / JSON, native print |
| Deployment | Vercel static hosting |

The application is self-contained: its markup, styling, business logic and bundled browser libraries are embedded in the HTML. No package installation or server-side application is required for the current demonstration.

## Getting started

```bash
git clone https://github.com/yashrane2007/E-mapan.git
cd E-mapan
python -m http.server 8000
```

Open **http://localhost:8000** in your browser.

Alternatively, visit the [live demo](https://emapan.vercel.app/) and look up the sample instrument **`IN-MH-PN-00028471`** using the public verification form.

### Repository structure

```text
E-mapan/
├── index.html              # Self-contained application
├── eMapan_Prototype.html   # Original prototype (same application)
├── vercel.json             # Static hosting configuration
└── README.md
```

## Scope and limitations

e-Māpan is an engineering prototype, not an official government service or production regulatory system.

- All inspection records, payments, signatures, location capture and controller integrations are demonstrations.
- No real fuel controller is operated, no money is processed, and no certificates are cryptographically signed.
- State is stored on the current browser. A shared production registry, authenticated access control and an independently validated statutory ruleset would require a backend.
- The public homepage is operational. QR deep-link routing requires a static-host rewrite before direct certificate URLs can be relied on.

---

<div align="center">

**Developed by [Yash Rane](https://github.com/yashrane2007) · Smart India Hackathon prototype**

</div>
