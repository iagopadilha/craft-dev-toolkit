# Tasks

**Goal**: Break into GRANULAR, ATOMIC tasks. Clear dependencies. Right tools. Parallel execution plan.

**Skip this phase when:** There are ≤3 obvious steps. In that case, tasks are implicit — go straight to Execute and list them inline in your implementation plan.

## Tasks format (orchestrated run)

When an orchestrator such as Rollo Loop runs the project, `tasks.md` uses THIS format (it wins over the template further down; without an orchestrator, use the template further down).
The orchestrator's engine reads it: with Rollo Loop, `harness tasks waves <slug>` turns it into waves of parallel executors.

```markdown
### T1: <one deliverable> [P]
**Type**: impl            <!-- impl | wiring -->
**Files**: path/a.py, path/b.py
**Deps**: none            <!-- T-ids, comma-separated -->
**Reqs**: FEAT-01, FEAT-02
**Done when**: <observable behaviour>
**Status**: pending
```

- **Type** is `impl` or `wiring` only. There is NO test type and no test task.
- **Files** are exactly what the task edits. Two tasks that share a file never run in the same wave (the engine separates them); keep file sets disjoint to get parallelism.
- **Wiring** (DI registration, route table, composition, index exports) is its own task, goes LAST and depends on every task it wires.
- **Size**: Small feature = 1 to 5 task lines. Do not split what one executor does in a single pass.
- **Done when** is observable behaviour (a command, a response, a screen). No "tests pass" line.
- **No tests in a project without tests**: if the project has no test suite, no task adds one.
- **Status** (`pending|running|done|failed`) is written by the orchestrator; the spec-writer leaves `pending`.
- Check the plan before approving (with Rollo Loop: `harness tasks waves <slug>`): a cycle, an unknown dependency or a missing file is a problem, and there are no waves.

---

## Why Granular Tasks?

| Vague Task (BAD) | Granular Tasks (GOOD)             |
| ---------------- | --------------------------------- |
| "Create form"    | T1: Create email input component  |
|                  | T2: Add email validation function |
|                  | T3: Create submit button          |
|                  | T4: Add form state management     |
|                  | T5: Connect form to API           |
| "Implement auth" | T1: Create login form             |
|                  | T2: Create register form          |
|                  | T3: Add token storage utility     |
|                  | T4: Create auth API service       |
|                  | T5: Add route protection          |

**Benefits of granular:**

- **Agents don't err** - Single focus, no ambiguity
- **Easy to check** - Each task = one observable outcome
- **Parallelizable** - Independent tasks run simultaneously
- **Errors isolated** - One failure doesn't block everything

**Rule**: One task = ONE of these:

- One component
- One function
- One API endpoint
- One file change

---

## Process

### 1. Review Design

Read `.specs/features/<slug>/design.md` before creating tasks.

### 2. Break Into Atomic Tasks

**Task = ONE deliverable**. Examples:

- ✅ "Create UserService interface" (one file, one concept)
- ❌ "Implement user management" (too vague, multiple files)

### 3. Define Dependencies

What MUST be done before this task can start?

### 4. Create Execution Plan

Group tasks into phases. Identify what can run in parallel.

**DEFAULT: describe the parallel tracks the shape allows, but do not assume they will run in parallel.** Anthropic's guidance ("When to fold subagents into your main agent loop", 2026-10-22) is one executor walking the tasks in order unless parallel work has a measured payoff. So `tasks.md` always states the tracks it *could* split into (an explicit plan is still part of a complete `tasks.md`), and the orchestrator's plan decides (`split=none|group|task`): the default is ONE executor for the whole list, in order; a track becomes its own executor only when the plan says so.

The shape allows independent tracks when ANY of these hold:

- The work spans **multiple repositories / packages / services** → one track per repo (they share no files: zero coordination needed)
- The work repeats the **same recipe over N targets** (N ≥ 3) → one track per target
- Tasks touch **disjoint file sets** → group by file set

Then, in the `tasks.md`, always include:

1. An **execution map** at the top: which tracks are parallel, which waves are sequential (`WAVE 0` setup → `WAVE 1` parallel tracks → `WAVE 2` closeout).
2. **Track grouping by effort**, so a track can be handed to one agent as a whole unit. Group cheap tracks together and keep expensive ones alone.
3. A **suggested agent allocation** (e.g. "4 agents: `[A1,A2]` · `[B1,B2]` · `[B3,C1]` · `[D1,D2]`").
4. An explicit **isolation statement**: which files each track owns, and whether a git worktree / lock is needed. If two tracks touch the same file, they are NOT parallel — merge them or serialize them.

Keep it sequential only when the tracks genuinely share state: a shared migration, a shared schema, or a foundation module every other task imports (then that foundation is `WAVE 0`).

### 5. Group Into Waves

A wave is what one chat executes before a checkpoint ([session-handoff.md](session-handoff.md)). Wave 1 has no pending dependency; each later wave depends only on earlier ones.

- **Size:** it fits comfortably in one chat, with the code it has to read. Join small waves that touch the same area; split one that needs many unrelated files.
- **Result:** prefer waves that end in something observable (a route that answers, a screen that opens) over one layer at a time.
- **`Read:`** lists the requirement IDs and design sections the wave uses, and any other file it needs. The next chat reads that, not the whole spec. If in doubt, include it.
- **`Note:`** is added during execution, when an earlier wave discovers something this one must know.

