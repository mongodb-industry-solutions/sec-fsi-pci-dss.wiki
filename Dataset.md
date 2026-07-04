# Test Dataset: default users, cards and bank accounts

This page lists the default test users seeded by the PSP demo and the data needed to run card
payments and bank transfers (ACH / SEPA / SWIFT) end to end, without data-entry errors. It is aligned
with the seeders and with the built-in validation modules (card issuer, account information, rail
engine), and it shows how movements are approved or blocked following standard PSP procedures.

> These are fictitious test values. No real cardholder data (full PAN / CVV) is stored by the PSP:
> seeded cards are PAN-masked, and card numbers below are standard Luhn-valid test ranges only.

## Source of truth (do not hand-edit user lists)

The login users are the same ones served by the login screen. The authoritative, always-current list
comes from the endpoint, so it never drifts from the seeders:

```
GET /api/v1/auth/users            (optionally ?featured=true)
```

Backing: `auth.controller.ts` -> `getDemoUsers` (`auth.service.ts`), collection
`customerAuthenticationAssessment`, seeded from `backend/data/customerAuthentications.json`.
Password for every demo user: `demo-password`. Regenerate the tables below from that endpoint plus
`backend/data/parties.json`, `paymentCards.json` and `payoutAccounts.json` whenever seeds change.

## Login users (featured roster)

| Name | Username (email) | Password | Role |
|---|---|---|---|
| Luis Fernandez | luis.fernandez@back.es | demo-password | customer |
| Julia Santos | julia.santos@back.es | demo-password | customer |
| Amara Okafor | amara.okafor@back.es | demo-password | customer |
| Carlos Garcia | carlos.garcia@back.es | demo-password | customer |
| David Chen | david.chen@back.es | demo-password | merchant_officer |
| Rachel Torres | rachel.torres@back.es | demo-password | merchant_officer |
| Sarah Chen | sarah.chen@back.es | demo-password | level1_analyst |
| Michael Obi | michael.obi@back.es | demo-password | level2_investigator |
| Anna Kowalski | anna.kowalski@back.es | demo-password | level1_analyst |
| James Wright | james.wright@back.es | demo-password | level2_investigator |
| Diego Sans | diego.sans@back.es | demo-password | security_auditor |
| Sophie Martin | sophie.martin@back.es | demo-password | security_auditor |
| Alex Rivera | alex.rivera@back.es | demo-password | manager |

## Payout accounts (per customer, from `payoutAccounts.json`)

| Customer | Account alias | Currency | Preferred rail | Available |
|---|---|---|---|---|
| Luis Fernandez | espressoworks-ledger | EUR | internal_ledger | 2847.50 |
| Luis Fernandez | Luis SEPA account | EUR | sepa | 430.20 |
| Julia Santos | Julia main account | EUR | sepa | 1284.60 |
| Amara Okafor | okafor-digital-ledger | EUR | internal_ledger | 1540.75 |
| Carlos Garcia | Carlos BBVA | EUR | sepa | 560.80 |
| Carlos Garcia | Carlos CaixaBank (suspended) | EUR | sepa | 0.00 |
| David Chen | fischer-web-ledger | EUR | internal_ledger | 9800.00 |

## Card test numbers (Visa / Mastercard)

Enter these at checkout / card-payment flows. All are Luhn-valid standard test PANs accepted by the
built-in card validator. Use any future expiry (MM/YY) and any 3-digit CVV.

| Brand | Card number | Expiry | CVV | Expected outcome |
|---|---|---|---|---|
| Visa | 4111 1111 1111 1111 | 12/29 | 123 | Approved |
| Visa | 4012 8888 8888 1881 | 12/29 | 123 | Approved |
| Mastercard | 5555 5555 5555 4444 | 12/29 | 123 | Approved |
| Mastercard | 2223 0000 1018 1375 | 12/29 | 123 | Approved |
| Visa | 4000 0000 0000 0002 | 12/29 | 123 | Declined (05 do not honor) |
| Visa | 4000 0000 0000 9995 | 12/29 | 123 | Declined (51 insufficient funds) |

## Bank transfer test destinations (rail engine)

Use these on the "New bank account" tab of `/system/transfer/bank`. The rail is auto-derived and the
coordinates validate against ISO 13616 (IBAN), ISO 9362 (BIC) and the NACHA ABA checksum.

