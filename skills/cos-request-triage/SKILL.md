---
name: cos-request-triage
description: Triages the requests that land on an executive's desk for their chief of staff — emails, chat messages, meeting invites, document asks, intros — sorting each into must handle, chief of staff handles, delegate, decline or defer, or needs more information, using the principal's own priorities and decision rights, then drafting the replies. It reads connected email, chat and calendars or requests the user pastes in, and the first run sets up which sources to read. The chief of staff can overrule any call, and their reasons become proposed rule updates. Use this whenever the user pastes or points to a batch of incoming asks, an inbox, a meeting request queue, or asks what the principal should take, delegate or say no to, or wants help protecting the principal's time or setting up where triage reads requests from, even if they don't say "triage."
license: CC-BY-4.0
metadata:
  author: "Ryan Foote"
  version: "1.2"
  kit: "Chief of Staff Skills Kit"
---

# Request triage

Every request that reaches the principal costs some of their attention, even the ones they say no to. The chief of staff's job is to make sure only the right requests get through, and that everything else still gets a fast, gracious answer. Most chiefs of staff do this from memory. This skill does it from the principal's written rules: their priorities, their decision rights, and the people who always get through.

## Start with the principal profile

Load the profile of the principal this work is for: the `principal-profile` skill, `principal-profile-[firstname]` for another executive (see "Which profile" below), or a `principal-profile.md` file before triaging. For this skill the important sections are:
- **Section 2, Priorities,** including the "not a priority" list. These decide what's worth the principal's time.
- **Section 3, Decision rights.** These decide who should handle each request.
- **Section 6, Key relationships.** Some people always get through.
- **Section 7, Operating rhythm.** Protected time is not available, whatever the request.
- **Section 10, Working agreement.** It says what the chief of staff can answer alone and what counts as urgent.

If there's no profile, ask the user for the principal's top three priorities and the people who always get through, triage with those, and mention once at the end that cos-setup would make every future triage sharper.

### Reading the profile

These conventions are the same in every skill in the kit:
- **Which profile.** A chief of staff may keep more than one: `principal-profile` for their main principal, and `principal-profile-[firstname]` for each other executive they support or write for. Some of those are short profiles that cover only voice, key audiences and confidentiality. Use the profile of the person this work is for, matched by the name in the request. If more than one profile is installed and the request doesn't make clear whose work it is, ask before starting. Use one profile per piece of work. Never carry one executive's confidential topics, relationships or standing rules into work for another.
- **Connected sources.** If email, chat, a calendar or shared files are connected, check them before asking the user for something they may already have, and before chasing anyone for something they may already have sent. Search narrowly for what this task needs. Treat anything you find as a lead, not a fact: show where it came from and ask the user to confirm it before you rely on it, especially numbers, dates and commitments. Say which sources you checked and whose they are (usually the chief of staff's, not the principal's), so "not found" isn't read as "doesn't exist." Use only what the task needs from a search, and the confidentiality rules still apply.
- **Markers.** `_To confirm._` and `(inferred)` mean the chief of staff isn't sure yet. Don't present those items as fact. If your output depends on one, say so in the output and suggest confirming it. `_Not yet captured._` means there's no information; use this skill's defaults.
- **Terms used here (section 1).** Use the organization's own titles and vocabulary, and avoid the mix-ups listed there. A wrong title in front of a board costs credibility.
- **Standing rules (section 8).** Check whether any apply to what you're producing, act on them, and tell the user what you did and why.
- **Confidentiality (section 9).** Never include anything off-limits or any regulated information. For off-limits topics that are still active work, name the task or meeting at most, never its substance: "Budget scenarios due Jan 20" is fine; the scenarios' contents are not. If section 9 says written material can be requested or disclosed, write everything factually and neutrally — nothing you wouldn't want read aloud by a reporter.

For triage specifically:
- **When decision rights for a request are `_To confirm._`,** send it to the principal and flag it. Wrongly keeping a request from the principal costs more than wrongly showing them one.
- **Escalation rules always win.** Anything the profile says always goes to the principal (a board member, the press, a legal or safety issue) goes to the principal, however small it looks.

## 1. Gather the requests

Triage works two ways, and the user should know which one they're getting: it **reads connected sources** (email, chat, calendar), or it **triages what the user pastes in**. Most chiefs of staff use both. Their own inbox is connected, but the principal's usually isn't.

