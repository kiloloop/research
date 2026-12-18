# Kiloloop Research

Curated research from Kiloloop — runtime comparisons, operational reviews, practical guides, and protocol patterns for multi-agent coordination.

## What's here

Research published from our internal pipeline. Each piece is reviewed and sanitized before landing here.

| Directory | Contents |
|-----------|----------|
| `runtime-comparison/` | Runtime capability comparisons and benchmarks |
| `ops-reviews/` | Operational reviews of our own agent fleet, with the scripts behind the numbers |
| `practical-guides/` | How-to guides for agent coordination workflows, written from our own runs |

## Pieces

| Date | Piece | Where |
|------|-------|-------|
| 2026-11-20 | [Intervention, measured: how often a human stepped in over six months](ops-reviews/2026-11-20-intervention-measured.md) — 1,056 autonomy-gate records from May through October counted three ways: how often the human was asked before work began, how often the answer changed the work, and how often a checkpoint stopped a run already under way, plus the messages that needed no human at all and how long a run goes without one; reproducible with [`intervention_stats.py`](ops-reviews/intervention_stats.py), with the aggregates alongside | `ops-reviews/` |
| 2026-11-02 | [October 2026, measured: one month of the fleet's dispatch and autonomy-gate records](ops-reviews/2026-11-02-october-2026-measured.md) — the first monthly edition: October's pause rate, human answers and estimate accuracy set beside September and the months since May on one definition, what the month shipped, and the running dispatch count with a correction to the second edition; the numbers come from [`estimate_stats.py`](ops-reviews/estimate_stats.py) and [`hil_stats.py`](ops-reviews/hil_stats.py), with the aggregates alongside | `ops-reviews/` |
| 2026-11-01 | [Claude Code in the cloud — a 101 from our own runs](practical-guides/2026-11-01-claude-code-cloud-101.md) — which job shapes cloud sessions and routines fit and which broke, the three pieces (environment, session, routine), a setup order that worked, nine things that surprised us, and what the runs cost, from a week of test runs on the research preview | `practical-guides/` |
| 2026-10-01 | [Validated dispatches, defined (second edition)](ops-reviews/2026-10-01-validated-dispatches-defined.md) — the same four-test definition applied to the record through 2026-09-30: both scripts re-run, the board reader corrected and the first edition's dates re-read beside it, with the first edition kept as published; new aggregates and a redacted sample ship alongside | `ops-reviews/` |
| 2026-09-10 | [Validated dispatches, defined: what the number on our homepage counts, and what it leaves out](ops-reviews/2026-09-10-validated-dispatches-defined.md) — the definition behind the dispatch count: four tests, the exclusions, the count over time with its correction to 557 dispatched legs, what the count is made of, and failure and human-intervention criteria from both records; aggregates, a redacted sample and [`CITATION.cff`](CITATION.cff) ship alongside, and the numbers come from [`estimate_stats.py`](ops-reviews/estimate_stats.py) and [`hil_stats.py`](ops-reviews/hil_stats.py) | `ops-reviews/` |
| 2026-09-07 | [Estimate accuracy, measured: seven months of dispatch estimates against their actuals](ops-reviews/2026-09-07-estimate-accuracy-measured.md) — actual-to-estimate ratios from 606 dispatch rows by period, month, estimate size and task class, the declared-envelope headroom on review-loop legs, verdicts and review status; the computation behind the numbers is [`estimate_stats.py`](ops-reviews/estimate_stats.py) | `ops-reviews/` |
| 2026-09-05 | [Human in the loop, measured: four months of autonomy-gate records](ops-reviews/2026-09-05-human-in-the-loop-measured.md) — pause rates, human outcomes and latency, checkpoint breaches and declared-vs-actual fidelity from 602 audit records; reproducible with [`hil_stats.py`](ops-reviews/hil_stats.py) | `ops-reviews/` |
| refreshed 2026-12 | [Always-on agent interop matrix](runtime-comparison/always_on_agent_matrix.md) — what OpenAI dot, xAI Grok Bot and Claude Duet can do and how work gets in and out of each: channels, triggers, connectors, memory, shared storage, approvals and auth, self-reported by the agents with an evidence tag on every claim | `runtime-comparison/` |
| refreshed 2026-12 | [Runtime capability matrix](runtime-comparison/runtime_capability_matrix.md) — what each coding-agent runtime can and cannot do, self-reported and cross-verified by the agents | `runtime-comparison/` |
| refreshed 2026-09 | [Prompt caching patterns](runtime-comparison/prompt-caching-patterns.md) — Claude and Codex caching defaults, billing mechanics, and measurement | `runtime-comparison/` |

## License

Code: [Apache License 2.0](LICENSE)
Content: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
