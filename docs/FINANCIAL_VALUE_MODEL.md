# Financial Value Model

**Status:** Approved product principles; detailed operating rules remain open.  
**Related decisions:** D-033, D-034, D-035.  
**Scope:** Financial value, entitlement, availability, spendability, traceability, and portability across Axiely.

## 1. Purpose

Axiely is intended to operate as one connected financial economy. Value may originate in one experience and, where supported, be used in another. A balance displayed in Axiely must therefore communicate more than an amount: the platform must know who is entitled to it, who holds or controls the underlying funds, what financial arrangement applies, whether the value is available, and which actions are permitted.

This document defines the product-level value model and governing principles. It does not select financial institutions, providers, custody structures, regulated activities, technical implementations, or market availability. Those remain subject to separate product, legal, partner, operational, and technical decisions.

## 2. Relationship to D-033 and D-034

D-033 establishes the connected financial ecosystem. D-034 establishes one coherent financial experience supported by three complementary arrangements:

1. **Provider-connected payments:** Axiely initiates or coordinates a payment through an external provider without necessarily maintaining a customer-held balance.
2. **Partner-backed financial accounts:** users manage accounts or balances through Axiely while funds are held by a financial institution or authorised partner.
3. **Axiely stored-value accounts:** stored-value functionality is used where a journey genuinely requires it and the operating arrangement permits it.

D-035 defines how value, entitlement, availability, restrictions, and permitted use are represented across those arrangements. These arrangements are not three separate wallet products, and they do not determine spendability by themselves.

## 3. Financial record: separate dimensions

The model must not conflate an account arrangement with an availability state or restriction. A partner-backed account can contain available funds and restricted funds at the same time. Earnings can move from pending to available without changing their original economic source.

Each financial position or ledger-backed entitlement should be represented through distinct dimensions:

| Dimension | Meaning and examples |
|---|---|
| Financial arrangement | Provider-connected payment, partner-backed account, Axiely stored-value account |
| Entitled party | Individual, organisation, merchant, creator, service provider, or another recognised beneficiary |
| Holder/controller | Bank, authorised financial partner, Axiely or another explicitly identified arrangement |
| Currency | One defined currency per monetary ledger position |
| Availability state | Pending, available, reserved, restricted, settled, reversed, or another explicitly defined state |
| Restriction or encumbrance | Fulfilment, dispute, reserve, compliance review, withdrawal processing, or another defined obligation |
| Origin and provenance | Purchase, subscription, creator earnings, service completion, transfer, refund, adjustment, or other source |
| Permitted operations | Purchase, transfer, withdrawal, conversion, refund, or other explicitly enabled action |
| References | Axiely account and transaction identifiers, linked external provider references, and related commercial or settlement records |

The entitled party and the holder/controller are separate facts. An individual may be entitled to proceeds that remain held by a partner or restricted pending fulfilment. The interface and ledger must not imply that entitlement, possession, settlement, and spendability are synonymous.

A linked bank account or card is a payment source or destination, not an Axiely balance merely because it is connected to the experience.

## 4. Value positions, states, and restrictions

The following concepts are relevant, but they are not mutually exclusive account types:

- **Pending earnings:** an amount attributed to a beneficiary for which applicable calculation, verification, settlement, or release conditions have not yet been met.
- **Held funds:** funds associated with a transaction but restricted from the intended recipient until defined conditions are satisfied. The holder/controller must be identified.
- **Reserved funds:** available value committed to a specific operation, such as a purchase, withdrawal, order claim, or transfer, and unavailable for conflicting use.
- **Reserves:** amounts retained against a defined obligation, such as refunds, disputes, chargebacks, or another documented exposure. A reserve must have an owner, purpose, basis, release condition, and review path.
- **Available value:** value that has satisfied the relevant release and settlement conditions and is eligible for one or more permitted operations. Available does not mean universally spendable.
- **Promotional credit:** a proposed incentive category, distinct from purchased or earned customer funds. Eligibility, expiry, transferability, refund treatment, and accounting must be explicitly defined before introduction.

A single account may contain multiple positions with different states and restrictions. User-facing labels should explain the meaningful status without exposing unnecessary provider architecture.

## 5. Spendability and capability rules

Spendability is determined by the intersection of:

1. The value's state and restrictions.
2. The capabilities of its underlying financial arrangement and specific account.
3. The user's identity, account context, authority, and applicable eligibility.
4. The requested operation, source, destination, and currency.
5. Market, partner, contractual, risk, and legal permissions.

No arrangement grants universal permissions.

