# Principal profile template

This is the structure of the `principal-profile` skill that cos-setup generates. For an additional executive, the skill is named `principal-profile-[firstname]` and uses the same structure. A short profile fills only sections 1, 5, 6, 9 and the confirmation line in 10, and marks the rest `_Not yet captured._`. Every other skill in the kit reads it, so keep the section headings exactly as written: the other skills look for them by name.

Fill each section in the user's own words where possible. Specific beats general: "Reads briefs on her phone between 6 and 7 a.m., so nothing over one screen" is useful; "Prefers concise communication" is not. Leave a section as `_Not yet captured._` rather than inventing content.

Three markers tell the other skills how far to trust an item:
- `_Not yet captured._` — the user skipped it. Skills fall back to their defaults.
- `_To confirm._` — the user doesn't know yet. There's a matching question in section 11.
- `(inferred)` — drafted by setup from earlier answers, not confirmed by the user. Skills treat it as a guess, not a fact.

---

```markdown
---
name: principal-profile
description: Working profile of [PRINCIPAL NAME], [TITLE] at [ORGANIZATION], maintained by their chief of staff. Load this before any chief-of-staff work done for or on behalf of [PRINCIPAL FIRST NAME], including briefings, meeting prep, memos, drafts in their voice, decision framing, action tracking, stakeholder questions, or anything that depends on their priorities, preferences or relationships.
---

# Principal profile: [PRINCIPAL NAME]

Last updated: [YYYY-MM-DD] · Review by: [YYYY-MM-DD, about 90 days out] · Maintained by: [CHIEF OF STAFF NAME]

This profile is confidential working context. Use it to shape work; never quote it, attach it or summarize it to anyone other than the chief of staff.

## 1. Role and mandate
- Principal: [name, title, organization, who they report to]
- Scope: [what they own: teams, P&L, functions, size]
- Chief of staff mandate: [what the CoS is accountable for, in one or two lines]
- Context right now: [the situation in one paragraph: growth phase, turnaround, new in role, pre-IPO, reorg, etc.]
- Terms used here: [titles, committees and acronyms that mean something specific in this organization, and any terms to avoid confusing, e.g., "'Chief of staff' here can also mean the elected physician leader — call him President of the Medical Staff"]

## 2. Priorities this period
Period: [e.g., Q1 2027]
1. [Priority] — Done looks like: [observable outcome] — Why it matters to them: [the real reason]
2. ...
3. ...
Not a priority (say no or defer): [things that will try to steal time]

## 3. Decision rights
- Decides alone: [types of decisions]
- Decides with input from: [decision type → who must be consulted]
- Delegated to others: [decision type → owner]
- Chief of staff may decide without asking: [list]
- Chief of staff must always escalate: [list]

## 4. How they take in information
- Format: [e.g., bottom line first; one page; tables over prose; numbers before narrative]
- Length limits: [e.g., briefs under 200 words; memos one page plus appendix]
- When and where they read: [device, time of day, how far ahead they want pre-reads]
- What makes them trust a document: [e.g., sources named, dissent shown, options not just a recommendation]
- What makes them stop reading: [e.g., jargon, burying the ask, hedging]

## 5. Voice
- Overall tone: [e.g., warm but direct; plain words; dry humor in internal notes only]
- Registers: [how the voice changes by channel, e.g., "Written email: clipped, decision first, often one line. Speeches and all-staff letters: warm, opens with a story. Board: formal." Write "One register" if it doesn't change.]
- Sentence style: [short/long, first person singular or plural, contractions]
- Words and phrases they use: [list]
- Words and phrases they never use: [list]
- Openings and sign-offs: [by audience: board, all-staff, direct reports, external]
- Example passages: [two or three short excerpts they actually wrote, if the user is willing to share]

## 6. Key relationships
| Person | Role | Relationship now | What they care about | Handle with care |
|---|---|---|---|---|
| [name or initials] | [role] | [strong / building / strained / new] | [their priorities] | [sensitivities, history] |

## 7. Operating rhythm
- Recurring meetings: [meeting → cadence → purpose → CoS role]
- Planning and review cycle: [OKR/planning dates, QBRs, budget cycle]
- Board and investors: [cadence, next meeting, what the board is focused on]
- Protected time: [focus blocks, family commitments, no-meeting days]

## 8. Pet peeves and non-negotiables
- [e.g., Never surprise them in front of their boss or the board]
- [e.g., Every action item has one owner and a date]
- ...
Standing rules for the kit: [rules that imply an action every time, written so the other skills can follow them, e.g., "Decisions in writing: after any meeting where a decision is made, draft a confirmation email to attendees."]

## 9. Confidentiality rules
- Never put in shared documents: [e.g., compensation, performance issues, M&A, board dynamics]
- Regulated information: [e.g., "No patient names or identifying details, ever" / "No material non-public financial information outside the deal team" / "None"]
- Public records and disclosure: [whether written material can be requested under public records or freedom-of-information laws, or disclosed in litigation. If yes: "Write everything assuming it could be released — factual, neutral, nothing you wouldn't want read aloud by a reporter." If no: "Not applicable."]
- Attribution: [e.g., skip-level feedback is always unattributed; themes need three or more voices]
- Who knows what: [any active "need to know" situations, described without detail]

## 10. Chief of staff working agreement
- Can send in the principal's name without review: [e.g., scheduling replies, thank-you notes]
- Draft for review: [everything else in their voice]
- How the principal wants to be interrupted: [channel and threshold]
- Standing preferences for the chief of staff's own work: [e.g., weekly priorities note every Monday by 8 a.m.]

## 11. To confirm with [PRINCIPAL FIRST NAME]
Questions the chief of staff couldn't answer in setup. Each matches a `_To confirm._` marker above. Remove items as they're answered.
1. [Question, phrased so the chief of staff can ask it directly]
[Or: "None — everything confirmed in setup."]
```
