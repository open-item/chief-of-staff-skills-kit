# Ledger format

Use this format when the user doesn't already have one. It works as a Markdown table (to paste into a doc) or as CSV (to paste into a spreadsheet) — ask which they prefer, or match what they gave you.

## Actions

| ID | Action | Owner | Due | Status | Source | Last update | Notes |
|---|---|---|---|---|---|---|---|
| A-001 | Send the board pre-read timeline to all execs | Jordan | 2027-02-19 | Done | Staff meeting, 2027-02-15 | 2027-02-18 | |

- **ID:** `A-` plus a three-digit number. Never reuse an ID.
- **Status:** `Open`, `Done`, `Blocked`, or `Dropped`. Add the reason for `Blocked` and `Dropped` in Notes.
- **Source:** meeting name and date, or "Email from X, date."
- **Last update:** the date the status or details last changed. The sweep uses this to find stale items.

## Decisions

| ID | Decision | Decided by | Date | Source | Linked actions | Revisit |
|---|---|---|---|---|---|---|
| D-001 | Freeze non-engineering hiring from Q3 if Q2 bookings miss plan by more than 10% | Maya | 2027-02-15 | Staff meeting | A-007, A-008 | Q2 close |

- **Decided by:** the person with the decision right, not everyone present.
- **Linked actions:** the actions that carry the decision out. A decision with none is a sweep flag.
- **Revisit:** optional — when or under what condition the decision should be re-examined.

## Open questions

| ID | Question | Raised by | Date raised | Who should resolve | Source |
|---|---|---|---|---|---|
| Q-001 | Do lighthouse deals get custom pricing, or standard enterprise tiers? | CRO | 2027-02-22 | Maya + CFO | Staff meeting |

## Change summary (after every update)

```
LEDGER UPDATE · [date] · from [source]
Added: [n] actions, [n] decisions, [n] questions
Updated: [IDs and what changed]
Closed: [IDs]
Needs your input: [OWNER? / DATE? / (assumed) items, ambiguous items]
Masked for confidentiality: [count, if any]
Done because of profile rules: [e.g., "Drafted decision confirmation — per 'decisions in writing'", or "None applied"]
```
