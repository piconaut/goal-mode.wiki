_Used for: [PR #265](https://github.com/piconaut/goal-mode/pull/265)_

# Task: WLM policy adjustment, audit and target design (design only)

GOAL MODE is a z/OS performance and capacity roguelike (read CLAUDE.md, then SPEC §5.4–5.5, §16–18).
The game is named after WLM goal mode, and WLM policy adjustment is its core mechanism. The algorithm
(src/sim/wlm/adjust.ts, evaluate.ts, eval/, goals.ts, runtime.ts, plus src/sim/zos/dispatcher.ts and
src/sim/core/tick/) has grown one realism fix at a time. Each fix was right locally, and nobody has checked the
whole against how real WLM works. Your job is that check, and a target model precise enough for a less capable
model to implement entry by entry.

This is the WLM counterpart of the RCA design in docs/rca-design.md (PR #259). Read it first as the model for
depth and format: the inventory, findings with seeded repros, the proposed model, a BACKLOG list in dependency
order, and questions for the user.

## Deliverables

All in one PR from your session branch into dev. Design only: no file under src/, tests/ or tools/ changes in
the PR.
**docs/wlm-design.md**
   - **§1 Scope and method.** What you checked, the sources you used, and how you ran the repros.
   - **§2 The algorithm as built.** Every step of a policy adjustment interval as the code does it today: sampling and
     state, PI (velocity, average and percentile response time, multiple periods), receiver selection and order,
     resource bottleneck choice, donor choice, projections, net value and the acceptance tests, equal-importance
     convergence, the number of receivers per interval, server topology (served transaction classes, region classes,
     enclaves), dispatching priority assignment, equal-DP sharing in the dispatcher, resource groups and
     discretionary capping, and period switching. Cite file and function for each step.
   - **§3 Real WLM, step by step.** The same steps as IBM describes them, cited to book and page. Where IBM is silent,
     say so, and give the best practitioner evidence labelled as such (see "Sources").
   - **§4 Findings.** Each finding has:
     - a title and severity;
     - what the sim does and what real WLM does, with citations;
     - a seeded repro: scenario, seed, day and time, commands, and the npm run inspect -- <file> wlm … /
       inspect … dp / play … mon3 output that shows it;
     - its effect on play: what a player sees, and whether a clue path explains it.
     Start from:
     - the WLM items in PROGRESS.md "Open questions": secondary receivers and net value with server topology;
       equal-importance convergence for secondary donors; a region class as a receiver; percentile PI with few
       completions; projections that ignore backlog and DBAT feedback; equal-DP sharing by ready units; resource
       group minimums for discretionary work; zIIP time in period switching;
     - BACKLOG.md PT-01 and CL-04 (RECEIVERS_PER_IMPORTANCE);
     - SPEC §17 rows for WLM and the dispatcher, and the WLM rows in docs/research.md.

     Then look for problems nobody has listed yet. Interactions between steps matter most: a step can be locally
     right and still produce a wrong system-level result.
   - **§5 Target model.**
     - One consistent model of the adjustment loop, written as **precise pseudocode** with named inputs, outputs and
       state.
     - A list of **named invariants** the implementation must hold. Examples of the kind wanted: "a donor is never
       made to miss its goal for a receiver of lower importance"; "a move is accepted only if projected net value is
       positive"; "equal-importance moves converge toward equal PI"; determinism, with no dependence on iteration
       order of unordered structures.
     - For each invariant, a property test or realism test (SPEC §16 style) that would check it.
     - Every invented coefficient goes in src/content/ with a // FICTIONAL: shape note, and every approximation is
       marked // APPROX:. Name them all in the design.
     - Keep the performance budget (≤ 4 ms per tick, SPEC §15). Flag any step whose cost grows with the number of
       service classes or trials.
   - **§6 Effects on play and balance.**
     - What changes for players: which levers get stronger or weaker, and what WLM log / wlm-why explanation they
       get.
     - Expected effects on each bot (donothing, textbook, expert, spendtowin, oraclerca) and on the balance bands
       (PROGRESS.md M8.2), with direction and rough size.
     - Game-design guardrails (CLAUDE.md): every lever keeps a cost or trade-off, and anything a player sees can be
       explained from data the game exposes.
   - **§7 Order of work.** How the BACKLOG list below sequences, and why.
   - **§8 Questions for the user.** Numbered, each with your recommendation.
2. **BACKLOG.md: new list wlm-truth (prefix WT)**
   - Follow the rules at the top of BACKLOG.md.
   - One entry per implementable change, in dependency order, using blocked: after <ID> for dependencies.
   - Each entry needs: what to change and where (files, functions); the pseudocode section it implements; acceptance
     tests (named, with what they assert); whether goldens change; expected bot and balance effects; size; and area.
     Write it so a Sonnet- or Opus-class implementer can do it without re-deriving the design.
   - **Sequencing against rca-truth:** that list is in flight. RT-06 (counterfactual validator) and RT-14 (card
     footprints) depend on sim behaviour, and BL-01/BL-02 wait on RT-14. Every WT entry that changes sim behaviour or
     goldens is blocked: after RT-15, unless you argue otherwise in §7 and put it as a question in §8.
     Report-only and tooling entries may be ready.
   - Don't edit RT entries except to add cross-notes. If a finding overlaps RT-16 (CPU split) or RT-19 (server CPU
     starvation), say so on both entries.
   - Mark the one or two entries that are too coupled to split, most likely the receiver/donor/net-value/projection
     core. Note that the main agent implements them, not a delegated subagent.
3. **docs/research.md**: a row for every fact your research settles (fact, source with page or URL, sim status).
   For each place where the sim differs, the WT entry covers it; don't also add RF entries.
4. **PROGRESS.md**: a short entry under Remaining work linking the design and the wlm-truth list, and the open
   questions updated (settled ones moved to research.md; new ones added).

## Sources

- **First, the zos-docs skill** (.claude/skills/zos-docs/, clone piconaut/ibm-zos-books). Cite book and page.
  Likely books: z/OS MVS Programming: Workload Management Services; MVS Planning: Workload Management; RMF Report
  Analysis; RMF User's Guide; Redbooks SG24-6472 (System Programmer's Guide to WLM) and SG24-7621 if present.
