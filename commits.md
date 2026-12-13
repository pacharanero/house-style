# Commits And Changelog

Use conventional commits so changelogs, release notes, and repo history can be generated rather than hand-curated from memory.

## Commit style

Use:

- `feat:` for user-visible capability.
- `fix:` for bug fixes.
- `docs:` for documentation-only changes.
- `ci:` for CI workflow changes.
- `test:` for tests.
- `refactor:` for code movement with no behaviour change.
- `chore(deps):` for dependency bumps.
- `chore(release): vX.Y.Z` for release commits created by `s/version++`.

Use a scope when it helps: `feat(cli):`, `fix(docs):`, `ci(release):`. Do not invent elaborate scopes that only make history harder to scan.

## Message body

Each commit should be one coherent change that can be understood, reviewed, reverted, and, where useful, cherry-picked on its own. Split unrelated cleanup from functional work. Add a body when the reason is not obvious from the diff. Good bodies explain tradeoffs, migration notes, or why a surprising choice is deliberate. Do not restate the file list.

## No tool attribution

Commits and pull requests carry no attribution that a tool adds by default: no `Co-Authored-By` trailer naming an AI model, no session-link trailer such as `Claude-Session`, and no "Generated with ..." line or session link in a PR description. A PR records agent authorship once, in its [`<summary>` line](#pull-request-descriptions). The tool lines repeat that on every commit, and their session links lead to pages other readers cannot open.

Turn the lines off in the tool instead of deleting them by hand. For Claude Code, set `attribution` in `~/.claude/settings.json`:

```json
{
  "attribution": {
    "commit": "",
    "pr": "",
    "sessionUrl": false
  }
}
```

A cloud session, including a scheduled routine, works on a fresh clone and never reads that file. A repository with cloud or scheduled Claude Code agents commits the same setting in its shared `.claude/settings.json`, and states the rule in its [nightly runbook](agents.md#scheduled-nightly-agents), because Claude Code ranks written instructions about attribution above its defaults. Keep the explicit three-key form: the shorter `"attribution": false` needs Claude Code v2.1.281 or later, and earlier versions reject it and skip the whole settings file. [dsc](https://github.com/koloki-co/dsc/blob/main/.claude/settings.json) does both.

Trailers already in published history stay: removing them would mean rewriting and force-pushing shared branches.

## Commit, push, and branch workflow

Commit validated, coherent work regularly without waiting for a separate request. Push according to the repository's local workflow; if it does not explicitly authorize automatic pushing, wait for a user request. The remote is the shared source of truth for people, CI, and scheduled agents, but pushing is externally visible and distinct from recording a local commit. Do not end a completed agent task with a dirty worktree by default.

Use commits as small, semantic parcels: one feature slice, fix, refactor, documentation change, or dependency update. A parcel should be safe to review and revert independently. Do not make a single end-of-day dump commit, and do not split tightly coupled implementation, tests, and required documentation merely to create more commits.

Choose the integration path from the repository's maturity and collaboration model:

| Repository state | Default workflow |
| --- | --- |
| New or fast-moving work with one or two active contributors and no `main` PR requirement | Commit directly to `main` or `live` in coherent parcels; push when the local policy or user authorizes it. |
| Mature repository with regular contributors, protected `main`, or a local PR convention | Create a descriptive branch from current `main` and commit parcels to it; push and open or update a focused PR when authorized. |
| Unsure which applies | Ask before changing branches or pushing. |

Use a concise, descriptive branch name such as `feat/export-report`, `fix/login-timeout`, or `docs/deployment-trust`. Keep it scoped to one coherent change. Rebase or merge the current `main` according to the repository's local convention, then delete the branch after the PR lands.

Before pushing, inspect `git status` and the staged diff, run the applicable validation, and ensure no secrets or unrelated user changes are included. Before starting work, fetch the remote and inspect the branch state. If another contributor's uncommitted changes conflict with the task, stop and ask; otherwise leave them untouched.

An agent may leave work uncommitted only when the user explicitly asks, validation is blocked and the partial state would misrepresent a completed parcel, or the repository's local instructions require review before committing or pushing. State the reason clearly in the handoff. Publishing releases, force-pushing, bypassing protections, and other externally consequential actions still need the approval required by local instructions.

## Changelog

`CHANGELOG.md` is generated by git-cliff in Keep a Changelog shape. The release script regenerates it in the same commit as the version bump, before the tag is created.

The changelog should be useful to a user:

- Features and fixes matter.
- Routine dependency bumps usually do not, unless they fix a security issue or change supported platforms.
- Release commits themselves should be skipped by the changelog config.

[`koloki-co/dsc`](https://github.com/koloki-co/dsc/blob/main/cliff.toml) is the reference `cliff.toml` shape. Copy from a living repo rather than recreating a config from scratch.

## Release commits

Release commit format is exactly:

```text
chore(release): vX.Y.Z
```

Do not hand-edit a release commit after tagging. If something is wrong, fix forward with a new commit and release again as needed.

## Dependency commits

Dependabot PRs should land as `chore(deps): ...` unless the dependency update directly fixes a user-visible bug. Grouped routine minor/patch PRs are expected; high/critical security fixes can be reviewed and merged outside the weekly routine.

## Pull request descriptions

A reviewer should be able to tell what a PR is for, and whether it needs their attention, in a few seconds. Agents write accurate, complete PR descriptions, but the length puts readers off before they find the point. Put the short summary in view and fold everything else, following Simon Willison's [details-summary pattern](https://simonwillison.net/2026/Nov/9/details-summary/).

- **Opener, always visible: two or three lines at most.** Say what the PR achieves and why, in plain language. Add how it was done only where that is the point of the PR. A screenshot, or short command output, can replace a paragraph. Leave out file lists, test counts, and process narration. Check the opener against [writing.md](writing.md#patterns-to-avoid).
- **Everything else goes inside `<details><summary>`.** Rationale, design alternatives, verification steps, test output, and follow-ups can all go there, in as much detail as is useful. GitHub renders the block collapsed.
- **Name the author in the summary line.** For agent-written detail, use the model name and effort level where it is known, for example `<summary>Claude Opus 5.5 (medium effort)</summary>`. For a human author, use a description such as `<summary>Implementation notes and verification</summary>`. This line is the PR's only attribution; tools add none of their own ([No tool attribution](#no-tool-attribution)).
- **Keep required review signals in the opener.** Breaking changes, migrations, security or clinical-safety impact, and anything the reviewer must decide go in the visible lines, not in the folded detail.
- **Keep the opener up to date.** When the PR changes scope during review, rewrite the opener. Do not leave it describing the first push.

Remember the tag order as "details-summary": `<details>` wraps everything, and `<summary>` is its first child. Leave a blank line after `</summary>` so the Markdown inside renders.

```markdown
Rejects unrecognised `config.toml` keys at load time, so a typoed strictness setting can no longer silently fall back to its lenient default.

<details>
<summary>Claude Opus 5.5 (medium effort)</summary>

## Problem

...

## Verification

...

</details>
```

The [PR template](examples/new-repo-template/pull-request-template.md) follows this shape.

## Squash and merge

For ordinary feature PRs, squash or merge according to the repo's local preference. For release PRs in the CI auto-tag cascade, prefer merge commits so the `chore(release): vX.Y.Z` commit survives unchanged and git-cliff can skip it reliably.

## Delete merged branches

A merged branch has served its purpose. Left behind, branches accumulate until the graph no longer shows which work is live, and a stale branch invites someone to build on a base that has already moved.

- **Turn on "Automatically delete head branches"** in the repository settings, so GitHub deletes the remote branch when the PR merges. Enable and verify this when creating a repo, as part of the [bootstrap runbook](new-repos.md#bootstrap-runbook).
- **Clean up the local branch as part of the merge handoff.** When the user has authorised branch deletion and local policy permits it, use `gh pr merge --delete-branch` and verify the result. If merging is queued or auto-merge is enabled, a successful command is not proof the PR has merged: check its actual state before local cleanup. GitHub's remote-branch setting does not remove branches in existing clones.
- **Prune stale tracking refs** with `git fetch --prune`, or set `git config --global fetch.prune true` once. Deleting a branch on the remote does not remove another clone's tracking ref.
- **Verify the exact branch before deleting it.** Confirm the PR is merged into the intended base, the local branch tip matches its merged PR head, and no worktree has the branch checked out or contains work to preserve. Fetch the base and check that the merge is present. Prefer `git branch -d` for an ancestor-merged branch. A squash or rebase merge can incorporate the work without making the original commits ancestors, so an ancestry failure alone does not mean the work is unmerged. Compare the PR's complete change with the recorded merge result, taking subsequent base changes into account; do not rely on the current branch names, a gone upstream, or equal-looking commit subjects. Only use `git branch -D` for that exact branch after equivalence and deletion approval are established. If the tip has moved, the change differs, the merge cannot be verified, or a worktree is in use, stop and ask; never force-remove a worktree or bulk-delete branches as cleanup.
- **Respect deletion approval.** A request to review or merge a PR is not itself permission to delete branches where local instructions require separate approval. A standing, explicit user or repository policy may authorise cleanup of verified merged branches; otherwise ask first and report the leftover branch. Never bypass branch protections or another repository's deletion rules.
- **Leave other people's forks alone.** A contributor's fork appearing as a remote is not clutter to tidy: their branches are theirs, and the tracking refs cost nothing.

The end state to aim for is a repository whose branch list is `main` plus whatever is genuinely in flight.
