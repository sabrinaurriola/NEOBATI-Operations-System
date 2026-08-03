# Solution Design
### Atelier NéoBâti — Conceptual Solution

**Sources:** NEOBATI Case Study (`neobati.md`), Business Discovery Report (`Business_Discovery_Report.md`), Business Process Analysis (`Business_Process_Analysis.md`)

---

## 1. Purpose

Business Discovery explained the business problem. Business Process Analysis mapped how work currently happens. This document is the bridge between those findings and the technical build: it defines what the solution needs to be capable of, and why, before any Airtable table, Make scenario, or AI prompt gets designed.

---

## 2. Design Goals

These goals shaped every capability decision below.

- Create a single operational source of truth across quoting, planning, progress, and invoicing.
- Remove duplicated manual reporting between the field and the office.
- Give direction reliable, current visibility into every chantier without depending on reaching field staff directly.
- Make client follow-up systematic instead of dependent on memory.
- Keep the solution simple enough for a nine-person team to run without ongoing specialist support.

---

## 3. System Capabilities

Each capability below traces to a specific business need or pain point already established in Business Discovery or Business Process Analysis. I did not add a capability the business hasn't already surfaced a need for.

### Centralized Chantier Information

**Why**
Business Discovery's root problem is the absence of a single, shared source of information; every handoff in Business Process Analysis depends on someone bridging that gap manually. This capability targets the root cause directly — a shared place for every activity to read from and write to, not a new activity.

The solution must be able to:
- Represent each chantier as a single reference point that its quote, planning, progress, and invoicing information all relate back to.
- Let direction and administrative staff view a chantier's current status without contacting field staff directly.
- Preserve the distinct ownership of each information type — quotes and margins with the chargé d'affaires, progress with field staff — rather than merging responsibilities.

**Out of Scope**
How this information gets structured (tables, fields, relationships) — deferred to Data Model Blueprint.

**Open Questions**
The unresolved "chefs de chantier" vs. "artisans" distinction (Business Discovery Report, Stakeholder Analysis) needs resolving before access rules for this shared record can be defined.

---

### Field Progress Capture

**Why**
Business Process Analysis identifies manual, duplicated progress reporting at the artisans→office handoff, with no defined channel back to the office beyond site photos. This capability replaces re-entry with capture at the source.

The solution must be able to:
- Let artisans report progress once, from the field, without re-entering the same information through a separate channel.
- Attach site photos to the relevant chantier at the point of capture.
- Make reported progress visible to the office without a separate reconciliation step.

**Out of Scope**
Field data-entry form design and the specific fields captured — deferred to later phases.

**Open Questions**
The case study doesn't specify what progress data artisans currently transmit beyond "advancement" — it names chefs de chantier as the group to co-design field tools with, and that consultation should define this capability's content, not this document.

---

### Planning Visibility for the Field

**Why**
Late planning delivery is a confirmed pain point in Business Process Analysis, tied to the office→artisans handoff. This is the lowest-priority need in Business Discovery, but it's still a named, confirmed problem.

The solution must be able to:
- Give artisans access to their chantier planning as soon as it's set, rather than only close to execution.
- Reflect planning changes without depending on a manual re-communication step.

**Out of Scope**
Scheduling logic and calendar structure — deferred to later phases.

---

### Financial Tracking & Margin Visibility

**Why**
Business Discovery ranks reliable margin computation as a high-priority need. Business Process Analysis ties the difficulty directly to the chargé d'affaires' reliance on scattered Excel data at the margin-calculated step.

The solution must be able to:
- Track costs and invoiced amounts against each chantier as they're recorded, not only at closeout.
- Let the chargé d'affaires state a chantier's margin without manually recalculating it from separate records.
- Apply the same margin logic to every chantier, so figures are comparable across the business.

**Out of Scope**
The specific calculation logic and underlying data structure — deferred to Data Model Blueprint.

---

### Systematic Client Follow-up

**Why**
This is Business Discovery's highest-priority need, tied directly to cash-flow risk. Business Process Analysis confirms the current process has no defined trigger, schedule, or owner for a follow-up.

The solution must be able to:
- Identify, on a repeatable basis, which quotes are pending and which invoices are unpaid.
- Trigger a follow-up on a defined schedule rather than depending on someone remembering.
- Record when a follow-up was sent, so reminders don't overlap or get missed.

**Out of Scope**
Follow-up wording (see Why AI?), exact cadence, and channel — deferred to later phases.

---

### Exception Detection & Alerts

