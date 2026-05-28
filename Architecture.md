# Architecture Overview

This document describes the structure of the FSI PCI DSS Payment Security Demo: what data it stores, how that data is protected, and how the components interact. It is written for a non-engineering audience: security reviewers, compliance officers, and FSI prospects who want to understand the system without reading source code.

---

## Table of Contents

1. [System Architecture](#1-system-architecture)
2. [Data Architecture](#2-data-architecture)
3. [Sensitive Fields and Encryption by Collection](#3-sensitive-fields-and-encryption-by-collection)
4. [Collection Relationships](#4-collection-relationships)
5. [Encryption Architecture](#5-encryption-architecture)
6. [Role-Based Access Model](#6-role-based-access-model)

---

## 1. System Architecture

The application has three layers: a browser-based frontend, a backend API, and a MongoDB Atlas database. AWS KMS sits outside the data path and holds the master encryption key.

```
+-------------------------------------+
|         Browser / Demo UI           |
|  Next.js frontend  (port 3000)      |
+----------------+--------------------+
                 | HTTPS / REST
                 v
+-------------------------------------+       +------------------+
|       Fastify API  (port 3001)      | <---> |    AWS KMS       |
|  Authentication, business logic,    |       |  Customer Master |
|  QE-enabled MongoDB client          |       |  Key (CMK)       |
+----------------+--------------------+       +------------------+
                 | MongoDB Wire Protocol (TLS 1.3)
                 v
+-------------------------------------+
|      MongoDB Atlas  (M10+)          |
|  Stores only ciphertext for         |
|  protected fields. Atlas cannot     |
|  decrypt without the CMK.           |
+-------------------------------------+
```

**Key points:**
- The frontend never talks directly to the database.
- The API decrypts protected fields in its own process memory, using keys fetched from AWS KMS at request time.
- Atlas stores binary ciphertext for all QE-protected fields. A MongoDB employee or admin with full cluster access sees only opaque bytes for those fields.
- TLS 1.3 protects all data in transit between the API and Atlas.

---

## 2. Data Architecture

### What is BIAN and why does it matter here

**BIAN** (Banking Industry Architecture Network) is an international non-profit that publishes a standard reference architecture for banking. Its core output is a catalogue of **Service Domains**: precisely defined business capabilities that any bank, regardless of vendor or technology, performs. Each Service Domain has a canonical name, a set of standard field names, and a defined lifecycle.

Using BIAN has a practical consequence for a security demo: it means the data model is not invented for the demo. Every collection name, every field name, and every relationship between entities corresponds to a concept that a bank architect, a QSA, or an FSI prospect will already recognise. When a fraud investigator sees `fraudDiagnosisCase` or `customerAgreementReference`, they understand what those mean without needing a glossary.

### How BIAN shaped the final solution

BIAN influenced five concrete decisions in this design:

**1. Collection names map directly to Service Domains.**
Each MongoDB collection is named after a BIAN Service Domain and suffixed with `QE` to signal that Queryable Encryption is active. This makes it unambiguous during a demo or a QSA review which business entity is being discussed.

| BIAN Service Domain | SD number | MongoDB collection |
|---|---|---|
| Party Authentication | SD-16 | `partyAuthenticationQE` |
| Customer Agreement | SD-53 | `customerAgreementQE` |
| Payment Card | SD-88 | `paymentCardQE` |
| Card Transaction | SD-254 | `cardTransactionQE` |
| Fraud Diagnosis | SD-83 | `fraudDiagnosisCase` |

**2. Field names follow BIAN naming conventions.**
BIAN defines a compound naming pattern: `<ServiceDomain><Qualifier><AttributeType>`. For example, `cardTransactionAccountReference` breaks down as Card Transaction (domain) + Account (qualifier) + Reference (attribute type). This verbosity is intentional: it removes ambiguity across teams, systems, and regulators. A field called `email` could mean many things; `customerEmailAddress` in the context of `customerAgreementQE` is unambiguous.

**3. The separation into `*Sensitive` collections reflects BIAN's distinction between a Control Record and its Sensitive Behavior.**
In BIAN, a Service Domain's Control Record holds the core operational data, while sensitive sub-records hold data that is subject to additional access controls. This maps directly onto the split between `customerAgreementQE` (searchable profile) and `customerAgreementSensitiveQE` (residential address, government ID). The split is not a database optimisation. It is a compliance boundary, and BIAN's model provided the natural place to draw it.

**4. The fraud investigation workflow follows the BIAN Fraud Diagnosis Service Domain lifecycle.**
BIAN defines Fraud Diagnosis as a distinct business service with its own case lifecycle: open, under review, escalated, resolved. The `fraudDiagnosisCase` collection and its status field (`fraudDiagnosisCaseStatus`) follow that lifecycle directly. The escalation path from Level 1 Analyst to Level 2 Investigator is not an arbitrary demo feature. It reflects how BIAN models the escalation behavior within this Service Domain.

**5. The recurring payment design (v4) fits into existing BIAN Service Domains without a new collection.**
When the recurring payment mandate was designed, the question was whether it needed a new `mandateAgreement` collection. BIAN's model says no: a customer's authorization to charge a card for future payments is a behavioral feature of the Customer Agreement (SD-53) and the Payment Card (SD-88), not a new entity. This kept the data model flat and avoided introducing non-standard collections.

### Collections overview

| Collection | BIAN Service Domain | Purpose | QE Protected |
|---|---|---|---|
| `partyAuthenticationQE` | Party Authentication (SD-16) | Demo user accounts and login credentials | Yes |
| `customerAgreementQE` | Customer Agreement (SD-53) | Customer profile and searchable PII | Yes |
| `customerAgreementSensitiveQE` | Customer Agreement: Sensitive | High-sensitivity PII revealed only on escalation | Yes |
| `paymentCardQE` | Payment Card (SD-88) | Tokenized card data and cardholder consent | Yes |
| `cardTransactionQE` | Card Transaction (SD-254) | Payment transaction records with searchable account reference | Yes |
| `cardTransactionSensitiveQE` | Card Transaction: Sensitive | Raw gateway payload and processor metadata | Yes |
| `fraudDiagnosisCase` | Fraud Diagnosis (SD-83) | Fraud investigation cases and audit trail | No (operational data only) |

The `*Sensitive` collections are split from their parent to enforce a hard access boundary: the Level 1 Analyst role never receives a DEK (Data Encryption Key) that can decrypt sensitive collections. Access to those fields requires Level 2 escalation.

---

## 3. Sensitive Fields and Encryption by Collection

### Legend

| Mode | Meaning |
|---|---|
| **QE:equality** | Encrypted client-side, searchable by exact match. Atlas stores ciphertext. |
| **QE:none** | Encrypted client-side, not searchable. Retrieved only after decryption with the correct key. |
| **Plaintext** | Stored unencrypted. Not sensitive or already de-identified (e.g., a token surrogate). |
| **bcrypt hash** | One-way hash. Plaintext is never stored or transmitted. |
| **Never stored** | The field is prohibited at all API endpoints. |

---

### partyAuthenticationQE

Stores demo user accounts. Used for login authentication.

| Field | Classification | Mode | Searchable | Notes |
|---|---|---|---|---|
| `authenticationUserEmailAddress` | PII | QE:equality | Yes | Used as username for login lookup |
| `authenticationPasswordHash` | Security credential | bcrypt hash | No | 12-round bcrypt; plaintext never stored |
| `authenticationUserRole` | Operational | Plaintext | No | `customer`, `level1_analyst`, `level2_investigator`, `security_auditor` |
| `authenticationUserName` | Display | Plaintext | No | First and last name for UI display |

---

### customerAgreementQE

Stores the customer profile. The three QE:equality fields are the primary search targets for fraud investigators.

| Field | Classification | Mode | Searchable | Notes |
|---|---|---|---|---|
| `customerEmailAddress` | PII | QE:equality | Yes | Primary fraud investigation search key |
| `customerMobilePhoneNumber` | PII | QE:equality | Yes | Secondary fraud investigation search key |
| `customerAgreementReference` | Account reference | QE:equality | Yes | Bank account number equivalent |
| `customerName` | PII (low sensitivity) | Plaintext | No | Becomes QE:equality in v2 |
| `customerSegment` | Operational | Plaintext | No | `retail`, `premium`, `corporate`, `sme` |
| `agreementStatus` | Operational | Plaintext | No | `active`, `suspended`, `closed` |
| `preferredPaymentCardReference` | FK | Plaintext | No | Link to saved card (v4 recurring payment) |

---

### customerAgreementSensitiveQE

High-sensitivity PII. Only accessible under Level 2 escalation. Linked to `customerAgreementQE` by the same `customerAgreementInstanceReference` key.

| Field | Classification | Mode | Searchable | Notes |
|---|---|---|---|---|
| `residentialAddressFull` | PII (high) | QE:none | No | Full address object: street, city, postal code, country |
| `governmentIdentificationReference` | PII (high) | QE:none | No | National ID or passport reference |
| `internalRiskProfileNotes` | Internal sensitive | QE:none | No | Analyst notes; never exposed to Level 1 |

---

### paymentCardQE

Stores tokenized card data. The PAN (Primary Account Number) is never stored. Only a token issued by the payment network is kept.

| Field | Classification | Mode | Searchable | Notes |
|---|---|---|---|---|
| `paymentCardReference` | Card token (not CHD) | Plaintext | Yes (standard index) | A surrogate, not the real PAN. Not CHD under PCI DSS v4.0. |
| `cardExpirationDate` | CHD (Cardholder Data) | QE:none | No | MM/YY format; encrypted because it is CHD when co-located with a card reference |
| `maskedPanDisplay` | Display only | Plaintext | No | `****-****-****-1234`; last 4 digits only, permitted by PCI DSS |
| `cardNetwork` | Operational | Plaintext | No | `VISA`, `MASTERCARD`, `AMEX`, `ELO` |
| `cardholderConsentTimestamp` | Legal record | Plaintext | No | Recorded at save-card time; required by PCI DSS Req 3.1 |
| `mandateStatus` | Operational | Plaintext | No | `active`, `cancelled`, `expired`; drives Req 3.7 purge logic |
| CVV / PIN | SAD (Sensitive Auth Data) | **Never stored** | n/a | Prohibited at all API endpoints |

---

### cardTransactionQE

Stores individual payment transactions. The account reference is encrypted and searchable, enabling fraud investigators to find all transactions for a customer without exposing the value to Atlas.

| Field | Classification | Mode | Searchable | Notes |
|---|---|---|---|---|
| `cardTransactionAccountReference` | Account reference / PII | QE:equality | Yes | Fraud investigation search key |
| `paymentCardReference` | Card token (not CHD) | Plaintext | Yes (standard index) | Same token as in paymentCardQE; plaintext by PCI DSS design |
| `transactionAmount` | Operational | Plaintext | No | Amount + ISO 4217 currency code. Becomes QE:range in v2. |
| `transactionDateTime` | Operational | Plaintext | No | Indexed for time-range queries |
| `transactionStatus` | Operational | Plaintext | No | `authorized`, `declined`, `pending`, `settled`, `disputed` |
| `merchantName` | Operational | Plaintext | No | |
| `merchantCategoryCode` | Operational | Plaintext | No | MCC code; used for fraud auto-trigger logic |
| `maskedPanDisplay` | Display only | Plaintext | No | Display copy; same value as in paymentCardQE |

---

### cardTransactionSensitiveQE

Raw data from the payment gateway and processor. Never exposed to the frontend. Linked to `cardTransactionQE` by the same `cardTransactionInstanceReference` key.

| Field | Classification | Mode | Searchable | Notes |
|---|---|---|---|---|
| `rawGatewayPayload` | Sensitive operational | QE:none | No | Full JSON payload from the payment gateway |
| `processorTransactionMetadata` | Sensitive operational | QE:none | No | Internal processor response metadata |

---

### fraudDiagnosisCase

Operational collection. Contains no PII directly — it holds references (UUIDs) to the protected collections, plus the case lifecycle, assessment, escalation record, and audit trail.

| Field | Classification | Mode | Notes |
|---|---|---|---|
| `linkedCardTransactionReference` | FK | Plaintext | UUID pointing to `cardTransactionQE` |
| `linkedCustomerAgreementReference` | FK | Plaintext | UUID pointing to `customerAgreementQE` |
| `fraudDiagnosisCaseStatus` | Operational | Plaintext | `open`, `under_review`, `escalated`, `resolved_cleared`, `resolved_fraud`, `closed` |
| `fraudDiagnosisCaseSeverity` | Operational | Plaintext | `low`, `medium`, `high`, `critical` |
| `diagnosisActionLog` | Audit trail | Plaintext | Append-only array of timestamped events |
| `agentDraftDiagnosis` | AI output (v3) | Plaintext | Draft risk summary from the AI agent |

---

## 4. Collection Relationships

```mermaid
erDiagram
    partyAuthenticationQE {
        string partyAuthenticationInstanceReference PK
        string authenticationUserEmailAddress "QE:equality"
        string authenticationUserRole
    }
    customerAgreementQE {
        string customerAgreementInstanceReference PK
        string customerEmailAddress "QE:equality"
        string customerMobilePhoneNumber "QE:equality"
        string customerAgreementReference "QE:equality"
        string customerName
        string preferredPaymentCardReference FK
    }
    customerAgreementSensitiveQE {
        string customerAgreementInstanceReference FK
        object residentialAddressFull "QE:none"
        string governmentIdentificationReference "QE:none"
        string internalRiskProfileNotes "QE:none"
    }
    paymentCardQE {
        string paymentCardInstanceReference PK
        string customerAgreementInstanceReference FK
        string paymentCardReference
        string cardExpirationDate "QE:none"
        string maskedPanDisplay
    }
    cardTransactionQE {
        string cardTransactionInstanceReference PK
        string paymentCardReference FK
        string cardTransactionAccountReference "QE:equality"
        number transactionAmount
        string transactionStatus
    }
    cardTransactionSensitiveQE {
        string cardTransactionInstanceReference FK
        object rawGatewayPayload "QE:none"
        object processorTransactionMetadata "QE:none"
    }
    fraudDiagnosisCase {
        string fraudDiagnosisInstanceReference PK
        string linkedCardTransactionReference FK
        string linkedCustomerAgreementReference FK
        string fraudDiagnosisAnalystInstanceReference FK
        string fraudDiagnosisInvestigatorInstanceReference FK
        string fraudDiagnosisCaseStatus
    }

    customerAgreementQE ||--|| customerAgreementSensitiveQE : "sensitive extension"
    customerAgreementQE ||--o{ paymentCardQE : "owns"
    paymentCardQE ||--o{ cardTransactionQE : "used in"
    cardTransactionQE ||--|| cardTransactionSensitiveQE : "sensitive extension"
    cardTransactionQE ||--o{ fraudDiagnosisCase : "triggers"
    customerAgreementQE ||--o{ fraudDiagnosisCase : "subject of"
    partyAuthenticationQE ||--o{ fraudDiagnosisCase : "handles"
```

**Reading the diagram:**
- `||--||` — one-to-one relationship
- `||--o{` — one-to-many relationship
- The `*Sensitive` collections are extensions: they hold fields that require higher access, identified by the same primary key as the parent collection.

---

## 5. Encryption Architecture

### Key hierarchy

```
AWS KMS
  |
  |  Customer Master Key (CMK)
  |  -- held by the customer in their AWS account
  |  -- MongoDB has zero access
  |
  v
Fastify API (application process)
  |
  |  Data Encryption Keys (DEKs) -- unwrapped from CMK at request time
  |  DEK-lookup   : used for QE:equality fields (searchable PII)
  |  DEK-sensitive: used for QE:none fields (high-sensitivity PII, CHD)
  |
  v
MongoDB Atlas
  -- stores encrypted fields as binary ciphertext (BSON subtype 06)
  -- never receives a DEK or CMK
  -- cannot decrypt any QE-protected field
```

### Two DEKs, two trust levels

The system uses two separate Data Encryption Keys to enforce a separation between searchable fields and non-searchable sensitive fields:

| DEK | Protects | Who can access |
|---|---|---|
| **DEK-lookup** | QE:equality fields across all collections | Any authenticated backend request |
| **DEK-sensitive** | QE:none fields in `*Sensitive` collections and `cardExpirationDate` | Level 2 Investigator role only (enforced in API middleware) |

This means a Level 1 Analyst can search by email or phone and retrieve the transaction record, but cannot access the residential address, government ID, or raw gateway payload — the middleware never passes DEK-sensitive to the QE client for Level 1 requests.

### What revoking the CMK does

Revoking or deleting the CMK in AWS KMS immediately renders **all QE-protected fields unreadable from every system** — including Atlas itself, the API, and any backup. This is a cryptographic guarantee, not a policy control.

---

## 6. Role-Based Access Model

| Role | Can search QE:equality fields | Can read QE:none fields | Can open fraud cases | Can escalate | Can view audit log |
|---|---|---|---|---|---|
| `customer` | Own records only | No | No | No | No |
| `level1_analyst` | Yes | No | Yes | Yes (triggers escalation) | Current case only |
| `level2_investigator` | Yes | Yes | Yes | N/A | Full |
| `security_auditor` | Read-only | Read-only | No | No | Full, all cases |

The role is encoded in the JWT issued at login. The API middleware enforces it server-side — the frontend cannot grant itself a higher role.

In v2 this model is extended with escalation workflow: a Level 1 Analyst explicitly requests escalation, which triggers a Level 2 Investigator assignment and logs the event in the case audit trail.
