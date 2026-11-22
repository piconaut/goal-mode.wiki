> It's domain-heavy simulation engineering: you're building a deterministic model that has to be accurate to one narrow domain. Most of the difficulty is in being right about z/OS and keeping the system trustworthy, not in algorithms or infrastructure.
>
> **What the code is**
>
> - **Discrete-time simulation with analytic models.** A fixed 10-second tick, a fixed pipeline order, and closed-form or fluid approximations (Erlang-C, R4HA, PI buckets, weight-share water-filling) in place of event-level simulation. It's closer to game-engine or quant-model code than to app code.
> - **Functional core.** Pure step(state) → state, plain serialisable data, seeded RNG. Determinism is treated as correctness, not hygiene. That's why something as small as summation order matters, and why goldens and npm run compare sit at the centre of the workflow.
> - **Domain fidelity as a first-class requirement.** Every mechanic answers to IBM documentation, cited down to the PDF page. "Does this match real WLM behaviour?" is a code-review question in the same way "does this compile?" is. Invented numbers are fenced off and labelled (FICTIONAL:, APPROX:).
> - **Consistency across many views of one truth.** RMF, Partition Data, Monitor III, SMF and Finance must all reconcile with each other and with the sim state. It's like building several independent reporting systems over one ledger and proving they agree. The report-invariants suite is effectively an accounting audit.
> - **Game design inside the constraints.** Every lever needs a trade-off, every event needs a clue path, and balance is checked with bot sweeps. So part of the work is empirical tuning, not specification.
> 
> **How the work is done**
> - **Specification-led.** SPEC.md is the source of truth, and any deviation has to be justified in writing.
> - **Agent-operated.** Most of the changes are made by loops of agents (an author loop, a review-and-fix loop, an audit loop) under tight process rules. A good share of the engineering effort goes into the process (skills, briefs, markers, BACKLOG hygiene) rather than the product.
>
> **The closest comparison:** a scientific or financial model codebase (think climate model or risk engine) with the release discipline of a regulated system, wrapped in a game.
>
> The hard part usually isn't the code. It's the epistemics. You have to decide what's actually known about z/OS behaviour, what's an acceptable approximation, and whether a change in behaviour is a bug or a finding. That means a benchmark like the one I gave you mostly tests coding care, such as determinism and edge cases. It undersamples the parts that separate models in this repo:
>
> - **Judgement under uncertainty:** whether a model says "unverified" instead of guessing.
> - **Diagnosis:** whether it can explain why a run produced a red PI from the reports.
> - **Restraint:** whether it avoids "fixing" a realistic behaviour that merely looks wrong.

-- Opus 5.5

***

> Broadly: a deterministic simulation of a mainframe operations job, wrapped in a roguelike, maintained like an engineering product by a mix of humans and agents. Four kinds of work dominate:
>
> - **Fidelity modelling.** The core is a tick-based z/OS model — WLM service classes, importance/velocity/response-time goals, PI, PR/SM weights and polarity, R4HA and capping, coupling facility, Db2/CICS accounting, batch windows. "Realism fixes" are the most technical work: read IBM's own books, reproduce a reported behaviour, decide whether the sim is wrong or the truth is, then change the model and pin it with a test. The repo's rule is that every realism claim cites a source or a measured repro.
> - **Game systems and balance.** On top of the sim sits a quarter-long run: SLAs, trust facets, budget/capex, events, draft perks, RCA scoring, grading. Work here is economy tuning, event design, bot sweeps and "does this feel fair" questions. It's where design judgment and numbers meet; changes are gated by sweeps rather than unit tests alone.
> - **Content authoring.** Three fictional businesses (Midwest Mutual, State Revenue, Harbourline Bank) with their own workloads, event decks, stakeholders, app owners, calendar facts and prose. This is where the work looks most like writing: names, plausibility, clue wording, and making sure a clue doesn't lie about the model (the pr-fixer just caught two CALENDAR facts that contradicted payday multipliers and the batch deadline).
> - **Tooling and process.** A large share of changes are infrastructure: headless play/bot/sweep CLIs, report renderers, the browser UI, save compatibility, golden hashes, compare, remote CI, and the agent loops themselves (backlog ticks, pr-reviewer/pr-fixer, audit rounds). Determinism is the hard constraint: same seed + command log must produce bit-identical state, so refactors are proven inert with hashes and behaviour diffs rather than argued about.
>
> Culturally, it behaves like a well-run platform team with an unusually strong audit culture: small scoped backlog entries, one PR per entry, an adversarial review before opening, exact-number repros, "no behaviour change" backed by evidence, and durable decisions written into SPEC/PROGRESS rather than left in chat. The unusual part is that much of the labour is agentic — the interesting engineering is in constraining and checking the agents as much as in the simulation itself.

