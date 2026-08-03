# Business Discovery Report
### Atelier NéoBâti — Business Discovery

**Role:** Business Analyst & Discovery Specialist
**Sources:** NEOBATI Case Study (`neobati.md`), NEOBATI Certification Dossier (`Dossier écrit - modèle NéoBâti.md`)

---

## 1. Executive Summary

Atelier NéoBâti is a 9-person renovation company in Nantes. Its daily operations run across four disconnected tools: Excel, Google Calendar, SMS, and email. The case study links this fragmentation directly to lost time, missed follow-ups, poor real-time visibility for management, difficulty calculating project margins, and inconsistent client payment reminders that weaken cash flow.

This report documents what I know, what I inferred, what I assumed, and what I still don't know about the business. I stopped before proposing any entity, automation, or system design — that work belongs to a later stage.

I framed the underlying business objective this way: move Atelier NéoBâti from an ad hoc, fragmented way of working toward standardized, scalable, and reliable job-site management. Better operational visibility, systematic client follow-up, and stronger financial control are the outcomes this initiative should serve — regardless of which tools eventually deliver them.

Two things need attention before the next phase. First, the case study already names a specific technology direction before business needs could be validated independently — I treated this as a risk to the project's own reasoning rather than a confirmed fit, documented in the Project Risks section. Second, the role "chefs de chantier" appears in the stakeholder interactions but cannot be reconciled with the documented 9-person headcount. I left this open rather than guessing — see the Stakeholder Analysis and the Unknowns Register.

---

## 2. Business Context

The case study describes Atelier NéoBâti as active in residential and small-business renovation in Nantes — apartment renovation, office fit-out, and second-œuvre work. The company has grown organically since 2015 around artisanal, personalized service. Its administrative side hasn't kept pace: quotes and invoices live in Excel, scheduling sits in Google Calendar, site photos travel by SMS, and client follow-ups happen through one-off emails.

The case study presents this tooling gap right after describing an already-differentiated, artisanal service — not alongside any complaint about service quality. That raised a question: is this a growth-stage problem, where good service has outgrown its own admin, or a quality problem in disguise? I read it as a growth-stage problem, because nothing in the source ties the tooling gap to client dissatisfaction or lost work — only to internal time loss and visibility. On that basis, I expect the intervention to be judged on operational reliability and time saved, not on repositioning the company in its market.

---

## 3. Company Profile

The case study lays out the company's structure directly:

| Attribute | Detail |
|---|---|
| Legal name | Atelier NéoBâti |
| Status | TPE (very small enterprise) — renovation and interior fit-out |
| Founder & Director | Paul Durieux |
| Founded | 2015 |
| Founder background | Former compagnon menuisier (carpenter) |
| Core activities | Custom carpentry, painting/finishing, light electrical work, multi-trade coordination |
| Positioning | Artisanal quality, proximity, personalized client follow-up |
| Competitors | IZI by EDF (national turnkey renovation network), TravauxLib (artisan/client matching platform), local independent artisans |
| Headcount | 9 permanent staff: 1 director, 1 assistant to direction, 1 chargé d'affaires, 3 pairs ("binômes") of artisans |

I could not confirm whether this headcount is current or a stable baseline. The document gives no hiring trend, turnover, or seasonal-staffing detail, so I left it as an open question rather than assume stability.

---

## 4. Stakeholder Analysis

Here is how each stakeholder's role, objectives, and dependencies come together, based on the case study's description of the team and the interactions expected of the freelance consultant:

