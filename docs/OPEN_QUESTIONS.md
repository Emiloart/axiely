# Open Questions and Decision Register

This document separates current direction from matters that still require investigation or an explicit decision.

## Recorded direction

| ID | Topic | Current direction | Status |
|---|---|---|---|
| D-003 | Experience model | One coherent platform with dedicated experiences for different activities. | Confirmed direction |
| D-004 | Social and media feeds | Text/social, video, and audio should have distinct experiences rather than being indiscriminately mixed. | Confirmed direction |
| D-005 | Marketplace | Managed and verified commerce, beyond a basic peer-to-peer classifieds model. | Confirmed direction |
| D-006 | Marketplace role | The platform intends to act as an intermediary in commerce, with trust and transaction protections. Exact operating and legal model remains open. | Direction; details open |
| D-007 | Services | Include restaurant ordering, transportation, appointments, and other on-demand services. | Confirmed direction |
| D-008 | Work and gatherings | Include meetings, appointments, movie parties, conferences, and other group experiences. | Confirmed direction |
| D-009 | Identity | HDIP is intended to provide the verification foundation for verified participation. | Confirmed direction |
| D-010 | Monetisation | Aim for monetisation eligibility from successful required identity verification, subject to method-specific requirements. | Confirmed direction |
| D-011 | Revenue | Do not rely only on ads and premium subscriptions; commerce and services are important potential revenue engines. | Confirmed direction |
| D-012 | Scope | The full feature vision is long-term; implementation will be staged. | Confirmed direction |
| D-013 | Individual accounts | Each individual has one primary platform account; multiple personal profiles are not required for different roles. | Confirmed |
| D-014 | Organisation accounts | Organisations have independent accounts, add individuals, and assign scoped roles and permissions. | Confirmed |
| D-015 | Organisation membership | Individuals may belong to multiple organisations; relevant identity and affiliation claims are established through HDIP, while the platform governs permissions. | Confirmed direction |
| D-016 | Multiple organisation owners | Organisations may have multiple authorised owners, with authority established through HDIP and explicit recovery, transfer, and succession rules. | Confirmed direction; rules open |
| D-017 | Acting context | Users can switch between their individual account and an organisation they are authorised to represent; the active identity must remain clear. | Confirmed |
| D-018 | Minors | Kids Mode and age-appropriate access are based on the user's HDIP-established age grade. | Confirmed |
| D-019 | Guardian privileges | HDIP-established parents or guardians can assign privileges to relevant sections, subject to platform policy and applicable law. | Confirmed direction |
| D-020 | Navigation | Persistent primary navigation is user-configurable; users can arrange and prioritise destinations. | Confirmed |
| D-021 | Global search | Search spans the platform and supports destination-specific filters. | Confirmed |
| D-022 | Background activity | Music and audio continue during navigation, with pause and stop controls. | Confirmed |
| D-023 | Offline video | Offline viewing has a dedicated mode that can switch off other platform activities, subject to content rights and technical constraints. | Confirmed direction |
| D-024 | Progressive enablement | Keep initial installation lean; optional experience modules and role-specific tools can be installed or enabled when needed. Delivery mechanisms may differ by operating system and app-distribution rules. | Confirmed product direction; implementation open |
| D-025 | Social relationships | Support following and mutual friendship relationships where appropriate. | Confirmed |
| D-026 | Communities | Users can create and manage communities with membership, administration, moderation, and governance. | Confirmed |
| D-027 | Visibility | Individuals can choose public or private visibility; organisations have appropriate visibility controls. | Confirmed |
| D-028 | Communication | Support direct and group messaging, organisation-to-customer communication, community channels, voice and video calls, and further communication capabilities. | Confirmed direction |
| D-029 | Encryption | Encryption policy varies by communication type and use case. | Confirmed direction; policy details open |
| D-030 | Social video routing | A video attached to a social post is represented by a preview in the feed and opens in the dedicated video experience. Related videos follow playback; back navigation returns to the originating post. | Confirmed |
| D-031 | Mobile client strategy | Flutter is not an approved platform decision. Axiely's media requirements require a comparative evaluation of native-first and cross-platform/hybrid approaches before selection. | Open; Flutter proposal challenged |
| D-032 | Media-critical client capabilities | Background audio, offline video, live streaming, synchronised watch experiences, media-session integration, downloads, and lifecycle behaviour must be evaluated as core native-platform requirements. | Confirmed architectural constraint |
| D-033 | Financial ecosystem | Finance is a connected platform system spanning financial accounts and wallets, ledger and accounting, payments and transfers, transaction orchestration and conditional flows, commerce finance, creator and service earnings, organisation treasury, cross-border and multi-currency finance, and financial intelligence and operations. Eligible value should be usable across supported Axiely experiences. | Confirmed product direction; detailed model open |
| D-034 | Unified hybrid financial experience | Axiely presents one coherent financial experience supported by three complementary underlying modes: provider-connected payments, partner-backed financial accounts, and Axiely stored-value accounts. Use each only where a user journey or operational requirement justifies it; make the underlying arrangement and fund-holding party explicit for every account and transaction. | Confirmed product direction; journey mapping and operating details open |
| D-035 | Financial value model and spendability | Distinguish financial arrangement from entitlement, holder/controller, currency, availability state, restrictions, provenance, and permitted operations. Spendability depends on the specific arrangement and account capabilities, user authority, transaction, currency, and market. Cross-experience spendability is an explicit platform capability, not an automatic property of every displayed balance. | Confirmed product principles; detailed capability and operating rules open |
| D-036 | Financial transaction orchestration | Material financial transactions use explicit, recoverable workflows with reservations where required, verified evidence before settlement or release, first-class unknown outcomes, idempotent operations, reconciliation, and defined failure recovery. Unreleased value is not ordinarily spendable; provisional access requires a separate risk-bearing decision. | Confirmed product and architectural principles; detailed state machines and risk policies open |

