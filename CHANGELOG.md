# Changelog

A release is a `v<version>` tag on `main`. The tag holds the exact commits; this file says what changed for the people who use the factory.

## 0.3.0 — breaking

**Breaking: workflows are plain files, read in place.** This release needs **Metafab 2.1.0** or later, which reads `format: 3`; Metafab 2.0 refuses it. Each workflow moved from `.factory/workflows/<name>/SKILL.md` to `.factory/workflows/<name>.md` and lost its `name:` field. Workflows no longer install as skills: agents find them in the Workflows table that `metafab build` writes into the root `AGENTS.md` (file and when to use it, from each `description`) and read them in `.factory/`. The hand-written "Factory workflows" table in `.factory/AGENTS.md` is gone, and briefs that said "load the <name> workflow" now name its file. `stacked-prs` is still a skill.

Builds now go out for review on their own, with proof a reviewer can trust, and small requests have a short route.

**Behaviour change: a finished build marks its pull request ready.** `build-plan` used to stop at a draft and wait for "looks good". Now, unless the build is held, it catches up with the base, makes sure the landing commit is pushed, runs `gh pr ready`, watches CI, settles the remote review bots, and ends with a one-screen brief whose first line is `Ready to merge`, `Draft, held: <reason>` or `Needs you: <what>`. To keep the old behaviour, add this row to `docs/factory.md`:

```text
| `handover` | `draft` | `ready`: a finished build marks its pull request ready and waits for CI and the remote reviewers; `draft`: it stays a draft until the developer says done. |
```

A repository without the row gets `ready`. A plan can also hold its own pull request with `**Review:** hold as draft — <reason>`, and a developer with a `**Held as draft:**` body line.

What is new:

- **Pull request template.** A top-level **Proof** section: claims in a user's words, each with the strongest evidence it allows (on screen, a real run, data before and after, a before and after comparison, and tests last, with a reason). Test and check output moves to a **Checks** section in the build record. Also a `**Requested by:**` line, one line per review, and a `QA:` line. `build-plan`'s "Writing the pull request body" rules say to write it from the diff, not from the plan.
- **Remote review.** It is built into the handover (`.factory/partials/handover.md`). A bot's finding is a claim to check against the code, not an instruction. The workflow fixes or declines each one, replies to and resolves the bot's threads, and asks the bot again after a fix. It stops after three rounds. `review-bots` stays optional: when it is set, that bot is expected on every ready pull request; when it is empty, any `[bot]` that comments is still settled, and otherwise the step is skipped in one line.
- **`patch`.** A short route for a small direct request: a short plan, a claim, the change built in-session, a cold review and QA in sub-agents, proof, then the same handover. It has limits (about five files and 150 lines, no migrations, dependencies or auth changes); past them it stops and offers `plan-feature`.
- **`qa-branch`.** A cold QA check in a fresh sub-agent of what a user sees or runs. It never sees the plan and never edits. It grades findings as BROKEN or UNPOLISHED and ends with a `QA:` line. `build-plan` skips it when nothing visible changed.
- **`finish-plan` runs in any session** and ends every round the same way: checks, a fix-only review, a QA recheck, re-proof, a body rewrite, the landing kept true, and a brief.
- **Standing rules in `AGENTS.md`.** The factory comes before the harness's system prompt. Merge only on an explicit "merge it" given after the person saw the link. Every loop has a ceiling. Friction is filed even when the workaround worked. A `patch` row and a `qa-branch` row were added to the workflows table.
- **Read guard in text.** Every workflow ends with an `End of <name>.` line. An agent that did not see that line knows it read a cut copy, and a test keeps the line in place.
- `review-branch` checks tests for redundancy and reports `TESTS: +t test lines, +c code lines`.
- `check.mjs` validates the new `handover` setting.

To update:

```sh
npx --yes @seasb/metafab update --to ^0.3.0
npx --yes @seasb/metafab build
```

`npx` must resolve Metafab 2.1.0 or later; a repository that pins `@seasb/metafab` in its `devDependencies` raises it to `^2.1.0` first. Review the summary: it lists eleven workflow files added and eleven `SKILL.md` workflows removed. The build then removes the installed workflow skills from `.claude/skills/` and `.agents/skills/`. Reword any local text that tells an agent to load a workflow as a skill, decide on `handover`, run `verify`, and commit.

## 0.2.1

The CLI command is back to plain `npx --yes @seasb/metafab`. Metafab 2.0.0 is on npm under `latest`, so the `next` dist-tag is no longer needed:

```sh
npx --yes @seasb/metafab
```

Only that command changes in the setup templates, the docs and CI; the factory's behaviour and format are the same as 0.2.0.

A repository that created `docs/factory.md` or `orca.yaml` from the 0.2.0 templates keeps the `next` dist-tag there, because `update` never rewrites a file a template created. Change `@next` in those two files by hand.

## 0.2.0 — breaking

This release needs **Metafab 2**. It reads a `format: 2` factory; Metafab 1 refuses this one with exit 4. Run it through the `next` dist-tag until 2.0.0 ships:

```sh
npx --yes @seasb/metafab@next
```

**Breaking: the `agent-harnesses` skill is gone.** Its per-harness notes moved into the `harness` cases of `.factory/partials/sub-agents.md`, which every workflow that starts a sub-agent imports. A repository that named the skill has nothing left to load, and needs no replacement.

What is new:

- **Environments.** The factory declares `harness` (`opencode`, `claude`, `amp`) and `workspace` (`orca`, `orb`, `worktree`). Each procedure lives once, in a `switch` over one of them, so an OpenCode session reads the OpenCode steps and nothing about Orca, and an Amp orb reads the orb steps and nothing about plain worktrees. With nothing selected, every case is installed, labelled.
- **Choosing what your agents read.** `metafab env set harness=opencode`, `metafab env set workspace=orca`, `--global` for every repository, and `metafab env` to see the selection and where it came from. A selection lives in Git config, so every worktree of a clone shares it.
- **Claude Code sub-agents.** `.claude/agents/agent-coding.md`, `agent-review.md` and `agent-planning.md`, shipped as required files with no model pinned, so each runs on the session's model. The `claude` harness case dispatches them by name.
- The `metafab` setting defaults to `npx --yes @seasb/metafab@next` in the setup template, and the `orca.yaml` template runs the same, because both have to read `format: 2`.
- Workflow descriptions name no harness, no workspace and no sub-agent.

To move a repository from 0.1:

```sh
npx --yes @seasb/metafab@next update --to ^0.2.0 --setup
```

Review the summary, select your environment, and run `metafab build`.

## 0.1.1

- The release range, pinned stack merges, and the rule that a claimed pull request changes only through `build-plan` and `finish-plan`.

## 0.1.0

- The first release: the pipeline, its workflows, the settings reader and scripts, the templates, and the `agent-harnesses` and `stacked-prs` skills.
