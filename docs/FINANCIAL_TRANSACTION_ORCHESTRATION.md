# Financial Transaction Orchestration

**Status:** Product and architectural requirements; detailed workflows and implementation remain open.  
**Related decisions:** D-033, D-034, D-035, D-036.  
**Reference:** HYEX settlement and fiat-ledger design informed several principles in this document. HYEX is a design reference, not evidence of a production implementation or a directly reusable protocol.

## 1. Purpose

Axiely supports financial activity across commerce, food ordering, bookings, services, creator earnings, subscriptions, events, transfers, and organisation operations. These journeys may cross platform domains, external payment providers, financial institutions, fulfilment systems, and other services.

A financial transaction must therefore be treated as a governed, recoverable workflow. It must not be implemented as loosely connected API calls that assume every external action succeeds immediately or can be rolled back automatically.

This document captures transaction orchestration principles. It complements [Financial Value Model](FINANCIAL_VALUE_MODEL.md), which defines entitlement, financial arrangements, availability, restrictions, spendability, and portability.

## 2. Core orchestration principles

### 2.1 Reserve before committing where the journey requires it

Where a transaction could otherwise permit conflicting use, secure the relevant funds, account capacity, inventory, booking slot, or other asset before making an irreversible commitment.

A reservation is not a final debit, settlement, or release. Its purpose, amount, owner, expiry, and linked operation must be explicit. Reservations must be consumed, extended, or released exactly once under guarded state transitions.

Not every payment needs an Axiely-held reservation. The required control depends on the provider arrangement, transaction type, and market.

### 2.2 Verify before release

A recipient's entitlement does not automatically mean the proceeds are available. Where release depends on fulfilment, attendance, a milestone, dispute resolution, or external settlement, the system must obtain and verify the required evidence before advancing the transaction.

Evidence requirements must be specific to the journey. Delivery confirmation, service completion, booking attendance, payment confirmation, and chain finality are not interchangeable.

### 2.3 Unknown outcome is a first-class state

A timeout, connection loss, worker crash, or missing webhook does not prove that an external operation failed. The system must distinguish confirmed success, confirmed failure, and unknown/pending outcome.

For an unknown outcome, retain the relevant reservation or controlled pending state, query or reconcile the original operation using its stable identifier, and do not issue a new economic operation merely because the first response was lost.

### 2.4 Recoverable state machine

Each transaction type must define explicit states, allowed transitions, required evidence, timeout behaviour, retry policy, cancellation conditions, compensation, and manual exception handling.

State transitions must be durable and monotonic where the business process requires it. A later stage must not be inferred from a client screen or an unverified callback. Recovery workers and operators must use the same guarded transitions as normal processing.

### 2.5 No assumed distributed atomicity

A platform database transaction cannot ordinarily commit atomically with an external bank, payment provider, fulfilment service, or blockchain. The design must coordinate these systems through explicit state, stable operation identifiers, idempotent commands, evidence verification, reconciliation, and defined recovery paths.

Do not describe a multi-system transaction as atomic unless the selected protocol actually provides and demonstrates that property.

### 2.6 Finality before availability by default

Value should not become ordinarily spendable merely because a payment or settlement instruction was submitted. The default policy is to wait for the relevant confirmation, settlement, fulfilment, and release conditions.

Provisional access before finality is a separate risk-bearing product decision. It requires an identified party willing and able to bear the loss, exposure and eligibility limits, a loss-allocation model, recovery rules, operational monitoring, customer disclosures, and market-specific approval. The interface must distinguish provisional from final value.

### 2.7 Idempotency and duplicate protection

Every money-moving or asset-moving command and every external event must have stable identifiers and deduplication rules. Retrying a request or receiving a webhook more than once must not create a second debit, credit, payout, refund, reservation, asset release, or state transition.

### 2.8 Ledger authority and reconciliation

Only the authoritative financial ledger may authorise internal spendability and commit financial postings. Caches, queues, client balances, analytics projections, and webhook payloads must not independently authorise spending.

Reconcile transaction state against ledger postings, provider evidence, external account statements, and fulfilment/asset evidence as appropriate. Mismatches must create actionable exceptions, not silent corrections.

## 3. General transaction lifecycle

A transaction type may use a subset or variation of these stages, but its state model must identify the applicable stages:

1. **Initiated:** request created with a stable transaction identifier and immutable or versioned terms.
2. **Validated:** identity, acting context, authority, eligibility, limits, pricing, currency, and policy checks completed.
3. **Reserved:** required funds, inventory, capacity, or other assets secured where necessary.
4. **Submitted:** external payment, transfer, booking, fulfilment, or asset operation submitted using a stable idempotency key.
5. **Pending/unknown:** outcome not yet established; the original operation is being queried or reconciled.
6. **Evidence verified:** required external and/or fulfilment evidence has been authenticated and matched to the transaction terms.
7. **Settled:** the relevant financial obligations have been committed or confirmed under the applicable arrangement.
8. **Released:** eligible proceeds or reserved resources are made available according to the release policy.
9. **Completed:** all required legs and obligations have reached their defined terminal conditions.
10. **Failed, cancelled, reversed, disputed, or exception:** explicit terminal or controlled non-terminal outcomes with defined financial consequences and recovery paths.

