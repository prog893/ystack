# ystack

A working agreement for projects built mostly by coding agents, with one human owner who decides things once and never has to repeat them. It assumes no language, runtime, framework or UI.

It rests on five habits:

1. **One spec that matches the code.** Every decision is written down before it is built, and the spec states only the current design. Nobody asks the owner the same question twice.
2. **One gate that defines done.** A short list of local commands. When they pass, the work merges; when they fail, it does not.
3. **Every bug is a failing test first.** The test confirms the bug before any fix starts. The fix is done when that test passes, and the test stays on as a regression test.
4. **Subagents by default.** The main session decides and delegates; agents do the work. The main session's context stays free for judgement.
5. **One task per agent.** Each agent works on its own branch, and each branch merges as soon as it passes the gate.

## Use it in a project

1. Copy the templates:
   - `templates/AGENTS.md` to the project root
   - `templates/DESIGN.md` to the project root
   - `templates/REGRESSIONS.md` into the test folder, as its `README.md`
2. Fill every `<...>` placeholder, at least the gate commands and Setup. Delete sections that do not apply.
3. Start each orchestrating session with the continuation prompt at the end of AGENTS.md.

The section "Owner's standing decisions" starts almost empty. Each time the owner settles something ("cards never get coloured edges", "merge yourself once tests pass"), it goes there in one line, and from then on no agent asks again.

## Files

| File | Read by | Holds |
|---|---|---|
| [templates/AGENTS.md](templates/AGENTS.md) | Every agent in the project | Workflow, the gate, hard rules, defects, reports, writing, orchestration |
| [templates/DESIGN.md](templates/DESIGN.md) | Every agent before changing anything | The spec index, Next, Rejected |
| [templates/REGRESSIONS.md](templates/REGRESSIONS.md) | Whoever fixes a defect | Failing test first, header, index |
| [WHY.md](WHY.md) | The owner, and agents tempted to drop a rule | The failure each rule prevents |

## Keeping it current

The rules here are generalised from a project that ran autonomously for weeks. When a project learns something that would help every project, generalise it and add it here, along with a line in WHY.md. Rules that are specific to one project stay in that project's AGENTS.md.