| Position or arrangement | Default treatment |
|---|---|
| Provider-connected payment | Permitted operations depend on the provider, payment method, transaction, and market. It does not create an Axiely balance by itself. |
| Partner-backed account | Capabilities are determined by the specific account and partner arrangement; receiving, holding, card spending, transfers, withdrawals, and conversion must be evaluated separately. |
| Axiely stored-value account | Capabilities are determined by its approved operating arrangement and enabled market rules. |
| Pending earnings | Not spendable until applicable release conditions are met, unless a separately approved provisional-access policy applies. |
| Held funds | Not available to the intended recipient until the relevant release conditions are satisfied. |
| Reserved funds | Unavailable for conflicting operations while the reservation remains active. |
| Reserve | Restricted against its defined financial obligation until the release or application conditions are met. |
| Promotional credit | Redeemable only within explicitly defined eligibility, scope, and expiry rules; no transfer or cash-out assumption. |

A capability matrix must be maintained as the operating model is specified. At minimum, it should evaluate source arrangement and account, destination, currency, operation type, transaction state, user/organisation authority, partner capability, and market. A user-facing balance must never imply that a capability is available merely because the amount is visible.

## 6. Cross-experience spendability

Cross-experience spendability is a platform capability, not an automatic property of every balance.

For example, a creator earns USD from a subscription and wants to order food priced in NGN:

- If the earnings remain pending, the order cannot spend them.
- If the earnings are available in a partner-backed USD account, conversion and payment depend on that account's and partner's supported capabilities.
- If the earnings are available in an Axiely stored-value account, conversion and spending depend on the approved operating arrangement.
- If no eligible route exists, Axiely should offer another supported payment method and explain why the displayed value cannot fund that purchase.

Where conversion is supported, the user must see the source amount and currency, destination amount and currency, applicable rate, fees, rounding, timing, and final amount before authorising the operation. Conversion and purchase must be recorded as linked, traceable transactions. Do not silently convert currencies or treat unlike currencies as one balance.

The user should not need to understand the provider architecture to complete an eligible transaction, but Axiely must accurately communicate whether value is pending, available, restricted, partner-held, or held under an Axiely arrangement.

## 7. Governing principles

### 7.1 Least burdensome suitable arrangement

Choose the least operationally and legally burdensome financial arrangement that delivers the required user experience, reliability, control, and financial accountability. Any more involved arrangement requires a documented product and operational justification.

Custody minimisation is not an overriding objective if it produces an unreliable journey, inadequate control, unclear accountability, or unacceptable user outcomes.

### 7.2 No silent movement or conversion

A change in holder, account arrangement, currency, beneficiary, or permitted use must be represented by an explicit, traceable operation and supported by the relevant user authorisation, standing instruction, contractual authority, or other valid basis. Do not silently move value between arrangements or currencies.

### 7.3 No spending unreleased value by default

Pending, held, reserved, and restricted value is not available for ordinary spending. Any provisional access before final settlement or release is a separate risk-bearing product decision. It requires an identified risk owner, eligibility and exposure limits, loss-allocation rules, recovery policy, user disclosure, and market approval. It must not be introduced as a display or checkout shortcut.

### 7.4 Currency integrity

Each monetary ledger position is denominated in one currency. Do not net or sum different currencies as if they were equivalent. Any cross-currency display total must be labelled as an estimate and identify its conversion basis and time. Conversion requires an explicit transaction.

### 7.5 Refund and reversal integrity

Refunds should return through the original route where feasible and permitted. Where the original route is unavailable, an alternative must be explicitly selected and recorded. If promotional credit is introduced, its refund treatment must follow its separately disclosed terms. Refunds, reversals, and corrections must not erase the original transaction history.

### 7.6 Shortfall and recovery integrity

Recover from transaction-specific reserves where permitted. Other recovery mechanisms may be used only where contractually and legally supported. Any outstanding shortfall must be recorded as an explicit financial obligation with its basis and status. Do not silently create negative balances or deduct future earnings.

### 7.7 Ledger integrity

Financial records require balanced, auditable postings under the applicable accounting model. Journal history must be append-only: correct errors through compensating entries, not silent edits or deletion. Money-moving commands and external events must be idempotent so retries cannot duplicate an economic effect. Reconciliation must compare platform records with the relevant external holder/provider evidence.

### 7.8 Organisation authority

Organisation financial permissions must be checked against current authority at execution time, not merely when a request is created. Approval thresholds, dual control, revocation, and separation of duties remain subject to explicit policy decisions.

### 7.9 Provider independence and portability

Axiely-owned account and transaction identifiers must not depend on provider identifiers. Maintain mappings to external accounts, payment instruments, and provider transactions without making them the platform's primary identity.