| Stakeholder | Responsibilities | Objectives | Concerns | Dependencies |
|---|---|---|---|---|
| **Paul Durieux** — Founder/Director | Business owner and project sponsor for the automation initiative | Modernize and make the organization more reliable to support growth | Lack of real-time, reliable data to steer job sites; difficulty calculating margins; treasury fragility — the case study attributes these directly to "la direction" | Depends on the chargé d'affaires for quote/margin data, and on field staff for site progress data |
| **Zineb Durieux** — Assistant to Direction | Named as a direct interaction point for the freelance consultant; I found no detail on her specific administrative tasks | Not stated | Not stated | Likely coordinates between direction and administrative/client-facing tasks — though this is a guess from the role title alone, since duties aren't described |
| **Chargé d'affaires** | Handles technical aspects, quotes, and margins | Accurate, timely margin and quote tracking, which I derived from the stated role scope | Not stated | Needs field progress data to keep quotes/margins current; is a named consultation point for automation design |
| **Chefs de chantier** (site leads) | Named as a stakeholder group to co-design field-adapted interfaces — notably **not** the group the case study credits with the late-planning/self-reporting problem, which is attributed to "les artisans" generally | Usable, field-adapted tools | Working from plannings received late; manual, duplicated progress reporting — inferred from the artisans' pain point, since the source doesn't state it for this title specifically | Depends on office for timely planning; office depends on them for progress updates |
| **Artisans (3 binômes / 6 people)** | Execute trade work on site; receive plannings; self-report progress, which the source says creates duplication and delay | Not stated | Late-arriving plannings; manual reporting burden | Reliant on office scheduling; office reliant on their field reporting |

**An inconsistency worth flagging:** the case study uses "artisans" and "chefs de chantier" in two separate passages to describe field-side roles. That raised a question: are these the same people, an informal lead inside each binôme, or a role outside the documented headcount? I considered merging them into a single role, since the documentation never contrasts the two directly. I decided against it, because nothing in the source explicitly supports that interpretation either — merging them would have been as much of a guess as keeping them separate. I carried this forward as an open question instead of resolving it by assumption. See the Unknowns Register.

---

## 5. Confirmed Business Problems

The case study's own account of the current situation — "Contexte du projet" — names five problems directly:

| # | Problem | What the case study says | Business impact |
|---|---|---|---|
| 1 | Tooling is fragmented across Excel (quotes/invoices), Google Calendar (planning), SMS (site photos), and isolated emails (client follow-up) | "L'organisation repose... sur une multitude d'outils dispersés" | Time loss, missed items, poor visibility |
| 2 | Field staff receive plannings late and must self-report progress | "les artisans reçoivent des plannings souvent au dernier moment et doivent transmettre eux-mêmes les informations d'avancement" | Duplicated effort and delays |
| 3 | Direction and admin rarely have reliable real-time data to steer job sites | "la direction et l'administratif disposent rarement de données fiables en temps réel pour piloter les chantiers" | Reduced ability to manage active projects proactively |
| 4 | Per-project margins are difficult to calculate | "Les marges par projet sont difficiles à calculer" | Reduced financial visibility per job |
| 5 | Client payment/quote follow-ups are not systematic | "les relances clients ne sont pas systématiques, ce qui fragilise la trésorerie" | Cash flow fragility |

I did not find any other business problem confirmed in the documentation. Things like trade-work quality, client satisfaction, or competitive pressure might matter too, but nothing in the source supports treating them as confirmed problems, so I left them out.

---

## 6. Root Problem Analysis

My objective here is to find the problem that explains the five confirmed problems above. I did not add any new problem — I only organized the existing evidence into a cause-and-effect chain.

**Root problem**

The case study describes four disconnected information channels — Excel, Calendar, SMS, email — each covering a different part of the business, with quotes/invoices, scheduling, site progress, and client communication split across them.

That raised a question: is the problem the tools themselves, or the absence of any shared source of truth across them?

I treated the absence of a single, reliable, shared source of information as the root problem, because it explains all five confirmed problems above without introducing any additional assumption. This is an inference on my part — the case study never states it directly; I reached it by tracing the five problems back to a common cause.

↓

**Operational consequences** — stated directly in the case study:
- Field staff receive plannings late and must self-report progress manually
- Direction and administrative staff rarely have reliable, real-time data to steer active job sites

↓

**Business consequences** — following from those:
- Duplication of effort and coordination overhead between field and office, since progress information gets re-entered manually instead of flowing from a shared source
- Reduced ability to steer active job sites proactively, since direction only sees status intermittently

