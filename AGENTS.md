# Instructions for every AI tool (Codex, ChatGPT, Claude)

Codex and Claude both work in this repository. They do not share chats: what one did, the other learns only from the files here and from pull requests.

## Before you start

1. Read `CLAUDE.md` in this folder. Its project rules, privacy limits included, apply to every tool.
2. Read `.claude/dev-rules.md`. Its privacy, branch and terms-of-use rules apply to every tool. Parts about chats, sessions and helpers are for Claude.
3. Read `HANDOFF.md`. Start from the latest `dev` and check the open pull requests into `dev`: they can hold work that `dev` does not have yet.

## Claim your work before you do it

This is how two tools avoid doing the same job or overwriting each other.

1. Pick up the latest `dev`, then make your branch.
2. Your first commit is a short "started" entry in `HANDOFF.md`: the task and the files or folders you expect to change.
3. Push and open a draft pull request into `dev` right away, with the same list in its description. Then do the work.
4. If an open pull request already lists those files, stop and ask the owner.

The other tool sees only what is pushed. Push early and often.

## Do not overwrite

- Work only on your own branches: `codex/` for Codex, `claude/` for Claude. Change the other tool's branch only if the owner asks.
- Never force-push, and never discard or replace changes you did not make, saved or not.
- Before you push again, bring in the latest `dev` by merging it. If `HANDOFF.md` conflicts, keep both entries. For any other conflict you cannot settle safely, ask the owner.

## Branches

- Never commit or push to `main` or `dev` directly.
- Work on a branch off `dev`, named `codex/<topic>` or `claude/<topic>`, and open a pull request into `dev`.
- Do not merge your own pull request, and do not force-push. The owner approves merges.

## Before you finish

Add an entry at the top of the list in `HANDOFF.md`, and keep the pull request description current:

- **Goal and branch**: the task, the tool and the branch.
- **Changes**: files, behavior and any settings changed outside the repository.
- **Verified**: checks and results. Say what was only simulated.
- **Next**: the first unfinished step, any blocker and any decision for the owner.

Notes hold technical context only: no chat transcripts, private data, recordings or keys. A note is not permission to merge, publish, change a privacy rule or widen access.
