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
|         Frontend | Demo UI          |
|  Next.js / React.js  (port 3000)    |
+----------------+--------------------+
                 | HTTPS / REST
                 v
+-------------------------------------+       +------------------+
|       Backend | API  (port 3001)    | <---> |    AWS KMS       |
|  Authentication, business logic,    |       |  Customer Master |
|  Fastify, QE MongoDB client         |       |  Key (CMK)       |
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
| Party Authentication | SD-16 | `partyAuthentication` |
| Customer Agreement | SD-53 | `customerAgreement` |
| Payment Card | SD-88 | `paymentCard` |
| Card Transaction | SD-254 | `cardTransaction` |
| Fraud Diagnosis | SD-83 | `fraudDiagnosisCase` |

**2. Field names follow BIAN naming conventions.**
BIAN defines a compound naming pattern: `<ServiceDomain><Qualifier><AttributeType>`. For example, `cardTransactionAccountReference` breaks down as Card Transaction (domain) + Account (qualifier) + Reference (attribute type). This verbosity is intentional: it removes ambiguity across teams, systems, and regulators. A field called `email` could mean many things; `customerEmailAddress` in the context of `customerAgreement` is unambiguous.

**3. The separation into `*Sensitive` collections reflects BIAN's distinction between a Control Record and its Sensitive Behavior.**
In BIAN, a Service Domain's Control Record holds the core operational data, while sensitive sub-records hold data that is subject to additional access controls. This maps directly onto the split between `customerAgreement` (searchable profile) and `customerAgreementSensitive` (residential address, government ID). The split is not a database optimisation. It is a compliance boundary, and BIAN's model provided the natural place to draw it.

**4. The fraud investigation workflow follows the BIAN Fraud Diagnosis Service Domain lifecycle.**
BIAN defines Fraud Diagnosis as a distinct business service with its own case lifecycle: open, under review, escalated, resolved. The `fraudDiagnosisCase` collection and its status field (`fraudDiagnosisCaseStatus`) follow that lifecycle directly. The escalation path from Level 1 Analyst to Level 2 Investigator is not an arbitrary demo feature. It reflects how BIAN models the escalation behavior within this Service Domain.

**5. The recurring payment design (v4) fits into existing BIAN Service Domains without a new collection.**
When the recurring payment mandate was designed, the question was whether it needed a new `mandateAgreement` collection. BIAN's model says no: a customer's authorization to charge a card for future payments is a behavioral feature of the Customer Agreement (SD-53) and the Payment Card (SD-88), not a new entity. This kept the data model flat and avoided introducing non-standard collections.

### Collections overview

| Collection | BIAN Service Domain | Purpose | QE Protected |
|---|---|---|---|
| `partyAuthentication` | Party Authentication (SD-16) | Demo user accounts and login credentials | Yes |
| `customerAgreement` | Customer Agreement (SD-53) | Customer profile and searchable PII | Yes |
| `customerAgreementSensitive` | Customer Agreement: Sensitive | High-sensitivity PII revealed only on escalation | Yes |
| `paymentCard` | Payment Card (SD-88) | Tokenized card data and cardholder consent | Yes |
| `cardTransaction` | Card Transaction (SD-254) | Payment transaction records with searchable account reference | Yes |
| `cardTransactionSensitive` | Card Transaction: Sensitive | Raw gateway payload and processor metadata | Yes |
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

### partyAuthentication

**BIAN origin:** Party Authentication (SD-16)

BIAN defines Party Authentication as the service domain responsible for managing and verifying the identity credentials of parties interacting with the bank. "Party" in BIAN terminology means any entity with a banking relationship: a customer, an employee, or an automated system. This collection stores the demo user accounts and serves as the authentication source for the login flow.

**Why this collection is needed:** Every user of the application must be identified and their role verified before they can access any data. Without this collection, there is no way to enforce the access boundary between customers, Level 1 analysts, and Level 2 investigators. The email field is encrypted with QE:equality so the login lookup query never exposes the plaintext address to Atlas.

**Understanding the field naming convention**

Looking at this collection for the first time, the naming may seem redundant:

```
Collection:  partyAuthentication
Fields:      partyAuthenticationUserEmailAddress
             partyAuthenticationCredentialHash
             partyAuthenticationUserRole
             partyAuthenticationUserName
             partyAuthenticationLoginDomain
             partyAuthenticationAccountStatus
```

Every field repeats the full `partyAuthentication` prefix. This is intentional and follows BIAN's compound naming rule: `<ControlRecord><Qualifier><AttributeType>`.

