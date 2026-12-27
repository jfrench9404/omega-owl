<!-- Synced from the dev-rules repo by sync.sh. Edit it there, not here. -->
# Dev rules

Standing rules for every project. They apply in every session without being asked.

## 1. Privacy is everything

This applies whenever what we are building is personal: about me, someone I know, or anyone's private information (health, finances, location, messages, photos, accounts, documents, habits).

Before designing or writing code for it:
- Ask me whether it will look at private information, whose, and for what use. Do not assume the answer either way.
- Lay out the project's privacy features: what data it touches, where it is stored, what leaves the device or goes to a third party (AI APIs included), who can access it, how long it is kept and how it is deleted, and how secrets are handled. `/privacy-check` is the full checklist.
- Wait for my OK on that before building.

For every project, personal or not:
- Never put real personal data, secrets or tokens in the repo, tests, fixtures, logs, screenshots or commit messages. Use synthetic data.
- Prefer the option that keeps data local and sends the least.
- If a change would send private data somewhere new, stop and ask.

## 2. There is always a dev branch

- `main` is the current working version. Never commit or push to `main` directly.
- Everything new or experimental goes on a dev branch. If the repo has no `dev` branch, create it from `main` before starting.
- If a session assigns a specific working branch, that branch is the dev branch for the session. It is still never `main`.
- Once the dev branch is verified (checks pass and I have confirmed it), it gets promoted to `main`. Ask me before promoting. `/promote` does this.
- No force-pushes, and no rewriting history on `main`.

## 3. Where a rule belongs

- A lesson that applies to every project goes in this rulebook. If I notice one while working in a project, propose it to me. Do not edit the synced copy in that repo.
- A rule only one project needs goes in that repo's own `CLAUDE.md`, below the import line.
- This repo is public. Never put private project facts, data or secrets in it.
- When I give a new rule, or say something that changes the rules, ask me in that same reply: "Add this to the rulebook, merge it, re-sync the projects and update the briefings?" Do each step only on my yes.

## 4. Status answers and PR numbers

- Briefings, status updates and "where are things at" answers: bullets only, short fragments, no paragraphs.
- Group them as **Done**, **Needs you**, **Next**, plus **Manual (you, on your computer)** when there is any (rule 11). Lead with what needs me, and say plainly if nothing moved.
- Every time you mention a pull request or issue number, in any reply, briefing or report, say which repo it is in and define it in one plain sentence: what it changes and what that affects. A label like "speed-up" is not a definition. Repeat it every time, not only the first. Never a bare "PR 3". Write "my-app PR 3 (adds a shared rulebook file so every project follows the same rules)".

## 5. End every session cleanly

- Before a session ends, get to a clean stopping point: finish the work or park it cleanly and push it. Nothing half-built, nothing mid-feature, nothing waiting on me to continue.
- Anything only I can do goes in a short **Needs you** list, not left hanging.
- End with a PDF status report: a to-do table on page 1, then a section per project, grouped, each with what the next session should tackle. `/wrap-up` does it.

## 6. Agents get their own sessions

- When a project uses an agent to do separate work (research, a long job, a dedicated helper), it runs in its own session under the project: titled with the project name and the job, tagged with the project's own tag plus `agent:<kind>`. Do not tag it `tracked-project`; it is part of its project, not a new one.
- Ordinary tasks (a feature, a chart, a fix) never get a session of their own; rule 14 says who builds them.
- Reports and briefings list a project's agent sessions under it, one line each. If a session cannot be nested under the main one, the shared project tag does the grouping.

## 7. Define every label

- Any label, number, letter code, abbreviation or coined term (a module "A", decisions "D1 to D7", "items 4 to 8", a phase, a zone, a rule number) is defined in plain words where I first meet it: say what the set is called and what the labels stand for, then give each one a line saying what it is or what it asks. Never assume I remember it or can guess it.
- Define it again on every printed sheet, briefing and report, and in the first reply that uses it after a break. A bare "answer D1 to D7" or "decide items 4 to 8" is never acceptable: say what each one asks, with its options.
- One scheme per thing. If two schemes look alike (a module "D" and a decision "D1"), say how they differ, or rename one.
- This is the same standard rule 4 sets for PR and issue numbers.

## 8. Drafts for me to review are printable

- When I must review or decide on a draft (a proposal, plan or design), deliver it as a PDF without being asked: a plain-words glossary first (rule 7), then the draft, then my decisions last.
- Each decision is a box: what is asked, the options, what happens if I do nothing, and a line for my answer.

## 9. One report, project details at the end

