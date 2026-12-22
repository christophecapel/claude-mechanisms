![Banner Alt Text](banner-claude-mechanisms.png)

![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)
![Built for](https://img.shields.io/badge/Built%20for-Claude%20Code-orange.svg)
![Version](https://img.shields.io/badge/version-v3.7-blue.svg)
![Stability](https://img.shields.io/badge/stability-stable-brightgreen.svg)

**Operating mechanisms for Claude Code: each one a rule with a trigger, a check and a failure alert, so a lesson Claude learns once stays learned.**

## Install

```bash
claude plugin marketplace add christophecapel/claude-mechanisms
claude plugin install operating-mechanisms@claude-mechanisms
```

Or in one step from inside a session (Claude Code 2.1.275 or later): `/plugin install operating-mechanisms --marketplace christophecapel/claude-mechanisms`

## How it works

1. Each mechanism is one short file: the rule, the failure that caused it, and how to apply it.
2. The plugin adds one skill, `/operating-mechanisms:apply`, which Claude also loads by itself when you ask it to stop a mistake recurring or to design a hook, gate or workflow.
3. Claude picks the mechanisms that fit, reads them and applies their "How to apply" steps to your repo.
4. The companion [`claude-mechanisms-tools`](https://github.com/christophecapel/claude-mechanisms-tools) ships hooks and skills that enforce many of them automatically.
5. Mechanism numbers never change, so "mechanism #17" in your own `CLAUDE.md` stays true.

> "Good intentions don't work. Mechanisms do." -- Jeff Bezos

Operating mechanisms codified from working with Claude Code every day. Distilled into the ones that actually stuck.

Not rules (rules get forgotten between sessions). Not principles (too abstract to enforce). **Mechanisms** -- with triggers, retry logic, and failure notifications that fire whether you remember them or not.

## Why mechanisms, not rules?

Early on, when something went wrong, I'd ask Claude to prevent it happening again. It would write a rule or save a note in memory. Next session? Gone. So I started thinking harder about what actually sticks.

A mechanism has:
- A **clear trigger** (not manual memory)
- **Consistent execution** when the trigger fires
- A **defined expected outcome**
- **Retry logic** (up to N attempts) when the outcome isn't met
- A **failure notification** if retries are exhausted -- never fail silently

## Stability commitment (v3.0)

v3.0 marks the catalog as **stable**. 28 mechanisms cataloged, with implementations across 5 release themes in the paired [`claude-mechanisms-tools`](https://github.com/christophecapel/claude-mechanisms-tools).

**What stable means here:**

- Existing **mechanism IDs are permanent**. The numbers (1-28) are stable identifiers used by `tools.yaml` `mechanism_ids:` arrays in the toolkit. They never get renumbered or reused.
- Existing **mechanism file paths** (`mechanisms/NN-name.md`) WILL NOT break in v3.x
- Existing **`mechanisms.yaml` entries** (id, name, file, scope, implementations) preserve their schema in v3.x
- The bidirectional **cross-link contract** with the toolkit is permanent: every `mechanisms.yaml` `implementations:` path resolves to a real toolkit file

**What's still allowed:**

- New mechanisms appended (next ID = max + 1)
- Mechanism file content refined for clarity (the prose may improve; the structure stays)
- New implementations added to existing mechanisms' `## Implementations` tables as new tools ship
- Deprecation: a mechanism may be marked superseded; it never gets deleted

Breaking changes (renumbering, schema changes, cross-link contract changes) ship as v4.0 with a deprecation cycle.

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for how to propose new mechanisms.

## The mechanisms

| # | Mechanism | One-liner |
|---|---|---|
| 01 | [Discover and derive, never assume or ask](mechanisms/01-discover-and-derive.md) | Check before creating, derive before asking, discover before computing |
| 02 | [git mv, not cp + rm](mechanisms/02-git-mv-not-cp-rm.md) | Preserve history when moving files |
| 03 | [No orphaned files](mechanisms/03-no-orphaned-files.md) | If content migrates, delete the source |
| 04 | [One focused thing per session](mechanisms/04-one-focused-thing-per-session.md) | Resist scope creep |
| 05 | [Deferred work needs persistent markers](mechanisms/05-deferred-work-needs-persistent-markers.md) | Write flags, not verbal promises |
| 06 | [Fix conflicts autonomously](mechanisms/06-fix-conflicts-autonomously.md) | Fix it directly, don't surface the problem |
| 07 | [Build mechanisms, not habits](mechanisms/07-build-mechanisms-not-habits.md) | The meta-mechanism that defines all others |
| 08 | [Incremental rollout, not big-bang swap](mechanisms/08-incremental-rollout-not-big-bang-swap.md) | Add alongside, verify, then remove the old |
| 09 | [Atomic credential persistence](mechanisms/09-atomic-credential-persistence.md) | Persist replacements before doing any other work |
| 10 | [Parity over independence](mechanisms/10-parity-over-independence.md) | Test that N things work the same, not just individually |
| 11 | [One branch, one scope](mechanisms/11-one-branch-one-scope.md) | Branch frozen once PR is ready; verify scope before committing |
| 12 | [Consolidate review in the artifact](mechanisms/12-consolidate-review-in-artifact.md) | Put proposed changes inside the file, not in chat |
| 13 | [Dry-run before committing data-patching scripts](mechanisms/13-dry-run-before-data-patching.md) | Test scripts against real data, not just synthetic tests |
| 14 | [Trace the cascade](mechanisms/14-trace-the-cascade.md) | Walk every downstream consumer before finalizing a pipeline change |
| 15 | [Build callables, not embedded logic](mechanisms/15-build-callables-not-embedded-logic.md) | One script, multiple callers, same behaviour |
| 16 | [Smallest shippable first](mechanisms/16-smallest-shippable-first.md) | Ship the smallest slice that validates the hypothesis; an order, not a ceiling |
| 17 | [Structural checks use hooks, not behavioral rules](mechanisms/17-structural-checks-use-hooks.md) | Enforce objective checks with hooks; reserve rules for judgment calls |
| 18 | [Safest path first on destructive ops](mechanisms/18-safest-path-first-destructive-ops.md) | Backup, replace, verify, parallel-run, confirm, then destroy |
| 19 | [Detection rules: more specific patterns, never broader allowlists](mechanisms/19-detection-rules-specific-patterns.md) | When a detector misses, tighten the pattern, never loosen the allowlist |
| 20 | [Hooks silent on pass](mechanisms/20-hooks-silent-on-pass.md) | Pass prints nothing; warn prints one line; block denies with full detail |
| 21 | [Structural intervention beats pattern N+1](mechanisms/21-structural-intervention-beats-pattern-n-plus-1.md) | After two rounds of patterns on the same detector, the third round is architectural |
| 22 | [A failure fix is a memory and a mechanism](mechanisms/22-failure-fix-memory-and-mechanism.md) | A memory records the lesson; a mechanism enforces it. Ship both. |
| 23 | [Unit-test the parts, then end-to-end-test the whole](mechanisms/23-unit-test-parts-then-e2e-whole.md) | Per-component unit tests AND a final real end-to-end run; a green gate is not running the thing |
| 24 | [Unblock the parallel path before your own serial work](mechanisms/24-unblock-parallel-path-before-serial-work.md) | Hand off concurrent work (a brief, a task, an interface) before doing your blocking work; optimize for others' throughput |
| 25 | [Plan before build](mechanisms/25-plan-before-build.md) | Substantive code needs an approved plan first; reading is free, building is gated; one-line fixes exempt |
| 26 | [Claude cannot defer on time; important work is done now or next](mechanisms/26-claude-cannot-defer-on-time.md) | Time is never a deferral reason; the timing call is the user's; quick work is simply done, not offered as a choice |
| 27 | [A mechanism is not done until it is wired, measured, and self-surfacing](mechanisms/27-mechanism-wired-measured-self-surfacing.md) | Writing a hook/gate/skill is not shipping it; verify the connection (does it fire?), the metric (how do we know it works?), and the trigger (no human memory), not just that the artifact exists |
| 28 | [Least reading load](mechanisms/28-least-reading-load.md) | Anything a person reads carries the fewest things to read: symbols over words, one symbol set defined beside its thresholds, only what they act on, said once; domain rules inherit, never restate |

## Without the plugin

Browse the [mechanisms/](mechanisms/) directory. Each file is self-contained: copy any mechanism into your own `CLAUDE.md` or project configuration. See [install.md](install.md) for all options.

## Tools that implement these mechanisms

Mechanisms describe how the work should be done. Tools enforce it. The companion repo [`claude-mechanisms-tools`](https://github.com/christophecapel/claude-mechanisms-tools) packages tools that each implement one or more mechanisms here.

v0.1 — Session Hygiene (3 tools):

| Tool | Implements | Kind |
|---|---|---|
| [`/check`](https://github.com/christophecapel/claude-mechanisms-tools/blob/main/skills/check/check.md) | [#16](mechanisms/16-smallest-shippable-first.md), [#11](mechanisms/11-one-branch-one-scope.md), [#1](mechanisms/01-discover-and-derive.md) | skill |
| [`worktree-edit-gate`](https://github.com/christophecapel/claude-mechanisms-tools/blob/main/hooks/worktree-edit-gate.py) | [#17](mechanisms/17-structural-checks-use-hooks.md), [#11](mechanisms/11-one-branch-one-scope.md) | hook |
| [`/press1-check`](https://github.com/christophecapel/claude-mechanisms-tools/blob/main/skills/press1-check/audit-permissions.py) | [#21](mechanisms/21-structural-intervention-beats-pattern-n-plus-1.md), [#19](mechanisms/19-detection-rules-specific-patterns.md) | skill+script |

v0.2 — Plan Discipline (2 tools):

| Tool | Implements | Kind |
|---|---|---|
| [`plan-review-gate`](https://github.com/christophecapel/claude-mechanisms-tools/blob/main/hooks/plan-review-gate.py) | [#14](mechanisms/14-trace-the-cascade.md), [#16](mechanisms/16-smallest-shippable-first.md), [#17](mechanisms/17-structural-checks-use-hooks.md) | hook (PreToolUse on `ExitPlanMode` + `Bash`) |
| [`/plan-archive`](https://github.com/christophecapel/claude-mechanisms-tools/blob/main/skills/plan-archive/SKILL.md) | [#5](mechanisms/05-deferred-work-needs-persistent-markers.md) | skill+script |

v0.3 — Detection & Audit (1 tool):

| Tool | Implements | Kind |
|---|---|---|
| [`/error-audit`](https://github.com/christophecapel/claude-mechanisms-tools/blob/main/skills/error-audit/SKILL.md) | [#19](mechanisms/19-detection-rules-specific-patterns.md), [#21](mechanisms/21-structural-intervention-beats-pattern-n-plus-1.md) | skill+script |

v0.4 — Memory Discipline (1 tool):

| Tool | Implements | Kind |
|---|---|---|
| [`feedback-memory-gate`](https://github.com/christophecapel/claude-mechanisms-tools/blob/main/hooks/feedback-memory-gate.py) | [#17](mechanisms/17-structural-checks-use-hooks.md), [#5](mechanisms/05-deferred-work-needs-persistent-markers.md) | hook (PostToolUse) |

v0.5 — Atomic Git Workflow (1 tool, 5 gates):

| Tool | Implements | Kind |
|---|---|---|
| [`git-workflow-gate`](https://github.com/christophecapel/claude-mechanisms-tools/blob/main/hooks/git-workflow-gate.py) | [#1](mechanisms/01-discover-and-derive.md), [#11](mechanisms/11-one-branch-one-scope.md), [#17](mechanisms/17-structural-checks-use-hooks.md) | hook (PreToolUse + PostToolUse on `Bash`) |

v0.5.1 / v0.6.0 — Gate 3 + Gate 6 (same `git-workflow-gate`, no new tool):

| Patch | Adds | Implements |
|---|---|---|
| v0.5.1 | Gate 3 — Pre-checkout dirty-tree deny on branch switch | [#1](mechanisms/01-discover-and-derive.md), [#11](mechanisms/11-one-branch-one-scope.md), [#17](mechanisms/17-structural-checks-use-hooks.md) |
| v0.6.0 | Gate 6 — SessionStart stale-branches digest (info-nag) | [#1](mechanisms/01-discover-and-derive.md), [#11](mechanisms/11-one-branch-one-scope.md), [#17](mechanisms/17-structural-checks-use-hooks.md) |

Each mechanism in this catalog with at least one implementation has an `## Implementations` section linking forward to the tool. The full cross-link manifest is in [`mechanisms.yaml`](mechanisms.yaml) under the `implementations:` field of each mechanism.

## About

Built by [Christophe Capel](https://github.com/christophecapel) -- a product leader building a personal operating system with Claude Code and codifying the discipline that makes it work.

These mechanisms emerged from real failures: wrong-branch commits, lost credentials, orphaned files, scope creep across parallel sessions, and rules that Claude forgot between conversations. Each one exists because something broke and I made sure it wouldn't break the same way twice.

If any of these save you time, I want to hear about it. If you have mechanisms of your own, open a PR or an issue.

## License

MIT