↓

**Financial consequences:**
- Per-project margins are difficult to calculate
- Client follow-ups for quotes and unpaid invoices are not systematic, weakening cash flow
- Taken together, profitability is both unmeasured and under-collected at the same time — a connection I drew myself, since the case study states the two facts separately but never combines them

---

## 7. Business Impact Analysis

Building on the five confirmed problems, here is how I read their combined weight on the business:

- Time and focus loss (Problem 1) shows up everywhere. Admin staff, direction, and field teams each lose time reconciling the same data across four channels. No single channel is the bottleneck — the fragmentation itself is.
- The field-office information gap (Problems 2 and 3) is one issue seen from two ends. Information doesn't flow reliably either way: planning doesn't reach the field on time, and progress doesn't reach the office on time. That's why duplication happens on the field side and blind steering happens on the office side, at the same time.
- Problems 4 and 5 both describe financial pain, but from different angles: one is about not knowing the numbers, the other about not collecting the money. That raised a question: are these two separate issues, or one compounding risk? I read them together as a single compounding financial risk — profitability that is both unmeasured and under-collected — because an unreliable margin figure and an inconsistent follow-up process reinforce each other rather than acting independently.
- One caveat: the case study states these as facts about current pain, but it doesn't quantify severity — no average delay, no € figure, no count of missed follow-ups. I left severity as an unknown, documented in the Unknowns Register, rather than assume it matches the strength of the wording.

---

## 8. Business Needs

Each of these needs comes directly from a confirmed problem above — never from a particular technology.

The case study doesn't prioritize the business needs it implies. To avoid making an arbitrary call later, I used two criteria instead: how directly a need connects to the financial risks above (cash flow, margin visibility), and how many stakeholders it affects across office and field. This prioritization is only meant to guide the next phase — it isn't a committed roadmap.

| Need | Derived from | Priority |
|---|---|---|
| A systematic, repeatable client follow-up mechanism for quotes and unpaid invoices | Problem 5 | **High** — the most acute risk, and the case study states the cash-flow impact directly |
| A way to reliably compute and monitor per-project margin | Problem 4 | **High** — a direct gap in financial control |
| A single, reliable source of job-site information accessible to direction and admin | Problems 1, 3 | **Medium** — underlies the other needs, but less immediately acute than cash flow |
| A field-to-office information flow that does not depend on manual, duplicated re-entry | Problem 2 | **Medium** — an efficiency need, linked to the financial risk only indirectly |
| Improved advance-notice for field teams on scheduling | Problem 2 | **Low** — narrower in scope than the financial risks above |

These describe what the business needs to be able to do. They are not solution requirements, and they don't depend on any particular tool.

---

## 9. Business Objectives

### Client Requested Objectives

The case study states these objectives directly, in the section describing my mission:
- Centralize all job-site-related data (clients, quotes, planning, progress, invoicing)
- Standardize step/milestone tracking across a job site
- Automate internal notifications and client follow-ups
- Provide clear dashboards for direction
- Improve client communication through consistent, coherent messaging

These objectives are already phrased as solutions — centralize, automate, dashboard — rather than as business outcomes. That raised a question: should I rewrite them into pure business language, or leave them as stated? I left them as stated, because they are a direct quote from the client brief, not my own analysis — rewriting them would blur what the client said from what I inferred. Instead, I logged the risk this creates in the Project Risks section, where it belongs to how the next stage validates fit.

### Underlying Business Objectives

The objectives below aren't stated anywhere in the case study — I derived them from the confirmed problems and needs already covered above, without adding anything beyond what those sections support.

| Underlying Objective | Derived from |
|---|---|
| Improve operational visibility for direction and admin over job-site status | Problems 1, 3 / Need: single reliable source (Business Needs) |
| Reduce manual, duplicated coordination between field and office | Problem 2 / Need: field-to-office flow (Business Needs) |
| Improve financial control through reliable margin calculation | Problem 4 / Need: reliable margin computation (Business Needs) |
| Strengthen cash flow through systematic client follow-up | Problem 5 / Need: systematic follow-up mechanism (Business Needs) |

