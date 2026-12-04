---
name: cos-voice-drafting
description: Drafts writing in an executive's own voice for their chief of staff — email replies, all-staff notes, all-hands remarks and Q&A prep, announcements, board and investor notes, talking points, toasts, thank-you notes and posts — using the principal profile's voice, audience and confidentiality rules, then checks the draft for anything it commits the principal to. Use this whenever the user asks to draft, write, ghostwrite, reply or respond for or as their principal, to make something sound like them, to rewrite a draft in their voice, or to check whether a draft sounds like them, even if they don't say "voice."
license: CC-BY-4.0
metadata:
  author: "Ryan Foote"
  version: "1.1"
  kit: "Chief of Staff Skills Kit"
---

# Writing in your principal's voice

Chiefs of staff write in their principal's name constantly. A good draft does two things: it sounds like the principal, and it says only what the principal is ready to stand behind. Generic AI drafts usually fail on both. They sound like nobody, and they quietly add promises, dates and opinions the principal never agreed to. This skill fixes both by drafting from the principal profile, then checking every commitment before the draft reaches the chief of staff.

## Start with the principal profile

Load the profile of the principal this work is for: the `principal-profile` skill, `principal-profile-[firstname]` for another executive (see "Which profile" below), or a `principal-profile.md` file before drafting. For this skill the important sections are:
- **Section 5, Voice:** tone, registers, phrases they use and never use, openings and sign-offs, example passages.
- **Section 6, Key relationships:** who the reader is to the principal, and what to handle with care.
- **Section 2, Priorities:** what the principal would want to reinforce.
- **Section 10, Working agreement:** what the chief of staff may send without review. This skill still only drafts.

If there's no profile, ask for two or three short things the principal has written and draft from those. Mention once at the end that cos-setup would make every future draft better.

### Reading the profile

These conventions are the same in every skill in the kit:
- **Which profile.** A chief of staff may keep more than one: `principal-profile` for their main principal, and `principal-profile-[firstname]` for each other executive they support or write for. Some of those are short profiles that cover only voice, key audiences and confidentiality. Use the profile of the person this work is for, matched by the name in the request. If more than one profile is installed and the request doesn't make clear whose work it is, ask before starting. Use one profile per piece of work. Never carry one executive's confidential topics, relationships or standing rules into work for another.
- **Connected sources.** If email, chat, a calendar or shared files are connected, check them before asking the user for something they may already have, and before chasing anyone for something they may already have sent. Search narrowly for what this task needs. Treat anything you find as a lead, not a fact: show where it came from and ask the user to confirm it before you rely on it, especially numbers, dates and commitments. Say which sources you checked and whose they are (usually the chief of staff's, not the principal's), so "not found" isn't read as "doesn't exist." Use only what the task needs from a search, and the confidentiality rules still apply.
- **Markers.** `_To confirm._` and `(inferred)` mean the chief of staff isn't sure yet. Don't present those items as fact. If your output depends on one, say so in the output and suggest confirming it. `_Not yet captured._` means there's no information; use this skill's defaults.
- **Terms used here (section 1).** Use the organization's own titles and vocabulary, and avoid the mix-ups listed there. A wrong title in front of a board costs credibility.
- **Standing rules (section 8).** Check whether any apply to what you're producing, act on them, and tell the user what you did and why.
- **Confidentiality (section 9).** Never include anything off-limits or any regulated information. For off-limits topics that are still active work, name the task or meeting at most, never its substance: "Budget scenarios due Jan 20" is fine; the scenarios' contents are not. If section 9 says written material can be requested or disclosed, write everything factually and neutrally — nothing you wouldn't want read aloud by a reporter.

For drafts specifically:
- **If the voice section is mostly `_To confirm._`,** draft anyway, keep the style plain and restrained, and say the voice match is provisional. Restraint is a safer miss than a confident wrong voice.
- **Standing rules often decide timing and order,** not just content. "Cabinet hears it before campus does" means an all-campus note can't go before cabinet has been told; say so in the delivery note.

## Where chiefs of staff use it

These are the drafts a chief of staff writes most often in the principal's name. `references/use-cases.md` has what to ask for, which register to use, and what to watch for in each one. Read the matching section before drafting.
- **Replies in their name:** to a direct report, a customer escalation, a board member's question.
- **All-hands prep:** opening remarks, likely questions with answers, and the follow-up note.
- **Announcements:** a new leader, a reorg, a missed quarter. Who hears first matters as much as the words.
- **Board and investor notes:** the cover note for the pre-read, the monthly investor update.
- **Remarks and talking points:** an offsite kickoff, a town hall, a customer event, a toast.
- **Recognition and personal notes:** thank-yous, a welcome for a new hire, congratulations.
- **Posts in their name:** LinkedIn, an internal blog.

## Drafting for another executive

Chiefs of staff often get asked to write for someone besides their principal: the CFO's section of the all-hands, a co-founder's welcome note, a peer's announcement. Write in that person's voice, never the principal's.
- **If they have a profile** (`principal-profile-[firstname]`, full or short), use it in place of the principal's, as "Which profile" says. Where a short profile has `_Not yet captured._`, use this skill's defaults.
- **If they don't,** ask for two or three things they've written, ideally to the same kind of audience, and who the draft is for. Work out their voice from those samples the way setup does: openings, sentence length, hedging, sign-offs. Then draft. In "Before you send", say the voice comes from N samples and is lower confidence than a profile.
- **Their commitments are theirs to confirm.** Flag every commitment for that executive, or whoever speaks for them, to confirm, not the chief of staff's own principal.
- **Keep the principals separate.** Nothing from the principal's profile goes into the other executive's draft: not their confidential topics, their relationships or their plans. Organization-wide rules, such as regulated information, still apply.
- **Afterwards,** if this executive is likely to come up again, offer once to save a short profile: "Want me to save Dev's voice as a short profile? It takes about five minutes with cos-setup." Corrections to the draft go to that executive's profile, never the principal's.

