---
name: wrap-up
description: Close the session cleanly. Tie up loose ends, then deliver a PDF status report with a to-do table, the overall status and a section per project, grouped, with what the next session should tackle.
disable-model-invocation: true
---

Close this session at a good stopping point so I can move on with my day. Keep it short, bullets only.

1. **Tie up loose ends.** In every repo touched: uncommitted changes, unpushed commits, test servers or background jobs you started (stop only those), half-done edits, open questions you still need answered. Finish what is small. Park the rest cleanly: committed and pushed on its dev branch and noted in its PR. Nothing half-built and nothing mid-feature. Never merge or promote without my go-ahead.
2. **Collect the state.** Per project: what was done this session, what is being worked on, open PRs and their checks, what needs me, what is next. In a hub session, also read the projects' own sessions (the ones tagged `tracked-project`) and their repos.
3. **Build the PDF.**
   - Page 1: a one-line headline, at most four overview bullets, then a **Things you need to do** table with columns Project, What to do, About. One row per action, grouped by project, short enough to fit on the page. Name every PR with its repo and define it in one plain sentence (rule 4). If the report uses any module name, numbered or lettered list or code, add a short **Labels used in this report** box defining each (rule 7).
   - Right under that table, a separate box **Manual (you, on your computer)**: only what I must do by hand, one line each (what, where, why it is mine). The to-do table holds decisions and answers only (rule 11).
   - Page 2: a table of projects with status and what is open, then one section per project, **grouped**. Group projects by the `group:<name>` tag on their session, in this order: `company`, `personal`, `research`; anything untagged goes under "Other". Put each group's name as a heading. Display names for groups belong in the report only, never in this repo.
   - Each project section: **Done**, **Working on**, **Needs you**, then **Next session should tackle** (numbered, 3 to 5 items, in order). If the project has agent sessions (rule 6: they share the project's own tag and carry an `agent:<kind>` tag), add one line each under **Working on**: the job, its state and its main finding.
   - Appendices (rule 9): after the summary, append each project's own full detail report to the same file, one appendix per project in the same group order: what it is working on, what it has so far, key findings or arguments, sources, what is still open. Put a one-page index with page numbers right after page 1. Never deliver the appendices as separate PDFs unless I say so.
   - Bullets, short fragments, dated. Use whatever PDF tool is available (the pdf skill, or reportlab or similar).
   - No secrets, tokens or real personal data in it. It is private: never commit it to a repo, and never put it in a public one. Save it in the session's scratchpad or working folder only.
4. **Deliver it.** Send me the file with a one-line caption.
5. **Confirm the stop.** Two bullets: everything is at a clean stopping point, and what (if anything) only I can do.
