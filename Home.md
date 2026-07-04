
![](https://github.com/mongodb-industry-solutions/sec-fsi-pci-dss/blob/staging/frontend/public/app-logo.png)

> A Payment Service Provider (PSP) solution: a PCI DSS-aligned platform used by digital banks or card issuers to authorize card payments, detect fraud, and investigate cases. It runs the full payment lifecycle on MongoDB Atlas, from checkout and authorization, through automated transaction scoring, to multi-tier analyst investigation and resolution.

**Core message:** *🔐 Encrypt everything. 🔍 Query anything. 🔑 Keys are yours.*


---

## 🎯 What This Demo Shows

A synthetic digital bank uses **MongoDB Queryable Encryption (QE)** with **AWS KMS** to protect cardholder data. The server stores only ciphertext. Fraud analysts still search encrypted fields by email, phone, and account reference: without server-side decryption. Access is controlled by role. Every action is audited.

This answers the most common FSI prospect question:

> *"How can we keep payment data fully encrypted and still run fraud investigations at speed?"*

---

## 🗺️ Roadmap

| Version | Theme | Status | Key Features |
|---|---|---|---|
| 🟢 **v1** | Security Foundation | Complete | Payment simulation, JWT auth, dual-mode UI, QE encryption visible, fraud investigation |
| 🔵 **v2** | Investigation & Control | In Development | RBAC, escalation workflow, audit trail, HRPC check, profile management |
| 🟠 **v3** | Integration-ready API Surface | Planned | Recurring payments, webhook events, stable OpenAPI contracts, performance visualization, Leafy Bank scaffold |
| 🟣 **v4** | Payment Gateway + Integration Refinement | Planned | Modular backend (BIAN SD modules), gateway API, merchant as first-class actor, full payment order lifecycle |
| 🔴 **v5** | Agentic Integration | Planned | AI agent (Magenta / ThreatSight360) for automated fraud pre-review; draft diagnosis with Accept / Override |

See [Scope](https://github.com/mongodb-industry-solutions/sec-fsi-pci-dss/wiki/Scope) for a detailed breakdown of what each iteration implements, what is out of scope, and how this compares to a real payment gateway. For the complete FR, NFR, and acceptance criteria per iteration, see [docs/roadmap.md](https://github.com/mongodb-industry-solutions/sec-fsi-pci-dss/blob/staging/docs/roadmap.md).

---

## ⚡ Key MongoDB Capabilities Demonstrated

| Capability | What the Demo Shows |
|---|---|
| 🔐 **Queryable Encryption (equality)** | Search encrypted email, phone, and account reference (PII fields) without server-side decryption |
| 🔒 **Queryable Encryption (none mode)** | Protect address and government ID; revealed only after L2 escalation approval |
| 🔑 **AWS KMS integration** | Customer-controlled master key (CMK); MongoDB has zero access |
| 👤 **RBAC** | Four roles: Customer, L1 Analyst, L2 Investigator, Security Auditor with field-level enforcement |
| 📢 **Escalation workflow** | L1 escalates a case; L2 approves and receives a short-lived escalation token to reveal QE:none fields |
| 🔍 **Audit trail** | Append-only `fraudDiagnosisCaseEvents` collection; every field access is logged |
| ⚠️ **HRPC risk check** | Lookup of High-Risk Person and Counterparty categories (PEP, SIP, HNWI, fraud history, etc.) against `customerCreditRating` (BIAN SD-60) |
| 📋 **Atlas Audit Log** | Per-field access trail in the investigation workflow (v2) |
| 🌐 **TLS 1.3** | All Atlas connections encrypted in transit by default |

---

## 🏛️ Regulatory Alignment

- **PCI DSS v4.0**: MongoDB Atlas certified September 2023
- **BIAN** (Banking Industry Architecture Network): data model follows BIAN Service Domain naming conventions

---

## 🎬 Demo Flow

```
💳  Customer pays with credit card
         ↓
🔒  PAN tokenized in the browser: never transmitted or stored
         ↓
🔐  PII fields encrypted client-side before reaching MongoDB Atlas
     (customerEmailAddress, customerMobilePhoneNumber, cardTransactionAccountReference, ...)
         ↓
🚨  Suspicious transaction triggers a Fraud Diagnosis Case
         ↓
🕵️  Level 1 Analyst searches by encrypted email: finds the record
     MongoDB server never decrypted the field
         ↓
⬆️  Analyst escalates → Level 2 Investigator reveals sensitive fields (v2)
         ↓
📋  Complete audit trail: who accessed what, when, under which role (v2)
```

---

## 🚀 Quick Start

To begin the process of testing, installation, and execution, please follow the instructions in [the installation guide](https://github.com/mongodb-industry-solutions/sec-fsi-pci-dss/wiki/installation).

Once running, verify the stack:

```bash
# 1. Install dependencies
npm run setup

# 2. Set up database (QE collections, DEKs, indexes)
npm run setup:db

# 3. Seed demo data
npm run setup:seed

# 4. Start dev servers (hot reload)
npm run dev

# Health check (no auth required)
curl http://localhost:3001/api/v1/system/health

# Swagger UI
open http://localhost:3001/doc
```

---

## 🗄️ Data Architecture

The data model follows **BIAN Service Domain** naming conventions. Collections as of v2:

| Collection | BIAN Service Domain | QE Protection | Module |
|---|---|---|---|
| `party` | Party Data Management (SD-13) | equality: email, phone | `customer` |
| `customerAuthenticationAssessment` | Customer Authentication (SD-91) | equality: login email | `identity` |
| `partyAuthenticationAssessment` | Party Authentication (SD-16) | plaintext: identity events | `identity` |
| `authenticationDomain` | Party Authentication (SD-16) | plaintext: provider config | `identity` |
| `customerAgreementProcedure` | Customer Agreement (SD-53) | equality: account reference; none (inline): address, government ID, risk notes | `customer` |
| `paymentCardManagement` | Payment Card (SD-88) | none: expiry date; card token is plaintext | `customer` |
| `cardTransactionLog` | Card Transaction (SD-254) | equality: account reference; none (inline): gateway payload, processor metadata | `transactions` |
| `fraudDiagnosisCase` | Fraud Diagnosis (SD-83) | plaintext: operational metadata only | `fraud` |
| `fraudDiagnosisCaseEvents` | Fraud Diagnosis (SD-83) | plaintext: append-only audit log | `fraud` |
| `customerCreditRatingState` | Customer Credit Rating (SD-60) | plaintext: HRPC risk classification flags | `fraud` |
| `merchantAgreement` *(v4)* | Merchant Relations (SD-89) | none: API key hash | `gateway` |
| `paymentOrder` *(v4)* | Payment Order (SD-64) | plaintext + TTL index | `gateway` |
| `tokenVault` *(v4)* | Card Etoken (SD-57) | none: network token | `gateway` |

**Two DEKs (Data Encryption Keys):**
- **DEK-lookup**: protects QE:equality fields (searchable encrypted PII) accessible to all authenticated analyst roles.
- **DEK-sensitive**: protects QE:none fields (address, government ID, raw gateway payload) accessible only to L2 Investigator with a valid escalation token and Security Auditor.

> Full schema definitions, field-level QE modes, index strategy, and collection relationships are in [docs/technical-spec.md](https://github.com/mongodb-industry-solutions/sec-fsi-pci-dss/blob/staging/docs/technical-spec.md) and [architecture.md](architecture.md).

---

## 🛡️ PCI DSS Alignment

This demo demonstrates a **PCI DSS-aligned reference architecture**. MongoDB Atlas holds PCI DSS 4.0 certification. The customer remains responsible for their own PCI compliance program.

Key PCI DSS v4.0 requirements addressed:

- ✅ **Req 3**: Cardholder data encrypted before storage; SAD (CVV, PIN) never stored
- ✅ **Req 3.6**: Customer-controlled key management via AWS KMS
- ✅ **Req 4**: TLS 1.3 on all Atlas connections
- ✅ **Req 7**: Role-based field visibility (v2)
- ✅ **Req 10**: Audit log for all field access events (v2)

---

## 📁 Repository Structure

```
sec-fsi-pci-dss/
├── 💻 frontend/        # Next.js 14 App Router + TypeScript
├── ⚙️ backend/         # Fastify 4 + TypeScript + NPM Tools (setup + seed)
└── 📚 docs/            # Engineering documentation
```

---

## 🏗️ Technology Stack

| Layer | Technology |
|---|---|
| 💻 Frontend | Next.js 14 App Router + TypeScript |
| ⚙️ Backend API | Fastify 4 + TypeScript |
| 🗄️ Database | MongoDB Atlas (M10+) with Queryable Encryption |
| 🔑 Key Management | AWS KMS (local KMS fallback for offline demos) |
| 📦 Project setup | npm workspaces + concurrently |
| 🎨 UI Design | LeafyGreen Design System |

---

## 🖥️ Application Modes

The demo runs in two modes accessible from the home screen:

**Application Mode** (requires login): Role-based UX with JWT authentication.
- **Customer**: Makes payments, views transaction history and status, manages profile (edit with QE:equality re-encryption)
- **L1 Analyst (Sarah Chen)**: Dashboard of investigation cases, search customers via QE, manage transactions, HRPC risk check, escalate cases, add notes
- **L2 Investigator (Michael Obi)**: Sees escalated cases first; approves escalations (issues DEK-sensitive token); reveals QE:none fields (address, government ID)
- **Security Auditor (Diego Sans)**: Read-only view of all cases, transactions, users, and the global audit log

**Simulator Mode**: Story-driven walkthrough (no login required). Shows all perspectives in one session.

---

## 📚 Documentation

| Document | Description |
|---|---|
| 📖 [Project Wiki](https://github.com/mongodb-industry-solutions/sec-fsi-pci-dss/wiki) | Installation guide, API reference, Q&A, and resources for non-engineering readers |
| 🔌 [API Reference](https://github.com/mongodb-industry-solutions/sec-fsi-pci-dss/wiki/API-Reference) | Complete REST API: all modules, endpoints, request/response shapes, PCI constraints |
| 📋 [PRD](https://github.com/mongodb-industry-solutions/sec-fsi-pci-dss/blob/staging/docs/PRD.md) | What and why: audience, storyline, BIAN data model, QE design overview |
| 🗺️ [Roadmap](https://github.com/mongodb-industry-solutions/sec-fsi-pci-dss/blob/staging/docs/roadmap.md) | FR and NFR per iteration (v1–v5) with acceptance criteria and Definition of Done |
| 🛠️ [Technical Specification](https://github.com/mongodb-industry-solutions/sec-fsi-pci-dss/blob/staging/docs/technical-spec.md) | BIAN TypeScript interfaces, QE `encryptedFieldsMaps`, API contracts, index strategy |
| 🏗️ [Engineering Proposal](https://github.com/mongodb-industry-solutions/sec-fsi-pci-dss/blob/staging/docs/engineering-proposal.md) | Architecture decisions (BIAN module map §3.8), implementation phases P1–P26, ADRs |
| 🗂️ [Architecture Overview](https://github.com/mongodb-industry-solutions/sec-fsi-pci-dss/wiki/architecture) | Data model, PII fields, encryption design, collection relationships, and role model |
| 🔐 [Encryption](https://github.com/mongodb-industry-solutions/sec-fsi-pci-dss/wiki/Encryption) | Queryable Encryption field config, DEKs, master key (CMK) management, CHD envelope, key lifecycle |
| 🎯 [Payment Gateway Scope](https://github.com/mongodb-industry-solutions/sec-fsi-pci-dss/wiki/Scope) | What this demo implements vs. a real payment gateway, mapped to roadmap iterations |
| ❓ [Q&A: PCI DSS](https://github.com/mongodb-industry-solutions/sec-fsi-pci-dss/wiki/q&a) | Common FSI client questions about MongoDB and PCI DSS compliance |
| 🧪 [Test Dataset](https://github.com/mongodb-industry-solutions/sec-fsi-pci-dss/wiki/Dataset) | Default test users, card numbers and bank accounts (ACH/SEPA/SWIFT) with approve/block scenarios |
| 🏦 [Bank Transfers](https://github.com/mongodb-industry-solutions/sec-fsi-pci-dss/wiki/Bank-Transfers) | End-user guide: ACH/SEPA/SWIFT transfers, recurring Direct Debit, approvals/blocks/errors |
| 🐛 [Issues](https://github.com/mongodb-industry-solutions/sec-fsi-pci-dss/issues) | Bug reports, feature requests, and task tracking |

---

## ⚠️ Disclaimer

This demo uses **synthetic data only**. No real cardholder data, personal information, or production credentials are included. The demo is a reference architecture illustration and does not constitute a PCI DSS compliance certification or legal compliance advice.
