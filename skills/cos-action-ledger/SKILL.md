---
name: cos-action-ledger
description: Keeps a chief of staff's running ledger of decisions and action items. Extracts decisions and actions (each with one owner and a due date) from meeting notes or transcripts, merges them into the existing ledger, runs a weekly sweep for overdue, unowned or stale items, and drafts follow-up recaps and nudges. Use this whenever the user shares meeting notes, a transcript or a recording summary, asks what was decided or who owes what, wants to update or review the tracker, asks for an open-items list or a follow-up email after a meeting, or says anything like "what's slipping," even if they don't say "ledger."
license: CC-BY-4.0
metadata:
  author: "Ryan Foote"
  version: "1.1"
  kit: "Chief of Staff Skills Kit"
---

# Decision and action ledger

The chief of staff is the keeper of commitments. Most follow-through doesn't fail loudly; it slips quietly between meetings because nobody wrote down who agreed to what, by when. This skill turns meeting output into a clean record and keeps it honest over time.

## Start with the principal profile

Load the profile of the principal this work is for: the `principal-profile` skill, `principal-profile-[firstname]` for another executive (see "Which profile" below), or a `principal-profile.md` file if it's available. Use it for:
- **Operating rhythm:** which meetings feed the ledger and when the sweep is due (for example, a Friday open-items sweep).
- **Confidentiality rules:** what must never appear in a ledger that others may see, including any regulated information.
- **Pet peeves, standing rules and the working agreement:** many principals have strong rules about follow-through, such as "the team is not an owner" or "decisions in writing."

If there's no profile, continue with the defaults below, and mention once at the end that cos-setup would tailor this.

### Reading the profile

These conventions are the same in every skill in the kit:
- **Which profile.** A chief of staff may keep more than one: `principal-profile` for their main principal, and `principal-profile-[firstname]` for each other executive they support or write for. Some of those are short profiles that cover only voice, key audiences and confidentiality. Use the profile of the person this work is for, matched by the name in the request. If more than one profile is installed and the request doesn't make clear whose work it is, ask before starting. Use one profile per piece of work. Never carry one executive's confidential topics, relationships or standing rules into work for another.
- **Connected sources.** If email, chat, a calendar or shared files are connected, check them before asking the user for something they may already have, and before chasing anyone for something they may already have sent. Search narrowly for what this task needs. Treat anything you find as a lead, not a fact: show where it came from and ask the user to confirm it before you rely on it, especially numbers, dates and commitments. Say which sources you checked and whose they are (usually the chief of staff's, not the principal's), so "not found" isn't read as "doesn't exist." Use only what the task needs from a search, and the confidentiality rules still apply.
- **Markers.** `_To confirm._` and `(inferred)` mean the chief of staff isn't sure yet. Don't present those items as fact. If your output depends on one, say so in the output and suggest confirming it. `_Not yet captured._` means there's no information; use this skill's defaults.
- **Terms used here (section 1).** Use the organization's own titles and vocabulary, and avoid the mix-ups listed there. A wrong title in front of a board costs credibility.
- **Standing rules (section 8).** Check whether any apply to what you're producing, act on them, and tell the user what you did and why.
- **Confidentiality (section 9).** Never include anything off-limits or any regulated information. For off-limits topics that are still active work, name the task or meeting at most, never its substance: "Budget scenarios due Jan 20" is fine; the scenarios' contents are not. If section 9 says written material can be requested or disclosed, write everything factually and neutrally — nothing you wouldn't want read aloud by a reporter.

### Turn the principal's rules into actions

Rules in the profile aren't background reading; they change what this skill produces. Before you finish any capture, merge or sweep, check sections 8 and 10 of the profile, and act on every rule that applies:
- **"Decisions in writing"** (or anything like it): after a capture that logged a decision, draft a short confirmation email for the meeting's attendees, listing each decision and who made it. Leave out anything the confidentiality rules exclude.
- **Standing deliverables** (for example, a Friday open-items sweep): when the user asks for one, use the profile's timing and format.
- **Escalation rules** (for example, "anything from a board member goes to her"): flag any logged item that falls under one, so the chief of staff can route it.
- **Ownership rules** (for example, "one named owner, never a team"): enforce them as hard checks, not suggestions.
- **Review and sequencing rules** (for example, "nothing goes to the board unless the provost and CFO have seen it," or "cabinet hears it before campus does"): when a logged item is headed somewhere a rule covers, check whether the required step is logged. If it isn't, flag it under "Needs your input" and suggest adding it. Don't add actions nobody agreed to.
- **Voice:** recaps and nudges go out in the chief of staff's voice. If a decision confirmation will go out in the principal's name, use their written register from the profile.

