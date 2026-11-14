_Used for: [PR #259](https://github.com/piconaut/goal-mode/pull/259)_

# Brief: RCA judging and incident truth — audit, model, and D1 design

You are working in the GOAL MODE repository (piconaut/goal-mode, branch from dev). Read CLAUDE.md first and
follow it, especially the realism policy, which requires the zos-docs skill and a book + page citation for every
z/OS claim. Your time is limited. Spend it on analysis and design, which are the hard parts. Don't implement fixes:
cheaper agents will implement the BACKLOG entries you write.

## Why this task

"Diagnosis is the gameplay" (SPEC §1) is the core pillar, and the RCA mini-game (SPEC §10) is where it is scored.
Human playtests found RCA judging flaky and often unfair. Design direction **D1** (PROGRESS.md, "Design
directions") wants an event's cheap targeted fix to unlock only after the player pins an accurate RCA. D1 is blocked
until the judging can be trusted, because gating fixes on it would turn every judging bug into a blocked fix.
Individual cases have been patched (#251 PT-03, #254 PT-09, #255 PT-13, #256 PT-04). Nobody has reviewed the whole
chain from sim causality to game "truth" to evidence matching to verdict. That review is this task.

## Read first

- SPEC §9 (events), §10 (RCA mini-game: trigger truth, mechanism truth, CPU three-way split, THREAD_LIMIT unqueued
  reference, failureMechanism, rcaGroup, BATCH incidents), §13.3, §17.
- PROGRESS.md: D1 with its notes; Playtest round 2 (INC19 CARDAUTH, and the D12 power cap where the player filed
  CPU_CAPACITY/HARDWARE_FAULT for both incidents while truth was CPU_PRIORITY/HARDWARE_FAULT and
  CPU_PRIORITY/POLICY; the player called it a gotcha).
- docs/research.md (confirmed facts; check here before re-researching anything).
- Code:
  - src/content/rca.ts (taxonomy), src/content/evidence.ts (metrics and relevance), src/content/incidents.ts,
    src/content/sla.ts
  - src/game/sla.ts and src/game/run/hourly.ts (incident opening, baselines, mechanism truth)
  - src/game/run/events.ts (trigger truth), src/game/run/rca.ts (submitRca), src/game/evidence.ts
    (judgeEvidence, judgeGroupEvidence)
  - src/game/rcaExplain.ts, src/game/rcAdvisor.ts, src/game/hints.ts
  - event cards: src/content/events/{midwest,harbourline,revenue}-events.ts and adapt.ts
  - wherever the sim records the response-time component groups the mechanism is chosen from
    (grep -rn failureMechanism\|unqueued src)
- Tests: tests/**/{evidence,groupedRcaEvidence,incident-triggers,powerCapRca,rcAdvisor,rcaVocabulary}.test.ts.

## Tools

- npm run play (headless play CLI; docs/agents.md): new, advance, report, mon3, pin, rca (it replies
  with the true mechanism/trigger), finance, capacity, batch.
- npm run inspect (dp, wlm): sim internals, for investigation only.
- npm run bot, npm run lab: reproduce cards on chosen seeds and A/B a cause on/off.
- The wlm-why skill for "why didn't WLM move X".
- Put scratch runs under runs/rca-audit/ (not committed).

## Work

**Truth inventory.** For every event card (27 Midwest, plus the Harbourline and Revenue cards and adaptations) and
   every scenario flaw, write one row:
   - what an expert analyst would name as mechanism × trigger, with a cited reason;
   - what the game's truth rules produce, from reading the code, and from a replay where the code is ambiguous
     (reproduce the card on a seed with play/bot, let the incident open, check rca output);
   - the discriminating evidence that separates it from its look-alikes (surge vs retry storm vs misclassification
     vs capping, and so on), and whether that evidence is pinnable with the reports and tools a player can reach;
   - a verdict: *agrees* / *game wrong* / *defensible but unfair* / *unpinnable* / *ambiguous by nature*.
**Rule audit.** Go through each truth rule in SPEC §10 and judgeEvidence looking for systematic failures, not
   only per-card ones. Candidate areas:
   - several causes at once (one card, two triggers; a card plus a policy flaw);
   - the CPU_CAPACITY / CPU_PRIORITY / CAPPING split thresholds and the "less than 10% to less important work" donor
     test, especially with transaction-managed CICS regions running at another class's DP (WLM Planning p.122–123)
     and with engines lost to a power cap;
   - EWMA baseline contamination and the 2-day new-work window;
   - the ±1 h evidence window, "notable" thresholds, and server-side clues;
   - rcaGroup merging incidents that have different real causes, or splitting ones that share a cause;
   - incidents caused by the player's own changes;
   - BATCH incidents.
   For each failure give a minimal repro (seed, scenario, commands) or say plainly why one isn't practical.
3. **A principled truth model.** Propose how truth should work so that a fair expert reading only player-visible data
   would agree with it. Cover:
   - primary vs contributing causes, and how partial credit maps onto them;
   - whether to accept a *set* of valid answers per incident (for example, a power cap is legitimately both a
     capacity loss and a priority problem);
   - how the mechanism should be chosen when delay groups move together;
   - what "evidence for a mechanism" means: a discriminating pair rather than a single metric, as the D1 notes on
     retry storms describe.

   Say what each change does to the bots and the balance bands (SPEC §16), and keep it compatible with determinism
   and layering (CLAUDE.md).
4. **D1 on top of it.** Draft the proof-as-mechanism unlock rules:
   - which evidence combination unlocks each card's targeted fix;
   - the cost of a wrong guess (anti brute-force);
   - how the hint ladder escalates with difficulty and the Mentor perk;
   - which generic levers stay open;
   - how the textbook and expert bots must diagnose before they can fix.

   This is a proposal for the user, not a decision.

## Deliverables (one PR into dev, no sim or game code changes, goldens unchanged)

- docs/rca-design.md: the truth inventory table, the rule-audit findings with repros, the proposed truth model,
  and the D1 draft. Cite book + page for every z/OS claim, and mark anything you couldn't verify as unverified.
- BACKLOG.md entries, following the rules at its top, each one PR's worth of work:
  - judging bugs and rule changes go in playtest-fixes; z/OS mismatches go in realism-fixes, with docs/research.md
    rows for facts you confirmed;
  - set status: ready only for entries that need no design call; mark the rest `blocked: user decision on
    docs/rca-design.md §…`;
  - order them so the truth-model changes land before anything D1 depends on.
- PROGRESS.md: under D1, link the design doc and replace "RCA judging must be trustworthy first" with what remains.
  Add any open questions to "Open questions".
- Open the PR as described in CLAUDE.md "Working process", with Backlog: none (design) in the body.

## Out of scope

Implementing fixes, UI work, new event cards, and balance tuning. If you find a bug that crashes or corrupts state,
note it in BACKLOG as high priority and move on.