---

## 10. Current Tools and Information Channels

The case study names four channels currently in use, each covering a different function:

| Function | Current Tool/Channel |
|---|---|
| Quotes and invoices | Excel |
| Scheduling / planning | Google Calendar |
| Site photos | SMS |
| Client follow-up/reminders | Individual, isolated emails |

The case study doesn't mention any CRM, accounting software, or project management tool in current use. It also doesn't say how these four channels get reconciled today — whether someone copies data between Excel and Calendar by hand, for example. I couldn't confirm this, so I carried it into the Unknowns Register as a question relevant to any future migration.

---

## 11. Constraints

### Business Constraints
- The case study describes Atelier NéoBâti as a TPE and states that any solution must respect "contraintes de simplicité et d'accessibilité propres à une TPE." I read simplicity and accessibility as required constraints here, not preferences.
- With only 9 people on staff, there's limited capacity for extensive training or added process overhead.
- Field roles need something usable on site, in a mobile context. The brief mentions a "mobile-friendly" field interface later on — I'm not treating that as a Stage 1 requirement, only noting it here as a constraint on how any future solution needs to work.

### Certification Constraints

The certification dossier adds a separate set of constraints — these apply to the written deliverable itself, not to the client's business or the solution:
- Final deliverable is a written dossier, maximum 15 pages total (cover, instructions, competency annex, screenshots, diagrams, tables all included) — roughly 10 pages of authored content.
- Must be submitted as PDF via the soutenance booking form at least 4 days (J-4) before the defense date.
- Submission is contingent on 100% course completion on learning.cube.fr, also by J-4.
- No URLs permitted inside the dossier.
- Content is organized around 4 fixed questions mapped to competencies C15–C19, each capped at 2 visuals.

I'm keeping these separate from the business constraints above deliberately, so they don't get blended into business requirements.

---

## 12. Business Risks

These are risks to Atelier NéoBâti itself — separate from how I ran this discovery.

| Risk | Why it matters |
|---|---|
| Durable use of any future solution across a small 9-person team, including field staff, isn't guaranteed by default | The brief itself frames adoption as something that has to be "assured" — "assurer une adoption fluide et durable" — which suggests it isn't automatic |
| The existing Excel/Calendar/SMS/email data has unknown volume and condition | This could affect any future reporting continuity or migration, regardless of which tool is chosen, as noted in Current Tools and Information Channels above |

---

## 13. Project Risks

These are risks to this discovery itself — to how accurately I scoped and prioritized the work.

| Risk | Why it matters |
|---|---|
| The solution direction was named in the case study before business needs could be validated independently, which risks a solution built to fit a predetermined tool stack rather than the confirmed problems above | The case study names a specific technology stack in its title and role description before it even details the business problem — an inference on my part, since the source doesn't flag this as a risk itself |
| "Chefs de chantier" vs. "artisans" remains unresolved | This could lead to incomplete stakeholder coverage, access design, or interface scoping later — a direct textual inconsistency described in the Stakeholder Analysis |
| None of the five confirmed problems come with a volume, frequency, or financial figure | This makes it hard to prioritize or size project scope accurately without more discovery, as shown in the Business Impact Analysis |

I left out implementation-specific risks like API limits or sync architecture — those belong to a later stage. One exception worth flagging: the certification brief already mentions automation execution cost and trigger optimization as something to watch later, noted again in the closing findings below.

---

## 14. Assumptions Register

