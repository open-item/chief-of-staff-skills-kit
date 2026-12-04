# Chief of Staff Skills Kit — Quick Start

**Version 1.0 · December 2026 · Created by Ryan Foote**

Skills that make your AI assistant work like a sharp deputy who knows your principal: it preps their meetings, keeps track of every commitment, frames decisions so they get made, drafts in their voice and sorts the requests that land on their desk.

**Time to set up:** about 5 minutes to install, then 10–30 minutes for the setup interview.

---

## What's in the kit

| Skill | What it does | Try saying |
|---|---|---|
| **cos-setup** | Interviews you about your principal and builds their profile. Start here. | "Run setup" |
| **cos-briefing-pack** | Short meeting briefs, or a daily or weekly pack for the calendar | "Brief Maya for tomorrow's meetings" |
| **cos-action-ledger** | Turns meeting notes into decisions and actions with owners and dates; weekly sweep of what's slipping | "Here are my staff meeting notes — update the ledger" |
| **cos-decision-memo** | One-page decision memos with real options, plus a red-team mode | "Help me frame the pricing decision for Maya" |
| **cos-voice-drafting** | Drafts in your principal's voice, then checks every commitment in the draft. If email is connected, it looks for where they said it | "Prep Maya's all-hands remarks and likely Q&A" |
| **cos-request-triage** | Sorts incoming requests into five buckets with a reason for each, drafts the replies, and turns your overrides into proposed rule updates. The first run sets up where requests come from: connected email, chat and calendar, or pasted in | "Triage these for Maya" |

The **principal profile** is what makes the kit yours. The setup interview creates it as a fifth skill, `principal-profile`, which every other skill reads every time. Without it they still work, but generically.

---

## Step 1: Install the skills

### In Claude (web, desktop or mobile)
1. Make sure **code execution and file creation** is turned on in your settings. Skills need it.
2. Go to **Customize → Skills**.
3. Click **+**, then **Create skill**, then **Upload a skill**.
4. Upload `cos-setup.zip` from the `install` folder.
5. Repeat for the other zips in the `install` folder. Upload each zip separately and don't unzip them first.

On a Team or Enterprise plan, your organization's owner may need to turn skills on first.

### In other AI tools that support Agent Skills
Many AI tools now read the same skill format. Copy the folders from the `skills` folder into your tool's skills folder. For example, in Claude Code that's `~/.claude/skills/`. Check your tool's documentation for its location.

---

## Step 2: Run the setup interview

Start a new conversation and say **"Run setup."**

- Choose **quick** (about 10 minutes) or **full** (about 30 minutes, best results). You can stop and finish later.
- **Shortcut:** share your principal's OKRs or priorities, an org chart, or a few emails they wrote. You'll get fewer questions and a better voice match.
- You can use initials or roles instead of names.
- **New in the role?** Say so. When you don't know an answer, it marks it and gives you a list of questions to ask your principal, a ready-made agenda for your next one-on-one.

At the end you'll get a `principal-profile` skill. Install it the same way as the others.

**Support more than one executive, or draft for others?** Say **"Add another executive."** You can choose a full profile or a five-minute short profile (their voice, main audiences and confidentiality) for someone you only write for now and then. Each executive gets their own profile, `principal-profile-[firstname]`, and the skills never mix one person's context with another's. Mention the executive's name when you ask for work: "Draft Dev's section of the all-hands."

> **Keep your profile private.** It holds sensitive working context about your principal. Keep it in your personal skills; don't share it or upload it anywhere shared.

---

## Step 3: Try these first

1. **"Brief [principal] for tomorrow's meetings."** If your calendar is connected, it reads it. If not, paste your meetings in.
2. **"Here are my notes from [meeting]. Update the ledger."** Paste your existing tracker too, or let it start a new one.
3. **"Help me frame a decision on [issue]."** Then try **"Red-team this."**
4. **"Prep [principal]'s opening remarks and likely Q&A for the all-hands."** Or try a reply, an announcement or a board cover note. Check the "Before you send" note. It lists every commitment in the draft and where each one came from.
5. **"Triage [principal]'s requests."** The first time, it asks where requests for your principal arrive and sets up what it can read. Usually that's your own connected inbox, chat and calendar. Your principal's inbox usually isn't connected, so paste in anything from places it can't read. Every triage starts by saying what it read and what it didn't.

---

## Getting the most out of it

- **Connect your apps.** Calendar, email, chat and documents give the skills real material to work with. The skills check them before asking you for something you already have, show you where anything they find came from, and ask you to confirm it before relying on it. A connected inbox is usually yours, not your principal's, so the skills say whose mail they read. Everything also works when you paste things in.
- **Everything is a draft.** The skills never send anything on your or your principal's behalf. You review, then you send.
- **Refresh the profile every quarter.** Say **"Update my principal profile."** Priorities and relationships go stale fastest.
- **When a draft misses**, tell it what was wrong. If it's a pattern ("she'd never say that"), update the profile so it sticks.
- **Customize freely.** Each skill is plain text. Open a `SKILL.md` to change templates, lengths or checks to match how you work.

---

## Upgrading from v1.0

Install the new zips from the `install` folder, replacing your existing copies of the kit skills. Your `principal-profile` keeps working as is. You don't need to run setup again.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| A skill doesn't seem to kick in | Name it directly: "Use cos-briefing-pack to…" |
| Outputs feel generic | Check that `principal-profile` is installed and turned on. |
| Upload fails | Upload the zip as it came. It must contain the skill folder, not loose files. |
| Drafts don't sound like your principal | Run "Update my principal profile — voice section" and share two or three real samples. |

---

*Chief of Staff Skills Kit v1.2, created by Ryan Foote, part of the AI for Chiefs of Staff series. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): share and adapt it freely, with credit. See LICENSE.md. Questions or feedback: reply to the [Open Item](https://openitem.substack.com) newsletter.*

*Outputs are drafts for your review. You're responsible for what gets sent and decided. Not affiliated with or endorsed by any AI provider.*
