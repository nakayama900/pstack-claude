# Hermes tools (pstack on the Hermes runtime)

Mapping from the Claude Code tool and model names pstack skills use to the Hermes runtime's equivalents. Read this before following any pstack skill on Hermes. Same shape as the Codex, Pi, Copilot, and Muse mappings in this directory.

## Dispatch

- Claude Code `Agent` tool → `delegate_task`. It takes no `model` parameter: children inherit the parent session's model. Never write a real model slug into the Hermes override sheet; every role line is `inherit-parent` or `auto`, and the sheet is the record of that choice, not a live router.
- `subagent_type: "pstack:poteto-agent"` has no equivalent: `delegate_task` takes no `subagent_type`. Spawn a generic child and put the poteto-mode SKILL.md absolute path into its context so the child loads the mandate and its bundled-skills pointers itself.
- `run_in_background` has no flag; child summaries return between the parent's turns. Plan fan-outs so the parent can end its turn without polling.

## Models and panels

- Panel lists (`arena runners`, `architect runners`, `interrogate reviewers`) set only the fan-out count on Hermes: every entry runs the parent model. Keep panels at 3 and get diversity from distinct briefs and seeds, not model names.
- A same-model reviewer is not cross-family verification. Label the reviewer family alongside the verdict, and when a review gate requires a different family, say so in the report instead of passing same-family review off as independent.

## Mandate and sheet loading

- Hermes has no SessionStart hook. The poteto-mode mandate loads message-driven: when the user's message signals a task, load poteto-mode with `skill_view` in that session. The `session hook` line in the sheet is inert.
- Sheet lives at `~/.hermes/pstack-models.md` and loads through a pointer line in the workspace `AGENTS.md` (read every session); Hermes has no `@` include.

## Todolist

- `TaskCreate`/`TodoWrite` → the deferred `todo_list` tool (load it via tool search). Fallback per the mandate: an uncommitted `todo.md` checklist in the work dir, playbook steps verbatim, one `skip: <reason>` line per skipped step.

## Loops, isolation, verification

Where Cursor has a mechanism, lean on the Hermes-native counterpart instead of stubbing the skill:

- `/loop` wake timers → Hermes cron jobs (one-shot or recurring) delivering to the originating chat; they survive session death.
- Cursor cloud agents and worktree isolation → Gas City waves, Orca worktrees, or `delegate_task` children; choose per the standing ops skills at task time.
- UI driver for `run`/`verify` → the machine's actual browser automation surface, resolved from local inventory at task time; do not assume a specific browser or Playwright.
- `AskUserQuestion` → the `clarify` tool; its choices render as tappable buttons, so offer concrete options rather than free-text forks.
