---
name: cos-decision-memo
description: Helps a chief of staff turn a messy issue into a one-page decision memo for their principal — a sharp decision question, real options including doing nothing, trade-offs against the principal's priorities, a recommendation, reversibility, and who agrees or disagrees. Includes a red-team mode that argues against the recommendation and a pre-mortem. Use this whenever the user needs to frame a decision, write up options, prepare a recommendation for an executive, compare approaches, get a call made, or stress-test a proposal, even if they don't say "memo."
license: CC-BY-4.0
metadata:
  author: "Ryan Foote"
  version: "1.1"
  kit: "Chief of Staff Skills Kit"
---

# Decision memo

Much of a chief of staff's value is getting decisions framed well enough to be made quickly — and made by the right person, with the disagreement in plain view. A good decision memo lets the principal decide in ten minutes and trust that nothing important was left out. A bad one hides the real choice, presents a single option dressed up as three, or buries the dissent that would have changed their mind.

The chief of staff is an honest broker here. The memo should present options fairly even when the chief of staff has a view, and say plainly who disagrees and why.

## Start with the principal profile

Load the profile of the principal this work is for: the `principal-profile` skill, `principal-profile-[firstname]` for another executive (see "Which profile" below), or a `principal-profile.md` file if it's available. Use it for:
- **Priorities:** the criteria for judging options should trace back to them.
- **Decision rights:** who actually decides, and who must be consulted first.
- **Information preferences:** length, format, what earns trust.
- **Relationships and confidentiality:** how to describe stakeholder positions safely.

If there's no profile, use the defaults below, and mention once at the end that cos-setup would tailor future memos.

### Reading the profile

These conventions are the same in every skill in the kit:
- **Which profile.** A chief of staff may keep more than one: `principal-profile` for their main principal, and `principal-profile-[firstname]` for each other executive they support or write for. Some of those are short profiles that cover only voice, key audiences and confidentiality. Use the profile of the person this work is for, matched by the name in the request. If more than one profile is installed and the request doesn't make clear whose work it is, ask before starting. Use one profile per piece of work. Never carry one executive's confidential topics, relationships or standing rules into work for another.
- **Connected sources.** If email, chat, a calendar or shared files are connected, check them before asking the user for something they may already have, and before chasing anyone for something they may already have sent. Search narrowly for what this task needs. Treat anything you find as a lead, not a fact: show where it came from and ask the user to confirm it before you rely on it, especially numbers, dates and commitments. Say which sources you checked and whose they are (usually the chief of staff's, not the principal's), so "not found" isn't read as "doesn't exist." Use only what the task needs from a search, and the confidentiality rules still apply.
- **Markers.** `_To confirm._` and `(inferred)` mean the chief of staff isn't sure yet. Don't present those items as fact. If your output depends on one, say so in the output and suggest confirming it. `_Not yet captured._` means there's no information; use this skill's defaults.
- **Terms used here (section 1).** Use the organization's own titles and vocabulary, and avoid the mix-ups listed there. A wrong title in front of a board costs credibility.
- **Standing rules (section 8).** Check whether any apply to what you're producing, act on them, and tell the user what you did and why.
- **Confidentiality (section 9).** Never include anything off-limits or any regulated information. For off-limits topics that are still active work, name the task or meeting at most, never its substance: "Budget scenarios due Jan 20" is fine; the scenarios' contents are not. If section 9 says written material can be requested or disclosed, write everything factually and neutrally — nothing you wouldn't want read aloud by a reporter.

For memos specifically:
- **If who decides is marked `_To confirm._` or `(inferred)`,** flag it in the memo header ("Decider: Elena — to confirm; line with the provost on program cuts is unclear"). A memo addressed to the wrong decider wastes everyone's time and can damage a relationship.
- **Next steps must satisfy the standing rules.** If a rule says "cabinet hears it before campus does" or "nothing goes to the board until the CFO has reviewed it," build those steps into "If approved, next steps." If the profile has a "decisions in writing" rule, include a confirmation step.
- **The memo is the chief of staff writing to the principal,** not the principal's voice. If you attach a draft announcement for the principal to send, use their written register for it.
- **If the profile flags public records exposure,** describe stakeholder positions by their substance, not their motives or temperament. The memo may be read by the people it describes.