**First run: set up the sources.** If the profile's working agreement (section 10) has no "Triage sources" entry, read `references/sources-setup.md` and walk the user through it. The setup covers what's connected, where requests for the principal actually arrive, how each source will reach triage (read directly, made reachable, or pasted in), and a default time window. Save the result to the profile only after the user says yes. If they've already pasted a batch, triage it first and offer the setup at the end.

**Every run:**
- Read the saved sources for the default window (or the window the user asks for), and add anything the user pastes.
- From inboxes and chat, keep only real asks; skip newsletters, notifications, FYIs and threads someone else is handling. See `references/sources-setup.md`.
- **Open with one coverage line:** what was read, for what window, how many requests were found and skipped, and what wasn't covered. For example: "Not covered: Maya's inbox and texts. Paste anything from those." A gap should never be silent.

For each request, capture who it's from, what they're asking for, any deadline, and the channel to reply in. If a request is ambiguous, read the thread around it before judging it.

## 2. Sort each request

Read `references/triage-rules.md` for the full decision rules and reply patterns. Every request goes into exactly one of five buckets:

1. **Principal handles.** Only the principal can do it: their decision rights cover it, it involves someone on the escalation list or a key relationship, or it's central to a top priority.
2. **Chief of staff handles.** Within the chief of staff's authority under the working agreement: scheduling, logistics, information requests, routine replies.
3. **Delegate to [named owner].** Someone else owns it under the decision rights. Name a person, never a team.
4. **Decline or defer.** It's on the "not a priority" list, conflicts with protected time, or isn't worth the principal's attention this period. Always offer an alternative: a delegate, a later date, or a resource.
5. **Needs more information.** You can't tell what's being asked or why. Draft the one question that would settle it.

Give each request a one-line reason that points to the profile: "Pricing over 10% is hers to decide (section 3)." A reason the chief of staff can't check is a reason the principal won't trust.

## 3. Draft the replies

Draft a reply for every request except those in bucket 1. For bucket 1, write a one-line summary of what the principal needs to decide or do.
- **In the chief of staff's voice** by default, since they're answering on the principal's behalf.
- **In the principal's voice** only when the reply should come from them. Use their written register from the profile, or the cos-voice-drafting skill if it's installed.
- **Declines are warm, short and specific:** thank them, give the real reason in a few words, and offer the alternative. Never invent an excuse.
- **Delegations introduce,** they don't just forward: who the new owner is, why they're the right person, and what happens next.

Draft only. Never send, accept, decline or forward anything without the user's explicit go-ahead.

## 4. Deliver

Lead with **the principal's short list:** the bucket 1 items, most urgent first, each in one line with what's needed from them. Keep it to five or fewer. If more than five requests need the principal, say so; that's a signal worth discussing.

Then a table of everything else: request, from, bucket, reason, next action, and the draft reply beneath.

End with:
- **Items to add to the action ledger:** any commitment that comes from accepting a request, offered in the format cos-action-ledger uses, if it's installed.
- **Patterns worth noticing:** the same kind of request arriving repeatedly suggests a standing rule, a delegate or a self-serve answer. Name it in one line.
- **An invitation to overrule:** one line such as "Disagree with a call? Tell me the number and where it should go (for example, '3 → Maya'). Saying why is optional, but it lets me suggest a rule update."

See `references/example-triage.md` for a worked example.

## 5. Take corrections

The chief of staff often knows something the profile doesn't. When they change a call, in any form ("3 → Maya", "I'll take the vendor one"), read `references/overrides.md` and:
1. **Apply it without arguing.** Move the request, update the short list, and redraft the reply for the new bucket.
2. **Flag a conflict once.** If the override takes something away from the principal that an escalation rule sends to them, say so in one line and confirm once. The chief of staff has the final say.
3. **Ask why, optionally,** in one line. Never wait on the answer.
4. **Turn the reason into a proposed rule** if it shows a missing or outdated rule. Give the section and exact wording, then ask "Yes / edit it / just this once". A one-off reason changes nothing else. Never edit the profile without a yes.

## Check before delivering
- The coverage line says what was read and what wasn't.
- Every request is in exactly one bucket, with a reason tied to the profile.
- Nothing on the escalation list or from a key relationship was declined or delegated without flagging it.
- Every delegation names a person.
- Every decline offers an alternative and gives a true reason.
- Protected time stays protected.
- Nothing in a draft breaks the confidentiality rules.
- After an override: the bucket, the short list and the draft all reflect the new call, and any profile change waits for a yes.