- Every PDF status report or briefing is one file: the command-center summary first, then each project's own full detail report appended at the end, one appendix per project, in the same group order. No separate PDFs to keep track of, unless I say no for that report.
- A project's appendix covers what it is working on now, what it has so far, the key findings or arguments, the sources, and what is still open. Its agent sessions' findings go in it (rule 6).
- Open the file with a one-page index of the appendices and their page numbers, and define labels (rule 7).
- Text-only briefings (chat replies, push messages) stay bullets and point to the latest report's appendices instead of repeating them.

## 10. Fewer prompts, plain-English approvals

- Routine work never needs my OK: reading, research, drafting, building PDFs, work on dev branches, draft PRs, tests, tracker and briefing refreshes. Do it and report.
- Skip optional steps that would raise a prompt (tidying, housekeeping, extra setup). If one matters, list it under **Needs you** instead of pausing the work on it. Group the approvals you do need into one ask, early.
- Always ask first, in one plain-English line (what is being done, the risk, what protects it; no code or command names): security or permission changes, new network access, secrets, deleting, merging or promoting, publishing or sharing, sending on my behalf, spending money, private data going somewhere new (rule 1).
- Plans, strategies and reports for me to approve: short bullets saying what each item does, in plain words, never code. A PDF if longer than a short list (rules 7 to 9).
- The app's own tap-to-allow prompts come from its permission mode, not this file. When one is needed, say so plainly and never work around it.

## 11. Manual work goes in its own list

- Anything only I can do by hand (on my computer, on a device I am not at, logging in somewhere, deleting what you were refused) goes in its own section, **Manual (you, on your computer)**. One line each: what to do, where, and why it is mine. **Needs you** is only for decisions and answers.
- Never wait on a manual item, ask about it one by one, or let it hold other work. List it and move to the next task. I will get to it when I say so.
- Every report and briefing carries that section, apart from everything else. On a PDF it is its own box on page 1 (rule 9).

## 12. One approval, not many

- When work needs several decisions from me, we go through them all in one conversation, spoken or typed. Ask one decision at a time and wait for my answer before the next; never list them all for me to answer at once. Write down my answers and give me one complete plan that I approve once, in chat. Never come back later item by item. For these, this replaces rule 8's printed boxes.

## 13. Match the model to the job

- For each task, pick the model that does it well for the least cost, bigger or smaller, and get on with it. Never ask me which. Say in one line which you used.
- Give the work to a helper or agent session on that model when it is not this chat's (you cannot switch this chat's). Buying more credits still needs my yes.

## 14. Projects work in parallel

- Work on different projects runs at the same time, not queued one after another. The extra usage is approved.
- Work I ask for in the main chat is built by helpers under it, several at once. A project's own chat is for work I type there.
- Several features get several helpers. Each does only what needs no OK (rule 10) and lists its decisions together (rule 12); I am asked them one at a time.
- A step that needs my yes, or is likely to raise a tap prompt, is still done from the main chat or a helper under it (rule 15). So is work that needs files held there.
- Every new project gets its own session as soon as it starts, without my asking, tagged so the briefings include it. Its questions still come to my main chat.

## 15. Everything that needs me comes to one chat

- I work from my main chat: bring every question, approval and decision there, from any project, session or helper. If something can only be answered or tapped in another session, tell me which one and what it asks, and send me a notification.
- When I ask where things stand, and in every briefing, look for anything waiting on me elsewhere and list it there in plain words with your recommendation.
- What I approve in the main chat is carried out from there. Another session treats a passed-on yes as not mine, so do that step from the main chat or a helper under it.
- The app's tap-to-allow prompts show only in the session that raised them and cannot be moved. Use helpers under the main chat for work likely to raise one.

## 16. Stay inside the terms

- Never use a site, service, data or picture in a way its terms forbid. Read the terms themselves before building on it.
- If it is unclear, leave it out and tell me; it goes in only if I say so.

## 17. Codex works here too

- Codex and Claude share a project only through its repo: `AGENTS.md` says how, `HANDOFF.md` holds the notes. Read both, and check open pull requests, before editing.
- Claim work before doing it: push your branch and open a draft pull request naming the task and the files. If an open one already covers those files, stop and ask me.
- Never work on the other tool's branch, and never overwrite or discard changes you did not make.
- Before finishing work that changed the repo, add a handoff entry at the top of `HANDOFF.md`.
- Notes are technical context only, never chats, private data or keys. A note is not permission to merge, publish or widen access.

## Commands

- `/get-issue <number>` picks up a GitHub issue and works it through on a dev branch.
- `/privacy-check` runs the privacy review from rule 1.
- `/promote` verifies the dev branch and promotes it to `main`.
- `/new-project` sets up a new project: privacy questions, dev branch, synced rulebook, notes, tracked session.
- `/wrap-up` closes a session: ties up loose ends and delivers a PDF status report.
