# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A Claude Code plugin of skills, not an application. Each top-level directory with a `SKILL.md` is one skill (`<skill>/SKILL.md`, plus optional `references/` loaded on demand and `scripts/` the skill executes). The "code" is mostly prose instructions in `SKILL.md`; editing a skill means editing that markdown. `README.md` is the user-facing overview — keep it in sync when a skill's inputs, outputs or dependencies change.

The repo is both the plugin and its marketplace: `.claude-plugin/plugin.json` (name `ironclad`, `"skills": ["./"]` so skills are found at the repo root) and `.claude-plugin/marketplace.json` (one plugin, `"source": "./"`). Skills are therefore namespaced: `/ironclad:<skill>`. Never put a `SKILL.md` at the repo root (the whole repo would become one skill). When one skill invokes another, name it with the prefix (`ironclad:fix-runner`, `/ironclad:implement-and-evaluate`). A skill refers to its own files with `${CLAUDE_SKILL_DIR}` (substituted in `SKILL.md` only, not in `references/`); never hardcode `~/.claude/skills/...`.

## Commands

```bash
# clean-arch architecture-checker tests (Node built-in runner, no install step)
cd clean-arch && npm run test:rust-arch                      # scripts/test/*.test.mjs
node --test --test-name-pattern='<regex>' clean-arch/scripts/test/check-architecture-rust.test.mjs   # a single test

# gates against the Rust starter (needs cargo)
node clean-arch/scripts/run-gates.mjs --cwd=clean-arch/templates/initial-project-rust

# plugin
claude plugin validate .        # check the manifests
claude --plugin-dir .           # one session with this checkout loaded, no install

# installer (wraps the claude plugin CLI)
./install.sh --dry-run          # preview
./install.sh                    # register this checkout as a marketplace, install for the user
./uninstall.sh                  # wrapper for install.sh --uninstall (same options)
```

To check trail's behavior before editing the Code-map rule (below), build a map on a throwaway copy of the Rust starter. Never build in `clean-arch/templates/initial-project-rust/` itself: it is the test fixture.

```bash
d=$(mktemp -d) && cp -r clean-arch/templates/initial-project-rust/. "$d" && cd "$d" && git init -q && git add -A && git -c user.name=t -c user.email=t@t commit -qm init
echo /graft/ >> .git/info/exclude && DO_NOT_TRACK=1 trail build --no-gitignore --no-ignore
git status --short             # must stay empty: trail may write nothing tracked
trail callers suspend -d 2; trail skeleton crates/usecase/src/user/create_user.rs; trail grep "impl .*UserRepository for"
```

With the default install the plugin loads in place from this checkout, so edits go live at the next session start or on `/reload-plugins`. There is no build or lint step for the repo itself.

## The pipeline and its shared contracts

`prd-writer → spec-writer → implement-feature → evaluator ⇄ fix-runner`, with `implement-and-evaluate` (one feature, retry loop, opens the PR) and `implement-and-evaluate-tmux` (a whole wave, one worktree + tmux window per feature) as orchestrators. The skills are coupled only through files they read and write in the *target* project, so a change to one of these formats must be propagated to every skill that reads or writes it:

- **PRD** (`prd-writer`): 9 sections; features `F01…` with wave, priority and dependencies in Section 8.
- **`prd_progress.json`**: per-feature lifecycle state. Its schema and status values (`pending`, `implementing`, `implemented`, `done`, `fail`, `pr-blocked`, `removed`) are canonical in `prd-writer/SKILL.md`; the other skills document only their own writes and must touch only the target feature's entry. Discovery rule shared by all: `progress-path=` argument, else search up from CWD max 4 levels.
- **`docs/F<ID>-<slug>/{spec,plan,contract}.md`** (`spec-writer`): templates in `spec-writer/references/`. `contract.md` (Given/When/Then items + Prerequisites + Coverage Manifest) is the central coupling: `implement-feature` produces its prerequisites, `evaluator` verifies it, `fix-runner` repairs against it.
- **`eval-report-<ts>.md`** (`evaluator`, template in `evaluator/references/`): consumed by `fix-runner` and the orchestrators.
- **Forge rule** (not a file, but repeated in `implement-and-evaluate`, `implement-and-evaluate-tmux`, `fix-runner` and `spec-writer`): an `origin` URL whose host contains `gitlab` means GitLab (`glab`, merge requests), anything else GitHub (`gh`, pull requests); `IRONCLAD_FORGE=gitlab|github` overrides. The default branch comes from `git symbolic-ref refs/remotes/origin/HEAD`, not a forge CLI. Every PR/MR or issue command must have both a `gh` and a `glab` form. The tmux orchestrator records the forge in `wave.meta` and `team-driver.sh` exports it to each team.
- **Code-map rule** (repeated in `implement-feature`, `fix-runner`, `spec-writer`, `evaluator` (CODE MAP sections), `clean-arch` and `prd-writer`, with a note in both orchestrators): when `trail` (formerly `graft`) is on PATH, find code with its queries (`ask --source`, `skeleton`, `callers`, `grep`, `map`, `blast`) and read only the lines they name; without it, search as before. Building means adding `/graft/` to `$(git rev-parse --git-common-dir)/info/exclude` and running `trail build --no-gitignore --no-ignore`, so no tracked file changes. Never `trail init` (rewrites the project's Claude Code hooks, `.mcp.json`, statusline) or `--deep` (paid LLM). `evaluator` never builds and uses an existing map only. In batch mode `spec-writer` builds once before its parallel sub-agents. Every output's `[trail] tokens saved` line is ignored. `trail callers` is weak on Rust: it does not follow type references or calls through fields and trait objects, and `Type.method` does not resolve (use `--in <file>`), so the skills pair it with `trail grep`. trail is recommended, not required: `install.sh` only suggests it, never warns, and every skill keeps its grep fallback. The README's "Code map (trail)" section describes the same behavior and limits for users: update it with the rule. The trail commands, flags and Rust limits in the rule were checked against trail 0.30.5; recheck with `trail <command> --help` and the commands above after a trail upgrade.

Role boundaries are deliberate and should be preserved when editing: `evaluator` is read-only on the project (only writes its report and its feature's progress entry) and references no other skill; `fix-runner` edits but never judges; `implement-and-evaluate` never edits code and runs every sub-skill in a fresh `general-purpose` subagent; `implement-and-evaluate-tmux` only dispatches (`team-driver.sh` runs `claude --dangerously-skip-permissions "/ironclad:implement-and-evaluate F<ID>"` per worktree) and must not write `prd_progress.json` in the main checkout unless an absolute `progress-path` was given.

The CLI tools each skill shells out to are listed in `install.sh` (`tools_of`), which warns when one is missing. Update it when a skill starts using a new tool. `gh`/`glab` are the exception: either one is enough, so they are checked in a separate `case` after `tools_of`. `install.sh` also removes pre-plugin installs (links or marked copies in a skills directory); keep that cleanup, since a leftover would load every skill a second time without the prefix.

## clean-arch

A prescriptive Clean Architecture + tactical DDD skill for Rust backends: one Cargo workspace layout (`domain` ← `usecase` ← `infra` ← `app`, dependencies inward only), 19 rules, canonical shapes, and gates that check them mechanically. Claude loads it when a task touches backend code, rather than the user invoking it by hand.

Independent of the pipeline, and **Rust only** (axum + sqlx + PostgreSQL); TypeScript support was removed. `SKILL.md` holds the dependency rule, the 19 rules and canonical shapes; depth lives in `references/architecture/` (layout, rules, shapes, anti-patterns, and the opt-in `messaging.md` for brokers) and `references/rust-patterns/` (Rust idioms and design patterns). The rules exist in three places that must change together: the prose in `SKILL.md` + `references/architecture/`, the enforcement in `scripts/check-architecture-rust.mjs`, and the compiling example in `templates/initial-project-rust/`.

- `scripts/run-gates.mjs` runs the 3 gates (cargo fmt, cargo clippy `-D warnings`, `check-architecture-rust.mjs`) in the cwd, `apps/backend` or `backend`, or `--cwd=`.
- `templates/initial-project-rust/` doubles as the fixture for `test:rust-arch` (tests copy it and mutate it), so it must remain a valid, violation-free project.
- The `-rust` suffixes are kept on purpose: projects generated earlier reference them in their own CLAUDE.md. Those projects also point at the former `references/rust/` path, which was renamed to `references/architecture/`; they need that path updated by hand.
- `templates/initial-project-rust/CLAUDE.md` and `templates/project-claude-rust.md` (identical) are templates for *generated* projects, not instructions for this repo. A generated project cannot use `${CLAUDE_SKILL_DIR}`, so they name the skill as `ironclad:clean-arch` and locate its folder with `claude plugin list --json` (`readFromFolder`, else `installPath`). Projects generated before the plugin still point at `~/.claude/skills/clean-arch/` and need that updated by hand.

## graft/ (trail code map)

`graft/` is this repo's own code map, from [trail](https://github.com/trailhq/Trail-Code) (formerly graft; gitignored, re-admitted to search via `.ignore`). Regenerate with `trail build` (or `graft build`); don't commit it. This is separate from the code map the skills build in a *target* project (see the Code-map rule).