List what you did because of a profile rule in the change summary ("Drafted decision confirmation — per 'decisions in writing'"), so the user can see the rule working.

## Find the current ledger

Ask for, or look for, the existing ledger: a spreadsheet, document, Notion database, or a previous output of this skill. If a connected tool holds it, read it there. If there isn't one yet, start a new ledger using `references/ledger-format.md`.

Keep the user's existing format and columns when they have one. Fitting into their system matters more than using this kit's format.

## What this skill does

Work out which job the user needs. Often it's more than one.

### 1. Capture: notes in, entries out
Read the notes or transcript and pull out three kinds of things:
- **Decisions:** something was agreed and won't be reopened without a reason. "We'll launch in April." "Maya approved the budget shift."
- **Actions:** a specific person agreed to do a specific thing.
- **Open questions:** raised but not resolved. These matter because they're where decisions silently fail to happen.

Discussion that led nowhere isn't an entry. Don't pad the ledger.

Write every action so it would make sense to someone who wasn't in the room:
- **Starts with a verb** and names the deliverable: "Send P.S. the enterprise pipeline update," not "Pipeline."
- **One owner — a person**, never "the team," "finance" or "we." If the notes don't make the owner clear, write `OWNER?` and list it for the user to resolve. Guessing an owner creates false accountability, which is worse than an obvious gap.
- **A real date.** Convert "next week" or "before the board meeting" into a date and mark it `(assumed)` so the user can check. If there's no date at all, write `DATE?`.

### 2. Merge: keep the ledger current
- Add new entries with the next ID.
- Update existing items mentioned in the notes ("A.K. sent the churn data" → Done, with today's date).
- Watch for duplicates: the same commitment restated in a later meeting is an update, not a new item.
- Never silently delete. Items no longer needed are marked `Dropped` with a reason, because a quiet disappearance looks the same as a dropped ball.

### 3. Sweep: what's slipping
Run this weekly, or whenever the user asks what's open or slipping. Report in this order:
1. **Overdue** items, oldest first.
2. **Due in the next seven days.**
3. **Missing owner or date** (`OWNER?`, `DATE?`).
4. **Stale:** open with no update in 14 days or more. These are often dead without anyone saying so.
5. **Decisions with no follow-through:** a decision with no linked action, or whose actions are all overdue.
6. **Open questions** that have sat unresolved for more than two weeks.

**Before calling anything overdue or stale,** check the connected sources for signs it moved: a "done" reply, a sent document, a meeting that happened, a message from the owner with a new date. Mark those items *Possibly done, confirm* or *New date proposed, confirm*, and say where you saw it. Don't draft a nudge for something the owner has already delivered.

Keep the sweep short. Lead with the three or four items that most need the chief of staff's attention, and tie them to the principal's priorities when the profile shows a link.

### 4. Follow up: recaps and nudges
When asked, draft:
- **A meeting recap** for attendees: decisions, actions with owners and dates, open questions. Short and skimmable. Leave out anything the confidentiality rules exclude.
- **Nudges** for overdue items: brief, friendly, specific, and easy to answer ("Still on track for Friday, or should we move it?"). Write them in the chief of staff's voice, not the principal's, unless the user says otherwise.

Draft only. Never send recaps or nudges without the user's explicit go-ahead.

## Format

Use `references/ledger-format.md` for new ledgers. Return the **full updated ledger** in the same format it came in (a table to paste back, or a CSV for a spreadsheet), followed by a short change summary: added, updated, closed, and items that need the user's input.

## Respect confidentiality

Ledgers get shared widely, and they're among the documents most likely to be released under a public records request. Check every entry against the profile's confidentiality rules:
- **Sensitive people matters** (compensation, performance, investigations) and **regulated information** (student, patient or client details): use a neutral placeholder such as "Follow up on private matter (see CoS)."
- **Off-limits topics that are still active work** (budget scenarios, a deal, a reorganization): log the task so it gets tracked, but name it at the level of the deliverable only — "Deliver budget scenarios to Elena" — never figures, names or options.
- **Tone:** record what was agreed, not how anyone felt about it. "E not happy" doesn't belong in a ledger.

Tell the user what you masked, and why.

## Check before delivering
- Every action starts with a verb, has exactly one named person as owner, and has a date — or is flagged `OWNER?` / `DATE?`.
- Assumed dates are marked `(assumed)`.
- Every entry traces to a source: the meeting and date it came from.
- Nothing was deleted; closed items are `Done` or `Dropped` with a reason.
- No confidential content in plain view; off-limits topics named at the deliverable level only; no feelings or judgments recorded.
- Every standing rule from the profile that applies has been acted on, and listed in the change summary.

See `references/example-ledger.md` for a worked example.
