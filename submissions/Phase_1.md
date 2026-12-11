
# Task 1

ADKAR table attached in the submission folder and can also be found via the following link:

https://docs.google.com/spreadsheets/d/1Ylwp11IA_JCpkaCYpzTGvyG45oemDZKnxpu-VGiD9jM/edit?usp=sharing


Practical Change Risks:

1. Reps bypass the portal and keep using spreadsheets because the old way feels faster or the portal adds work.
2. Customers can't or won't use the portal and send work back to reps.
3. People disagree on what "straightforward" and each status mean, so routing and portal wording are inconsistent.
4. Nobody owns routing, measuring or follow-through, so the change fades after launch.

Mitigation Actions:

1. Run a "race" on real cases, new way against the current workaround, before launch, and fix the portal until it is the faster option.
2. Hand every failed or disputed portal case to a rep with the customer's history, so no customer hits a dead end.
3. Write a one-page routing rule with reps, analysts and compliance that defines "straightforward" and a fixed status list, and use it as the portal's eligibility check.
4. Name an owner and book a monthly review at the start, with three agreed measures: portal completion, return-to-rep rate, and recovery against a comparison group.

# Task 2

# Phase 1 scope definition: self-service portal

As of 9 December 2026

## Included in Phase 1

Opportunity 3 in the ROI model (balance and options view plus choosing a standard plan) is rows 1 and 2. Rows 3 to 5 are the controls that make it auditable and usable for reps.

| Capability | What it does | Why it is in |
| --- | --- | --- |
| 1. Account summary | A verified customer sees their balance, what they were told and their options. | Ranks first in ROI: 3,665% base, 1,290% conservative, cash-positive in every scenario. Serves the customer job "see what I owe, what I was told and my options" (High). Targets PP1: customers call back about three times (SN-002), many don't know they can pay online (SN-017), and customers would pay more readily if they could see their options (SN-065). |
| 2. Standard payment-plan selection | The customer picks from fixed plans set by balance and term. | Carries finance's 4% recovery uplift for plan selection (FA-07, Low confidence), which is the whole cash benefit of Opportunity 3. Serves the finance job "proof savings are real" (High). Rules-based, so no judgement is needed. |
| 3. Portal actions written to the case record with a timestamp, with promise and payment kept as separate statuses | Every view, choice and hand-off is logged in the case record in plain language. | Delivers Daniel's data capture and auditing from the start. The audit trail is scattered across systems (SN-008, SN-066), a case can be "resolved" in one system and "in progress" in another (SN-015), and promises are treated like payments (SN-112, SN-126). Compliance wants measured evidence before committing (SN-043), and a single record avoids another place for data to drift (SN-062). It also supplies the pilot measures. |
| 4. Eligibility gate using existing flags | Only accounts flagged self-service candidate = Y and risk flag = N can use the portal. Everyone else stays on the phone route. | No new build: both flags are in the accounts export, and 512 of the 515 risk-flagged accounts (unique accounts) are already marked not a candidate. Keeps hardship, vulnerability and disputes with a person (SN-041, SN-054, SN-121, SN-120) and limits customer failure. |
| 5. Hand-off summary | When a customer asks to speak to someone, the rep gets a short plain note of what the customer saw, chose and where they stopped. | Reps spend more time reading notes than calling (SN-094) and will reject the portal if cases return with no context (SN-108), which answers Gareth's bypass concern. It is built from the logged actions, so it needs no extra data, and it is rated Low effort in the Opportunities sheet. |

## Excluded from Phase 1

Each exclusion is out for a reason in the evidence, and most have a clear point to revisit.

| Excluded | Why it is out | Revisit when |
| --- | --- | --- |
| Specialist and high-risk routing: automated hardship or vulnerability decisions, dispute handling, escalation and Legal referral, non-standard plans, risk-flagged accounts | These need human judgement and carry regulatory risk (SN-041, SN-054, SN-121, SN-120, SN-047), and no escalation trigger is defined today (SN-045). The one vulnerability-flag note (SN-069) comes from an unconfirmed role. These customers use the phone route. | Not planned. Only after a compliance policy exists. |
| Promise-to-pay capture | Ranks third in ROI (2,359% base, 788% conservative, cash-positive in every scenario), so the value is real. It is held back to keep Phase 1 buildable, and because promise and payment statuses (SN-112, SN-126) and the dispute path need compliance approval first. It is the first Phase 2 candidate, which responds to Gareth's request. Promises that reps record still appear as a separate status in the case record. | The pilot shows at least 15% of eligible customers use the portal (the Week 1 trigger) and statuses are agreed. |
| Online payment | ROI is 87% base but −65% conservative, and the benefit is mostly staff time, which is not cash. It adds payment handling before statuses are fixed. | Statuses are in place and pilot customers ask for it. |
| Automatic follow-up scheduling with a named owner | ROI is −25% base and negative in cash in every scenario. It needs legacy and tracker changes. Follow-up loss stays in Phase 1 (PP2, PP7, SN-040, SN-118). | The case record is trusted and reconciliation is priced. |
| Full spreadsheet reconciliation | ROI is 25% base and −77% conservative, and its £150k build cost is an estimate. Phase 1 writes only the fields the portal touches, so reps still use the spreadsheet for non-portal work (SN-111, SN-011). | A narrow version has been priced. Defer if its cost approaches the £180k Year 1 estimate. |
| Automatic reminders, the promise-kept check and a single "already contacted" history | Unticked or High effort in the Opportunities sheet, and the single history needs a deep legacy integration. Checking stays manual, which takes 28% of logged rep time (PP1). | Phase 2, alongside reconciliation. |
| Reporting dashboard and manager pipeline view | Pilot measures can be read from the timestamped case-record log, so no dashboard is needed in Phase 1. | After the pilot. |

