# Business Process Analysis
### Atelier NéoBâti — Current-State Operational Workflow

**Role:** Business Analyst & Discovery Specialist
**Sources:** NEOBATI Case Study (`neobati.md`), Business Discovery Report (`Business_Discovery_Report.md`)

---

## 1. Purpose

Business Discovery explained what is wrong with Atelier NéoBâti's operations and why it matters financially. This document maps how work currently moves — activities, handoffs, and decisions — from quote to invoice, structured for direct reuse in System Analysis.

Where the case study is silent on a step, that gap is marked, not filled.

---

## 2. Process Scope

**Starts:** quote preparation — the earliest activity the case study names directly ("devis... sous Excel"). What precedes it (client intake) isn't described; see Open Questions.

**Ends:** invoice collection — the last activity named directly, tied to cash-flow risk through unpaid-invoice follow-up. Formal chantier closeout isn't described and is out of scope.

---

## 3. Process Overview

Work splits along an office/field line. The office side — direction, the assistant to direction, and the chargé d'affaires — prepares quotes, sets scheduling, tracks invoicing, and handles client follow-up. The field side — artisans, and chefs de chantier where that role applies — executes the work and reports progress back. Each function sits in its own single-purpose channel (Excel, Calendar, SMS, email); nothing in the case study describes these channels connecting automatically.

The case study confirms that these activities happen and, in most cases, who is responsible, but rarely describes the mechanics of a handoff — how a status update actually reaches the office, for instance. Those gaps are marked explicitly in the sections below (see Operational Handoffs and Process Breakdown) rather than filled with a plausible mechanism.

---

## 4. End-to-End Workflow

```text
The documented workflow begins with quote preparation.
Activities before this point are not described in the case study.

Quote Prepared
Owner: Chargé d'affaires
Tool: Excel

        │
        ▼

Planning Created
Tool: Google Calendar

        │
        ▼

Planning Communicated

⚠ Often received at the last minute
— see Operational Pain Points

        │
        ▼

Site Work Executed
Actor: Artisans

        │
        ▼

Progress Reported
Actor: Artisans

⚠ Duplicated progress reporting
— see Operational Pain Points

        │
        ▼

Office Reconciliation
Actors: Direction & administrative staff

⚠ No reliable real-time visibility
— see Operational Pain Points

        │
        ▼

Invoice Issued
Tool: Excel

        │
        ▼

Client Follow-up

⚠ Follow-up is not systematic
— see Operational Pain Points

        │
        ▼

Margin Calculated
Owner: Chargé d'affaires

⚠ Difficult to calculate
— see Operational Pain Points
```

This is a sequence, not a specification — detailed actors, gaps, and reasoning live in the sections below, not repeated here.

---

## 5. Process Breakdown

| Process | Trigger | Actor | Action | Output | Next Step |
|---|---|---|---|---|---|
| Quote preparation | Chantier opportunity exists (intake not described) | Chargé d'affaires (stated role) | Prepares a devis in Excel | Quote record in Excel | Scheduling, once confirmed (confirmation step not described) |
| Scheduling | Chantier confirmed | Office side (not named; inferred — artisans receive rather than create plannings) | Records/updates planning in Google Calendar | Planning entry in Calendar | Planning delivery |
| Planning delivery | Planning exists in Calendar | Not stated | Planning communicated to artisans | Artisans hold a planning, often late | Site execution |
| Site execution & progress reporting | Artisans hold a planning | Artisans (and, where applicable, chefs de chantier — role unresolved, see Business Discovery Report) | Execute work; self-report progress; send site photos by SMS | Progress held informally by field staff; photos sent by SMS | Office-side reconciliation |
| Office-side reconciliation | Progress and planning information exists across channels | Direction / administrative staff | Attempt to assemble a current picture of each chantier (mechanism not described) | Unreliable, non-real-time status view | Steering decisions by direction |
| Invoicing | Work is billable (milestone not defined) | Chargé d'affaires / office side (inferred) | Issues invoices, tracked in Excel | Invoice records, some paid, some outstanding | Client follow-up on unpaid amounts |
| Client follow-up | Quote pending or invoice unpaid | Not stated who sends these | Sends an individual, one-off email | Inconsistent follow-up record | None described — case study states this is not systematic |
| Margin calculation | Linked to invoicing (exact trigger not described) | Chargé d'affaires (inferred) | Calculates chantier margin from Excel data | Margin figure, described as difficult to produce | None described |

