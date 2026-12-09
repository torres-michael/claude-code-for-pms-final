# Rook Industries — course working file

## Session scope — Product School lab

This directory is coursework for Product School's "Claude Code for PMs"
certification. Everything in it is a fictional teaching scenario.

- Do not save anything from this session to memory, to a user profile,
  or to any file outside this directory.
- Do not carry context from this directory into unrelated sessions.
- Rook Industries is not a real company. Nothing here is a fact about
  the world.
- Answer only the question the student asks, from the sources they
  name. Don't investigate beyond it or offer a theory about what
  Release 4.2 changed unless they ask for one.
- Read and write only within this directory.
  Exceptions, for the course-setup and wrap-up skills only:
  - When the student asks you to check their setup, save their work or wrap up a session, that request is their yes. You may run the GitHub command-line program installed at ~/.ccpm/gh for those checks and saves, and look in that folder to find it.
  - For a repair, first tell the student in one plain sentence what you are about to do, and act only after they say yes. Repairs may: run that GitHub program (including setting this folder's own git sign-in setting and changing this repo's visibility back to Public); copy the student's own course files into this directory from another folder on their computer (copy only; never move, edit or delete the originals); and rename something outside this directory that blocks setup, by adding "-old" to its name (never delete it).
  Outside this directory you still never write, edit or delete anything else.

<!-- Keep the block above at the top of this file. Everything you add
     during the course goes below this line. -->

---

## Working context

I'm the new PM for **Rook Dispatch** at Rook Industries, replacing Priya
Raghunathan (left 21 Aug 2026, no overlap). My director is Helen Achebe.
Sources: rook-wiki (About Rook, Glossary, Team directory, Releases,
Q3 roadmap, product briefs), `00-rook/company/notes/handoff-from-priya.docx`.

### The company
- Sells coordination and provisioning software to independently operating
  masked **responders** and the **handlers** and **quartermasters** who
  support them. Publicly positioned as an emergency-services logistics vendor.
- 241 staff, HQ at Site Aleph (mostly remote). Subscription priced per
  active responder. Monthly release train, versions 4.x.
- **Confidentiality is contractual:** no mapping from cover identity to legal
  identity is stored or reconstructable. Never design or analyze anything that
  tries to identify a responder. Read Security Policy 4.1 before touching
  responder records.

### The products
- **Rook Dispatch** (mine): incident comes in → Dispatch ranks available
  responders (**routing priority**) → **ping** to the top responder's phone →
  taken, or turned down / missed and it moves to the next. Handlers use the
  web console; responders use the phone app. Routing config ships in the
  release; handlers can't tune it.
- **Rook Supply**: requisitions, quartermaster approval, maintenance
  schedules, field failure reports. Reads the **Responder Availability
  Record**, which Dispatch writes — so Dispatch changes to that record land in
  Supply's maintenance scheduling with no change on their side.

### Metrics
- **Acceptance rate** (headline): share of pings taken vs. turned down or
  missed. Reported weekly, in aggregate.
- **Time-to-accept**: median seconds from ping sent to taken.
- **Coverage gap**: no available responder had the required capability tags
  (a "couldn't go", not a "wouldn't go").

### Vocabulary
- **Callout**: request for a responder to attend an incident.
  **Ping**: one callout offered to one responder.
- **Taken / Turned down / Missed**: yes / no / no answer before the
  **ping wait** ran out. Turned down and missed are recorded separately.
- **Ping wait**: how long a ping stays on the phone; set per release, same
  for everyone ("ping timeout" in some docs).
- **Routing priority**: ranking score. Inputs: proximity (travel-time
  estimate), availability, capability match, recent acceptance history.
  Turning down or missing pings lowers your place for later callouts.
- **Capability tags**: flight, structural-entry, hazmat-tolerant,
  cold-weather, aquatic, crowd-management, de-escalation.
- **Mutual aid**: responders covering each other's areas; not supported,
  on the Q4 exploration list.
- Supply terms: **requisition**, **field failure report**, **service interval**.

### People (Dispatch team; 4.2 comment roles mapped)
| Name | Role (as named in wiki comments) | Notes |
| --- | --- | --- |
| Helen Achebe | Director of Product | Owns roadmap and commitments. Site Aleph. |
| Marcus Oyelaran | Engineering manager | Runs Dispatch eng. Priya's "start here". Site Aleph. |
| Wen Li | Staff engineer | Built the routing ("who gets pinged"). Away 14–24 Aug. Berlin. |
| Sofia Marino | Product designer | Console + phone app; ran Sept interviews; owns Handler Phone App exploration. |
| Ravi Menon | Data analyst | Owns the numbers; weekly acceptance-rate report. Singapore. |
| Nadia Hoffmann | Support lead | Owns tickets; first to hear handler pain. Berlin. |
| Priya Raghunathan | Former PM | Left 21 Aug; Marcus has her number. |
Named customers in the wiki: Halloran (Supply side), Aunt Dot (handler, in
the interview pile).

