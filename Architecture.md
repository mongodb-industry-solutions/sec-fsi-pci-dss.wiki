# Architecture Overview

This document describes the structure of the FSI (Financial Services Industry) PCI DSS (Payment Card Industry Data Security Standard) Payment Security Demo: what data it stores, how that data is protected, and how the components interact. It is written for security reviewers, compliance officers, and FSI prospects who want to understand the system without reading source code.

---

## Table of Contents

1. [System Architecture](#1-system-architecture)
2. [Data Architecture](#2-data-architecture)
3. [Sensitive Fields and Encryption by Collection](#3-sensitive-fields-and-encryption-by-collection)
4. [Collection Relationships](#4-collection-relationships)
5. [Encryption Architecture](#5-encryption-architecture)
6. [Role-Based Access Model](#6-role-based-access-model)

---

## 1. 🧱 System Architecture 

This demo is one microservice in a broader MongoDB FSI ecosystem. Its role is the **Payment Security service**: it owns PCI DSS-scoped storage and encryption, fraud-case lifecycle management, and the RBAC (Role-Based Access Control) controls that govern who can read which encrypted fields. It does not simulate or duplicate payment execution or fraud detection, those responsibilities belong to the two peer systems it integrates with.

The architecture is also designed to serve as the foundation for an **Open Finance / Open Banking** extension. The stable REST (Representational State Transfer) API (Application Programming Interface) boundary, the field-level QE (Queryable Encryption) model, and the DEK (Data Encryption Key)-per-access-tier pattern are the three technical primitives that Open Banking consent-scoped access requires. See [Open Finance / Open Banking readiness](#open-finance--open-banking-readiness) below.

### Components and integration context

```
+--------------------------------------+     +-----------------------------+     +-----------------------------+
|  Payment Gateway | Frontend | UI/UX  |     |  Leafy Bank                 |     |  Agentic ThreatSight360     |
|  Next.js / React.js  (port 3000)     |     |  Core banking platform      |     |  AI fraud-detection agent   |
|                                      |     |  (card issuance, accounts)  |     |  (autonomous investigation) |
+----------------+---------------------+     +----------+------------------+     +---------------+-------------+
           HTTPS |                               HTTPS  |       ^  HTTPS                         ^  HTTPS
            REST |                                REST  |       |  Webhooks                      |  Webhooks   
                 |          payment initiation requests |       |  REST                          |  REST
                 |          and read card data          |       |                                |
                 +--------------------------------------+       |                                |
                 |                                              |                                | 
                 v                                              |                                |
+-------------------------------------+  REST / Tool calls      |                                |
|  Payment Gateway | Backend | API    | ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┴ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─┘
|  Authentication, business logic,    |                 +------------------+
|  Fastify, QE MongoDB client         | <-------------> |  AWS KMS         |  
+----------------+--------------------+                 |  Customer Master |  
                 | MongoDB Wire Protocol                |  Key (CMK)       |
                 | (TLS 1.3)                            +------------------+ 
                 |
                 v
+-------------------------------------+
|  MongoDB Atlas  (M10+)              |
|  Stores only ciphertext for         |
|  protected fields. Atlas cannot     |
|  decrypt without the CMK.           |
+-------------------------------------+
```

### How each system contributes

The Payment Security service plays the role of the **Payment Gateway** in the standard card payment chain: `Merchant backend → Payment Gateway → Processor → Acquirer → Card Network → Issuer`. Card-lifecycle events (authorization responses, settlement notifications, chargebacks) arrive at the gateway from the card network side; they are not sourced from Leafy Bank. Leafy Bank is the merchant backend: it initiates payment requests and receives authorization outcomes.

| System | Role in the ecosystem | Integration with Payment Security |
|---|---|---|
| **Leafy Bank: Transactions Service (`:8001`)** | **Merchant backend.** Owns ACID (Atomicity, Consistency, Isolation, Durability)-safe fund transfers, account management, and payment order initiation. Calls the Payment Gateway to create, confirm, and capture payments. | Sends payment initiation requests (`POST /payment/create`, `confirm`, `capture`) to the Payment Security API. Authorization outcomes and settlement status flow back from the gateway to Leafy Bank, not the other way around. Card-lifecycle events (auth responses, chargebacks) originate from the card network / processor downstream of the gateway. |
| **Leafy Bank: Open Finance Service (`:8003`)** | **AISP (Account Information Service Provider)** in PSD2 (Payment Services Directive 2) terms. Aggregates financial data from external institutions on behalf of the customer. | Reads customer transaction and card data from the Payment Security API using consent-scoped tokens (OAuth (Open Authorization) 2.0 / FAPI (Financial-grade API) flow, planned as a future iteration). This is the primary Open Finance integration point. |
| **Agentic ThreatSight360** | Financial crime detection and AML (Anti-Money Laundering) / KYC (Know Your Customer) compliance. Runs a 6-agent LangGraph pipeline (Triage → Case Analyst → Trail Follower → SAR (Suspicious Activity Report) Author → Compliance QA) with human-in-the-loop checkpoints. | Calls the Payment Security API as a `level2_investigator` service account, reading QE-encrypted fields, updating fraud-case status, and writing audit events. It does not bypass RBAC or encryption; it operates through the same API surface as human investigators. |
| **Payment Security (this demo)** | **Payment Gateway.** PCI DSS-scoped storage and access control. Owns Queryable Encryption, the two-DEK key hierarchy, RBAC enforcement, gateway orchestration, and the fraud-case lifecycle. | Receives payment requests from Leafy Bank upstream, routes to processor/acquirer downstream (simulated in v1–v3, implemented in v4), and exposes fraud investigation endpoints consumed by ThreatSight360. |

### Internal layers

```
  Frontend | Demo UI (port 3000)
       |  HTTPS / REST
       v
  Backend | API (port 3001)  <---->  AWS KMS (CMK)
  - JWT (JSON Web Token) authentication  [extensible to OAuth 2.0 + consent tokens]
  - RBAC middleware (role + escalation token)
  - QE MongoDB client (DEK-lookup / DEK-sensitive)
  - [future] consent-scope validator -> DEK grant per field set
       |  MongoDB Wire Protocol (TLS 1.3)
       v
  MongoDB Atlas (M10+)
  - QE-protected fields stored as BSON subtype 06 ciphertext
  - Atlas never holds a DEK or CMK
```

**Key points:**
- The Payment Security service is the single source of truth for PCI DSS-scoped data. Leafy Bank and ThreatSight360 consume it; neither duplicates its storage or encryption logic.
- The frontend never talks directly to the database.
- The Backend API decrypts protected fields in its own process memory using keys fetched from AWS KMS at request time. No other system in the ecosystem can decrypt these fields.
- Atlas stores binary ciphertext (BSON (Binary JSON) subtype 06) for all QE-protected fields. A MongoDB admin with full cluster access sees only opaque bytes.
- TLS 1.3 protects all data in transit between the API and Atlas.
- All callers, the Demo UI, Leafy Bank webhooks, and ThreatSight360 tool calls go through the same API endpoints and are subject to the same RBAC and DEK-access rules.

### Open Finance / Open Banking readiness

Open Banking regulations (PSD2 in Europe, CDR (Consumer Data Right) in Australia, and emerging Open Finance frameworks globally) require three technical capabilities: a stable API boundary that third-party providers (TPPs) can call with scoped tokens, field-level access control tied to customer consent rather than internal roles, and an immutable audit trail of every TPP data access.

This architecture addresses all three without requiring structural changes to the storage or encryption layer:

| Open Finance requirement | How this architecture supports it |
|---|---|
| **Stable versioned API (FAPI / PSD2)** | The Backend API is the only entry point. No caller reads Atlas directly. Adding OAuth 2.0 / FAPI token validation is a middleware addition, it does not change the storage or encryption layer. |
| **Field-level consent-scoped access** | QE uses two DEKs today (`DEK-lookup` for searchable PII, `DEK-sensitive` for high-sensitivity fields). This model extends naturally: a `DEK-consent-<scope>` can be issued per customer consent grant, restricting a TPP to exactly the fields the customer authorized. Atlas never sees which DEK a caller holds enforcement is entirely in the API process. |
| **Immutable audit trail** | `fraudDiagnosisCaseEvents` is already an append-only collection. A future `consentAccessLog` collection follows the same pattern: every TPP field access writes a signed event, satisfying PCI DSS Req 10 and PSD2 access-log obligations simultaneously. |
| **Consent revocation** | Revoking a consent grant means revoking or rotating the corresponding DEK in AWS KMS. The revocation is cryptographic and immediate: the TPP can no longer decrypt previously authorized fields, even from cached Atlas ciphertext. |

**What a future Open Finance module would add:**
- OAuth 2.0 authorization code flow (FAPI 1.0/2.0) as an alternative auth path in the API middleware
- `consentAgreement` and `consentAccessLog` collections (maps to BIAN SD-36 Information Provider Operations)
- A `DEK-consent-<scope>` per customer per TPP, provisioned and managed in AWS KMS alongside the existing DEKs
- Leafy Bank's Open Finance Service (`:8003`) as the first TPP consumer of the consent-gated API endpoints

---

## 2. 🏦 Data Architecture 

### What is BIAN and why does it matter here

**BIAN** (Banking Industry Architecture Network) is an international non-profit that publishes a standard reference architecture for banking. Its core output is a catalogue of **Service Domains (SDs)**: precisely defined business capabilities that any bank performs. Each SD has one **Control Record** (the central business artifact it manages), a set of standard field names, and a defined lifecycle.

Using BIAN means the data model is not invented for the demo. Every collection name, field name, and entity relationship corresponds to a concept that a bank architect, a QSA (Qualified Security Assessor), or an FSI prospect will already recognise.

### BIAN simplifications in this demo

The demo makes three documented simplifications for scope and clarity. All three deviate from strict BIAN but are acceptable for a single-team demo:

| Simplification | Strict BIAN | Demo choice |
|---|---|---|
| **PII placement** | Raw PII lives only in `PartyDataManagement`; all other SDs store `party_reference_id` | `customerAgreement` stores email, phone, and name directly (combines PartyDataManagement + CustomerAgreement) |
| **Control Record naming** | CRs carry a type suffix: `CustomerAgreementProcedure`, `FraudResolutionProcedure` | Collection names omit the suffix: `customerAgreement`, `fraudDiagnosisCase` |
| **BIAN SD for auth** | The correct SD is `CustomerAuthentication` with CR `CustomerAuthenticationAssessment` | Uses `partyAuthentication` (aligns with the BIAN Party concept but is an informal mapping) |

---

### How BIAN shaped the final solution

**1. Collection names map directly to Service Domains.**
Each MongoDB collection is named after a BIAN Service Domain, making it unambiguous during a demo or a QSA review which business entity is being discussed.

| BIAN Service Domain | SD number | MongoDB collection |
|---|---|---|
| Party Authentication | SD-16 | `partyAuthentication` |
| Customer Agreement | SD-53 | `customerAgreement` |
| Payment Card | SD-88 | `paymentCard` |
| Card Transaction | SD-254 | `cardTransaction` |
| Fraud Diagnosis | SD-83 | `fraudDiagnosisCase` |

**2. Field names follow BIAN naming conventions.**
BIAN defines a compound naming pattern: `<ControlRecord><Qualifier><AttributeType>`. The Control Record name mirrors the SD name (the Card Transaction SD manages a Control Record also named `cardTransaction`). `cardTransactionAccountReference` decomposes as: `cardTransaction` (Control Record) + `Account` (qualifier) + `Reference` (attribute type). This verbosity is intentional: `cardTransactionAccountReference` is unambiguous across any team, system, or regulator, while `accountRef` is not.

**3. The `*Sensitive` collection split reflects PCI DSS access boundaries.**
BIAN's Control Record model makes a natural distinction between operational data and data requiring stricter access controls. This maps onto the split between `customerAgreement` (searchable profile) and `customerAgreementSensitive` (residential address, government ID): the split is a compliance boundary, not a database optimisation.

**4. The fraud investigation workflow follows the BIAN Fraud Diagnosis SD lifecycle.**
BIAN defines Fraud Diagnosis as a distinct business service with its own case lifecycle: open, under review, escalated, resolved. The `fraudDiagnosisCase` collection and its `fraudDiagnosisCaseStatus` field follow that lifecycle directly.

**5. The recurring payment design (v4) fits into existing BIAN SDs without a new collection.**
A customer's authorisation to charge a card for future payments is a behavioral feature of the Customer Agreement (SD-53) and the Payment Card (SD-88), not a new entity. This kept the data model flat and avoided non-standard collections.

### Collections overview

| Collection | BIAN Service Domain | Purpose | QE Protected |
|---|---|---|---|
| `partyAuthentication` | Party Authentication (SD-16) | Demo user accounts and login credentials | Yes |
| `customerAgreement` | Customer Agreement (SD-53) | Customer profile and searchable PII (Personally Identifiable Information) | Yes |
| `customerAgreementSensitive` | Customer Agreement: Sensitive | High-sensitivity PII revealed only on escalation | Yes |
| `paymentCard` | Payment Card (SD-88) | Tokenized card data and cardholder consent | Yes |
| `cardTransaction` | Card Transaction (SD-254) | Payment transaction records with searchable account reference | Yes |
| `cardTransactionSensitive` | Card Transaction: Sensitive | Raw gateway payload and processor metadata | Yes |
| `fraudDiagnosisCase` | Fraud Diagnosis (SD-83) | Fraud investigation cases with embedded transaction snapshot | No (operational data only) |
| `fraudDiagnosisCaseEvents` | Fraud Diagnosis (SD-83) | Append-only audit trail events per case (separated from case document) | No |
| `customerCreditRating` | Customer Credit Rating (SD-60) | HRPC risk classification flags per customer account reference | No (compliance metadata, no PII or CHD) |

The `*Sensitive` collections enforce a hard access boundary: the Level 1 Analyst role never receives a DEK (Data Encryption Key) that can decrypt sensitive collections. Access requires Level 2 escalation.

> **MongoDB schema patterns applied:** All collections include a `schemaVersion` field (Schema Versioning Pattern) to enable zero-downtime migrations across v1–v4. `fraudDiagnosisCaseEvents` separates the audit trail from the case document (Unbounded Array anti-pattern fix). `fraudDiagnosisCase` embeds a `transactionSnapshot` (Extended Reference Pattern) for single-query fraud investigation display. `customerCreditRating` is a static lookup collection seeded once and queried read-only at investigation time (Lookup Table Pattern).

---

## 3. 🔐 Sensitive Fields and Encryption by Collection 

### Legend

| Mode | Meaning |
|---|---|
| **QE:equality** | Encrypted client-side, searchable by exact match. Atlas stores ciphertext. |
| **QE:none** | Encrypted client-side, not searchable. Retrieved only after decryption with the correct key. |
| **Plaintext** | Stored unencrypted. Not sensitive or already de-identified (e.g., a token surrogate). |
| **bcrypt hash** | One-way hash. Plaintext is never stored or transmitted. |
| **Never stored** | The field is prohibited at all API endpoints. |

---

### partyAuthentication

**BIAN origin:** Party Authentication (SD-16)

Party Authentication manages and verifies the identity credentials of parties interacting with the bank. "Party" in BIAN means any entity with a banking relationship: a customer, an employee, or an automated system.

**Why this collection is needed:** Every user must be identified and their role verified before accessing any data. The email field uses QE:equality so the login lookup never exposes the plaintext address to Atlas.

**Field naming convention.** Every field carries the full `partyAuthentication` prefix, following BIAN's `<ControlRecord><Qualifier><AttributeType>` pattern:

```
partyAuthenticationUserEmailAddress
|                   |    |
|                   |    AttributeType: EmailAddress
|                   Qualifier: User
ControlRecord: partyAuthentication
```

This makes every field globally unambiguous. Any automated compliance scanner can identify the owning SD from the field name alone.

> ⚠️ **Implementation extensions:** `partyAuthenticationCredentialHash` (bcrypt is not a BIAN attribute type), `partyAuthenticationUserRole`, and `partyAuthenticationLoginDomain` are not defined in BIAN SD-16. They follow the naming convention but are demo-specific additions.

| Field | Classification | Mode | Searchable | Notes |
|---|---|---|---|---|
| `partyAuthenticationUserEmailAddress` | PII | QE:equality | Yes | Login lookup; BIAN: `partyAuthentication` + `User` + `EmailAddress` |
| `partyAuthenticationCredentialHash` | Security credential | bcrypt hash | No | 12-round bcrypt; implementation extension |
| `partyAuthenticationUserRole` | Operational | Plaintext | No | `customer`, `level1_analyst`, `level2_investigator`, `security_auditor` |
| `partyAuthenticationUserName` | Display | Plaintext | No | First and last name for UI display |
| `partyAuthenticationLoginDomain` | Operational | Plaintext | No | `local` or `msentra` (MS Entra ID, v2) |
| `partyAuthenticationAccountStatus` | Operational | Plaintext | No | `active`, `suspended` |

---

### customerAgreement

**BIAN origin:** Customer Agreement (SD-53)

Customer Agreement maintains the product and service contracts between the bank and its customers: contact details, account reference, segment classification, and agreement status.

**Why this collection is needed:** Fraud investigators search for a customer by email, phone, or account reference. Those three fields use QE:equality so queries execute against Atlas without the plaintext value ever leaving the application.

| Field | Classification | Mode | Searchable | Notes |
|---|---|---|---|---|
| `customerEmailAddress` | PII | QE:equality | Yes | Primary fraud investigation search key |
| `customerMobilePhoneNumber` | PII | QE:equality | Yes | Secondary fraud investigation search key |
| `customerAgreementReference` | Account reference | QE:equality | Yes | Bank account number equivalent |
| `customerName` | PII (low sensitivity) | Plaintext | No | Becomes QE:equality in v2 |
| `customerSegment` | Operational | Plaintext | No | `retail`, `premium`, `corporate`, `sme` |
| `customerAgreementStatus` | Operational | Plaintext | No | `active`, `suspended`, `closed` |
| `customerAgreementEnrollmentDate` | Operational | Plaintext | No | Date the customer enrolled |
| `customerAgreementPreferredLanguage` | Operational | Plaintext | No | ISO 639-1 language code |
| `preferredPaymentCardReference` | FK (Foreign Key) | Plaintext | No | Link to saved card (v4 recurring payment) |

---

### customerAgreementSensitive

**BIAN origin:** Customer Agreement (SD-53), sensitive data partition

This is not a separate BIAN SD. It is a partition of Customer Agreement that holds fields requiring stricter access control. The split is cryptographic: `customerAgreement` and `customerAgreementSensitive` use different DEKs, and the middleware only passes the sensitive DEK to Level 2 Investigator requests.

**Why this collection is needed:** Storing high-sensitivity PII alongside searchable fields would risk returning it on a standard customer lookup. A separate collection with a separate encryption key creates a boundary that no role misconfiguration can bypass.

| Field | Classification | Mode | Searchable | Notes |
|---|---|---|---|---|
| `customerAgreementResidentialAddress` | PII (high) | QE:none | No | Full address object: street, city, postal code, country |
| `governmentIdentificationReference` | PII (high) | QE:none | No | National ID or passport reference |
| `customerAgreementRiskNotes` | Internal sensitive | QE:none | No | Analyst notes; never exposed to Level 1 |

---

### paymentCard

**BIAN origin:** Payment Card (SD-88)

Payment Card manages the lifecycle of payment instruments issued to customers: issuance, activation, blocking, and the link between a card and the customer's agreement.

**Why this collection is needed:** A transaction references a card; a card references a customer. This collection is that link. For the recurring payment mandate (v4), it holds the consent timestamp and mandate status required by PCI DSS Req 3.1 and 3.7.

| Field | Classification | Mode | Searchable | Notes |
|---|---|---|---|---|
| `paymentCardReference` | Card token (not CHD) | Plaintext | Yes (standard index) | Surrogate for the PAN (Primary Account Number); not CHD (Cardholder Data) under PCI DSS v4.0 |
| `paymentCardExpirationDate` | CHD | QE:none | No | MM/YY format; CHD when stored alongside a card reference |
| `paymentCardMaskedPanDisplay` | Display only | Plaintext | No | `****-****-****-1234`; last 4 digits only, permitted by PCI DSS |
| `paymentCardNetwork` | Operational | Plaintext | No | `VISA`, `MASTERCARD`, `AMEX`, `ELO` |
| `paymentCardStatus` | Operational | Plaintext | No | `active`, `blocked`, `expired`, `pending_activation` |
| `paymentCardIssuanceDateTime` | Operational | Plaintext | No | Date the card was issued |
| `paymentCardIsPreferred` | Operational | Plaintext | No | `true` when saved as preferred payment method |
| `paymentCardConsentDateTime` | Legal record | Plaintext | No | Recorded at save-card time; required by PCI DSS Req 3.1 |
| `paymentCardMandateStatus` | Operational | Plaintext | No | `active`, `cancelled`, `expired`; drives Req 3.7 purge logic |
| `paymentCardMandateExpiryDate` | Operational | Plaintext | No | Auto-purge trigger for Req 3.7 |
| CVV / PIN | SAD (Sensitive Authentication Data) | **Never stored** | n/a | Prohibited at all API endpoints |

---

### cardTransaction

**BIAN origin:** Card Transaction (SD-254)

Card Transaction records and manages individual card payment events. Each document represents one payment attempt: amount, channel, merchant, status, and the encrypted account reference linking it to the customer.

**Why this collection is needed:** This is the primary event log of the payment flow. The account reference uses QE:equality so investigators can find all transactions for a given customer without that value leaving the application in plaintext.

| Field | Classification | Mode | Searchable | Notes |
|---|---|---|---|---|
| `cardTransactionAccountReference` | Account reference / PII | QE:equality | Yes | Fraud investigation search key |
| `paymentCardReference` | Card token (not CHD) | Plaintext | Yes (standard index) | Same token as in paymentCard; plaintext by PCI DSS design |
| `cardTransactionAmount` | Operational | Plaintext | No | Object: `{ amount: number, currency: string }` (ISO 4217). Becomes QE:range in v2. |
| `cardTransactionDateTime` | Operational | Plaintext | No | Indexed for time-range queries |
| `cardTransactionStatus` | Operational | Plaintext | No | `authorized`, `declined`, `pending`, `settled`, `disputed` |
| `cardTransactionChannel` | Operational | Plaintext | No | `online`, `pos`, `contactless`, `atm` |
| `cardTransactionMerchantName` | Operational | Plaintext | No | Merchant display name |
| `cardTransactionMerchantCategoryCode` | Operational | Plaintext | No | MCC (Merchant Category Code); used for fraud auto-trigger logic |
| `cardTransactionInitiationType` | Operational | Plaintext | No | `customerInitiated` or `merchantInitiated` (v4 recurring payment) |
| `cardTransactionMaskedPanDisplay` | Display only | Plaintext | No | Display copy; same value as `paymentCardMaskedPanDisplay` |

---

### cardTransactionSensitive

**BIAN origin:** Card Transaction (SD-254), sensitive data partition

Same partition logic as `customerAgreementSensitive`. Raw gateway payloads and processor metadata contain authorisation codes and network identifiers that should not be accessible to all roles.

| Field | Classification | Mode | Searchable | Notes |
|---|---|---|---|---|
| `rawGatewayPayload` | Sensitive operational | QE:none | No | Full JSON payload from the payment gateway |
| `processorTransactionMetadata` | Sensitive operational | QE:none | No | Internal processor response metadata |

---

### fraudDiagnosisCase

**BIAN origin:** Fraud Diagnosis (SD-83)

Fraud Diagnosis manages the lifecycle of fraud investigation cases: creation, assignment, escalation, resolution, and the audit trail. It is a distinct SD from Card Transaction: a transaction records what happened in the payment network; a fraud case records what analysts do in response.

**Why no QE:** This collection contains no PII or CHD directly. The `linkedCardTransactionReference` and `linkedCustomerAgreementReference` fields are UUIDs; without the source collection and the corresponding DEK, they reveal nothing.

**MongoDB patterns applied:**
- **Extended Reference Pattern:** `transactionSnapshot` embeds the stable display fields from `cardTransaction` so the fraud investigation view requires only one collection query instead of three.
- **Unbounded Array fix:** The audit trail is stored in `fraudDiagnosisCaseEvents` (separate collection), not as an embedded array. This eliminates the risk of document growth without bound as cases accumulate events over weeks.

| Field | Classification | Mode | Notes |
|---|---|---|---|
| `linkedCardTransactionReference` | FK | Plaintext | UUID pointing to `cardTransaction` |
| `linkedCustomerAgreementReference` | FK | Plaintext | UUID pointing to `customerAgreement` |
| `transactionSnapshot` | Extended Reference | Plaintext | Embedded display fields from `cardTransaction`: amount, merchant, datetime, status, masked PAN |
| `fraudDiagnosisCaseStatus` | Operational | Plaintext | `open`, `under_review`, `escalated`, `resolved_cleared`, `resolved_fraud`, `closed` |
| `fraudDiagnosisCaseSeverity` | Operational | Plaintext | `low`, `medium`, `high`, `critical` |
| `agentDraftDiagnosis` | AI output (v3) | Plaintext | Draft risk summary from the AI agent |
| `schemaVersion` | Operational | Plaintext | Schema Versioning Pattern: `1` in v1, incremented per iteration |

---

### fraudDiagnosisCaseEvents

**BIAN origin:** Fraud Diagnosis (SD-83), audit trail partition

Append-only audit events for each fraud case. Separated from `fraudDiagnosisCase` to avoid an unbounded array growing inside the case document as investigators work the case over days or weeks.

**Why compliance requires this collection to be always readable:** The audit trail must survive DEK rotation or revocation. Since this collection has no QE fields, it remains readable regardless of key lifecycle events.

| Field | Classification | Mode | Notes |
|---|---|---|---|
| `fraudDiagnosisInstanceReference` | FK | Plaintext | Links event to its case; part of the compound index |
| `actionDateTime` | Operational | Plaintext | Event timestamp; part of the compound index for ordered retrieval |
| `actionType` | Operational | Plaintext | `case_opened`, `assigned`, `note_added`, `field_accessed`, `escalated`, `ai_review`, `resolved`, `closed` |
| `performedByInstanceReference` | Operational | Plaintext | FK to `partyAuthentication`; `system` for automated events |
| `performedByRole` | Operational | Plaintext | Role at time of action |
| `actionDetails` | Audit detail | Plaintext | Free-form JSON payload specific to the action type |
| `schemaVersion` | Operational | Plaintext | Schema Versioning Pattern |

---

### customerCreditRating

**BIAN origin:** Customer Credit Rating (SD-60)

Customer Credit Rating manages the creditworthiness and compliance risk classification state for a customer. In this demo it is used to store High-Risk Person and Counterparty (HRPC) classification flags, which indicate whether a customer account requires enhanced scrutiny under fraud, AML, KYC, sanctions, or EDD policies.

**Why this collection is needed:** HRPC flags are a structured risk indicator used during L1 triage and L2 investigation. Storing them in a dedicated collection keeps risk classification data separate from operational PII, supports lookup by `customerAgreementReference`, and makes the data visible in Atlas Data Explorer without exposing sensitive customer records.

**No QE:** The collection contains no PII, no CHD, and no sensitive authentication data. Classification labels, category codes, and source references are compliance metadata only.

> **Relationship to HRPC framework:** The HRPC (High-Risk Person and Counterparty) framework defines nine risk categories: PEP (Politically Exposed Person), SIP (Special Interest Person), HNWI (High Net Worth Individual), UBO (Ultimate Beneficial Owner), terrorism-linked, high-risk jurisdiction, sanctioned, prior fraud history, and suspicious transaction patterns. Each record in `customerCreditRating` maps one customer account to one or more of these categories. See `tmp/wiki/HRPC.md` for the full framework definition.

| Field | Classification | Mode | Notes |
|---|---|---|---|
| `customerCreditRatingInstanceReference` | PK | Plaintext | UUID, primary key |
| `customerAgreementReference` | FK | Plaintext | Links to `customerAgreement.customerAgreementReference` (QE:equality field in parent collection) |
| `customerCreditRatingClassificationFlags` | Compliance | Plaintext | Array of HRPC flag objects (see sub-fields below) |
| `bianServiceDomain` | Operational | Plaintext | Always `CustomerCreditRating` |
| `bianControlRecordType` | Operational | Plaintext | Always `CustomerCreditRatingState` |
| `recordCreatedDateTime` | Operational | Plaintext | ISO 8601 timestamp |
| `recordUpdatedDateTime` | Operational | Plaintext | ISO 8601 timestamp |
| `schemaVersion` | Operational | Plaintext | Schema Versioning Pattern |

**Flag sub-fields** (`customerCreditRatingClassificationFlags[]`):

| Sub-field | Description |
|---|---|
| `customerCreditRatingClassificationCategory` | HRPC category code: `pep`, `sip`, `hnwi`, `ubo`, `terrorism_linked`, `high_risk_jurisdiction`, `sanctioned`, `financial_fraud_history`, `suspicious_transaction_patterns` |
| `customerCreditRatingClassificationLevel` | Risk level: `low`, `medium`, `high` |
| `customerCreditRatingClassificationLabel` | Human-readable label for UI display |
| `customerCreditRatingClassificationDescription` | Narrative explanation of why the flag was raised |
| `customerCreditRatingClassificationDetectedDateTime` | Date when the flag was first detected |
| `customerCreditRatingClassificationSource` | Detection source: `kyc_periodic_review`, `transaction_monitoring`, `correspondent_screening`, `aml_due_diligence`, `internal_case_history` |
| `customerCreditRatingReviewRequiredIndicator` | Boolean: whether active EDD or review is pending |

---

## 4. 🔗 Collection Relationships 

```mermaid
erDiagram
    partyAuthentication {
        string partyAuthenticationInstanceReference PK
        string authenticationUserEmailAddress "QE:equality"
        string authenticationUserRole
    }
    customerAgreement {
        string customerAgreementInstanceReference PK
        string customerEmailAddress "QE:equality"
        string customerMobilePhoneNumber "QE:equality"
        string customerAgreementReference "QE:equality"
        string customerName
        string preferredPaymentCardReference FK
    }
    customerAgreementSensitive {
        string customerAgreementInstanceReference FK
        object residentialAddressFull "QE:none"
        string governmentIdentificationReference "QE:none"
        string internalRiskProfileNotes "QE:none"
    }
    paymentCard {
        string paymentCardInstanceReference PK
        string customerAgreementInstanceReference FK
        string paymentCardReference
        string cardExpirationDate "QE:none"
        string maskedPanDisplay
    }
    cardTransaction {
        string cardTransactionInstanceReference PK
        string paymentCardReference FK
        string cardTransactionAccountReference "QE:equality"
        number transactionAmount
        string transactionStatus
    }
    cardTransactionSensitive {
        string cardTransactionInstanceReference FK
        object rawGatewayPayload "QE:none"
        object processorTransactionMetadata "QE:none"
    }
    fraudDiagnosisCase {
        string fraudDiagnosisInstanceReference PK
        string linkedCardTransactionReference FK
        string linkedCustomerAgreementReference FK
        object transactionSnapshot
        string fraudDiagnosisAnalystInstanceReference FK
        string fraudDiagnosisInvestigatorInstanceReference FK
        string fraudDiagnosisCaseStatus
    }
    fraudDiagnosisCaseEvents {
        string fraudDiagnosisInstanceReference FK
        date actionDateTime
        string actionType
        string performedByInstanceReference
    }
    customerCreditRating {
        string customerCreditRatingInstanceReference PK
        string customerAgreementReference FK
        array customerCreditRatingClassificationFlags
        string bianServiceDomain
        string bianControlRecordType
    }

    customerAgreement ||--|| customerAgreementSensitive : "sensitive extension"
    customerAgreement ||--o{ paymentCard : "owns"
    paymentCard ||--o{ cardTransaction : "used in"
    cardTransaction ||--|| cardTransactionSensitive : "sensitive extension"
    cardTransaction ||--o{ fraudDiagnosisCase : "triggers"
    customerAgreement ||--o{ fraudDiagnosisCase : "subject of"
    partyAuthentication ||--o{ fraudDiagnosisCase : "handles"
    fraudDiagnosisCase ||--o{ fraudDiagnosisCaseEvents : "audit trail"
    customerAgreement ||--o| customerCreditRating : "HRPC risk profile"
```

**Reading the diagram:**
- `||--||`: one-to-one relationship
- `||--o{`: one-to-many relationship
- `||--o|`: one-to-zero-or-one relationship (not every customer has HRPC flags)
- `*Sensitive` collections are extensions identified by the same primary key (PK) as their parent.
- `customerCreditRating` links via `customerAgreementReference` (the QE:equality field), not the UUID, because HRPC lookups happen by account reference during investigation search.

---

## 5. 🔑 Encryption Architecture 

### Key hierarchy

```
AWS KMS
  |
  |  CMK (Customer Master Key)
  |  -- held by the customer in their AWS account
  |  -- MongoDB has zero access
  |
  v
Fastify API (application process)
  |
  |  DEKs (Data Encryption Keys) -- unwrapped from CMK at request time
  |  DEK-lookup   : used for QE:equality fields (searchable PII)
  |  DEK-sensitive: used for QE:none fields (high-sensitivity PII, CHD)
  |
  v
MongoDB Atlas
  -- stores encrypted fields as binary ciphertext (BSON subtype 06)
  -- never receives a DEK or CMK
  -- cannot decrypt any QE-protected field
```

BSON (Binary JSON) subtype 06 is the wire format MongoDB uses for QE-encrypted fields.

### Two DEKs, two trust levels

| DEK | Protects | Who can access |
|---|---|---|
| **DEK-lookup** | QE:equality fields across all collections | Any authenticated backend request |
| **DEK-sensitive** | QE:none fields in `*Sensitive` collections and `cardExpirationDate` | Level 2 Investigator role only (enforced in API middleware) |

A Level 1 Analyst can search by email or phone and retrieve the transaction record, but cannot access the residential address, government ID, or raw gateway payload. The middleware never passes DEK-sensitive to the QE client for Level 1 requests.

### 🚫 What revoking the CMK does

Revoking or deleting the CMK in AWS KMS immediately renders **all QE-protected fields unreadable from every system** (Atlas, the API, and any backup). This is a cryptographic guarantee, not a policy control.

---

## 6. 🪪 Role-Based Access Model 

| Role | Can search QE:equality fields | Can read QE:none fields | Can open fraud cases | Can escalate | Can view HRPC profile | Can view audit log |
|---|---|---|---|---|---|---|
| `customer` | Own records only | No | No | No | No | No |
| `level1_analyst` | Yes | No | Yes | Yes (triggers escalation) | Summary flags only | Current case only |
| `level2_investigator` | Yes | Yes (with escalation token) | Yes | Approves escalation | Full detail | Full |
| `security_auditor` | Read-only | Read-only | No | No | Read-only | Full, all cases |

The role is encoded in the JWT (JSON Web Token) issued at login. The API middleware enforces it server-side. The frontend cannot grant itself a higher role.

**v2 escalation workflow:**

1. L1 Analyst calls `POST /fraud/:id/escalate` with an escalation reason. Case status changes to `escalated`. An `escalated` event is written to `fraudDiagnosisCaseEvents`.
2. L2 Investigator calls `POST /fraud/:id/escalate/approve`. The backend calls `generateToken(caseId, 'level2_investigator')` and returns a short-lived UUID token (4-hour TTL). A `field_accessed` event is written to the audit trail.
3. L2 Investigator includes the token in `X-Escalation-Token` header on subsequent requests. The RBAC middleware validates the token before allowing access to QE:none fields in `customerAgreementSensitive` and `cardTransactionSensitive`.
4. Every sensitive field access writes an additional `field_accessed` event, satisfying PCI DSS Req 10.

**HRPC check:** Available to L1 and L2 via `GET /fraud/hrpc/check?accountRef=<ref>`. Queries `customerCreditRating` collection. L1 sees flag summary; L2 sees full flag detail including source and review status.
