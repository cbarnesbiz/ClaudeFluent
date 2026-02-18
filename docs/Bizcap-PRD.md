# Bizcap — Product Requirements Document (PRD)

**Product name:** Bizcap  
**Version:** 1.0  
**Status:** Draft  
**Last updated:** February 2025  

---

## 1. Overview

### 1.1 Vision

Bizcap is a **non-bank SME fintech lender** that gives UK small and medium-sized businesses **fast, flexible short-term business loans** for **cash flow**. We exist so that time-sensitive, seasonal, and newer businesses can access working capital in days—not weeks—with clear terms and a simple digital experience.

### 1.2 Problem statement

- **Banks** are slow, form-heavy, and often say no to SMEs with short trading history or seasonal profiles.
- **Overdrafts** are being reduced or withdrawn and don’t scale with need.
- **Other alternative lenders** can be opaque on speed, cost, and flexibility, or force long terms for short-term needs.

SMEs need a **dedicated short-term cash flow lender**: fast decisions, flexible amounts and terms, transparent pricing, and a digital-first experience.

### 1.3 Solution summary

Bizcap provides:

- **Short-term business loans** (e.g. 1–12 months) for working capital and cash flow.
- **Fast application and decision** — digital application, same-day or next-day decision where possible, funds in days.
- **Flexible structure** — amounts and terms that fit seasonal or one-off needs; optional draw/repay where product allows.
- **Transparent pricing** — clear total cost, fees, and repayments before commitment.
- **Simple UX** — minimal steps, e-signatures, and status visibility throughout.

---

## 2. Goals & success metrics

### 2.1 Business goals

| Goal | Description |
|------|-------------|
| **G1** | Become a top-of-mind option for UK SMEs seeking short-term business loans for cash flow. |
| **G2** | Achieve sustainable unit economics (CAC, LTV, default rates within risk appetite). |
| **G3** | Scale volume and portfolio while keeping decision speed and service quality. |
| **G4** | Build a repeat and referral base (repeat borrowers, accountants, brokers). |

### 2.2 Success metrics

| Metric | Target (example) | Measurement |
|--------|-------------------|-------------|
| **Time to decision** | Majority of decisions within 1 business day | From application submit to decision |
| **Time to funds** | Funds in ≤5 business days from approval | From signed agreement to cleared funds |
| **Application completion rate** | ≥60% of started applications completed | Funnel analytics |
| **Approval-to-acceptance rate** | ≥70% of approved offers accepted | Accepted / approved |
| **Customer NPS** | ≥40 | Post-drawdown / post-repay survey |
| **Repeat / referral share** | ≥25% of new applications from repeat or referred | Attribution |
| **Portfolio default rate** | Within risk appetite (e.g. &lt;5% by balance) | Monthly portfolio reporting |
| **CAC payback** | &lt;18 months | CAC / margin per customer |

---

## 3. User segments & priorities

Aligned to [Bizcap Personas](Bizcap-Personas.md):

| Segment | Persona | Priority | Primary need |
|---------|---------|----------|--------------|
| Time-sensitive borrowers | Urgent Sarah | P0 | Speed, simplicity, funds in days |
| Seasonal / flexible need | Seasonal Sam | P0 | Flexible term, amount, draw/repay |
| Newer / first-time borrowers | First-time Fran | P1 | Accessibility, transparency, trust |
| Advisers (accountants, brokers) | Adviser Alex | P1 | Reliable process, referral tools |

---

## 4. Product scope (MVP & beyond)

### 4.1 MVP (Phase 1) — “Fast loan, digital journey”

**Objective:** One clear product: a short-term business loan with a fully digital application, quick decision, and funds in days.

| ID | Feature | Description | Persona |
|----|---------|-------------|---------|
| F1 | **Eligibility checker** | Quick check (amount, term, business type) with soft outcome; no hard search without consent. | All borrowers |
| F2 | **Digital application** | Single flow: business details, bank connection (open banking or statements), director/owner info, loan amount and term. Save & resume. | Urgent Sarah, First-time Fran |
| F3 | **Instant / same-day decision** | Automated decision for majority of applications; clear approve/decline/needs-review outcome. | Urgent Sarah |
| F4 | **Offer & e-sign** | Offer document with total cost, repayments, and fees; e-signature; audit trail. | All borrowers |
| F5 | **Disbursement** | Funds to business account within agreed SLA (e.g. 3–5 business days post-sign). | Urgent Sarah |
| F6 | **Borrower portal** | View loan status, balance, next payment, and statements; update contact details. | All borrowers |
| F7 | **Repayment** | Direct debit (and/or card) setup; on-time collection; early repayment option where policy allows. | All borrowers, Ops |
| F8 | **Transparent pricing** | APR and total cost shown at quote and offer; no hidden fees in core flow. | First-time Fran, Adviser Alex |

**Out of scope for MVP:** Draw facility (revolving), broker portal, multiple products, complex affordability tools beyond standard policy.

### 4.2 Phase 2 — “Flexibility & repeat”

| ID | Feature | Description |
|----|---------|-------------|
| F9 | **Flexible term & amount** | Broader range of terms (e.g. 1–12 months) and amounts; optional custom repayment dates. |
| F10 | **Repeat borrower flow** | Simplified application for returning customers; pre-filled data; faster decision. |
| F11 | **Early repayment** | Clear early-repay option; rebate or fee structure documented. |
| F12 | **Referral / partner track** | Referral links and simple partner (accountant/broker) tracking and reporting. |

### 4.3 Phase 3 — “Scale & diversify”