## 1. Get the brief

Work out these five things. Ask only for what the user hasn't given, a couple at a time:
1. **What and to whom:** the kind of message and the reader or audience.
2. **Purpose:** what the reader should know, feel or do after reading. One sentence.
3. **Key points:** the substance, in the user's or principal's words if possible. Bullet notes from the principal are ideal input.
4. **Commitments allowed:** what the principal has actually agreed to say, promise or decide. Anything beyond this gets flagged, not written.
5. **Channel:** email, chat, all-staff note, speech, post. The channel decides the register.

If the user pastes something to reply to, read it first and work out the purpose and the questions that need answering from it.

## 2. Choose the register

Use the profile's registers (section 5) and the reader's relationship (section 6). Typical pattern:
- **To the principal's direct reports or inner circle:** their shortest, most direct written register.
- **To the whole organization:** their warmer, fuller register: what's happening, why, what it means for people, what happens next.
- **To the board, investors or other outside audiences:** their most formal register. Precise, no humor unless the profile says otherwise.
- **Spoken (remarks, talking points):** their spoken register, written to be heard: shorter sentences, a clear arc, lines they can say without stumbling.

When the profile names openings and sign-offs for an audience, use exactly those.

## 3. Draft

Read `references/voice-checklist.md` for the patterns to match. The essentials:
- **Match the structure, not just the words.** How they open (straight to the point, or context first), how long their paragraphs are, whether they end with an ask, a thank-you or nothing.
- **Use signature phrases sparingly,** at most one per message and only where they'd naturally say it. Overused catchphrases read as parody.
- **Never use a word on their "never" list,** even when it's the obvious word.
- **Keep it shorter than you think.** Executives' real messages are usually shorter than AI drafts. Cut until removing anything would lose meaning.
- **Write only what the brief supports.** Where you need a fact you don't have (a date, a number, a name), put it in brackets — `[DATE]` — rather than inventing it.

## 4. Check before delivering

Run these checks on every draft. They're what make it safe to hand to a principal.

**Commitment check.** List every promise, date, number, decision, position or "we will" in the draft. For each, mark whether it came from the brief or whether you added it. Remove anything you added, or keep it bracketed and flagged. A chief of staff who drafts a promise the principal didn't make costs the principal credibility.

**Look for the source, if email, chat or documents are connected.** For each commitment you'd flag, and each one from the brief that's going to a wider audience than it was first said to, search the connected tools for where the principal said it. Search narrowly (the commitment's key words, the principal as sender, the last few months) and read only what you need to cite it.
- **Found:** cite it ("Maya's Jan 12 email to the cabinet: 'playbook draft by Feb 28'") and keep it flagged as *found, confirm*. Something said privately or to a smaller group isn't approval to say it more widely, and an older date may have moved.
- **Found, but different:** if the source has a different date, number or wording, flag the conflict and don't pick one.
- **Not found:** say so, and keep it flagged as before.
- **Say whose mail you searched.** A connected inbox is usually the chief of staff's, not the principal's, so "not found" may only mean it isn't in their inbox.
- **Searching doesn't widen the draft.** Nothing found in a search goes into the draft unless the brief calls for it, and the confidentiality rules (section 9) still apply. Never quote someone else's private email in the draft.

If nothing is connected, skip this step and flag as usual.

**"Would they actually say this?"** Read it as the principal. Check it against the example passages in the profile: sentence length, warmth, how they hedge or don't. Flag any line that sounds like a press release or an AI.

**Relationship and confidentiality check.** Check the reader against section 6 ("handle with care") and the whole draft against section 9. Anything sent widely may be forwarded; write accordingly.

**Personal messages.** Condolences, serious apologies and anything about someone's job or health land best in the principal's own words. Draft if asked, and say in one line that the principal should make it their own before it goes.

## 5. Deliver

Give the draft, then a short **Before you send** note:
- **Commitments to confirm:** each flagged item, where it came from (the brief, a source you found, or added by you), and any bracketed placeholders. If you searched, say what you searched.
- **Choices made:** register, length, anything deliberately left out and why.
- **Rules applied:** any standing rule or confidentiality rule that shaped the draft, including timing ("send after cabinet on Tuesday").

When the stance is genuinely open (firmer or softer, shorter or fuller), offer two versions with one line each on the trade-off. Otherwise give one.

Draft only. Never send anything in the principal's name. If the working agreement lets the chief of staff send this kind of message without review, say so, but leave the sending to them.

## 6. Learn from edits

The voice section gets better every time the chief of staff corrects a draft. When the user edits a draft or says "she'd never say that," work out the pattern behind the correction, not just the fix — "never opens with thanks," "says 'team,' not 'folks.'" Offer once to add it to the profile's voice section: "Want me to add that to the profile so future drafts get it right?" If they agree, give the exact line to add and suggest running "update my principal profile." Don't save it silently.

See `references/example-drafts.md` for a worked example.