## Open product questions

### Identity, accounts, and verification
- What exact HDIP proofs or credentials are needed for each role and organisation type?
- How are revoked, expired, compromised, or disputed credentials handled?
- What information is disclosed to the platform, and what can be verified through selective disclosure?
- What are the detailed rules for organisation ownership, transfer, succession, and recovery?
- How are organisational invitations, membership changes, role assignment, and permission revocation governed?
- Which actions require fresh or step-up authorisation?
- How should age-grade policies and guardian-assigned privileges vary by activity and jurisdiction?

### Navigation and experience
- What is the default destination and layout before users customise navigation?
- What limits, if any, apply to pinned destinations?
- How should global search rank and group results across destinations?
- Which activities beyond audio can continue in the background, and under what controls?
- What exactly does offline video mode disable, and how does a user exit it?
- How should notifications be prioritised across social, commerce, work, and finance?
- Which capabilities belong in the core installation, optional modules, or on-demand resources?
- How should optional modules be installed, updated, disabled, removed, and kept compatible across operating systems and app-store policies?

### Social and communication
- Which contexts use following, mutual friendship, or both, and what are the rules for each?
- What organisation visibility controls are required?
- What messaging encryption, retention, backup, reporting, and moderation policies apply to each communication type?
- What are the boundaries between personal and business messaging?
- What community discovery, membership, moderation, and governance models are needed?
- How should users return to the exact originating feed position after opening a video preview?

### Mobile architecture and platform capabilities
- Should Axiely use native-first clients (Swift for iOS and Kotlin for Android), a shared cross-platform application with native media modules, or another hybrid approach?
- Which media-critical destinations and capabilities require native UI and lifecycle ownership rather than platform-channel bridges?
- What are the measurable acceptance criteria for background audio, offline video, live streaming, synchronised watch parties, playback continuity, media controls, battery use, memory use, and low-connectivity behaviour on both operating systems?
- Which code, domain logic, design tokens, API contracts, and business rules can be shared without compromising native media control?
- What is the staffing, delivery-time, maintenance, and testing cost of each mobile approach across iOS and Android?

