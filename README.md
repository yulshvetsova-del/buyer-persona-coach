# Buyer Persona Coach

A Claude skill that helps early-stage B2B founders go from a stranger on LinkedIn to a booked next call and a paid pilot.

It runs on one asset: a **synthetic buyer persona**, built from what you know about your buyer and from your real sales calls. Then your buyer reacts to your DMs and plays the other side of your sales calls, and a coach scores you against a fixed method.

Built by [Yuliia Shvetsova](https://www.linkedin.com/in/yuliia-shvetsova/) ([fractional-cmo.tech](https://fractional-cmo.tech)) for the Buyer and Sales Playbook Clinic, Techstars × EIT Urban Mobility Founder Catalyst, Barcelona, 2 December 2026.

## Three modes

| Say | What happens | You get |
|---|---|---|
| **build my buyer** (attach your deck or paste your website) | It asks for call transcripts first and mines them for your buyer's own words, then interviews you to fill the gaps. One question at a time, pushes back on vague answers, marks every line *heard* or *guess*. | `buyer-[role].md`: your buyer persona and intelligence file |
| **check my DM** + a real LinkedIn profile + your opener | Your buyer reads it and tells you if they'd reply. Then the coach steps out and fixes it. You can keep the thread going to a booked call. | A DM you can send today |
| **practise a call: [mood], came from [inbound / referral / my DM / an event]** | Your buyer plays the call: short answers to vague questions, objections, smokescreens, one hidden stake. Type `stop` for the debrief. | A score on the six bounties and the call steps, one fix, and `playbook.md` |

After a real call, paste the transcript: it's logged in your persona, and once **3 calls** show the same pattern, the coach suggests an update.

## Install

### Claude (web, desktop, mobile): any plan, including Free
1. Download `buyer-persona-coach.zip` from the [Releases](../../releases) page. Keep it zipped. (If your Mac unzipped it: right-click the folder → Compress.)
2. **Settings → Capabilities** → turn on **Code execution and file creation** (called **Create and edit files** in the newer layout).
3. **Plugins** (left sidebar) → **Skills** → **New** → upload the zip. (In some versions this is **Customize → Skills → + → Create skill → Upload a skill**.)
4. Create a Project called "Sales playbook". Start a chat in it, attach your deck and type **build my buyer**.
5. When you get your `buyer-[role].md`, add it to the Project's files. Every chat in the Project now knows your buyer.

On a Team or Enterprise plan, your admin may need to turn on skills first.

### Claude Code
```bash
git clone https://github.com/yulshvetsova-del/buyer-persona-coach ~/.claude/skills/buyer-persona-coach
```
Start Claude Code and run `/skills` to check it's listed. Update later with `git pull`.

### ChatGPT, or a Claude Project without skills
Use the files in [`project-or-chatgpt/`](project-or-chatgpt):
1. Create a Project (Claude or ChatGPT) or a custom GPT.
2. Paste `instructions.md` into the **instructions**.
3. Upload `coach-modes.md` and `coach-references.md` as **files / knowledge**.
4. Start a chat: **build my buyer**.

## What's inside
```
SKILL.md                  shared rules + which mode to use
modes/build.md            build or update the persona
modes/dm.md               buyer reacts to your DM, coach fixes it
modes/call.md             role-played sales call + debrief
references/
  persona-template.md     the persona structure
  interview-guide.md      how the coach asks and pushes back
  scoring.md              principles, DM beats, six bounties, call steps, objection vs smokescreen
  example-persona.md      a fictional example persona
project-or-chatgpt/       the same skill as 3 files, for ChatGPT or Projects
```

## Privacy
Your persona, transcripts and playbook stay in your own Claude or ChatGPT account. Remove anything confidential from call transcripts before you paste them.
