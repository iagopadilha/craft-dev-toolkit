# Checkpoint and Handoff

A feature is executed in **waves** ([tasks.md](tasks.md)). The end of a wave is a **checkpoint**: save what matters to files, stop, and let the next wave start in a clean chat. The chat is disposable; the files are what remains.

**Under an orchestrator** none of this applies: it controls the waves and owns the state. Do not stop at waves and do not write a feature `HANDOFF.md`.

## Files

| File | Answers | Lifetime |
| --- | --- | --- |
| `.specs/features/<slug>/tasks.md` | What is done and what is left | The whole feature |
| `.specs/features/<slug>/HANDOFF.md` | What the next chat needs to continue | Overwritten at every checkpoint |
| `.specs/project/DECISIONS.md` | What the project decided and why | Permanent ([decisions.md](decisions.md)) |

## At the end of a wave

1. Confirm every task of the wave is committed and `done` in `tasks.md`.
2. Save what outlives this wave **before** overwriting the handoff:
   - it applies to the whole project: `DECISIONS.md`;
   - it changes a later wave: a `Note:` line in that wave, in `tasks.md`;
   - it changes what is being built: `spec.md` or `design.md`.
3. Read the current `HANDOFF.md`. Carry over what is still open, then overwrite the file.
4. Stop and tell the user, in two or three lines: what the wave delivered, what the next one is, and that they can run `/clear` and say "continue".

Small waves can share a checkpoint. If the user asked for several waves at once ("run everything", "until wave 4"), save at every checkpoint and go on without stopping. After the last wave there is no `/clear` to suggest: go to validation (when it was asked for) and delete the feature's `HANDOFF.md`.

## In the middle of a wave

Compaction gives no warning, so do not leave the state for the end:

- update the task status in `tasks.md` as soon as each task is committed;
- write a user decision to its file when it is given.

**"Pause work", "end session", "create handoff":** write the handoff right away, with the interrupted task under `In progress`.

## HANDOFF.md

```markdown
# Handoff: [feature]

> What the next chat needs to continue. Overwritten at every checkpoint. History: git and tasks.md.

**Updated:** [YYYY-MM-DD HH:MM]
**Repository:** [repo name], branch [branch] at [short commit], folder [full path of the folder or worktree]
**Finished:** Wave [N] - [name]
**Next:** Wave [N+1] - [name], starting at [T-id]

## What the next wave needs to know

- [What now exists and how to use it: file, function, route, contract]
- [Behavior discovered in the code that the spec does not say]
- [What was tried and did not work, and why]

## In progress

- [Only when a task was interrupted: T-id, file:line, what is missing]

## Open

- [Blocker or question waiting for the user, and what it blocks]

## Uncommitted

- [Files, and why they were left that way]
```

Leave out a section that has nothing. When the feature touches more than one repository, repeat the `Repository` line for each one, always with the full path, the repository that holds `.specs/` first, and name the repository in the notes that belong to only one of them.

**Size:** usually up to ~800 tokens, but this is guidance, not a limit. Include all the context the next wave needs. If the next chat would have to investigate again, the handoff is too short. Point to files and sections instead of copying them, and leave out the story of what was done: the commits tell it.

## Resume

**Triggers:** "Resume work", "Continue", a new chat on a feature in progress, and **after a compaction** (the summary keeps the task but can lose the rules of this skill).

1. Read `RULES.md` and `DECISIONS.md`, when they exist.
2. Read the feature's `HANDOFF.md`, then the next wave in `tasks.md`.
3. Read only what the wave's `Read:` line points to.
4. **Check against git before editing:** confirm you are in the repository and folder of the handoff (each one, when there are several), then the current branch, uncommitted files and latest commits.
   - Task committed but still open in `tasks.md`: mark it `done`, do not redo it.
   - Uncommitted work that belongs to the current task: keep it and finish it.
   - Changes you cannot explain: stop and ask. Never discard them.
   - The handoff disagrees with git: git wins.
5. New chat: say where it stopped and what comes next, and wait for the go-ahead (skip the wait if the user already said to continue). After a compaction in the middle of a wave, just continue.

With no feature `HANDOFF.md`, rebuild the position from `tasks.md` and git. A project may still have the old `.specs/HANDOFF.md`: read it, and write the new one in the feature folder at the next checkpoint.