### Video, audio, and live
- Which upload formats, durations, resolutions, and streaming protocols are supported?
- What content licensing and rights-management model applies to music, audiobooks, films, and synchronised movie parties?
- What creator revenue calculations and reporting are required?
- How are copyright claims, takedowns, appeals, and repeat infringement handled?
- What live-stream latency, moderation, and recording policies are required?

### Marketplace and services
- Which product categories are allowed or restricted?
- What merchant due diligence is required by category and jurisdiction?
- What is the platform's role in payment custody, escrow-like protection, refunds, and chargebacks?
- Who is responsible for fulfilment, shipping, returns, warranties, and product authenticity?
- Which logistics providers or platform-operated delivery capabilities are contemplated?
- How are service-provider licensing, insurance, qualifications, and background checks handled?
- What is the initial scope for food ordering and transportation?
- How are disputes between customers, merchants, restaurants, drivers, and providers resolved?

### Finance and monetisation

The financial ecosystem scope is confirmed at the product-direction level. The following questions concern its detailed operating, policy, and technical definition; they do not narrow the approved long-term scope.

#### Financial value, spendability, and transaction orchestration
- Which account and transaction capabilities are enabled for each financial arrangement, currency, user/organisation role, and market?
- Which value states and restrictions must be exposed to users, and how should they be labelled consistently?
- Can any earnings or proceeds become provisionally spendable before final settlement, and who would bear the loss under each eligible arrangement?
- What evidence is required to release funds for each marketplace, food, booking, service, event, subscription, creator, and transfer journey?
- Which transaction categories require reservations, and what are their expiry, extension, consumption, and release rules?
- What are the state machines, retry policies, timeout rules, cancellation conditions, compensation paths, and manual exception procedures for each transaction category?
- Which external provider events and statements are authoritative for reconciliation, and how are unknown outcomes resolved safely?
- What exposure limits, reserves, guarantees, liquidity, insurance, or other controls would be required before any provisional-access product is considered?
- What are the permitted shortfall-recovery and offset mechanisms, and what contractual and legal basis supports each?
- What are the account migration, consent, notice, reconciliation, and unsettled-transaction requirements when a financial provider or operating arrangement changes?

#### Financial accounts, identity, and authority
- How do financial accounts map to individual and organisation accounts, and how are personal and organisation contexts kept distinct?
- Which HDIP attributes support financial onboarding and role assurance, and what additional financial due diligence is required?
- Which roles can view balances, add or remove payment methods, initiate payments, transfer funds, request withdrawals, or administer financial accounts?
- Which actions require step-up authentication, multiple approvals, or separation of duties?

#### Wallets, ledger, and accounting
- Which journeys should use provider-connected payments, partner-backed financial accounts, or Axiely stored-value accounts, and what user or operational requirement justifies each choice?
- For each account and transaction type, which party holds or controls the funds, and how is that arrangement disclosed accurately to the user?
- What financial account and wallet types are required for individuals, organisations, merchants, creators, and service providers?
- Which balance states are needed, and how are available funds, pending earnings, reserves, holds, and obligations represented?
- What accounting model, journal structure, transaction identifiers, correction procedures, and audit requirements should govern the authoritative ledger?
- How are platform-recorded entitlements distinguished from funds held or controlled by external financial partners, including where a single user experience spans more than one arrangement?
- How are ledger records reconciled with payment, banking, and payout providers, and how are discrepancies investigated and resolved?