**Why the full prefix and not just `authentication`.**
The collection is named after the BIAN Service Domain "Party Authentication" (SD-16). In BIAN's convention, fields within a Control Record carry the **full Control Record name** as prefix, not a shortened form. This makes every field globally unambiguous: in a bank with hundreds of tables and dozens of integration partners, `partyAuthenticationUserEmailAddress` is unmistakable, while `email` or `userEmail` is not. Consistency also means any automated tooling or compliance scanner can identify the owning SD from any field name alone.

**How the pattern decomposes.**
BIAN naming: `<ControlRecord><Qualifier><AttributeType>`:
- `partyAuthentication` = Control Record (the SD prefix)
- `User` = qualifier (whose data: the user, not a session or method)
- `EmailAddress` / `UserRole` / `UserName` = attribute type

**`partyAuthenticationCredentialHash` is an implementation extension.**
BIAN defines authentication credentials abstractly as `partyAuthenticationCredential`. "Hash" is an implementation detail (bcrypt, 12 rounds). The field name uses the correct SD prefix and makes the storage format explicit, but `CredentialHash` is not a BIAN-defined attribute type. It is marked as an implementation extension in the data model.

**`partyAuthenticationUserRole` and `partyAuthenticationLoginDomain` are non-BIAN additions.**
BIAN SD-16 does not define application roles or authentication domains. These fields are required by the demo to enforce role-based access and to support MS Entra ID delegation (v2). They follow the naming convention and carry the SD prefix, but the concepts themselves are implementation-specific.

| Field | Classification | Mode | Searchable | Notes |
|---|---|---|---|---|
| `partyAuthenticationUserEmailAddress` | PII | QE:equality | Yes | Login lookup by email; BIAN: partyAuthentication + User + EmailAddress |
| `partyAuthenticationCredentialHash` | Security credential | bcrypt hash | No | 12-round bcrypt; BIAN-prefixed implementation extension |
| `partyAuthenticationUserRole` | Operational | Plaintext | No | Non-BIAN addition: `customer`, `level1_analyst`, `level2_investigator`, `security_auditor` |
| `partyAuthenticationUserName` | Display | Plaintext | No | First and last name for UI display |
| `partyAuthenticationLoginDomain` | Operational | Plaintext | No | Non-BIAN addition: `local` or `msentra` (MS Entra ID, v2) |
| `partyAuthenticationAccountStatus` | Operational | Plaintext | No | `active`, `suspended` |

---

### customerAgreement

**BIAN origin:** Customer Agreement (SD-53)

BIAN defines Customer Agreement as the service domain that maintains the product and service contracts between the bank and its customers. It holds the master customer profile: contact details, account reference, segment classification, and agreement status. In BIAN terms it is the central record that links a customer to every service they hold at the bank.

**Why this collection is needed:** Fraud investigators search for a customer by email address, phone number, or account reference. This collection is the primary search surface. Those three fields are encrypted with QE:equality so the search query can be executed against Atlas without the plaintext value ever leaving the application.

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
| `preferredPaymentCardReference` | FK | Plaintext | No | Link to saved card (v4 recurring payment) |

---

### customerAgreementSensitive

**BIAN origin:** Customer Agreement (SD-53), sensitive data partition

This is not a separate BIAN Service Domain. It is a partition of Customer Agreement that holds fields subject to stricter access control. BIAN distinguishes between a Service Domain's operational data and data that carries additional behavioral constraints — in this case, fields that should only be visible under a formal escalation. The split into two collections implements that constraint at the cryptographic level: `customerAgreement` and `customerAgreementSensitive` use different DEKs, and the middleware only passes the sensitive DEK to Level 2 Investigator requests.

**Why this collection is needed:** Residential address, government ID, and internal risk notes are high-sensitivity PII. Storing them alongside the searchable fields would mean any standard customer lookup could return them. A separate collection with a separate encryption key creates a boundary that no role misconfiguration can bypass: without the correct DEK, the fields are unreadable binary data regardless of database permissions.

| Field | Classification | Mode | Searchable | Notes |
|---|---|---|---|---|
| `customerAgreementResidentialAddress` | PII (high) | QE:none | No | Full address object: street, city, postal code, country |
| `governmentIdentificationReference` | PII (high) | QE:none | No | National ID or passport reference |
| `customerAgreementRiskNotes` | Internal sensitive | QE:none | No | Analyst notes; never exposed to Level 1 |

---

### paymentCard