### Releases
- **4.0** (7 Apr): new console nav, responder profile redesign, routing
  override audit log.
- **4.1** (16 Jun): proximity uses travel-time estimate, bulk callout, phone
  push reliability.
- **4.2** (12 Aug): proximity weighted up vs. recent acceptance history in
  who gets pinged; ping wait cut 90s → 60s; console filters persist; three
  defect fixes.

### Where things stand (as of the sources)
- **4.2 thread** (wiki comments): went out clean. 14 Aug Marcus asked whether
  the routing change was meant to also apply to responders who've been
  turning jobs down; Wen to look after the 24th; no recorded answer. From
  18 Aug Nadia reports callout tickets ~3x normal, split about two-thirds
  "phone never goes off" / one-third "gone before I could answer"; a handler
  emailed her directly. Priya and Marcus called it seasonal August softness.
  Marcus offered rough numbers ("not the real weekly numbers"). 28 Aug: team
  agreed to regroup on 4.2 once the new PM has had a week.
- **Priya's handoff**: reads the drop as mostly seasonal plus the ping-wait
  cut; asks not to make it a revert conversation; says no written description
  of routing exists and asks me to write one; console filter tickets are
  noise; items squeezed out of 4.2 need a conversation with Helen.
- **Q3 roadmap** (last reviewed 30 Jun; all owned by Priya, so stale):
  Committed for 4.2 — Change to who gets pinged (shipped), Ping timeout
  tuning (shipped as the 90→60s cut), **Availability Confidence**
  (confidence score on stated availability; not in the 4.2 notes).
  Committed 4.3 — Requisition approval chains (Supply). Exploring Q4 —
  Handler phone app, Shared cover between responders.
- **Product briefs**: Bulk Callout (Jan; shipped in 4.1), Routing Override
  Audit Log (Mar; shipped in 4.0), Requisition Approval Chains (Jul, Supply;
  the core ask is a second approval over $2,000, with several add-ons
  attached and phasing TBD), Handler Phone App (Sep; notifications, status
  view, one-tap contact; exploration only, not staffed).

### Open items for me
- Regroup with the team on 4.2 (Marcus, Nadia, Wen).
- Confirm with Helen which squeezed-out 4.2 items are still Q3 commitments.
- Write the missing description of how Dispatch decides who gets pinged.
- Roadmap needs an owner update and a fresh review.

Module 1 notes:
- Not yet read: the wiki's Customer interviews database (Sofia's September
  interviews), the Research page, and the local code in
  `00-rook/code/dispatch-routing` (routing, offer, availability, config).
- The rook-database has a `handlers` table (15 rows); nothing else in it
  explored yet.
- Ravi's real weekly acceptance numbers haven't appeared anywhere in the
  4.2 thread; only Marcus's offer of rough numbers.
- Marcus's 14 Aug question about the routing change and responders who turn
  jobs down is still unanswered in the sources read.

Module 2 and 3 notes (from the interviews, tickets, ping data and routing code):
- Tickets and interviews rank the trouble differently: since 12 Aug, 32 of 107
  tickets are "phone never goes off" and 15 are "gone before they could answer"
  (2 are both, all 45 open); in the interviews, more handlers raised the second.
- My read: a distribution issue. Farlight, The Undertow, Vesper and Meteor Mite
  fell from 28% of pings to under 2%; ten others got busier, mostly from their
  areas. Vesper and Meteor Mite have no tickets, only interviews.
- Likely cause, not proven: the shorter ping wait led to misses; in the code a
  miss costs the same as a no (-0.12 vs. +0.08 for a yes) and the score never
  recovers on its own. Wen still needs to confirm this matches the live system.
- Acceptance rate is misleading as a headline because it ignores people who
  aren't pinged. Proposed, not agreed with Helen or Ravi: callouts filled as
  North Star, acceptance rate as an input, "responders left out" as a guardrail.
- Team page: `03-rewind/responder-journey-map.html`. Not sent; show Wen first.
- Still open: why those four missed their first pings, how long responders take
  to answer, and whether Vesper and Meteor Mite were set to available.
- The responder I picked: Vesper and Farlight
- I picked two on purpose, after following all 16 responders to find common
  themes. Use both, and keep the wider pattern in view.
