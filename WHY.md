# Why each rule exists

Each rule here prevents a failure that actually happened. Before dropping a rule, read the failure it prevents.

## Spec and decisions

- **Decisions go into "Next" before they are built.** Otherwise a decision made in chat is lost when the session ends, and the owner has to state it again.
- **Standing decisions are one line each, in AGENTS.md.** Agents re-ask settled questions unless the answer sits in the file they read first.
- **Docs state the current design only.** A spec that recorded decisions as a dated history grew to hundreds of kilobytes, and agents read superseded rules as current ones.
- **One index plus small files per area.** One large spec costs every agent its whole context; per-area files let an agent read only its area.
- **A rejected alternative gets one line.** Without it, the same rejected idea comes back every few rounds.
- **Proposals live in open PRs.** A proposals folder on `main` gets mistaken for agreed design.

## Gate and tests

- **One gate defines done, runnable locally.** CI was once blocked by billing for days. With the owner's agreement, a local gate whose results were posted to each PR kept work merging and left a record.
- **Failing test first for every bug, before any fix.** A fix without a test that failed beforehand often fixed a different problem. A test that passes on the old code shows the bug was misread. The same test then keeps the bug from coming back.
- **Flaky failures are named, not ignored.** An unnamed one-off failure can be a real race that a fix just made more likely.
- **Noisy outcomes need samples and bounds.** Balance tuned on a handful of seeds swung from too easy to unwinnable. Judging it on a hundred seeds against written bounds kept it steady.
- **Verify with a test, not by reading code.** Claims based on reading code were wrong often enough that every stated fact now needs a test or a measurement.
- **Read actual state.** Guessing a review bot's or a queue's state from silence led to wrong timing estimates and wasted retries.
- **Measure with real profilers.** A performance round based only on frame counters missed where the time went. Full traces showed it was pixel fill, not code, which changed which fixes made sense.
- **Three verification tiers.** Some defects only show in the real engine or on real devices (audio after backgrounding, zoom on double tap, a stale cache, real frame rates). Headless browsers missed them. A simulator caught most of them with no human involved, and only the rest needed the owner's hardware.
- **Tier 2 and 3 checks never block.** Running them after merge, in a lane that cannot block merges, kept remote work moving.

## Agents and orchestration

- **One task per agent.** One agent carrying four features ran for hours, merged nothing, and froze all four when it hit a usage limit.
- **At most three agents at once.** More than that hit the usage limit together and stalled everything.
- **One branch at a time per tuned system.** Two branches tuning the same thresholds each passed alone and broke together.
- **Resume a stopped agent rather than replace it.** A new agent starts cold and redoes the old one's work.
- **Subagents by default.** A main session that implements things itself fills its context, loses the judgement it is there for, and gets summarised away mid-task. Delegating kept one session running a project for weeks.
- **Merge permission is written down.** Merge grants that lived only in chat had to be granted again in every session.
- **Follow-ups start fresh from `main`.** Commits added to an already merged branch either went missing or reopened merged work.
- **Kill what you start; no unbounded loops.** A runaway process once exhausted a large machine's memory.

## Writing and publishing

- **Published text is written as the owner.** Commits and PR text go out under the owner's name. Text that says "I was asked to" reads as the owner talking to themselves.
- **Cut every sentence that adds nothing.** Long status messages buried the one question the owner needed to answer.
- **No process commentary.** Reflection on how the work went is noise to every reader of a commit or PR.
- **No em or en dashes.** The owner's house style, enforced so that it never has to be raised again.
- **Copy in another language comes from a native-language brief.** Every line translated from English was rejected as unnatural. Lines from an agent briefed in the target language were accepted.
- **Look-and-feel calls get pictures.** Decisions about looks made from descriptions were reversed once the result was seen. A side-by-side comparison settled them in one round.
- **Private material stays private.** Edit history on public repos keeps text forever, so it has to be right before it is posted.