**BIAN origin:** Payment Card (SD-88)

BIAN defines Payment Card as the service domain that manages the lifecycle of payment instruments issued to customers: issuance, activation, blocking, and the link between a card and the customer's agreement. It does not deal with individual transactions — that belongs to Card Transaction (SD-254).

**Why this collection is needed:** A transaction references a card; a card references a customer. This collection is the link between those two. It holds the card token (not the real PAN), the masked display number for the UI, and the encrypted expiry date. For the recurring payment mandate (v4), it also holds the consent timestamp and mandate status required by PCI DSS Req 3.1 and 3.7.

| Field | Classification | Mode | Searchable | Notes |
|---|---|---|---|---|
| `paymentCardReference` | Card token (not CHD) | Plaintext | Yes (standard index) | A surrogate for the PAN, not the PAN itself. Not CHD under PCI DSS v4.0. |
| `paymentCardExpirationDate` | CHD (Cardholder Data) | QE:none | No | MM/YY format; encrypted because it is CHD when stored alongside a card reference |
| `paymentCardMaskedPanDisplay` | Display only | Plaintext | No | `****-****-****-1234`; last 4 digits only, permitted by PCI DSS |
| `paymentCardNetwork` | Operational | Plaintext | No | `VISA`, `MASTERCARD`, `AMEX`, `ELO` |
| `paymentCardStatus` | Operational | Plaintext | No | `active`, `blocked`, `expired`, `pending_activation` |
| `paymentCardIssuanceDateTime` | Operational | Plaintext | No | Date the card was issued |
| `paymentCardIsPreferred` | Operational | Plaintext | No | `true` when saved as preferred payment method |
| `paymentCardConsentDateTime` | Legal record | Plaintext | No | Recorded at save-card time; required by PCI DSS Req 3.1 |
| `paymentCardMandateStatus` | Operational | Plaintext | No | `active`, `cancelled`, `expired`; drives Req 3.7 purge logic |
| `paymentCardMandateExpiryDate` | Operational | Plaintext | No | Auto-purge trigger for Req 3.7 |
| CVV / PIN | SAD (Sensitive Auth Data) | **Never stored** | n/a | Prohibited at all API endpoints |

---

### cardTransaction

**BIAN origin:** Card Transaction (SD-254)

BIAN defines Card Transaction as the service domain that records and manages individual card payment events. Each document in this collection represents one payment attempt: its amount, channel, merchant, status, and the encrypted account reference that links it to the customer.

**Why this collection is needed:** This is the primary event log of the payment flow and the main record a fraud investigator retrieves when looking for suspicious activity. The account reference is encrypted with QE:equality so investigators can find all transactions for a given customer without that value ever leaving the application in plaintext.

| Field | Classification | Mode | Searchable | Notes |
|---|---|---|---|---|
| `cardTransactionAccountReference` | Account reference / PII | QE:equality | Yes | Fraud investigation search key |
| `paymentCardReference` | Card token (not CHD) | Plaintext | Yes (standard index) | Same token as in paymentCard; plaintext by PCI DSS design |
| `cardTransactionAmount` | Operational | Plaintext | No | Object: `{ amount: number, currency: string }` (ISO 4217). Becomes QE:range in v2. |
| `cardTransactionDateTime` | Operational | Plaintext | No | Indexed for time-range queries |
| `cardTransactionStatus` | Operational | Plaintext | No | `authorized`, `declined`, `pending`, `settled`, `disputed` |
| `cardTransactionChannel` | Operational | Plaintext | No | `online`, `pos`, `contactless`, `atm` |
| `cardTransactionMerchantName` | Operational | Plaintext | No | Merchant display name |
| `cardTransactionMerchantCategoryCode` | Operational | Plaintext | No | MCC code; used for fraud auto-trigger logic |
| `cardTransactionInitiationType` | Operational | Plaintext | No | `customerInitiated` or `merchantInitiated` (v4 recurring payment) |
| `cardTransactionMaskedPanDisplay` | Display only | Plaintext | No | Display copy; same value as `paymentCardMaskedPanDisplay` |

---

### cardTransactionSensitive

**BIAN origin:** Card Transaction (SD-254), sensitive data partition

Same partition logic as `customerAgreementSensitive`. The raw payload from the payment gateway and the processor metadata contain authorization codes, network identifiers, and internal routing data that should not be accessible to all roles. Separating it into its own collection with the sensitive DEK ensures it is never returned in a standard transaction lookup.