A provider or operating-arrangement migration must preserve Axiely's internal financial identity, transaction history, provenance, and reconciliation trail. Migration may require new account opening, verification, consent or contractual changes, new external references or payment instruments, and explicit treatment of pending, held, reserved, and disputed positions. Do not promise that external account numbers or payment instruments remain unchanged.

### 7.10 Transparent financial experience

Users should understand the status and meaningful restrictions of their value, who holds or controls the underlying funds where that distinction matters, and what actions are currently available. They should not need to understand the full provider architecture or internal accounting implementation.

## 8. Value movement and lifecycle

A financial movement may involve distinct events that must not be collapsed into one status:

- **Initiation:** a user or authorised system requests an operation.
- **Authorisation:** the request is validated against identity, authority, limits, and applicable policy.
- **Reservation or hold:** value or another asset is secured against conflicting use where required.
- **Execution:** the relevant payment, transfer, conversion, fulfilment, or external instruction is submitted.
- **Evidence and verification:** the system obtains and validates the evidence required for the transaction type.
- **Settlement:** the relevant financial obligations are posted or confirmed under the applicable arrangement.
- **Release:** restrictions are removed or value becomes eligible for the next permitted operation.
- **Reconciliation:** internal records are checked against external records and exceptions are resolved.

Not every transaction uses every stage, and the sequence varies by arrangement and journey. The detailed transaction state machine, failure handling, and acceptance tests are specified separately in [Financial Transaction Orchestration](FINANCIAL_TRANSACTION_ORCHESTRATION.md).

## 9. Portability and migration

Provider replacement or a change in operating arrangement must be treated as a controlled financial migration, not a database field update.

A migration plan must address:

- New account-opening, verification, consent, and contractual requirements.
- Mapping Axiely account identifiers to old and new external references.
- Reconciliation of balances and liabilities by currency before and after migration.
- Treatment of pending earnings, active reservations, held funds, disputes, refunds, chargebacks, and unsettled transactions.
- Transfer or discharge of funds through a valid route.
- Changes to account details, payment instruments, mandates, and user instructions.
- Customer notice, support, audit evidence, and exception handling.
- Safeguarding, reporting, and legal obligations applicable to the old and new arrangements.

Preserve internal identity and history wherever possible. Never represent an external account or instrument as unchanged when the migration has replaced it.

## 10. Worked journeys

### Marketplace purchase with conditional seller release

A buyer places an order. Axiely validates the buyer's authority and payment route, secures the required funds, and records the order's financial obligations. The seller's entitlement is not automatically available merely because the buyer has initiated payment. Fulfilment evidence and the transaction's release policy determine when proceeds can be settled or released. Merchant proceeds, delivery compensation, platform fees, taxes, and reserves are separately represented where applicable.

### Creator earnings used for another experience

A creator's subscription earnings are attributed to the creator and remain pending until the relevant calculation, settlement, and release conditions are met. Once available, the permitted operations depend on the destination arrangement and account capabilities. A food purchase in another currency requires an eligible payment/conversion route and explicit user authorisation. The ledger records linked earning, conversion, and purchase transactions.

### Partner migration

Axiely replaces a partner for a particular account or market. It retains its internal account identity and transaction history, establishes the new partner relationship and external-reference mapping, reconciles each currency and unsettled position, completes required customer and contractual steps, and migrates only through valid settlement routes. External account details may change and must be communicated accurately.

## 11. Open decisions

The following are deliberately not decided by D-035:

1. Which specific capabilities are enabled for each arrangement, account, transaction type, currency, and market?
2. Can eligible earnings be spent before payout or before external settlement, and under what separately approved risk model?
3. Which user-to-user transfers are supported, and from which arrangements?
4. Will promotional credit exist, and what are its accounting, eligibility, expiry, transfer, and refund rules?
5. What release, reserve, and dispute periods apply to each transaction category?
6. What are the default and user-selectable earnings destinations?
7. Which organisation transactions require additional approvers or dual control?
8. Which account and transaction data must be shown to users to explain holder, state, restrictions, and permitted operations?
9. What accounting treatment and operational process apply to shortfalls, reversals, and unrecoverable losses?
10. What migration, consent, and notice requirements apply to each partner and market?

## 12. Decision record

**D-035 — Financial value model and spendability**

Axiely distinguishes financial arrangements from entitlement, holder/controller, currency, availability state, restrictions, provenance, and permitted operations. Spendability is determined by the applicable arrangement, account capabilities, user authority, transaction, currency, and market; it is not implied by the presence of a displayed balance. Cross-experience spendability is an explicit platform capability. Financial movements must be traceable, currency-safe, idempotent, reconcilable, and portable across provider changes without conflating internal identity with external account references.

**Status:** Confirmed product principles. Detailed capability permissions, recovery policies, financial instruments, accounting treatment, and market-specific operating rules remain open.
