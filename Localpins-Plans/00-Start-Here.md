# Localpins | Project guide

**Planning snapshot · December 24, 2026 · Atlanta pilot**

Localpins turns places Krissh saves and discoveries from local sources into searchable recommendations. The first useful question is “Which of my saved places has dinner under $20?” Every answer should explain why the place appeared, what the price covers and when someone last checked it.

## First working milestone

Share one Reel from a personal account. The receiver records the message once, preserves available evidence, links the personal save and queues a job. An operator can inspect and replay it. An inaccessible Reel remains visible for review. No model call is required.

## Reading order

| Document | Decision or task |
|---|---|
| [01 · Product and search](01-Product-and-Search.md) | Define the first useful answer and the path to city discovery. |
| [02 · Architecture and data](02-Architecture-and-Data.md) | Set module boundaries, identities and database constraints. |
| [03 · Acquisition](03-Acquisition.md) | Choose sources, schedules, backfill and fallback behavior. |
| [04 · Instagram pilot](04-Instagram-Pilot.md) | Configure the first integration and measure what arrives. |
| [05 · Evaluation and operations](05-Evaluation-and-Operations.md) | Label benchmark items, measure quality and handle failures. |
| [06 · Roadmap](06-Roadmap.md) | Work through the five acquisition sprints and later milestones. |

## Working files

- [Pilot log](07-Pilot.csv) contains 20 planned sends. Keep failed deliveries in the denominator.
- [Source registry](08-Sources.csv) allocates 75 candidate slots. Add real accounts only after checking access.
- [Benchmark](09-Benchmark.csv) reserves 100 examples with an 80/20 development and holdout split.
- [Claim labels](10-Claims.csv) accepts multiple observations per benchmark item. Use a new row for every branch, dish or offer.

## Where work stands

The separate localpins.zip prototype demonstrates SQLite capture, manual review, price filtering, expiry, saved-first ranking and limited query patterns on fictional data. Its 11 tests cover that prototype only. The PostgreSQL service, live connectors, real dataset, automatic extraction, map and conversational search remain planned. All blank tracker cells are unmeasured.

**First session:** Begin the two setup tracks in document 04. While Meta access is pending, use synthetic events to test replay and prepare the 20 examples. Keep the pilot log separate from the held-out evaluation data.