**Why this collection is needed:** Gateway payloads often contain data sensitive under bank operational policy even when not strictly PII or CHD. Keeping them in a QE:none collection means they are encrypted at rest and readable only when the correct DEK is explicitly provided, limiting the blast radius of any partial breach.

| Field | Classification | Mode | Searchable | Notes |
|---|---|---|---|---|
| `rawGatewayPayload` | Sensitive operational | QE:none | No | Full JSON payload from the payment gateway |
| `processorTransactionMetadata` | Sensitive operational | QE:none | No | Internal processor response metadata |

---

### fraudDiagnosisCase

**BIAN origin:** Fraud Diagnosis (SD-83)

BIAN defines Fraud Diagnosis as the service domain that manages the lifecycle of fraud investigation cases: creation, assignment, escalation, resolution, and the audit trail of all actions taken. It is a distinct business capability from the transaction it originated from — a transaction records what happened in the payment network; a fraud case records what analysts do in response.

**Why this collection is needed:** Keeping the investigation case separate from the transaction record preserves the immutability of the transaction (it reflects what the payment network reported) while allowing the case record to evolve freely as investigators work it. The case also aggregates links to both the transaction and the customer, making it the single point of truth for an investigation without duplicating or decrypting any protected data.

**Why this collection has no QE:** It contains no PII or CHD directly. The `linkedCardTransactionReference` and `linkedCustomerAgreementReference` fields are UUIDs, not personal data. A UUID without its source collection and the corresponding DEK reveals nothing about the person or transaction behind it. The audit trail (`diagnosisActionLog`) is kept in plaintext intentionally: compliance requires it to be always readable, even in scenarios where DEKs are rotated or revoked.

| Field | Classification | Mode | Notes |
|---|---|---|---|
| `linkedCardTransactionReference` | FK | Plaintext | UUID pointing to `cardTransaction` |
| `linkedCustomerAgreementReference` | FK | Plaintext | UUID pointing to `customerAgreement` |
| `fraudDiagnosisCaseStatus` | Operational | Plaintext | `open`, `under_review`, `escalated`, `resolved_cleared`, `resolved_fraud`, `closed` |
| `fraudDiagnosisCaseSeverity` | Operational | Plaintext | `low`, `medium`, `high`, `critical` |
| `diagnosisActionLog` | Audit trail | Plaintext | Append-only array of timestamped events |
| `agentDraftDiagnosis` | AI output (v3) | Plaintext | Draft risk summary from the AI agent |

---

## 4. Collection Relationships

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
        string fraudDiagnosisAnalystInstanceReference FK
        string fraudDiagnosisInvestigatorInstanceReference FK
        string fraudDiagnosisCaseStatus
    }

    customerAgreement ||--|| customerAgreementSensitive : "sensitive extension"
    customerAgreement ||--o{ paymentCard : "owns"
    paymentCard ||--o{ cardTransaction : "used in"
    cardTransaction ||--|| cardTransactionSensitive : "sensitive extension"
    cardTransaction ||--o{ fraudDiagnosisCase : "triggers"
    customerAgreement ||--o{ fraudDiagnosisCase : "subject of"
    partyAuthentication ||--o{ fraudDiagnosisCase : "handles"
```

**Reading the diagram:**
- `||--||`: one-to-one relationship
- `||--o{`: one-to-many relationship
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

This means a Level 1 Analyst can search by email or phone and retrieve the transaction record, but cannot access the residential address, government ID, or raw gateway payload. The middleware never passes DEK-sensitive to the QE client for Level 1 requests.

### What revoking the CMK does

Revoking or deleting the CMK in AWS KMS immediately renders **all QE-protected fields unreadable from every system**, including Atlas itself, the API, and any backup. This is a cryptographic guarantee, not a policy control.

---

## 6. Role-Based Access Model

| Role | Can search QE:equality fields | Can read QE:none fields | Can open fraud cases | Can escalate | Can view audit log |
|---|---|---|---|---|---|
| `customer` | Own records only | No | No | No | No |
| `level1_analyst` | Yes | No | Yes | Yes (triggers escalation) | Current case only |
| `level2_investigator` | Yes | Yes | Yes | N/A | Full |
| `security_auditor` | Read-only | Read-only | No | No | Full, all cases |

The role is encoded in the JWT issued at login. The API middleware enforces it server-side. The frontend cannot grant itself a higher role.

In v2 this model is extended with escalation workflow: a Level 1 Analyst explicitly requests escalation, which triggers a Level 2 Investigator assignment and logs the event in the case audit trail.