## Assumptions that must be true

- **Finance's uplift is roughly right.** Plan selection lifts recoveries by 4% (FA-07, Low confidence). Break-even is about 0.11% extra recoveries.
- **Enough eligible customers use the portal.** About 30% is my estimate (Low confidence). The conservative scenario uses 15%.
- **The self-service flag is reliable.** It marks 77.5% of accounts as candidates, against finance's 38% straightforward share (FA-03). This is unresolved, so check it first.
- **Balances and plans are accurate and available.** A customer can have five records (SN-010), and reconciliation never matches (SN-123). The legacy system must supply balances and plans and accept timestamped entries, which IT has not confirmed.
- **The costing covers the scope.** The £85k medium-complexity figure (FA-11) is assumed to cover the whole scope. At the £180k Year 1 high-complexity estimate, break-even would still be about 0.19%.
- **Compliance and reps back it.** Compliance approves the dispute path, audit trail, plan rules and wording (SN-043). Reps accept hand-offs and the message about their role (SN-097, SN-108).

## Dependencies and constraints

- **Identity verification (a dependency, not built in Phase 1).** Reuse the bank's existing authentication if one exists, subject to a security review. The account summary cannot launch without it.
- **Compliance approval before build and launch** of the audit trail, dispute path, plan rules and wording (SN-043, SN-019).
- **Legacy data.** The database was built for a tenth of today's volume (SN-022), a customer can have five records (SN-010), and it does not sync with the email tracker (SN-011). Test balance accuracy on a sample before launch.
- **Agreed statuses and a one-page routing rule before build** (SN-085, SN-107, SN-122, SN-039, SN-079).
- **Open decision:** whether reps see portal events through a narrow feed into the spreadsheet, pending an IT price. Without it, they see them in the case record and hand-off summary.
- **Owners and pilot.** Gareth Evans and Priya Nair own rollout, training and adoption. Finance oversees the numbers, compliance exposure and measurable value. A pilot with a comparison group (about eight weeks proposed in Week 1) measures portal completion, return-to-rep rate and recovery.

## Why this scope is credible

Phase 1 is built around Opportunity 3, the top-ranked opportunity. It costs £102k in Year 1, returns a base cash benefit of £3.74m with payback in 0.3 months, and still returns 1,290% (£1.78m in cash) in the conservative scenario, breaking even at about 0.11% extra recoveries. The timestamped writes and separate statuses are the part of Opportunity 4 (second, for dependency) that the portal needs, without the full reconciliation that loses money in the conservative case. Promise to pay (third) is deferred, not dismissed. The value rests on finance's Low-confidence 4% uplift, so the pilot with a comparison group is the test.

It is buildable at medium complexity on data that already exists, and it leaves out the deepest legacy integration and all high-risk routing. It answers the main change risks: the eligibility gate and unchanged phone route limit customer failure, the hand-off summary and single case record limit bypass, agreed statuses address disagreement over definitions, and named owners with pilot measures address follow-through. Reps still use the spreadsheet for work the portal does not touch, and follow-up loss and repeat checking remain for Phase 2.

## Evidence used

- ROI model: Opportunities and Scenarios tabs.
- Opportunities sheet: pain points PP1 to PP7, the jobs to be done, and the step assessment.
- Stakeholder interviews: 126 notes, cited by note ID (SN-###).
- Accounts export: 3,214 unique sample accounts, including the self-service and risk flags.
- Recovery activity tracker: a 66-day window of rep activity.
- Finance assumptions: FA-03, FA-07 and FA-11.
- ADKAR assessment for the five stakeholder groups.

# Task 3

| Deliverable | Expected completion | Time estimate and potential blockers | Justifications required |
|---|---|---|---|
| **To-Be workflow** | **Tue, 16:00** (Tue 09:00 to 16:00) | About 6 hrs, including re-reading the As-Is and Phase 1 scope. The main blocker is that identity verification is outside our control, so it is drawn as an assumed step. | Each changed step maps to the pain point it removes. Steps that stay manual need a reason. |
| **Jira backlog** | **Wed, 12:00** (Tue 16:00 to Wed 12:00) | About 5 hrs, and it can't start properly until the To-Be is done. The blockers are an unclear format (live Jira or export) and no dev team to size stories. | Every story traces to a pain point, JTBD and ROI opportunity. Priorities must match the ROI ranking and scope exclusions. |
| **Annotated prototype** | **Thu, 12:00** (Wed 12:00 to Thu 12:00) | About 8 hrs, the heaviest item, with 2 to 3 hrs going on the failure and hand-off states. The blockers are choosing the tool early and keeping annotations in step with the backlog. | Each annotation cites its story ID, pain point or ADKAR risk. Deliberate omissions, such as promise-to-pay, get one line of reasoning. |
| **Executive deck and speaker notes** | **Fri, 09:00** (Thu 12:00 to Fri 09:00) | About 5.5 hrs, and it needs the other three finished first. The blocker is presenting weak assumptions (30% uptake, 4% uplift) honestly in one clear message. | Value and ROI are shown as ranges with weak assumptions labelled. Every claim needs a source, plus a clear case for the scope and exclusions. |
| **Recording** | **Fri, 11:00** (Fri 09:00 to 11:00) | About 2 hrs, with one dry run and time for retakes. The blockers are the unknown tool or length limit, and any earlier slippage landing here. | The talk track must match the speaker notes. Keep it to the key decisions, ideally under 10 minutes. |
| **Buffer and final check** | **Fri, 12:00** | 1 hr to cross-check figures, IDs and terms across all four deliverables, then submit. | The same scope, figures and terms must appear in every deliverable. |
