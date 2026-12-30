# Decisions and Rules

**Purpose:** what has to outlive a chat and a feature. Two files with different owners: `DECISIONS.md` (choices the project made) and `RULES.md` (limits the user stated).

Where the work stands right now is not here: that is `HANDOFF.md` ([session-handoff.md](session-handoff.md)).

## `.specs/project/DECISIONS.md`

### What goes in

Record a decision when all three hold:

1. **Hard to reverse** - changing it later has a real cost.
2. **Not obvious** - a future reader would ask "why was it done this way?"
3. **A real choice** - there was an alternative, and it was rejected for a reason.

Also record a **lesson** that would make another feature fail the same way.

| It is... | It goes to |
| --- | --- |
| A choice that only matters inside one feature | that feature's `design.md` |
| A "never" or "always" stated by the user | `RULES.md` |
| Progress, a blocker, an open question | `HANDOFF.md` |
| An idea for later | `ROADMAP.md`, `Future Considerations` (no ROADMAP: the feature's `spec.md`, out of scope) |
| A finished task | the commit and the status in `tasks.md` |

A user decision given in chat is written the moment it is given. The chat is what a compaction loses.

### Format

```markdown
# Decisions

> What the project decided and why. Read before specifying, designing or implementing. Where the work stands: HANDOFF.md of the feature.

## AD-001: [Decision title] ([YYYY-MM-DD])

**Decision:** [What was decided]
**Why:** [The reason, and the alternative that was rejected]
**Applies to:** [Features, folders or layers]
**Watch out:** [What it costs, or what breaks if ignored. Optional]

## L-001: [Lesson title] ([YYYY-MM-DD])

**What happened:** [The problem and its cause]
**Do this:** [What prevents it]
```

Numbers are never reused. Create the file with the first entry, not before.

### Size

There is no hard limit. An entry keeps all the context another person needs to follow it without the chat: never cut a reason to save space.

What keeps the file small is what goes in, not how short each entry is. Around 1,500 tokens, review it: move replaced entries to `DECISIONS-ARCHIVE.md` (with `Replaced by AD-NNN`), and merge entries about the same subject. The archive is read only on request.

## `.specs/project/RULES.md`

RULES.md is the **permanent limits of the application**: it never expires, is not tied to a phase or feature, and is read at the start of every session, after context compaction and in new conversations (the project `CLAUDE.md` imports it with `@.specs/project/RULES.md`; see `${CLAUDE_PLUGIN_ROOT}/shared/templates/project-claude-md.md`).

- **Write only on an explicit user statement** ("never create tracking", "always use the same OrderTemplateId"). Never infer a rule. Record ID `R-xx`, rule, why, how to apply, origin (quote + date). Model: a table with the columns ID, Rule, Why, How to apply, Origin.
- **Owner:** the main agent. When an orchestrator such as Rollo Loop runs the project, only the orchestrator writes it and subagents cannot (hook-enforced); they suggest rules in `NOTES`.
- **Precedence:** RULES.md beats decisions, spec, design, tasks and skills. On conflict stop and ask.
- **Feature level:** `spec.md` carries `Applicable rules: R-xx` (IDs only) and, when needed, `Feature limits: LIM-xx`.
- **Size:** up to ~40 rules / ~600 words.

## A project that still has `STATE.md`

`STATE.md` is the old name, and it mixed several subjects. Read it as before while `DECISIONS.md` does not exist. On the first write, split it:

| Section of `STATE.md` | Goes to |
| --- | --- |
| Decisions and lessons that pass the three conditions above | `DECISIONS.md` |
| Decisions that only concern one feature | that feature's `design.md` |
| Current work, active blockers, open todos | `HANDOFF.md` of the feature in progress |
| Deferred ideas | `ROADMAP.md`, `Future Considerations` |
| Quick tasks completed, finished todos, preferences | nowhere: git has the history |

Then rename the old file to `STATE-ARCHIVE.md`, so nothing is lost and nobody reads it by default. If an orchestrator owns the project's state, leave the split to it.
