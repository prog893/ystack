# Instructions for coding agents

Before changing anything, read [DESIGN.md](DESIGN.md) and the design files for your area. Together they are the spec and must keep matching the code. The owner's standing decisions apply to every change. The last section is for the orchestrating session only.

Roles used below:
- **Owner:** the human who decides what gets built and approves what ships.
- **Contributors:** everyone who changes the repo, agents and humans alike.
- **Users:** the people or systems that run what the project ships.

## Workflow

- Work on your own branch, in a worktree. Never push to `main`; the orchestrating session merges.
- Build only the DESIGN.md "Next" items you were given. When one ships, move it out of Next into the matching design file and describe what was built.
- If the code contradicts a recorded decision, report it. Do not change the decision.
- Proposals (directions, naming, anything the owner has to judge) live in an open PR on their own branch, never on `main` and never in a proposals folder. They merge only once the owner agrees.
- If you are about to ask the owner something, check the spec and the standing decisions first. If the answer is there, follow it.

## The gate

A branch is done when, after a fetch and rebase onto `origin/main`, all of these pass locally:

```
<build command>
<test command>
<other suites, with the condition that triggers each: "<integration tests> for any change under <path>">
```

- CI, if there is one, runs the same commands and is the default proof.
- If CI cannot run for a reason unrelated to the code (billing, quota, an outage), ask the owner once whether to merge on the local gate. If they agree, run the gate on a real machine, post its result to the PR as a comment (commands, pass counts, head commit), and record the agreement in the standing decisions.
- A test that fails once and then passes three runs in a row is reported by name, never ignored, never merged blindly.
- Outcomes that are noisy (simulations, benchmarks, model output, anything random) are judged on enough samples, with bounds written in the spec, never on a handful of runs.

## Hard rules

- **User data is never lost.** No update may drop or reset what users have stored: saves, records, settings, history. Adding an optional field with a default is fine. A schema change that drops or reshapes data needs the owner's explicit approval before it is built, and ships with a migration and a test that loads the old format. If one looks unavoidable, stop and report.
- **Never delete or overwrite something you have not looked at.**
- **Verify claims with a test or a measurement before stating them.** Reading code is not evidence.
- **Read actual state; never infer it.** Third-party bots, CI, deploys and queues report their state somewhere. Fetch it before saying what it is.
- **Measure before optimising,** with the platform's real profiling tools (full traces, flame graphs, GPU and memory views), not just counters. State the constraints, such as "no quality loss", before choosing fixes.
- **Kill every process you start** (servers, browsers, emulators, watchers). No unbounded loops or polling. Keep screenshots few and small.
- **Secrets never go into the repo,** logs, issues or PR text.
- <project hard rules: determinism, i18n, accessibility, licence limits ...>

## Writing

Applies to code comments, commits, PRs, issues and docs.

- Published text is authored as the owner. Never mention the owner, "the user", "you", an agent or the conversation. State findings by their evidence: "Testing against the real archive showed ..." rather than "I was asked to test ...".
- Delete any sentence whose removal loses nothing. No previews, recaps, hedges, praise, or narration of how the work was done.
- A finding is what was wrong, what the fix is and what proves it, and nothing more.
- No em dash or en dash. Use a period, comma, colon or parentheses; ranges use a hyphen (2-20).
- Docs describe the current state only: no dates, decision history, or "once" or "replaced" narration. Git holds the history. A rejected alternative worth remembering is one undated line in DESIGN.md's Rejected list.
- Times are in the owner's time zone (<zone>).
- Commit messages are plain and impersonal, and end with the attribution line the tool requires.
- Copy in a language other than the one you are working in comes from an agent briefed entirely in that language. Translation from the working language reads as translation.
- Never put private material (client data, transcripts, names of people involved) into anything public, synthetic examples included.

## Defect reports

Every bug starts as a failing test. No fix is written before it.

1. Write a test that reproduces the report, following the [regressions README](<path to tests>/regressions/README.md).
2. Run it on the current code and see it fail for the reported reason. That failure confirms the bug. If the test passes, the bug is not understood yet: report that instead of fixing anything.
3. Only then write the fix, on the same branch, until the test passes.
4. The test stays on as a regression test. If an existing test already pins the defect, add a row to the index instead of a duplicate.

