# Context

The goal is to load only what the current wave needs, whatever the size of the model's window. A bigger window is slack for a wave that grew, not a reason to skip the checkpoint.

## No size limit on spec, design and tasks

These files hold the context the work depends on. Never cut or summarize them to save tokens. What is controlled is **how much of them is read at a time**:

- requirements have IDs and design sections are numbered, so a wave can point to them;
- each wave in `tasks.md` has a `Read:` line with the IDs and sections it uses;
- on a long file, find the section and read that range, not the whole file.

If the `Read:` line is not enough to do a task, read more and fix the line. Missing context costs more than tokens.

## Files read in every session

| File | Guidance | When it grows |
| --- | --- | --- |
| `RULES.md` | ~600 words | Merge similar rules |
| `DECISIONS.md` | ~1,500 tokens | Archive replaced entries ([decisions.md](decisions.md)) |
| `HANDOFF.md` | ~800 tokens | Remove history, keep what the next wave needs |
| `PROJECT.md` | ~2,000 tokens (~300 words in an orchestrated project) | Move detail to `docs/codebase/` |
| `ROADMAP.md` | ~3,000 tokens | Shorten finished milestones |

These numbers are a signal to review the file, never a reason to drop necessary context.

## Heavy exploration goes to a subagent

Build logs, wide searches and reading many files fill the chat faster than the code being written. When the answer needs more than a handful of files and only the conclusion matters, send a read-only subagent (for example `Explore`). Ask for file paths, line numbers and the conclusion, not file contents.

Do it yourself when the target is already known or when you will edit those files next.

## Signs that a wave is too big

- The context was compacted before the wave ended.
- The same files are being read again to recover the thread.

Finish the current task, checkpoint, and split the rest of the wave in `tasks.md`.