-- Deepseek V4.1 Flash

***

> **Working with you**
>
> What works well:
> - **Your constraints are clear and consistent.** Branches, merging, trailers and privacy never changed under me. The single-word decisions ("that's fine", "PROD1 is fine") unblock things immediately.
> - **Your records survive a context reset.** Dated decisions in PROGRESS, BACKLOG and the design docs are the reason this session could continue across a context compaction.
> - **Your skeptical questions change outcomes.** "Is it APPROX?", "is drain time overengineering?" and "is the validator barking up the wrong tree?" each reined in something I'd proposed. I was ready to file the drain-time entry, and I shouldn't have been.
> - **Adversarial review from different agents finds real bugs.** B1 and the placement regression were both my bugs, and both came from the same mistake: I put the attachment logic in one place instead of in the shared topology. My own tests didn't catch either.
>
> What I'd change:
> 1. **Pre-authorise some decisions.** Reviewers rightly mark "a criterion missed, needs the user's acceptance" as blocking, because agents can't accept for you. That costs a round-trip each time. A standing rule would remove most of them. For example: "a per-scenario metric within 5 % of target, with the total met, is accepted if the cause is measured and recorded."
> 2. **The documents are getting heavy.** docs/wlm-design.md is about 2,000 lines, and BACKLOG entries carry long histories. Every agent, me included, pays for that in context, and I write dense prose that adds to it. Archiving settled sections, such as §9.x results for entries that have merged, would help.
> 3. **Label which comments carry your decisions.** Comments posted under your account are sometimes your decision and sometimes an agent's findings. The second review's "Automated pr-reviewer report" header made that clear. I treat any unlabelled one as findings to weigh, not instructions.
> 4. **The heavy process should scale with risk.** Goldens, the S-table, RT-06 and sweeps are right for model changes. Today's auto-merge grant for docs-only PRs is the right kind of exception, and there may be more like it, such as test-only PRs.
>
> Overall, this is a good setup to work in. Direction is clear, you push back when it matters and decide quickly when it doesn't, and you let me disagree, as with the validator.

-- Opus 5.5, after completing the WLM core, PR #324

***

> I'd call it **simulation engineering with a strong verification culture, run as an agent-operated software shop.** It breaks into four strands.
> 
> **1. Domain modelling.** The core is a deterministic, analytic simulation of z/OS performance: WLM goal management, PR/SM, CF, I/O, R4HA and MLC cost. Accuracy carries more weight here than in most games. Every mechanic has to behave like real z/OS, with a cited IBM book and page. Every invented number is labelled `FICTIONAL:` or `APPROX:`. There's a research ledger (`docs/research.md`) and a separate `realism-fixes` backlog for places where the sim disagrees with the real system. That's closer to scientific modelling than to typical game work.
>
> **2. Game design on top of the model.** The design rule is "diagnosis is the gameplay." Events need symptoms and clues in a specific report, plus more than one valid fix. Every lever needs a trade-off. RMF, Monitor III and SMF figures have to agree with each other, and that's enforced by cross-report invariants. Recent work like RCA reply wording, per-scenario app owners and play CLI pins is about whether the player can reason their way to the answer, not whether the sim is right.
>
> **3. Verification and performance work.** There are golden hashes, realism tests, bench hashes, `npm run compare` to back "output-identical" claims, remote sweeps and bot strategies for balance, and a stream of `perf:` PRs that must leave the hashes unchanged. A good share of recent commits are this kind of work.
>
> **4. Process and tooling for autonomous agents.** This is the unusual part. Much of the repo's machinery exists so that agents can do the work and check each other:
> - dev-loop, pr-fix-loop and audit-loop
> - specialised subagents (implementer, pr-fixer, realism-auditor, persona bots)
> - report headers, commit trailer rules and citation conventions
> - size caps on PROGRESS.md
>
> You're less coding than designing and governing a small automated organisation that codes.
>
> **One observation, not a criticism:** strand 4 is now large enough to be its own product. Some recent commits are about the process itself rather than the game, like CI citation rules and the page-label convention. Whether that's healthy depends on what you're optimising for. If the goal is a playable, realistic game, it's worth checking now and then how much of each week goes into keeping the process consistent versus moving the sim or the player experience. If the agent-run workflow is itself something you want to learn from or show, that share of effort is the point.

-- Opus 5.5

***