| Assumption | Why | Risk | Validation Needed |
|---|---|---|---|
| The stated 9-person headcount is current and stable at the time of this discovery, not a historical or projected figure | The case study gives no date stamp or trend data for headcount | A solution scoped for 9 users could misalign if the team has since grown or shrunk | Confirm current headcount and any near-term hiring plans with Paul Durieux |
| The three "binômes d'artisans" perform generally similar/interchangeable renovation work rather than being fixed, trade-specific pairs | Activities listed (carpentry, painting, light electrical) aren't explicitly mapped to specific binômes | Assumptions about resourcing or scheduling patterns could be incorrect if trades are rigidly siloed | Ask whether binômes are trade-specialized or flexible/rotating |
| Client follow-up and quote/margin data are not currently backed up or version-controlled beyond the Excel files themselves | No backup, versioning, or archival practice is mentioned | Any future data migration could be built on an assumption of data integrity that doesn't hold | Confirm current backup practices for Excel-based records |
| "Chantiers" (job sites/projects) are treated internally as the natural unit around which client, quote, schedule, and invoice information already relate, even without a formal system | Repeated framing of the business around "gestion des chantiers" throughout the brief | If the business actually organizes information differently in practice (e.g., by client, not by job site), needs analysis could start from a false premise | Validate with direction and chargé d'affaires how work is currently organized/tracked informally |

---

## 15. Unknowns Register

| Unknown | Why It Matters | Discovery Question |
|---|---|---|
| Whether "chefs de chantier" is a distinct role, an informal lead within an artisan binôme, or an unlisted position outside the stated 9-person headcount | Directly affects stakeholder mapping and any future role-based access/interface design | "Who currently holds site-lead responsibility on a job, and how does that person relate to the three artisan binômes?" |
| Severity/volume of each confirmed business problem (e.g., how many missed follow-ups per month, typical planning delay, size of margin calculation error) | Needed to prioritize which problems matter most and to size any future solution | "Can you quantify, even roughly, how often plannings arrive late, how many client follow-ups are missed monthly, and the typical error/uncertainty in margin figures today?" |
| Number of concurrent and annual job sites (chantiers) | Affects scale considerations later flagged in the brief (e.g., automation execution cost) | "How many chantiers run concurrently, and how many per year on average?" |
| Volume and condition of historical data in Excel/Calendar/SMS/email that might need to carry forward | Needed to assess migration feasibility, independent of any tool choice | "How many years of historical client/quote/invoice data exist, and in what state (complete, consistent, archived)?" |
| Definition and thresholds for "retard" (delay) and "dépassement budgétaire" (budget overrun) in business terms | These are referenced as conditions to detect, but no business definition or threshold is given | "How does the business currently define a job as 'late' or 'over budget' — is there an existing rule of thumb or tolerance?" |
| Who holds final authority over pricing/margin decisions | Not stated whether this is the chargé d'affaires or Paul Durieux | "Who signs off on final quote pricing and margin targets?" |
| Any data protection/compliance obligations tied to client personal data and site photos | Not mentioned at all in either source document | "Are there existing data protection practices or obligations (e.g., client consent for photos) the business already follows?" |
| Specific administrative duties of the assistant to direction (Zineb Durieux) | Role is named but responsibilities are not described | "What day-to-day tasks currently fall to the assistant to direction?" |

I didn't resolve any of these through assumption. I'm carrying all of them forward as open questions for the next round of discovery.

---

## 16. Discovery Questions

Questions I'd want answered before architecture work begins:

1. Who currently holds site-lead ("chef de chantier") responsibility, and how does that relate to the three artisan binômes?
2. What is the current monthly/annual volume of job sites (chantiers)?
3. Can the business quantify the frequency and impact of late plannings, missed follow-ups, and margin calculation uncertainty?
4. What volume and condition is the existing Excel/Calendar/SMS/email data in, for any future migration?
5. How does the business currently define "late" or "over budget" for a job site?
6. Who has final sign-off authority on quotes and margins?
7. What day-to-day tasks does the assistant to direction currently own?
8. Are there any existing data protection or client-consent practices in place today?
9. Is the current 9-person headcount expected to remain stable, or is growth anticipated in the near term?

---

## 17. Preliminary Success Criteria

These are preliminary — none of them have been validated with the client yet. I wrote each one as something observable: a fact that can be checked directly, without pointing to any specific tool.

