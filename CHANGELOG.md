# Changelog

All notable changes are listed here, newest first. The format follows Keep a Changelog and the versions follow Semantic Versioning.


## [Unreleased]

## [0.5.0] - 2026-12-30

### Security

- Updated `serde_json` to a version without the published RustSec advisories.

### Changed

- `HANDOFF.md` names the repository, branch, commit and full folder path of the work, one line per repository.
- Waves, checkpoint and handoff are the default of any feature with `tasks.md`. "Phase" now names only the four steps of the method.
- `tlc-spec-driven` runs in waves with a checkpoint at the end of each one: `HANDOFF.md` per feature for the next chat, `DECISIONS.md` in place of `STATE.md` (an old `STATE.md` is still read, and split on the first write), and each wave in `tasks.md` says what to read. Spec, design and tasks have no size limit. `/spec-run wave` runs one wave.

### Added

- Git shortcut commands on top of the `github` skill: `/branch-from-dev`, `/branch-from-dev-pr`, `/branch-from-dev-merge`, `/dev-pr-main`, `/dev-merge-main`, `/pr`, `/pull`, `/sync-dev`, `/clean-branches`, `/hotfix`. They read the work from the git state, name the branch themselves and need no arguments. Engine in the `git-shortcuts` skill.
- `/dev-pr-main` and `/dev-merge-main` first commit and push the work on the integration branch directly (no new branch), then open or merge the PR to the default branch.
- `/spec-full` (spec, design and tasks in one go, name derived, no test tasks) and `/spec-run` (run the pending tasks up to a named point) over `tlc-spec-driven`.
- `/quality-gate` (standards, bug hunt and spec adherence over finished code, in a subagent by default, read-only) and `/review-pr` (a PR review that includes the gate).

## [0.4.0] - 2026-11-21

### Changed

- Renamed to **Craft Dev Toolkit** (repository and plugin id `craft-dev-toolkit`, formerly `claude-craft-kit`): the skills serve AI coding agents in general, written in the Claude Code plugin format. Reinstall with `/plugin marketplace add iagopadilha/craft-dev-toolkit`; Rolo Loop still finds an install made under the old id.
- Claude Maestro is now Rolo Loop (`iagopadilha/rolo-loop`); every mention follows.
- README rewritten short.

### Added

- First version of the Rust rebuild.
- `craft standards check`: runs the deterministic rules of the skills (`rules.json` next to `backend-dev` and `frontend-dev`) on the changed files, judging only new code; the `llm` rules are left to the Agent Maestro `quality-gate` agent.

### Changed

- `tlc-spec-driven` tasks reference: `tasks.md` still describes the parallel tracks it could split into, but the orchestrator's plan decides; the default is one executor walking the tasks in order (Anthropic, "When to fold subagents into your main agent loop", 2026-10-22).
