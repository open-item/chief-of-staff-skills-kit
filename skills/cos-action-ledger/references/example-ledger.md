# Example: from raw notes to ledger update

Fictional company and people (see the cos-setup example profile).

## Input: the chief of staff's notes from Monday staff meeting, 2027-02-22

```
- enterprise: Kestrel signed!! 2 others in legal. T says Brightwater may slip to April
- pricing for lighthouse deals - custom or std tiers? T and A disagree. Maya wants a proposal
- break-even plan: A to have v2 by next fri. Maya: hiring freeze trigger stays as agreed
- someone needs to fix the MBR deck template, it's a mess
- L raised roadmap concerns re enterprise asks - took offline
- CRO search: 3 finalists, Maya meeting them next week (confidential)
```

## Output

**New and updated entries**

| ID | Action | Owner | Due | Status | Source | Last update | Notes |
|---|---|---|---|---|---|---|---|
| A-015 | Send v2 of the break-even plan to Maya | A.K. | 2027-03-05 (assumed) | Open | Staff meeting, 2027-02-22 | 2027-02-22 | "Next Fri" |
| A-016 | Propose a pricing approach for lighthouse deals (custom vs. standard tiers), with CRO and CFO views | OWNER? | DATE? | Open | Staff meeting, 2027-02-22 | 2027-02-22 | T.B. and A.K. disagree; Maya asked for a proposal |
| A-017 | Fix the monthly business review deck template | OWNER? | DATE? | Open | Staff meeting, 2027-02-22 | 2027-02-22 | Likely CoS — confirm |
| A-018 | Follow up on private matter (see CoS) | Maya | 2027-03-01 (assumed) | Open | Staff meeting, 2027-02-22 | 2027-02-22 | Masked |
| A-019 | Set up a follow-up between L.M. and Maya on enterprise roadmap asks | Jordan | 2027-02-26 (assumed) | Open | Staff meeting, 2027-02-22 | 2027-02-22 | "Took offline" — no owner named |

| ID | Decision | Decided by | Date | Source | Linked actions | Revisit |
|---|---|---|---|---|---|---|
| D-001 | (Reaffirmed) Hiring freeze trigger unchanged | Maya | 2027-02-22 | Staff meeting | A-007, A-008 | Q2 close |

| ID | Question | Raised by | Date raised | Who should resolve | Source |
|---|---|---|---|---|---|
| Q-001 | Do lighthouse deals get custom pricing or standard enterprise tiers? | T.B. | 2027-02-22 | Maya, after A-016 | Staff meeting |

```
LEDGER UPDATE · 2027-02-22 · from Monday staff meeting
Added: 5 actions, 0 decisions, 1 question
Updated: D-001 reaffirmed (no change)
Closed: none
Needs your input: owners for A-016 and A-017; dates for A-016 and A-017; confirm assumed dates on A-015, A-018, A-019
Masked for confidentiality: 1 (CRO search — A-018)
Done because of profile rules: flagged A-015 as board-related (the break-even plan goes to the March 18 board) — per Maya's standing rule
Not logged: "Kestrel signed" and "Brightwater may slip" are status updates, not actions. Noted in the briefing context instead.
```

## Example sweep (Friday)

```
OPEN-ITEMS SWEEP · Friday, March 5

NEEDS YOU FIRST
1. A-014 Pipeline update to P.S. — 4 days overdue, and the board pre-read goes out March 11. Maya promised this personally.
2. A-016 Lighthouse pricing proposal — still no owner after 11 days, and it blocks two enterprise deals (Priority 1).
3. A-015 Break-even plan v2 — due today; no update since Monday.

DUE NEXT 7 DAYS: A-019 (Wed), A-021 (Thu)
MISSING OWNER/DATE: A-016, A-017
STALE (14+ days, no update): A-009 Office lease options — likely droppable (office move is off the Q1 list)
DECISIONS WITHOUT FOLLOW-THROUGH: none
OPEN QUESTIONS > 2 WEEKS: none
```