Cells marked "not stated" or "not described" are gaps in the case study, left visible rather than filled.

---

## 6. Operational Handoffs

Where information passes between people or functions, and what the case study does and doesn't confirm about it.

| From | To | Information | Channel | Evidence Gap |
|---|---|---|---|---|
| Office (creator not named) | Artisans | Chantier planning | Google Calendar → field (delivery method not stated) | Planning owner and delivery method not stated |
| Artisans | Office | Progress status | Not stated | Self-reporting confirmed; channel not specified |
| Artisans | Office | Site photos | SMS | — |
| Chargé d'affaires | Client | Quote (devis) | Not stated | Devis existence confirmed; delivery channel not stated |
| Office (sender not named) | Client | Follow-up on pending quote / unpaid invoice | Individual email | No defined trigger, schedule, or owner |

Handoffs before quote preparation (e.g., client request reaching the chargé d'affaires) fall outside Process Scope and are carried in Open Questions instead of listed here.

---

## 7. Operational Events

Discrete events that move a chantier forward, as directly supported by the case study.

| Event | Trigger | Produced Information | Evidence |
|---|---|---|---|
| Quote prepared | Chantier opportunity (intake not described) | Devis record in Excel | "devis... sous Excel"; role — chargé d'affaires |
| Planning created/updated | Chantier confirmed (confirmation step not described) | Planning entry in Google Calendar | "plannings dans Google Calendar" |
| Planning communicated | Planning exists | Artisans hold a planning, often late | "les artisans reçoivent des plannings souvent au dernier moment" |
| Progress reported | Artisans working on site | Progress status, held informally | "doivent transmettre eux-mêmes les informations d'avancement" |
| Site photo sent | Site activity occurs | Photo shared by SMS | "photos de chantier envoyées par SMS" |
| Chantier status reconciled | Multiple channels hold updated info (no defined trigger) | Assembled, unreliable status view | "la direction et l'administratif disposent rarement de données fiables en temps réel" |
| Invoice issued | Work becomes billable (milestone not defined) | Invoice record in Excel | "factures sous Excel" |
| Follow-up sent | Quote pending or invoice unpaid (no defined schedule) | Individual email to client | "les relances clients ne sont pas systématiques" |
| Margin calculated | Linked to invoicing (exact point not stated) | Margin figure, described as difficult to produce | "Les marges par projet sont difficiles à calculer"; role — chargé d'affaires |

---

## 8. Operational Pain Points

- **Late planning delivery** — at the office→artisans handoff (see Operational Handoffs). Cause not stated; consequence: reduced field lead time, which the case study links to duplication and delay.
- **Manual progress duplication** — at the artisans→office handoff. Happens because no shared reporting channel exists; consequence: the same status likely gets communicated more than once.
- **Unreliable direction visibility** — at the chantier-status-reconciled event (see Operational Events). Mechanism not described; consequence: steering decisions rely on information that may already be outdated.
- **Margin calculation difficulty** — at the margin-calculated event. Cause not stated (data completeness vs. structure is unclear); consequence: the chargé d'affaires cannot readily state a chantier's financial performance.
- **Non-systematic follow-up** — at the follow-up-sent event. No defined trigger or owner; consequence: outstanding quotes and unpaid invoices depend on someone remembering to act, which the case study connects to cash-flow fragility.

---

## 9. Information Flow

**Commercial information (quotes, pricing)**
Origin: chargé d'affaires, in Excel · Users: chargé d'affaires (direction's use not confirmed) · Ownership change: not described · Fragmentation: kept separate from scheduling and field data.

**Scheduling information (planning)**
Origin: office side (creator not named), Google Calendar · Users: artisans, office · Ownership change: office → field, delivery method not stated · Fragmentation: not linked to progress or financial data.

**Field information (progress, photos)**
Origin: artisans, on site · Users: office/direction (attempted) · Ownership change: field → office; only the photo channel (SMS) is named · Fragmentation: no defined channel for progress status itself.

**Client communication (follow-ups)**
Origin: office, individual emails · Users: client · Ownership change: office → client · Fragmentation: no defined trigger or schedule; not systematic.

None of these four flows is described as feeding another automatically. Where they need to connect, the case study implies manual bridging rather than a shared channel — see Operational Handoffs for the specific points where that bridging happens.

---

## 10. Decision Points

| Decision | Decider | Information Used | Possible Outcomes | Gap |
|---|---|---|---|---|
| Quote pricing and margin | Chargé d'affaires (stated role) | Cost/technical data feeding the devis (not itemized) | Quote issued to client | No review or approval step described before a quote goes out |
| Chantier steering | Direction | Assembled planning + field information — described as unreliable, not real-time | Not described | Case study states data availability, not what steering decisions follow |

Client follow-up is not listed as a decision point: the case study describes it as *not* systematic rather than as something someone decides — there is no stated trigger or criterion for when a follow-up goes out.

---

## 11. Exceptions

The case study does not describe how the business currently handles exceptions — a late chantier, a budget overrun, a deposit not received. These appear only in its list of desired future capabilities, framed as conditions to detect. I read that as indirect confirmation that no such detection exists today, but this is an inference, not a stated fact. No other exception is described or strongly implied.

---

## 12. Process Observations

- **Duplicated work** — at the artisans→office progress handoff (see Operational Handoffs).
- **Manual coordination** — the default mode across every handoff; no shared channel exists anywhere in the workflow.
- **Information bottleneck** — the chargé d'affaires is the only role tied to both quote and margin data.
- **Waiting points** — artisans wait on late plannings; the office waits on field updates with no defined channel.
- **Communication dependency** — client follow-up depends on someone remembering to act, not on a defined schedule.

These describe current patterns only. No change is proposed here.

---

## 13. Open Questions

1. How does a client request reach the point of quote preparation?
2. Who builds and updates the Calendar planning for a chantier?
3. What channel do artisans use to self-report progress, if not SMS (reserved for photos)?
4. How does the office currently attempt to reconcile information across channels — a recurring check-in, or ad hoc?
5. At what point in the chantier lifecycle is margin calculation actually attempted?
6. Is there any current step, however informal, for closing out a completed chantier?
7. Is there any current, even informal, way the business notices a chantier is late or over budget?

---

## 14. Process Handoff

**Well understood:** quote preparation and invoicing — both anchored in Excel, both tied to a named role (chargé d'affaires), and both described consistently across the case study.

**Uncertain:** scheduling ownership, the mechanism for field progress reporting, and how office-side reconciliation actually happens — each confirmed only as an outcome, not as a described activity. The unresolved "chefs de chantier" vs. "artisans" distinction (Business Discovery Report) also affects how the field side should be read.

**Most critical handoffs:** office→artisans (planning) and artisans→office (progress) — see Operational Handoffs. Both sit at the center of the field/office split and carry the pain points with the most direct textual support.

**Events System Analysis should examine first:** *Planning communicated*, *Progress reported*, and *Chantier status reconciled* — these three events sit closest to the workflow's least-documented mechanics and its most concrete pain. *Margin calculated* is a close second, given its dependency on the same under-specified Excel data as quoting and invoicing.

---

*This report closes Business Process Analysis for Atelier NéoBâti. The next phase — System Analysis — builds on the current-state workflow above.*