#### Payments and transaction orchestration
- Which payment, transfer, deposit, withdrawal, and recurring-payment journeys are required across Axiely's experiences?
- How should transaction lifecycles represent authorisation, collection, allocation, fulfilment, settlement, refund, reversal, chargeback, failure, and dispute?
- How are multi-party splits, commissions, royalties, fees, and other entitlements calculated and recorded?
- Which events or conditions can trigger a hold, release, adjustment, or reversal of funds?
- How should idempotency, duplicate requests, retries, partial failures, and asynchronous provider notifications be handled?

#### Commerce, earnings, and organisation treasury
- How do payment and settlement workflows differ across product marketplace purchases, restaurants, delivery, transportation, service bookings, subscriptions, and events?
- Which party is responsible for each payment, fulfilment, refund, dispute, chargeback, and settlement obligation?
- How are creator and collaborator earnings attributed, calculated, reported, and paid?
- What treasury, budgeting, payroll-related, expenditure, and approval workflows do organisations require?
- Which transactions or withdrawals require dual control or approval by multiple organisation owners?

#### Cross-border and multi-currency finance
- How should multi-currency accounts, balances, pricing, statements, conversion, and settlement be represented?
- Which cross-border payment and payout corridors, currencies, and local payment methods should be supported over time?
- How are exchange rates, conversion timing, fees, rounding, and currency exposure disclosed and reconciled?
- How should market-specific partners, financial networks, onboarding requirements, limits, and operating rules integrate with the global financial model?

#### Financial intelligence, risk, and operations
- Which spending, earnings, revenue, cash-flow, and performance insights should be available to each account role?
- What fraud, suspicious-activity, transaction-monitoring, and anomaly-detection controls are required?
- What are the policies for reserves, refunds, chargebacks, negative balances, transaction limits, and financial disputes?
- What support, investigation, audit, reporting, and partner-oversight workflows are required?

#### Operating model and market enablement
- Which payment and account capabilities can be delivered through provider-connected payments without creating a customer-held balance?
- Which partner-backed account capabilities require a licensed financial institution or authorised partner, and what responsibilities remain with Axiely?
- Under what conditions, if any, should Axiely stored-value accounts be used, and what legal, safeguarding, settlement, and operational requirements apply?
- Which financial activities are performed by Axiely, and which are performed by external financial institutions or licensed providers?
- Who legally holds or controls funds at each stage of each transaction type?
- What role does Axiely assume in payment collection, marketplace intermediation, conditional releases, and settlement?
- Which capabilities can be enabled in each market, under which operating arrangements and approvals?
- How are providers evaluated, monitored, replaced, and kept from becoming an architectural single point of failure?
- What market-entry evidence is required before enabling a financial capability in a jurisdiction?

### Meetings, events, and collaboration
- What are the meeting size, duration, recording, and storage limits?
- Which calendar and conferencing integrations are required?
- How will ticketing, access control, refunds, and event organiser verification work?
- What licensing or rights are required for movie parties and other synchronised media experiences?
- Are collaborative documents, tasks, and workspaces in scope for the first major product phases?

### Trust, safety, privacy, and operations
- What are the platform's moderation policy and appeal model?
- Which actions require human review?
- What is the reputation model, and how can it resist manipulation?
- What privacy and data residency commitments will be made?
- What support coverage and service-level targets are required?
- What audit and transparency reporting should users and businesses receive?

### Global operations
- Which launch jurisdictions are considered first?
- Which languages and currencies are initial priorities?
- What local rules affect payments, commerce, food, transport, identity, privacy, and media licensing?
- Which capabilities require country-specific partners?

## Technical decision discipline

The earlier broad technology-stack recommendation is a proposal, not an approved implementation baseline. Flutter is specifically not approved as the primary mobile framework. The mobile-client strategy must be evaluated against Axiely's actual media requirements before a decision is recorded. Do not describe a candidate technology as selected until the comparison, validation criteria, and decision rationale are documented.

## Decision discipline

An item becomes a binding decision only when it is explicitly reviewed and recorded as such. Discussion, analogy to another platform, and feature brainstorming are not sufficient by themselves to establish a final requirement.