1. **Management can determine the current status of every chantier without contacting field staff directly.**
2. **Field staff can report job-site progress once, without re-entering or duplicating the same information through a separate channel.**
3. **The chargé d'affaires can state the margin of any active or completed chantier without manually recalculating it from multiple disconnected sources.**
4. **Every client with an outstanding quote or unpaid invoice receives a follow-up on a defined schedule, without depending on someone remembering to send it.**
5. **The time spent each week reconciling client, quote, planning, and progress information across separate channels is measurably reduced compared to today.**
6. **Staff across office and field roles continue operating the delivered solution on their own, without recurring specialist intervention, three months after deployment.**

---

## 18. Stage 1 Scope Boundary

### Belongs to Stage 1 (this report)
Business context, company profile, stakeholder analysis, confirmed problems and root-problem hierarchy, business impact, business needs and objectives, current-state tools/channels, business and certification constraints, business and project risks, assumptions, unknowns, discovery questions, and observable business success criteria.

### Does NOT belong to Stage 1
- Airtable base/table/field design
- Any data model or entity relationship design
- Make scenario design or automation logic
- AI prompt design
- Dashboard or interface design
- Any technical architecture or implementation decision

I'm leaving these for later stages, led by the Lead Solution Architect, building on what's in this report.

---

## 19. Findings for the Next Phase

1. **Stakeholder role ambiguity** — I could not reconcile "chefs de chantier" with the documented 9-person headcount. This needs resolving before any role-based access or interface work begins — see the Stakeholder Analysis and the Unknowns Register.
2. **Pre-set technology direction** — the case study names a tool stack before describing the business problem. The next phase should check independently that this direction still fits the needs described in Business Needs, rather than treating the objectives in Business Objectives as proof enough on their own.
3. **Unquantified problem severity** — none of the five confirmed problems come with a volume, frequency, or € figure. Sizing or prioritizing later work on how strongly a problem is worded, without gathering that data first, would be a mistake — see the Business Impact Analysis and the Unknowns Register.
4. **Scale unknowns relevant to automation cost** — the certification brief flags execution cost and trigger optimization as things to watch. That can't be sized without knowing job-site volume, which is still unknown — see the Unknowns Register and discovery question 2 above.
5. **Data migration readiness** — the condition and volume of the existing Excel/Calendar/SMS/email data is unknown and should be assessed before anyone designs a migration approach, as flagged in Current Tools and Information Channels, the Assumptions Register, and the Unknowns Register.
6. **Certification format constraints** — the 15-page limit, 2-visuals-per-question cap, and no-URL rule apply only to the written dossier, not to the client-facing solution. Later deliverables should be structured with that distinction in mind, as described in Constraints.

---

## 20. Architecture Summary

This is a handoff, not a design. Here's what matters most for the next phase:

1. **Primary business problem:** Atelier NéoBâti has no single, reliable, shared source of information across quotes, planning, site progress, and client communication, as laid out in the Root Problem Analysis. This one gap explains all five confirmed problems identified earlier in this report.
2. **Most important unknowns:** how severe and how frequent the confirmed problems actually are — missed follow-ups, planning delays, margin error, job-site volume. None of this is quantified in the source — see the Unknowns Register.
3. **Stakeholder ambiguity:** "chefs de chantier" cannot be reconciled with the documented headcount. Clarify this before any role-based design starts — see the Stakeholder Analysis and the Unknowns Register.
4. **Priority business capability:** systematic client follow-up and reliable margin calculation are the two needs ranked highest in Business Needs, because the case study ties both directly to cash-flow and financial-control risk.
5. **Major project risk:** the technology direction was fixed before business needs could be validated independently, as flagged in Project Risks. Treat it as a hypothesis to check against Business Needs, not as something already decided.

---

*This report closes Business Discovery for Atelier NéoBâti. The next phase — Business Process Analysis — builds directly on the findings above, led by the Lead Solution Architect.*