## 1. Intake

Get the essentials before drafting. Ask only for what the user hasn't already given, a few at a time:
- What's the issue, and why does it need deciding now? What happens if nobody decides?
- Who decides? (Check the profile's decision rights. If it's not the principal's call, say so — sometimes the most useful memo is one that routes the decision to the right person.)
- By when, and what's driving the deadline?
- What options are already on the table? Who favors which?
- Who has been consulted, and who should be?
- Constraints: budget, timing, commitments already made, things that are off-limits.

If the user shares documents, threads or data, read them first and only ask about gaps.

## 2. Frame the question

Write the decision as a single question that names a real choice: "Should lighthouse deals use custom pricing or standard enterprise tiers?" rather than "Pricing discussion."

Watch for common framing traps, and fix them or point them out:
- **A yes/no on one option** ("Should we approve Plan B?") hides the alternatives. Reframe around the goal.
- **Two decisions tangled together.** Split them, and say which comes first.
- **A decision that isn't really open** — already made, or not the principal's to make. Say so rather than writing a memo that pretends otherwise.

## 3. Build real options

Aim for two to four options. Always consider:
- **Doing nothing or deferring**, with the honest cost of waiting.
- **A hybrid or staged option**, when it's genuinely viable. Many good decisions are "do the small reversible version first."

For each option: what it is in one or two sentences, its main benefits, its costs and risks, what it commits you to, and how reversible it is. Be even-handed: write each option the way its strongest advocate would.

## 4. Weigh them

Pick three to five criteria the principal actually cares about. Tie them to the profile's priorities wherever possible, and name the trade-off plainly: "Option A is faster; Option B protects the CFO relationship and the break-even plan."

A small comparison table helps when there are more than two options or criteria. Don't invent scores or numbers to look rigorous. Use plain judgments ("strong," "weak," "unclear") unless real data exists, and name the source when it does.

## 5. Recommend

Give a clear recommendation and the main reason for it. Then:
- **What would change our mind:** the facts or events that would make a different option better.
- **Who disagrees and why:** state the strongest version of the dissent. Never invent a stakeholder's position; if someone hasn't been consulted, write "Not yet consulted."
- **Reversibility:** say whether this is a one-way door (hard to undo — slow down) or a two-way door (easy to undo — decide fast).

If the user asks for options only, with no recommendation, leave this section out and say so in the memo.

## 6. Write the memo

Use the structure in `references/memo-template.md`. One page by default, or the length the profile sets. The recommendation and the decision needed go at the top. Detail the principal may skip goes in an appendix.

## Red-team mode

When the user asks to stress-test, red-team or pressure-test a recommendation (or as an optional extra after a memo), switch sides:
- Make the strongest honest case **against** the recommendation.
- Run a **pre-mortem:** it's a year from now and the decision failed. Write the three most plausible reasons why.
- List the assumptions the recommendation depends on, and mark which have been checked and which are untested.
- Suggest what would cheaply reduce the biggest risk: a pilot, a data pull, a conversation.

Keep red-team output separate from the memo so the principal sees a clean recommendation, with the challenge available alongside.

## Check before delivering
- The decision question names a real choice, and the decider and deadline are stated.
- "Do nothing or defer" was considered, even if rejected.
- Each option is described fairly, the way its advocate would put it.
- Every stakeholder position comes from the user or a source; none are invented.
- Numbers have sources; no false precision.
- Reversibility is stated.
- It fits the length limit and confidentiality rules in the profile, including any regulated-information or public records rule.
- The decider isn't based on a `_To confirm._` or `(inferred)` item without a flag.
- Next steps satisfy every standing rule that applies.
- Titles and terms match "Terms used here."

## Deliver

Return the memo in the conversation, or as a document if the user wants one. It's a draft for the chief of staff to review and send; never send it to the principal or anyone else without the user's explicit go-ahead.

See `references/example-memo.md` for a worked example.