| Rail | Country | Currency | IBAN / account | Routing / BIC | Expected |
|---|---|---|---|---|---|
| SEPA | DE | EUR | IBAN DE89 3704 0044 0532 0130 00 | BIC DEUTDEFF | Submitted (fee 0) |
| SEPA | FR | EUR | IBAN FR14 2004 1010 0505 0001 3M02 606 | (optional) | Submitted (fee 0) |
| ACH | US | USD | Account 123456789 | Routing 021000021 | Submitted (fee 0.25) |
| SWIFT | SG | SGD | Account 000123 | BIC DBSSSGSG | Submitted (fee 15) |
| SWIFT | SG | SGD | Account 000123 | BIC DBSSSGSG + correspondent CHASUS33 | Submitted (fee 25) |
| (invalid) | DE | EUR | IBAN DE89 3704 0044 0532 0130 01 | | Blocked: IBAN fails mod-97 (AC01) |
| (invalid) | US | USD | Account 1 | Routing 021000020 | Blocked: ABA checksum fails |
| (unsupported) | US | USD | (no IBAN, no routing) | | Exception: unsupported corridor |

## Approve / block scenarios (standard PSP procedures)

Each scenario states the input, the module that decides, and the standard code returned.

| Scenario | Input | Deciding module | Result | Standard code |
|---|---|---|---|---|
| Card approved | Visa 4111…1111, sufficient funds | card issuer + funds gate | Approved | ISO 8583 `00` |
| Card do-not-honor | Visa 4000…0002 | card issuer (built-in) | Declined | ISO 8583 `05` |
| Insufficient funds | amount over available balance | account information (funds gate) | Declined | ISO 8583 `51` |
| SEPA transfer | valid EUR IBAN, EEA | rail engine + payment initiation | Submitted -> settled | ISO 20022 |
| ACH return | closed destination account | payment initiation | Failed | NACHA `R02` |
| SEPA reject | invalid IBAN | rail engine (validate) | Blocked | ISO 20022 `AC01` |
| SWIFT error | invalid BIC | rail engine (validate) | Blocked | `SW01` |
| Unsupported corridor | no IBAN/routing/BIC | rail resolver | Exception | `UNSUPPORTED_CORRIDOR` |
| Fraud / sanctions | high-risk beneficiary (see `fraudCases.json`) | FDS / HRP / AML providers | Blocked / review | internal risk code |

## Seeded transfer executions (recipient-identity variants)

Three demo executions initiated by **Luis** (from `pao00001…`), one per Recipient variant, so the
detail page `/system/payment/history/{ref}` shows the correct link / full destination:

| Execution ref | Recipient variant | Detail shows |
|---|---|---|
| `e0000001-0000-4000-8000-000000000001` | Saved beneficiary (Carlos, `cab00002…`) | Link → `/system/beneficiaries/cab00002…` + payout account |
| `e0000002-0000-4000-8000-000000000002` | Registered payout account (`pau00001…`) | Link → `/system/accounts/pau00001…` |
| `e0000003-0000-4000-8000-000000000003` | Unregistered external IBAN | Full IBAN `ES1215830001109043445477` (Marie Dubois, ES) |

## Notes

- Rail auto-derivation: EUR + IBAN + EEA country -> SEPA; USD + routing + account + US -> ACH; BIC
  cross-border -> SWIFT. The user can override the rail; validation still applies.
- Unregistered destinations: the **full destination IBAN** is persisted on the execution encrypted at
  rest (QE:none `DEK-exec-dest-iban`, L2 only — GDPR Art. 32 / PSD2, *not* PCI) and shown to the owner;
  a masked form is kept plaintext for lists. Registered destinations link by reference instead.
- **KYC demographics (SD-13 Party) apply to every user, staff included**: `partyDateOfBirth`,
  `partyNationality` and `partyPostalAddress` are backfilled deterministically by `seedParties`, so
  staff `/system/profile` pages are as complete as customers'. KYC *verification* + govId stay in SD-53
  (customers); KYB is merchant-level. `partyPostalAddress` and `partyDateOfBirth` are **GDPR PII, QE:none
  (L2 only)** — encrypted at rest like the email/phone; shown to the party via a reveal toggle.
- **Seeded demo executions move the seeded balance**: `seedPaymentExecutions` applies each completed
  transfer's debit/credit to the payout-account balance (after the opening deposit is logged), so the
  account-movement ledger reconciles (opening − Σ sent + Σ received). Only settled movements affect the
  running balance; failed/exception/pending transfers never shift it.
- Every transfer emits a `businessProcessEvent` and a `complianceProcessEvent` sharing the execution
  reference as correlation id (PCI DSS Req 10 audit trail).