| ID | Feature | Description |
|----|---------|-------------|
| F13 | **Revolving / draw facility** | Optional facility where eligible customers can draw and repay within a limit (Seasonal Sam). |
| F14 | **Broker / adviser portal** | Dedicated portal for brokers and accountants: multi-client view, status, and documents. |
| F15 | **Integrations** | Accounting (e.g. Xero, QuickBooks) and/or banking APIs for faster onboarding and monitoring. |
| F16 | **Additional products** | E.g. invoice finance or trade finance if strategy extends. |

---

## 5. User stories (MVP)

### 5.1 Application & decision

- **US1** As a business owner, I can check in under 2 minutes whether I’m likely to qualify, so I don’t waste time if I’m not eligible.
- **US2** As a business owner, I can complete the full application online in one sitting or save and return later, so it fits my schedule.
- **US3** As a business owner, I can link my business bank account (open banking) or upload statements, so I don’t have to post paperwork.
- **US4** As a business owner, I receive a clear decision (approve / decline / needs more info) quickly, so I can plan.
- **US5** As a business owner, I see the total cost and repayment schedule before I sign, so I can make an informed decision.

### 5.2 Funding & servicing

- **US6** As a business owner, I can sign the agreement electronically and get confirmation, so I have a record.
- **US7** As a business owner, I know when to expect the funds and get notified when they’re sent, so I can manage cash flow.
- **US8** As a business owner, I can log in to see my loan balance, next payment, and statements, so I stay in control.
- **US9** As a business owner, I can repay early and understand any fee or rebate, so I can optimise cost.

### 5.3 Trust & transparency

- **US10** As a business owner, I see no hidden fees in the core loan flow, so I trust the pricing.
- **US11** As a business owner, I can contact support easily and get a timely response, so I feel supported.

---

## 6. Functional requirements (MVP)

### 6.1 Application

- Capture: business name, type, sector, registration number, trading address, turnover range, and time trading.
- Capture: director/owner name, DOB, contact details, and ID (document or digital verification).
- Integrate with open banking or allow upload of bank statements for income/expenditure verification.
- Validate inputs; allow save and resume with secure link.
- Record consent for credit search, terms, and marketing (where applicable).

### 6.2 Decisioning

- Automated decision engine using policy rules and data (application, bank, credit bureau where used).
- Output: Accept / Decline / Refer; with reason codes for decline/refer (for compliance and learning).
- Referrals routed to underwriters with clear queue and SLA.
- Same-day decision for majority of straight-through applications.

### 6.3 Offer & agreement

- Generate offer document with loan amount, term, repayment schedule, total cost, and fees.
- E-signature (legally binding); store signed agreement and audit trail.
- Send copy to borrower and attach to account.

### 6.4 Disbursement & servicing

- Initiate transfer to verified business account; confirm payee against application.
- Set up direct debit (and/or card) for repayments; retry logic and communications for failed payments.
- Calculate and support early repayment; apply rebate/fee per policy.
- Borrower portal: balance, next payment, history, statements, and contact update.

### 6.5 Compliance & risk

- Affordability and suitability checks in line with regulation (e.g. CONC, responsible lending).
- Anti–money laundering (AML) and know-your-customer (KYC) checks on applicants and beneficial owners.
- Clear, fair communications (pre-contract, post-contract, arrears).
- Audit trail for decisions, disbursements, and key actions.

---

## 7. Non-functional requirements

| Area | Requirement |
|------|-------------|
| **Performance** | Application and portal pages load within 3s under normal load; decision engine responds within defined SLA. |
| **Availability** | 99.5% uptime for application and portal (excluding planned maintenance). |
| **Security** | Encryption in transit and at rest; secure authentication (e.g. 2FA where appropriate); access control and audit logs. |
| **Compliance** | FCA and data protection (UK GDPR) by design; evidence for audits. |
| **Accessibility** | WCAG 2.1 AA for customer-facing digital journeys where practicable. |
| **Mobile** | Application and portal usable on mobile and tablet (responsive or native). |

---

## 8. Assumptions & dependencies

### 8.1 Assumptions

- UK SMEs will pay a premium for speed and flexibility versus traditional banks.
- Open banking (and/or statement upload) is sufficient for affordability and verification in MVP.
- One core short-term loan product is enough for MVP; flexibility can be expanded in Phase 2/3.
- We can acquire customers at sustainable CAC via digital marketing and referrals.
- Regulatory authorisation (e.g. FCA) and capital are in place to lend as planned.

### 8.2 Dependencies

- Credit bureau and open banking integrations.
- Banking partner for disbursement and collections.
- E-signature and document generation provider.
- Identity verification provider.
- Core banking or lending platform (or build) for ledger, payments, and reporting.

---

## 9. Risks & mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Default rates above appetite | Financial, reputational | Robust policy, monitoring, and limits; stress testing. |
| Slow or unreliable decisions | Conversion, NPS | Strong automation, clear refer criteria, and ops capacity. |
| Regulatory or conduct findings | Fines, restrictions | Compliance by design, legal/review, and training. |
| Key integration failure (e.g. open banking) | Friction, drop-off | Fallback (e.g. statement upload); monitoring and SLAs. |
| Fraud | Losses, portfolio quality | ID checks, bank verification, and fraud rules. |

---

## 10. Open questions

- Exact loan size and term ranges for MVP (e.g. £5k–£150k, 1–12 months).
- Pricing model (e.g. flat fee vs interest vs blended) and positioning vs competitors.
- Whether MVP includes a soft eligibility check only or a full soft search.
- Partner strategy: accountant/broker in MVP or Phase 2.
- Roadmap timing for Phase 2 and Phase 3 relative to funding and capacity.

---

## 11. Document history

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | Feb 2025 | — | Initial PRD (personas, MVP scope, metrics, stories). |

---

*This PRD should be read alongside [Bizcap-Personas.md](Bizcap-Personas.md) for user context. It is a living document and will be updated as scope and priorities are refined.*
