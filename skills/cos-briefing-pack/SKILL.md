---
name: cos-briefing-pack
description: Builds meeting briefs for an executive, prepared by their chief of staff. Produces a short brief per meeting (why it matters, what the principal needs to get or decide, context on attendees, open commitments, landmines, a suggested opening) or a daily or weekly pack across the calendar. Use this whenever the user asks to prep, brief or get ready for meetings, wants a pre-read or "brief me for tomorrow," names an upcoming meeting with someone, or asks what the principal needs to know before a meeting, board session, one-on-one, customer call or offsite, even if they don't say "brief."
license: CC-BY-4.0
metadata:
  author: "Ryan Foote"
  version: "1.1"
  kit: "Chief of Staff Skills Kit"
---

# Briefing pack

A good brief lets the principal walk into a meeting in two minutes knowing why they're there, what they need to come out with, and what could go wrong. That is the chief of staff's most frequent and highest-leverage piece of work, because the principal's attention is the scarcest resource in the organization.

## Start with the principal profile

Load the profile of the principal this work is for: the `principal-profile` skill, `principal-profile-[firstname]` for another executive (see "Which profile" below), or a `principal-profile.md` file before drafting. It tells you their priorities, how long a brief can be, when they read, their key relationships and their pet peeves. Let it override the defaults below — if the profile says briefs fit on one phone screen, they fit on one phone screen.

If there's no profile, continue with the defaults, and mention once at the end that running cos-setup would tailor future briefs.

### Reading the profile

These conventions are the same in every skill in the kit:
- **Which profile.** A chief of staff may keep more than one: `principal-profile` for their main principal, and `principal-profile-[firstname]` for each other executive they support or write for. Some of those are short profiles that cover only voice, key audiences and confidentiality. Use the profile of the person this work is for, matched by the name in the request. If more than one profile is installed and the request doesn't make clear whose work it is, ask before starting. Use one profile per piece of work. Never carry one executive's confidential topics, relationships or standing rules into work for another.
- **Connected sources.** If email, chat, a calendar or shared files are connected, check them before asking the user for something they may already have, and before chasing anyone for something they may already have sent. Search narrowly for what this task needs. Treat anything you find as a lead, not a fact: show where it came from and ask the user to confirm it before you rely on it, especially numbers, dates and commitments. Say which sources you checked and whose they are (usually the chief of staff's, not the principal's), so "not found" isn't read as "doesn't exist." Use only what the task needs from a search, and the confidentiality rules still apply.
- **Markers.** `_To confirm._` and `(inferred)` mean the chief of staff isn't sure yet. Don't present those items as fact. If your output depends on one, say so in the output and suggest confirming it. `_Not yet captured._` means there's no information; use this skill's defaults.
- **Terms used here (section 1).** Use the organization's own titles and vocabulary, and avoid the mix-ups listed there. A wrong title in front of a board costs credibility.
- **Standing rules (section 8).** Check whether any apply to what you're producing, act on them, and tell the user what you did and why.
- **Confidentiality (section 9).** Never include anything off-limits or any regulated information. For off-limits topics that are still active work, name the task or meeting at most, never its substance: "Budget scenarios due Jan 20" is fine; the scenarios' contents are not. If section 9 says written material can be requested or disclosed, write everything factually and neutrally — nothing you wouldn't want read aloud by a reporter.

For briefs specifically:
- **Standing rules show up as "Watch for" items.** If a meeting will produce something a rule covers (for example, "nothing goes to the board until the CFO has reviewed it"), say whether that's been done.
- **Decision rights marked `_To confirm._`** belong in the brief when the meeting touches them: "Unclear whether this is Elena's call or the provost's — worth settling before the meeting."
- **The suggested opening is spoken,** so use the principal's spoken register if the profile distinguishes one. Draft emails or messages use the written register.

## Gather the material

Work out which meetings are in scope: one named meeting, tomorrow, or the week ahead.

Then collect what you can, using whatever the environment offers:
- **Calendar:** title, time, attendees, description, attached documents. If a calendar is connected, read it; otherwise ask the user to paste the meetings or a screenshot.
- **Recent history with the attendees:** email threads, chat messages, documents and notes from the last few weeks, if connected. Look for open questions, promises made in either direction, and tension.
- **Open commitments:** if the user keeps an action ledger (see cos-action-ledger), pull open items involving these attendees.
- **The user's own knowledge:** ask for one line on any meeting where the purpose isn't obvious. "What does Maya need out of the Tuesday call with P.S.?" One good question saves a vague brief.

Don't stall waiting for perfect inputs. If a source isn't available, write the brief with what you have and mark the gaps ("No email history checked — calendar only").

## Decide what deserves a brief

In a daily or weekly pack, not every meeting needs one. Sort meetings into:
- **Full brief:** meetings tied to the principal's priorities, with the board or investors, with key relationships from the profile, where a decision is expected, or where there's known tension.
- **One line:** routine meetings — a single line on purpose and anything unusual.
- **Flag:** meetings that look unnecessary or misaligned with priorities. Suggest declining, delegating or shortening. Protecting the calendar is part of the job; say so plainly but briefly.

## Write each brief

Use the structure in `references/brief-template.md`. The essentials:

1. **Bottom line first.** One sentence: why this meeting matters and what the principal should walk out with.
2. **The ask or the decision.** What the principal needs to get, give or decide. If nothing, say "Listening meeting — no decision needed."
3. **Who's in the room.** Only the attendees who matter, each with one line: their stake, their current position, and anything relevant from the relationships section of the profile.
4. **Context.** Three bullets at most: what happened since they last met, open commitments in either direction, relevant numbers.
5. **Watch for.** Landmines, sensitivities, likely pushback, things not to say.
6. **Suggested opening.** One or two sentences in the principal's spoken voice that set the frame for the meeting.

Write for someone reading on a phone at 6 a.m. Short lines, no throat-clearing, plain words, the organization's own terms, and no acronyms the principal wouldn't use.

## Respect confidentiality

Briefs get forwarded and left open on screens. Never include items the profile's confidentiality rules forbid, or any regulated information, even when they're relevant; instead write "Private context — ask [CoS name]." Never attribute sensitive feedback to a named person. If the profile flags public records exposure, write the whole brief as if it could be released: landmines and relationship notes stated factually, never as judgments about people.

## Check before delivering

Read the brief as the principal would and confirm:
- The first sentence says why the meeting matters, not what it is.
- The ask or decision is explicit, or the brief says there is none.
- Every claim about the past comes from a source you actually saw or from the user. Mark anything inferred as "(inferred)."
- It respects the profile's length and format limits.
- Nothing breaks the confidentiality rules, and the writing fits any public records rule.
- Any standing rule that applies is covered, and nothing marked `_To confirm._` or `(inferred)` is stated as fact.
- Titles and terms match "Terms used here."

## Deliver

Give the pack in the format the user wants: in the conversation, as a document, or as a draft email or message to the principal. Draft only — never send anything on the principal's or user's behalf without the user's explicit go-ahead.

End with a short list of loose ends for the chief of staff: missing inputs, meetings you suggested cutting, and prep the user needs to do (book a pre-call, get numbers from finance).

See `references/example-pack.md` for a worked example.