**Why**
Business Process Analysis found no current mechanism for detecting a late chantier, a budget overrun, or a missing deposit — only confirmed gaps. Direction can't steer chantiers proactively (Business Discovery, Problem 3) without these conditions surfacing as they happen.

The solution must be able to:
- Flag when a chantier falls behind schedule, exceeds its quoted budget, or is missing an expected deposit.
- Surface these conditions to the relevant person without requiring a manual check.

**Out of Scope**
The trigger logic and thresholds that define "late" or "over budget" — deferred to later phases.

**Open Questions**
The business hasn't defined what counts as "late" or "over budget" (Business Discovery Report, Unknowns Register) — this needs validation with the business directly, not an assumption made here.

---

## 4. Future Workflow (TO-BE)

The step sequence mirrors the current-state workflow in Business Process Analysis — only the outcome at each marked step changes.

```text
Quote Prepared

        │
        ▼

Planning Set

        │
        ▼

Planning Visible to the Field
✓ Available as soon as it's set — see Planning Visibility for the Field

        │
        ▼

Site Work Executed

        │
        ▼

Progress Captured at the Source
✓ Reported once, from the field — see Field Progress Capture

        │
        ▼

Status Available to the Office
✓ Reflects the shared chantier record — see Centralized Chantier Information

        │
        ▼

Exceptions Flagged
✓ Delay, budget, or deposit gaps surfaced without a manual check — see Exception Detection & Alerts

        │
        ▼

Invoice Issued

        │
        ▼

Follow-up Sent on a Defined Schedule
✓ No longer dependent on memory — see Systematic Client Follow-up

        │
        ▼

Margin Visible Without Manual Recalculation
✓ See Financial Tracking & Margin Visibility
```

---

## 5. Solution Architecture

```text
Human Users
(Direction · Admin · Chargé d'affaires · Field staff)
— Make business decisions; enter and validate information at the source

        │
        ▼

Airtable
— Holds the shared chantier record: the single source of truth every other component reads from and writes to

        │
        ▼

Make
— Reacts to changes in that record and moves information to the person who needs it: notifications, follow-ups, exception alerts

        │
        ▼

AI
— Drafts natural-language output only where the task can't be reduced to a fixed rule
```

Each component owns exactly one kind of responsibility: Airtable owns data, Make owns movement and reaction, AI owns language generation, people own judgment and decisions the solution doesn't make for them. This shows where each responsibility sits, not the order in which the software runs — execution sequencing belongs to Make scenario design, a later phase.

---

## 6. Why AI?

AI is proposed only for the three use cases below. Every other capability in this document — exception detection, margin calculation, follow-up scheduling — is handled by deterministic rules, because each has a fixed, auditable definition that doesn't benefit from generative uncertainty.

### Site Visit Note Summarization

**Problem**
Field notes and exchanges are unstructured free text; the office needs a readable summary without reading every raw note.

**Why AI?**
Summarizing free-form natural language is a task generative models handle well and rule-based parsing doesn't.

**Why deterministic logic is insufficient**
A fixed parser would need to anticipate every phrasing an artisan might use — not realistic for open text.

**Human review**
The generated summary should stay reviewable and editable by the person who reads it before it's treated as the record of the visit.

### Client Follow-up Message Drafting

**Problem**
The case study asks for follow-up messages that are coherent and consistent across clients and situations.

**Why AI?**
This need splits in two: deciding who gets a follow-up and when (a fixed, auditable fact — see Systematic Client Follow-up), and deciding what the message says. AI is scoped to the second part only. Personalizing tone and content across varied clients and payment situations suits natural-language generation better than a fixed template covering every case.

**Why deterministic logic is insufficient**
A single template can't cover every client and payment situation without turning generic or multiplying into dozens of variants. Keeping the who/when decision deterministic also matters here: if AI owned that decision too, an unreliable follow-up — the exact problem this capability exists to fix — could return through a different door.

**Human review**
These messages represent the business to a paying client; a person should be able to review a message before it sends, at least until the pattern is proven.

### Follow-up Point Suggestions for Reports

**Problem**
The case study asks for suggested follow-up points drawn from field notes to include in reports.

**Why AI?**
Deciding what's worth tracking from raw, unstructured field input is a judgment-adjacent language task, not a fixed calculation.

**Why deterministic logic is insufficient**
What counts as worth following up on varies by chantier and context — a fixed keyword rule would miss most of it.

**Human review**
The case study itself frames this as a suggestion, not a decision — the person compiling the report chooses what to keep.

---

## Closing Paragraph

This conceptual design establishes the foundation for the next phase, where the operational data model will be defined and later implemented.