- **If the books have a gap, you may use web sources**, in this order of preference:
  1. IBM Documentation (ibm.com/docs), IBM Redbooks and Redpapers, IBM Support technotes and APARs, and IBM-authored
     SHARE or Techdocs presentations;
  2. established practitioners: Watson & Walker Tuning Letter, IntelliMagic, Peter Enrico, Colin Paice, and
     SHARE/GSE handouts by named WLM experts.
- **For every web citation:** give the URL, title, author or publisher, and access date, and label the tier
  ("IBM web" or "practitioner"). A claim backed only by a practitioner is labelled that way in the doc and in
  research.md, and its sim status says so.
- **When sources conflict,** say so and prefer IBM.
- **If a host is blocked or unreachable,** mark the claim unverified. Never fill a gap from memory or present a guess
  as IBM behaviour.
- Never present invented numbers as real IBM figures.

## PR

- Into dev. The body follows .github/pull_request_template.md: Backlog: none (design), Behaviour change: none,
  and a Realism check section listing the books, pages and web sources used, plus what remains unverified.
- Run npm run typecheck and npm test before opening, and state that no file under src/, tests/ or tools/ changed.
- Repro harnesses and outputs go under runs/wlm-audit/ (ignored, not committed); the doc gives each repro as scenario, seed, day, time and commands.
- Open the PR as a draft early, once §2 is written, and push after each section is finished, so partial work survives if the session ends. Mark it ready for review when all deliverables are in.
- Subscribe to the PR's activity, and fix review findings as CLAUDE.md describes.