The exact names, ordering, terminality, and transitions must be specified per transaction category. A single generic state machine must not erase material differences between a card payment, partner-backed transfer, stored-value movement, marketplace order, service booking, creator payout, and cross-border conversion.

## 4. Failure and recovery requirements

Each transaction specification must define behaviour for at least:

| Scenario | Required treatment |
|---|---|
| Validation fails | Do not reserve or submit; return a clear reason where disclosure is appropriate. |
| Reservation fails | Do not proceed to an irreversible external operation. |
| Submission is rejected | Verify rejection and release or reverse reservations according to the arrangement. |
| Submission times out | Treat outcome as unknown; query the original operation before retrying. |
| Duplicate request or webhook | Deduplicate by stable operation/event identity; no duplicate economic effect. |
| External provider is unavailable | Retain a controlled state, apply bounded retries, and expose an actionable status. |
| Fulfilment is delayed or disputed | Keep proceeds subject to the applicable hold/release policy; route the case through defined dispute handling. |
| External success but ledger unavailable | Preserve verified evidence and recover the single required ledger posting idempotently. |
| Ledger posting succeeds but status update fails | Reconcile by transaction and posting identifiers; advance state without posting again. |
| Cancellation races with execution | Guard transitions so only a valid outcome wins; never assume cancellation succeeded after submission. |
| Refund or reversal occurs after proceeds are used | Apply transaction-specific reserves or other expressly authorised recovery; record any remaining shortfall as an explicit obligation. |

A timeout is not proof of failure. A client closing the application must not terminate a server-side financial workflow or change its authoritative state.

## 5. Risk, provisional value, and early access

Some journeys may seek faster availability than the underlying settlement or fulfilment system can guarantee. This is not merely a performance optimisation; it changes who carries the financial risk.

Any provisional-credit or early-access proposal must define:

- The party legally and economically bearing loss if the expected settlement or delivery does not occur.
- Eligible users, transactions, providers, currencies, and markets.
- Per-user, per-transaction, aggregate, and time-based exposure limits.
- Required collateral, reserves, liquidity, insurance, guarantees, or other risk mitigants, if any.
- Reversal, recovery, dispute, and shortfall treatment.
- Customer-facing status, disclosures, and consent where required.
- Monitoring, suspension, incident response, and approval authority.

No early-access mechanism is approved by this document. The default remains that unreleased value is not ordinarily spendable.

## 6. Transaction-specific specifications

Before implementation, each material transaction category must specify:

- Parties, entitlements, holder/controller, and financial arrangement.
- Source and destination accounts, currencies, fees, and amounts.
- User and organisation authority, approval requirements, and limits.
- Reservation requirements and expiry.
- External operations and provider dependencies.
- Evidence required for payment, fulfilment, settlement, and release.
- State machine, idempotency keys, retry policy, and timeout handling.
- Cancellation, refund, reversal, dispute, and compensation rules.
- Reconciliation sources, exception queues, and operational ownership.
- Security, privacy, audit, support, and market-specific controls.
- Acceptance tests for concurrency, duplicate delivery, partial failure, recovery, and reconciliation.

## 7. Acceptance criteria

Transaction designs must include automated tests demonstrating, as applicable:

- Concurrent requests cannot reserve or spend the same available value twice.
- Concurrent order or booking claims cannot exceed available inventory or capacity.
- Duplicate client requests and external events produce one economic effect.
- A retry after timeout checks the original operation and does not create a duplicate payout or transfer.
- A crash between external execution and ledger posting is recoverable without duplicate posting.
- A crash after ledger posting but before status publication is recoverable without reposting.
- Unverified or mismatched evidence cannot advance a transaction to settled or released.
- Reservations are consumed or released exactly once.
- Cancellation racing with execution cannot produce contradictory terminal outcomes.
- Reconciliation detects mismatched platform, ledger, provider, and fulfilment states.
- Administrative recovery is authorised, evidenced, auditable, and cannot silently bypass financial invariants.

These are baseline design requirements. Exact test cases and thresholds must be tailored to each transaction category and operating arrangement.

## 8. Relationship to HYEX

HYEX's repository provides a useful design reference for reserve-before-settlement, explicit unknown outcomes, recoverable state machines, idempotent processing, finality policies, reconciliation, and failure-oriented acceptance tests.

Axiely should reuse those principles, not HYEX's product-specific P2P trading flow, digital-asset escrow assumptions, or fiat custody model. Axiely's D-034 arrangements and transaction-specific release conditions remain authoritative.

## 9. Decision record

**D-036 — Financial transaction orchestration**

Material financial transactions must use explicit, recoverable workflows with transaction-specific states, reservations where required, verified evidence before release, first-class unknown outcomes, idempotent operations, reconciliation, and defined failure recovery. Unreleased value is not ordinarily spendable. Any provisional access is a separate risk-bearing decision with an identified loss bearer, limits, recovery rules, disclosures, and market approval.

**Status:** Confirmed product and architectural principles. Detailed state machines, provider protocols, settlement thresholds, risk policies, and implementation choices remain open.