This applies to bugs found while working, not only to reported ones.

## Verification tiers

Each tier catches defects the one before cannot. Use the lightest tier that can show the defect, and add the next tier when the change touches what only it can see.

1. **Emulated:** unit tests, mocks, headless runtimes (for web: Playwright browsers, which imitate but are not the real engines). Runs anywhere, including hosted CI.
2. **Simulated:** platform simulators and emulators (iOS Simulator, Android emulator, hardware-in-the-loop rigs). Closer to the real platform: for web, iOS Simulator Safari runs the real WebKit engine. Needs the owner's machine or specialised CI (the iOS Simulator needs macOS, which standard hosted runners do not provide cheaply). Agents run it autonomously: no human has to connect or touch anything.
3. **Real hardware:** the owner's actual devices, GPUs, accounts or paid services. Catches what simulators cannot show: real performance, thermals, memory limits, sensors, real network. Needs the owner, so it comes last and is requested rarely.

Rules for tiers 2 and 3:
- Each check is a script in `<path>`, with asserts and a header stating what its tier cannot verify.
- To request checks, label the PR `needs-local` and name them in the PR body (`Local checks: <name>, <name>`).
- The orchestrating session on the owner's machine runs tier 2 after merging, or when the label is set, and posts one comment with pass or fail per check.
- These checks never block a merge, and remote work never waits for them. Tier 3 results from the owner arrive after merge and become defect reports like any other.

## Report

Keep it short: what changed, the test status, the head commit, where artifacts are, and anything left or unverified.

## Setup

- Repo: <owner/name>, local path <path>.
- Stack: <language, package manager, version source>.
- Hosting and previews: <where it runs, how a branch preview is reached, how to confirm a preview serves the new build>.
- The owner's machines and devices: <what tier 2 and 3 checks run on>.

## Owner's standing decisions (do not ask again)

One line per decision. Add a line each time the owner settles something. Remove a line only when the owner reverses it.

- <decision>

## Orchestrating session

This section is for the session that runs the project, not for task agents.

- **Subagents by default.** The main session makes core decisions and delegates the work: implementation, research, profiling, broad searches, image review, long test runs. It does a task itself only when the task is shorter than writing the brief. Its context is kept for judgement across the whole session.
- One task per agent, each on its own branch and worktree. Unrelated tasks may run in parallel, at most three at once. Only one branch at a time changes a shared tuned system (balance, thresholds, prompts, a schema).
- Write every decision into DESIGN.md "Next" before an agent builds it. Approved work is built, never left as a plan.
- Brief each agent with: the Next items to build, the hard rules that apply, the gate, where tests and artifacts go, the writing rules, and "kill every process you start". If the owner has already rejected a direction, include the rejection reasons.
- **Merging:** once the local gate passes, the orchestrator merges with a PR body written as the owner. Changes to look and feel or to behaviour wait for the owner's OK on a preview, unless the owner said to merge and check afterwards. Merge permission is granted in writing in this file, never assumed. When two PRs touch the same files, rebase and rerun the gate before the second merge.
- **Look-and-feel calls** (anything users see, hear or read: UI, visuals, copy, sound, CLI output, API shape) come with a rendered comparison (images or output side by side, sent into the chat) before anything is built. A direction rejected twice gets a comparison of several options.
- **Follow-up to a merged PR** starts a new branch from `main`. Never add commits on top of merged history.
- **Usage limits:** when an agent stops at a limit, resume that same agent after the reset rather than starting a new one.
- **Replies to the owner** are short and ask only what is needed from them, in one message. No status dumps.
- **Open threads** live in DESIGN.md "Next", open PRs and issues. No other file holds state.
- Avoid: several features on one agent (one stall blocks them all), more than three agents at once (they hit the usage limit together), trusting code reading over a test, and long replies.
- Continuation prompt: "<Project> (`<path>`). Read `AGENTS.md`, then `DESIGN.md` and the design files for the area; follow the Orchestrating session section exactly. Then wait for my input."
