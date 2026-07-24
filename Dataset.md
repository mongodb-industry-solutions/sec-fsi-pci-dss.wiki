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

| Customer | Account alias | Currency | Rail | IBAN (full) | Available |
|---|---|---|---|---|---|
| Luis Fernandez | espressoworks-ledger | EUR | internal_ledger | — | 2847.50 |
| Luis Fernandez | Luis SEPA account | EUR | sepa | ES9121000418450200051332 | 3500.00 |
| Luis Fernandez | Luis Santander | EUR | sepa | ES7620770024003102575766 | 4800.00 |
| Julia Santos | Julia main account | EUR | sepa | GB29NWBK60161331926819 | 3800.00 |
| Julia Santos | Julia Barclays | EUR | sepa | GB94BARC10201530093459 | 5200.00 |
| Amara Okafor | okafor-digital-ledger | EUR | internal_ledger | — | 1540.75 |
| Amara Okafor | Amara Barclays | EUR | sepa | GB33BUKB20201555555555 | 4500.00 |
| Amara Okafor | Amara Monzo | EUR | sepa | GB69MONZ04000482991234 | 3200.00 |
| Carlos Garcia | Carlos BBVA | EUR | sepa | ES8023100001180000012345 | 4100.00 |
| Carlos Garcia | Carlos Santander | EUR | sepa | ES1120807182183625664112 | 3600.00 |
| Carlos Garcia | Carlos CaixaBank (suspended) | EUR | sepa | ES6621000418401234567891 | 0.00 |
| David Chen | fischer-web-ledger | EUR | internal_ledger | — | 9800.00 |

> The four featured customers (Luis, Julia, Amara, Carlos) each hold at least two **active bank
> accounts funded above 3000 EUR** so card-payment and funds-gate tests pass. Their registered cards
> are spread across their own accounts (a card funds from exactly one account; an account may back
> several cards) and no card is funded by an account belonging to another party.
>
> **All IBANs above are ISO 13616 (mod-97) valid** — use the full IBAN verbatim on the
> "New bank account" tab of `/system/transfer/bank` or when registering a payout account. Copy the
> exact value; a different IBAN registers a *different* account and will not reconcile with the
> balances/tests documented here.

## Registered cards (per customer, from `paymentCards.json`)

Each row is a card saved to the customer's wallet with the **full card number** to type at
card-payment flows, its funding bank account, and status.

> **Why the full number matters.** The surrogate token stored per card is derived deterministically
> from the card number: `token = "pm_" + HMAC-SHA256(cardNumber, key).hex[0:24] + last4` (see
> `frontend/src/lib/cardTokenize.ts`, key `demo-psp-tokenization-key-v1`). The **same card number
> always yields the same token**, so entering the exact number below makes the system recognise the
> card as this customer's registered card. A different number derives a different token — the system
> would treat it as a brand-new card, silently breaking any test that assumes you are paying with a
> specific registered card. Expiry: any future MM/YY is accepted by the validator (the card's stored
> expiry is shown for realism). CVV: any 3-digit value (Visa/Mastercard). The four featured customers
> share no card number between them.

| Customer | Brand | Card number (full) | Masked | Expiry | Status | Alias | Funding account |
|---|---|---|---|---|---|---|---|
| Luis Fernandez | Visa | 4539 0010 0007 0144 | ****-0144 | 05/27 | active | Emergency | Luis SEPA account |
| Luis Fernandez | Visa | 4539 0010 0001 0348 | ****-0348 | 12/28 | active | Work | Luis SEPA account |
| Luis Fernandez | Visa | 4539 0010 0004 1202 | ****-1202 | 11/27 | active | Business | Luis SEPA account |
| Luis Fernandez | Visa | 4539 0010 0006 3040 | ****-3040 | 10/31 | blocked | Subscriptions | Luis Santander |
| Luis Fernandez | Mastercard | 5555 0010 0005 2262 | ****-2262 | 11/27 | active | Family card | Luis Santander |
| Julia Santos | Mastercard | 5555 0010 0001 1177 | ****-1177 | 10/31 | active | Online shopping | Julia main account |
| Julia Santos | Mastercard | 5555 0010 0007 5909 | ****-5909 | 02/30 | active | Work | Julia main account |
| Julia Santos | Visa | 4539 0010 0004 4685 | ****-4685 | 09/30 | active | Personal | Julia main account |
| Julia Santos | Visa | 4539 0010 0006 2224 | ****-2224 | 10/27 | active | Subscriptions | Julia Barclays |
| Julia Santos | Visa | 4539 0010 0007 2041 | ****-2041 | 08/30 | active | Shared home | Julia Barclays |
| Amara Okafor | Visa | 4539 0010 0009 2403 | ****-2403 | 09/28 | active | Family | Amara Barclays |
| Amara Okafor | Mastercard | 5555 0010 0001 1599 | ****-1599 | 11/30 | active | Business | Amara Barclays |
| Amara Okafor | Visa | 4539 0010 0008 5100 | ****-5100 | 06/30 | active | Personal | Amara Monzo |
| Amara Okafor | Mastercard | 5555 0010 0003 5739 | ****-5739 | 11/31 | active | Online shopping | Amara Monzo |
| Carlos Garcia | Visa | 4539 0010 0006 6266 | ****-6266 | 11/27 | active | Savings-linked | Carlos BBVA |
| Carlos Garcia | Visa | 4539 0010 0005 1243 | ****-1243 | 01/27 | active | Subscriptions | Carlos BBVA |
| Carlos Garcia | Mastercard | 5555 0010 0006 4093 | ****-4093 | 05/30 | active | Business | Carlos Santander |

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


---

## Multi-owner merchants + Operations Officer scope

The three seed merchants now carry realistic beneficial-owner cap tables: Espresso Works (60/40, 2 owners), Leafy Wallet (50/30/20, 3 owners), Fischer Web Studio (80/15 free-float, 2 owners). Owners reference existing seeded parties (b0000001, b0000002, b0000057-b0000061). The primary owner equals the legacy `merchantOwnerPartyReference`. The `operations_officer` demo user now also administers KYC/KYB records and beneficial owners (data correction); `merchant_officer` keeps the KYB decision. capabilityModuleConfiguration seeds decisionMode (KYC=automated, KYB=manual).

*Added 2026-07-24.*
