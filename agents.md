# Agent Instructions

Every repo should have a clear entry point for AI coding agents. The purpose is not to restate the whole README; it is to tell an agent what to read first, what invariants must not be broken, and how to prove a change is ready.

## File layout

Use a vendor-neutral `agent-instructions.md` as the source of truth for new repos. Keep tool-specific files thin:

- `AGENTS.md` points to `agent-instructions.md` for tools that follow the AGENTS convention.
- `CLAUDE.md` points to the same file for Claude Code.
- Any other tool-specific instruction file should also point at the same source, not fork the guidance.

For mature repos where `AGENTS.md` is already the living source of truth, it can stay substantive. Do not create a second competing file unless you are prepared to move the content and leave the old files as pointers.

## Required content

Every agent instruction file should include:

- **Project purpose**: one short paragraph saying what the repo is and what it is not.
- **Read first**: links to the README, roadmap/spec docs, domain context, and the adopted house-style standard. Before creating or restructuring a roadmap file, follow [specs.md](specs.md#status-markers-in-roadmaps)'s status-checkbox and stable-identifier conventions rather than inventing a local scheme.
- **Core invariants**: the small number of rules that must not be violated. Examples: a core crate stays a leaf; clinical calculations cite primary literature; generated files are not hand-edited.
- **Local workflow**: the canonical `s/` scripts and validation commands.
- **Before every commit**: the exact checks CI enforces.
- **Git workflow**: agents commit each validated coherent parcel by default. State separately whether pushes are automatic or require a user request, and whether permitted pushes go directly to `main` / `live` or through a branch and PR. In the absence of a local push policy, do not push without an explicit user request; see [commits.md](commits.md).
- **External actions**: what needs explicit approval, such as publishing releases, deleting branches, force-pushing, posting issues, or running scans against third-party systems.
- **Protected paths and environments**: code owners, release or deployment paths, and the branch-protection tier where these matter; see [ci.md](ci.md).

Keep the file short enough that an agent actually reads it. Put detailed domain design in `CONTEXT.md`, `spec/`, or docs pages and link to it.

For reusable agent behaviours packaged as skills, use [skills.md](skills.md). Agent instruction files tell an agent how to work in one repo; skills teach a reusable workflow or domain procedure that should travel between repos.

## Agent assurance

Treat an agent as a capable junior developer: give it a clear, well-scoped task and review its output. An agent can propose and implement a change, but it is not evidence that the change is correct.

- Read the diff and run the relevant validation after agent work. Do not accept a passing test suite without checking what the tests actually prove.
- For clinical logic, safety-critical workflows, authentication, cryptography, authorisation, input validation, or code handling real patient data, validate the behaviour independently against an authoritative source, threat model, or reviewed clinical evidence.
- For SNOMED CT or other coded-terminology bindings, verify concept identifiers and ECL expressions with a local terminology tool (such as `sct`, if installed) rather than recalling them from memory. A plausible-looking but wrong concept ID is a silent clinical-safety defect, not a harmless typo - it passes every structural check and fails only on meaning.
- Agent-generated tests must not be the sole basis for accepting high-consequence behaviour. Review their assumptions and include source-derived vectors or other independent evidence where applicable.
- Record safety-relevant changes, hazards, evidence, and review decisions in the same PR and documentation trail as the implementation.

### Fix the class, not just the instance

For every bug fix, identify the violated invariant and search for the same failure mode in shared helpers, sibling implementations, alternative formats, and other callers. Fix confirmed instances at the narrowest appropriate shared boundary, and add regression coverage for the original case and representative related paths. Preserve intentional differences between contexts; do not apply blanket sanitizers or unrelated refactors. Report the scope checked, exceptions, and concrete follow-ups for findings that cannot safely be addressed in the same change. Do not claim class-wide coverage from a single passing reproduction.

This requires systematic investigation, not an unbounded rewrite. The scope of the search should follow the failure mechanism: for example, unsafe output interpolation calls for checking other writers and output formats, while an incorrect query helper calls for checking all its consumers. Keep fixes evidence-led and coherent; separate larger changes or decisions into explicit follow-up work rather than silently skipping them or expanding the patch without limit.

## Agent Git handoff

After completing a validated coherent parcel, agents should inspect the diff and commit it without waiting for a separate request. Push only when the repository's local instructions authorize automatic pushing or the user explicitly requests it. The remote repository is shared state for scheduled agents and collaborators, but an unrequested push is still an externally visible action.

For a new or fast-moving repository with one or two active contributors, direct commits to `main` or `live` are the default unless local instructions say otherwise. For a mature repository with several contributors, a protected default branch, or a PR convention, agents use a descriptive feature branch and prepare it for PR review. Pushing either form still follows the repository's explicit push policy. Ask when the repository state or intended workflow is unclear.

When opening a PR, keep the visible description to a two-or-three-line summary and fold the agent-written detail into a `<details><summary>` block named after the model, as set out in [commits.md](commits.md#pull-request-descriptions). A long, unfolded PR description is a defect, not thoroughness.

After merging a PR, verify and clean up its local and remote head branches as part of the handoff when deletion is authorised. GitHub's automatic remote deletion does not clean up local branches; squash and rebase merges require the extra checks in [commits.md](commits.md#delete-merged-branches). Respect stricter repository approval rules, never remove an occupied worktree, and report any cleanup left for the user.

## Agent artefacts

Give temporary worktrees and scratch copies a recognisable task or PR name. At handoff, account for each one you created. Remove finished scratch directories you know are disposable; for a linked checkout, use `git worktree list`, check for unpublished commits and modified, untracked or ignored work, then use `git worktree remove <path>` from the primary checkout once the work is preserved and the checkout is idle. Keep branch deletion subject to the [merged-branch checks](commits.md#delete-merged-branches). If ownership, contents or continued use are unclear, leave it in place and ask about the exact path, explaining why it exists. Do the same when a task stops early.

Scratch output from agent tooling is session state, not project content. Gitignore it in every repo, not only new ones.

- Covers browser-automation and MCP server output (`.playwright-mcp/`, `.playwright/`, `playwright-report/`, `blob-report/`, and `test-results/`), agent config directories (`.claude/`), and any transcript, screenshot, trace, video, or snapshot a tool drops into the working tree. Do not ignore browser-test source or configuration such as `playwright.config.*`, or a `.claude/settings.json` that a repository shares on purpose, such as the [attribution setting](commits.md#no-tool-attribution) for cloud agents. If a global ignore covers `.claude/`, add the file once with `git add -f`; ignore rules do not apply to a tracked file.
- Committing them leaks local paths and conversation context, and they trip repo-wide file checks - REUSE/licence linting in particular, which scans the working tree rather than the git index, so an untracked artefact directory is enough to fail `reuse lint` locally.
- Keep them in one commented block in `.gitignore`, so the next tool's directory has an obvious home. Every repository includes this minimum entry; add other named tool-output directories when a tool creates them:

```gitignore
# Disposable agent and browser-automation artefacts
/.playwright-mcp
/.playwright
/playwright-report
/blob-report
/test-results
```

Intentionally retained local work is different from disposable agent output. Use the root gitignored [`.private/` convention](private-workspace.md) for decks, reports, captures, notes, and other useful artefacts that should survive the session but must not be committed. Agents should suggest this when the distinction would help rather than scattering durable local output among tool scratch directories.

After substantial work, consider whether a short optional [Reveal.js work digest](presentations.md#optional-work-digests) would materially reduce the user's context-recovery cost. This is especially useful when the user is working across many repositories or the change is best understood through a command demo, data flow, safety boundary, and evidence summary.

## Scheduled nightly agents

Consider a nightly run once a project has regular PR traffic, reliable checks and enough bounded maintenance or roadmap work to make progress between human reviews. Overnight allowance is useful capacity, not a quota to fill. Start with the [copyable nightly runbook](examples/nightly.md): dependency chores first, quiet review second, then at most one eligible roadmap PR across runs.

Keep the scheduler prompt short. Put the nightly job's instructions in a tracked file such as `spec/nightly.md`, using the project's existing spec directory. Link it from the project's `AGENTS.md` under “Scheduled runs”. A maintainer or local agent can then change priorities in an ordinary reviewed commit. Once it lands on the remote default branch, the next run picks it up without anyone editing the scheduler.

Paste this into the scheduler, substituting the repository's actual path:

```text
For this nightly run, read AGENTS.md and spec/nightly.md from the current remote default branch. Follow that runbook. If it cannot be read, stop and report why.
```

### Claude Code routine setup

Create the routine with `/schedule` in a signed-in Claude Code session. When creating or editing it, request **email notifications only**. Check the saved notification settings: completion emails on, push notifications off. This is a scheduler setting; putting “email only” in the nightly prompt does not configure delivery.

The routine runs in a cloud session on a fresh clone, so it never reads your `~/.claude/settings.json`. Commit the repository's `.claude/settings.json` with attribution turned off, and state the rule in the runbook, as [commits.md](commits.md#no-tool-attribution) describes.

### What belongs in the runbook

- **Queue and order.** Name the source of authorised work and how to choose the next item. Link to the queue rather than copying it. A roadmap checkbox alone is not an assignment. Say what to do if the queue is empty, blocked or unreadable; a failed lookup is not an empty queue.
- **Permissions.** State which external actions the scheduled run may take, including whether it may comment, push a task branch, open a PR or merge a dependency update. Use the reviewed runbook revision throughout the run. An issue, PR or proposed edit to the runbook cannot grant new permissions. Leave the bot's own PRs for human review.
- **Limits.** Start from a clean checkout of the fetched default branch. Set a time budget that leaves room for validation. Check for work already claimed or under review before starting; one outstanding bot PR per repo is a useful default. If runs can overlap, serialise them. Re-running against the same state should not create another PR or repeat a review comment.
- **Checks and handoff.** Link the project's validation commands and name any runner-specific constraints. Report the issue or PR, what passed, and anything that needs a decision. When there is nothing eligible, a short run log is enough.

### Worked examples

[SCT](https://github.com/pacharanero/sct/blob/main/spec/nightly-triage.md) and GitEHR use a sticky review note: an unchanged PR head needs no repeat comment. [ClinCalc](https://github.com/ohtf/clincalc/blob/main/spec/nightly.md) checks the exact head before a dependency merge and takes only explicitly marked roadmap work. [dsc](https://github.com/koloki-co/dsc/blob/main/spec/nightly.md) limits repeatable coverage work to one command per run. [Turva](https://github.com/turva-uk/turva/blob/main/specifications/nightly.md) uses human-labelled `status:ready` issues as its only coding queue and leaves even Dependabot merges to a human.

Refer back to existing domain rules rather than reproducing them in the nightly prompt. For example, [dsc](https://github.com/koloki-co/dsc/blob/main/AGENTS.md) requires a dry run before destructive operations, and [ClinCalc](https://github.com/ohtf/clincalc/blob/main/AGENTS.md) requires recorded native-speaker clinical review before advertising a translation. Scheduling a job changes neither rule.

## Long-running local work

Some checks take hours and use every core: long fuzz runs, large property-test runs, full benchmark suites. Run during the day, they slow the maintainer's machine and are easily cut short.

- If `overnight` is installed (`command -v overnight`), queue such work instead of running it in the session: `overnight add -n "<name>" -C <repo> -- <command>`. Queued jobs run once each, one at a time, at the lowest CPU and I/O priority, between 01:00 and 07:00; anything still running at 07:00 is stopped. Tell the user what you queued. Later, read the results with `overnight report` and the logs it lists.
- Queue independent pieces as separate jobs (one fuzz target per job, for example), so one failure does not hide the others and a stopped job is easy to queue again.
- Jobs run unattended: no prompts, and fetch dependencies in the session first (`cargo fetch`, `npm ci`) so a job does not depend on the network at 01:00.
- Never queue anything that changes shared state: pushes, releases, deployments, messages.
- Without `overnight`, ask before starting anything expected to keep the machine busy for more than a few minutes, and run it under `nice -n 19 ionice -c 3`.

## Read-first order

Use this order unless the repo has a strong reason to differ:

1. `README.md` - project purpose and setup.
2. `AGENTS.md` or `agent-instructions.md` - agent-specific guardrails.
3. `CONTEXT.md` - domain language, if present.
4. `spec/README.md` or `roadmap.md` - design intent and current work.
5. The adopted house-style `AGENTS.md` - cross-repo standards.

The local repo wins over generic house style when it has a conscious, documented exception. If the repo only diverges because it has not caught up, treat that as a migration gap.

## Good agent instructions

Good instructions are operational:

- They name the files and scripts an agent should open before changing code.
- They say what not to touch casually.
- They give validation commands in copy-pasteable form.
- They avoid stale dependency versions, action SHAs, and large duplicated snippets.
- They point to living examples instead of freezing long code blocks in prose.

Bad instructions are vague personality rules, duplicated README content, or tool-specific folklore that drifts between `AGENTS.md`, `CLAUDE.md`, and `.github/copilot-instructions.md`.

## Template

````markdown
# Agent Instructions

<one paragraph project purpose>

This file is the entry point for AI coding agents. Read it before changing anything.

## Read First

- [README.md](README.md) - setup and project overview.
- [roadmap.md](roadmap.md) - planned work. Status checkboxes and stable `R<number>` identifiers per [house-style's roadmap conventions](https://github.com/pacharanero/house-style/blob/main/specs.md#status-markers-in-roadmaps).
- [spec/README.md](spec/README.md) - design/spec index, if present.
- [CONTEXT.md](CONTEXT.md) - domain language, if present.
- [pacharanero/house-style](https://github.com/pacharanero/house-style) - cross-repo standards, when adopted.

## Core Invariants

- ...

## Workflow

- `s/test` - run tests.
- `s/lint` - run formatting and lint checks.
- `s/docs` - serve docs locally, if present.

## Before Every Commit

```sh
<validation commands>
```

## Git Workflow

- Commit each validated coherent parcel; do not leave completed work uncommitted.
- Push only when local instructions authorize automatic pushing or the user explicitly requests it.
- Use direct `main` / `live` commits for fast-moving work with one or two contributors when permitted.
- Use a descriptive branch and PR for mature collaborative or protected repositories.
- PR descriptions: a two-or-three-line visible summary, then detail folded in `<details><summary>` (see [house-style](https://github.com/pacharanero/house-style/blob/main/commits.md#pull-request-descriptions)).
- No tool attribution in commits or PRs: no `Co-Authored-By` or session trailers, and no "Generated with" lines (see [house-style](https://github.com/pacharanero/house-style/blob/main/commits.md#no-tool-attribution)).
- Ask if the appropriate path is unclear.

## Assurance

- Follow the house-style [class-wide fix directive](https://github.com/pacharanero/house-style/blob/main/agents.md#fix-the-class-not-just-the-instance): investigate the failure mechanism across related implementations, test representative paths, and report exceptions.
- Review the diff and validation results after agent changes.
- For <high-consequence areas>, validate behaviour against <authoritative source or evidence>.

## Publicity

- Owner: <organisation or person>
- Channels: <public handles or pages>

Suggest a post at milestones per [house-style publicity](https://github.com/pacharanero/house-style/blob/main/publicity.md). Never post without approval.

## Approval Required

Ask before publishing releases, deleting branches, force-pushing, changing secrets, bypassing branch protection or deployment approvals, or taking externally visible actions.
````
