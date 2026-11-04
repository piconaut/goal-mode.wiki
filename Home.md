# GOAL MODE

*A z/OS workload performance and capacity management roguelike.*

You are the capacity and performance lead at a bank. Keep service level agreements (SLAs) green, control the software bill, and maintain the business's confidence as workloads grow and incidents pile up.

GOAL MODE turns mainframe performance analysis into a strategy game: read the reports, form a hypothesis, make a change, and see whether the evidence supports your diagnosis.

[Source code](https://github.com/piconaut/goal-mode) · [README](https://github.com/piconaut/goal-mode/blob/dev/README.md) · [Issues](https://github.com/piconaut/goal-mode/issues) · [Development progress](https://github.com/piconaut/goal-mode/blob/dev/PROGRESS.md)

## How it plays

Each run represents a fiscal quarter. Each played day covers 24 simulated hours, from 06:00 to 06:00, and takes about ten minutes at normal speed.

1. **Review the morning briefing.** Check yesterday's results, business requests, upcoming events, and available budget and engineer-hours.
2. **Diagnose the bottleneck.** Use RMF-style reports, Monitor III views, alerts, and analytics tools to understand which workloads are missing their goals and why.
3. **Choose your changes.** Tune Workload Manager (WLM) policy, LPAR configuration, subsystem settings, routing, hardware capacity, or measurement tools. Every lever has a cost or trade-off.
4. **Watch the live day.** Follow online peaks and the overnight batch window. Respond to incidents and track whether the critical batch path will finish by 06:00.
5. **Learn from the result.** Review SLA performance, software costs, and trust; investigate root causes and choose your next opportunity.

The challenge is diagnosis: a slow application may need a different policy, better subsystem health, or a capacity change. Buying more CPU is only one possible response.

## What you will manage

| Area | Examples |
| --- | --- |
| Workload management | Service classes, importance, response-time and velocity goals, performance index (PI) |
| Capacity and partitions | PR/SM weights, logical processors, HiperDispatch polarity, CP and zIIP capacity |
| Subsystems and dependencies | CICS, Db2/DDF, MQ, batch/JES2, storage, I/O, and the coupling facility |
| Cost and business outcomes | Rolling four-hour average (R4HA), capping, hardware spending, SLA results, and trust |
| Investigation | RMF-style reports, Monitor III, analytics tools, and the in-game Codex |

The mechanics draw on real z/OS behavior. Ratings, prices, and other numerical values are fictional but plausible; the [design specification's fidelity notes](https://github.com/piconaut/goal-mode/blob/dev/SPEC.md#17-model-fidelity-notes) explain the abstractions.

## Play locally

With Node.js and npm installed:

```sh
git clone --branch dev https://github.com/piconaut/goal-mode.git
cd goal-mode
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser. The simulation runs in a Web Worker, and your run is autosaved locally in the browser using IndexedDB.

To build for static hosting:

```sh
npm run build
npx vite preview --port 4173
```

The build is written to `dist/` and supports hosting under a sub-path. No application server is required.

## Project documentation

| Document | Start here for… |
| --- | --- |
| [README](https://github.com/piconaut/goal-mode/blob/dev/README.md) | Setup, build commands, and a quick project overview |
| [Design specification](https://github.com/piconaut/goal-mode/blob/dev/SPEC.md) | Gameplay, simulation models, economy, scoring, and fidelity notes |
| [Progress tracker](https://github.com/piconaut/goal-mode/blob/dev/PROGRESS.md) | Milestones, decisions, balance results, and open questions |
| [Research ledger](https://github.com/piconaut/goal-mode/blob/dev/docs/research.md) | Sources for the real z/OS behavior behind the models |
| [Contributor guide](https://github.com/piconaut/goal-mode/blob/dev/CLAUDE.md) | Architecture, conventions, validation, and contribution workflow |
| [Codex instructions](https://github.com/piconaut/goal-mode/blob/dev/AGENTS.md) and [agent configuration](https://github.com/piconaut/goal-mode/blob/dev/docs/codex.md) | Working on the project with Codex |
| [Headless play guide](https://github.com/piconaut/goal-mode/blob/dev/docs/agents.md) | Playing through the CLI and using game-playing agents |

This wiki is the project's entry point; the repository documents above hold the detailed design and development record.

## Develop and contribute

GOAL MODE uses TypeScript, React, Zustand, Vite, uPlot, and Vitest. Content lives in `src/content`, the deterministic engine in `src/sim`, run and scoring logic in `src/game`, and the browser interface in `src/ui`. The worker hosts the simulation; `tools/` provides headless runners and strategy bots.

```sh
npm run check  # TypeScript checks and the test suite
```

Read the [contributor guide](https://github.com/piconaut/goal-mode/blob/dev/CLAUDE.md) before changing the code. Use [GitHub Issues](https://github.com/piconaut/goal-mode/issues) for bug reports and suggestions; include reproduction steps, the scenario, seed, difficulty, and relevant reports when available.
