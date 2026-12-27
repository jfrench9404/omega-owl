---
name: new-project
description: Set up a new project the right way. Privacy questions first, then a dev branch, the synced rulebook, project notes, and a tracked-project session so the daily and weekly briefings pick it up.
disable-model-invocation: true
argument-hint: [project name, optional]
---

Set up a new project: $ARGUMENTS. Ask one question at a time, keep replies short, and stop at any problem instead of pushing on. Follow the rules in CLAUDE.md throughout. Never merge or promote anything; every change goes in as a draft pull request for me to approve.

1. **Ask first.** Ask me, briefly, and wait for each answer: what it is called, what it does in one line, whether the repo exists yet (some projects, such as research, have none), whether it is personal or work, and which group it belongs to: `company`, `personal` or `research`.
   - If it is work (an employer's or a client's material), stop. Personal repos never hold work material. Ask me where it belongs instead.
   - If it is personal or touches anyone's private information, run the `/privacy-check` steps and wait for my sign-off before building anything.
2. **Repo and dev branch.** If the repo does not exist, create it private (if your tools cannot, tell me exactly what to do). Make sure a `dev` branch exists, created from `main`. Never commit to `main`.
3. **Sync the rulebook.** From a dev-rules checkout, run `./sync.sh <path-to-repo>` onto a small branch off `main`, and open a draft PR. Never hand-edit the synced `.claude/` copy.
4. **Project notes.** Read the repo's existing `CLAUDE.md` first and keep it. Below the import line add only what is specific to this project: what it is, the rules only it needs (secrets, data limits), how to check it, and where it stands. Do not repeat the shared rules, and put no real data or secrets in it.
5. **Make it trackable.** Create a session for the project tagged `tracked-project`, its own tag and `group:<name>` (the group I chose), titled with the project name, with the repo as its source (no source if it has no repo). Its first job is read-only: read the repo if there is one, give a short status, ask me one question, change nothing. The daily and weekly briefings find projects by that tag, so this is what puts the new project in them. If you cannot create sessions, tell me the title and tags to set up by hand.
6. **Report.** One short table: what was created, which PRs wait for my approval, and what is still undecided. Nothing is done until I have approved the PRs.

Keep anything private out of the dev-rules repo itself: it is public.