In a wave, `[P]` tasks can run in parallel. The tracks of step 4 are the parallel split inside a wave.

### 6. ASK About MCPs and Skills

**CRITICAL**: Before execution, ask the user:

> "For each task, which tools should I use?"
>
> **Available MCPs**: [list from project or user]
> **Available Skills**: [list from project or user]

---

## Template: `.specs/features/<slug>/tasks.md`

```markdown
# [Feature] Tasks

**Design**: `.specs/features/<slug>/design.md`
**Status**: Draft | Approved | In Progress | Done

---

## Waves

### Wave 1: [What it delivers]

**Tasks**: T1, T2, T3
**Read**: spec [FEAT]-01..03, design §2, §3.1
**Status**: pending | in progress | done

### Wave 2: [What it delivers]

**Tasks**: T4, T5
**Read**: spec [FEAT]-04, design §3.2
**Note**: [added by an earlier wave, when there is something to know]
**Status**: pending

---

## Execution Plan

### Phase 1: Foundation (Sequential)

Tasks that must be done first, in order.
```

T1 → T2 → T3

```

### Phase 2: Core Implementation (Parallel OK)
After foundation, these can run in parallel.

```

     ┌→ T4 ─┐

T3 ──┼→ T5 ─┼──→ T8
└→ T6 ─┘
T7 ──────→

```

### Phase 3: Integration (Sequential)
Bringing it all together.

```

T8 → T9

---

## Task Breakdown

### T1: [Create X Interface]

**What**: [One sentence: exact deliverable]
**Where**: `src/path/to/file.ts`
**Depends on**: None
**Reuses**: `src/existing/BaseInterface.ts`
**Requirement**: [FEAT]-01
**Status**: pending

**Tools**:

- MCP: `filesystem` (or NONE)
- Skill: NONE

**Done when**:

- [ ] Interface defined with all methods from design
- [ ] Types exported correctly
- [ ] No TypeScript errors

---

### T2: [Implement Y Service] [P]

**What**: [Exact deliverable]
**Where**: `src/services/YService.ts`
**Depends on**: T1
**Reuses**: `src/services/BaseService.ts` patterns

**Tools**:

- MCP: `filesystem`, `context7`
- Skill: NONE

**Done when**:

- [ ] Implements interface from T1
- [ ] Handles error cases from design
- [ ] Handles the error cases from the design (observable: the returned error, not a test run)

---

### T3: [Create Z Component] [P]

**What**: [Exact deliverable]
**Where**: `src/components/ZComponent.tsx`
**Depends on**: T1
**Reuses**: `src/components/BaseComponent.tsx`

**Tools**:

- MCP: `filesystem`
- Skill: NONE

**Done when**:

- [ ] Component renders correctly
- [ ] Handles props from interface
- [ ] Follows existing component patterns

---

### T4: [Add A Feature to Y]

**What**: [Exact deliverable]
**Where**: `src/services/YService.ts` (modify)
**Depends on**: T2, T3
**Reuses**: Existing service patterns

**Tools**:

- MCP: `filesystem`, `github`
- Skill: `api-design`

**Done when**:

- [ ] Feature works per acceptance criteria
- [ ] The call returns the result the acceptance criteria describe

**Commit**: `feat([scope]): [description]`

---

## Parallel Execution Map

Visual representation of what can run simultaneously:

```

Phase 1 (Sequential):
  T1 ──→ T2 ──→ T3

Phase 2 (Parallel):
  T3 complete, then:
    ├── T4 [P]
    ├── T5 [P]  } Can run simultaneously
    └── T6 [P]

Phase 3 (Sequential):
  T4, T5, T6 complete, then:
    T7 ──→ T8

```

---

## Task Granularity Check

Before approving tasks, verify they are granular enough:

| Task                            | Scope         | Status       |
| ------------------------------- | ------------- | ------------ |
| T1: Create email input          | 1 component   | ✅ Granular  |
| T2: Add validation function     | 1 function    | ✅ Granular  |
| T3: Create form with all fields | 5+ components | ❌ Split it! |
| T4: Connect to API              | 1 function    | ✅ Granular  |

**Granularity check**:

- ✅ 1 component / 1 function / 1 endpoint = Good
- ⚠️ 2-3 related things in same file = OK if cohesive
- ❌ Multiple components or files = MUST split

---

## Tips

- **[P] = Parallel OK** — Mark tasks that can run simultaneously
- **Reuses = Token saver** — Always reference existing code
- **Tools per task** — MCPs and Skills prevent wrong approaches
- **Dependencies are gates** — Clear what blocks what
- **Done when = Observable** — If you can't see it in the behavior (a response, a screen, a file), rewrite it
- **Requirement ID = Traceable** — Every task traces back to a spec requirement
- **One commit per task** — Plan the commit message format in advance

---

## Task "Done when" Standards

Every task MUST include:

**Done when checklist:**

- Specific, observable outcomes (a response, a screen, a file, a command's output)
- Pass/fail criteria that do not depend on judgment
- No test task and no "tests pass" line: tests are not part of the task list

**Structure:**

```markdown
### T1: [Task name]

**What:** [Deliverable]
**Where:** [File path]

**Done when:**

- [ ] [Specific observable outcome]
- [ ] [Specific observable outcome]
```

**Quality check:**

- Can the outcome be seen without reading the code?
- Is the success criterion binary (pass/fail)?
- Does the validation phase (when requested) have what it needs to check it?
