# Audit knowledge graph

## Executive summary

**A knowledge graph stores the links between risks, controls, systems and findings, so audit questions that follow those links can be shorter to write than in SQL. This project measures where that holds and where it doesn't.**

- **Same answers.** Asked in SQL and in a graph over the same reconciled data, all 7 planning questions return the same answers, and tests check each answer.
- **Graph shorter in 3.** Repeat findings under new titles (query size: graph 12, SQL 17), open issues by business unit (graph 7, SQL 9), year-over-year findings (graph 8, SQL 10).
- **SQL shorter in 1.** A new vendor register arrives as tables, and loading it into the graph costs more than the shorter query saves (SQL 29, graph 41).
- **Close in 3.** Among them, a system failure's reach across 20 business units (SQL 8, graph 7).

What the linked data surfaced: a data warehouse under 44 controls, 6 controls failing again under new titles, 15 high-rated risks with no control tested in 24 months, and 2 people holding 9 key controls each.

A synthetic bank with invented names, not any employer's data. Query size, not speed: scale is the next milestone. The graph informs auditor judgment; it does not score risk or set the audit plan.

[https://neifertg.github.io/audit-knowledge-graph/](https://neifertg.github.io/audit-knowledge-graph/)

## The brief

The [public page](https://neifertg.github.io/audit-knowledge-graph/) has each finding below with the figures behind it, and it draws the warehouse dependency as a graph you can click through. The data sits in SQLite and in Neo4j. The [methods page](https://neifertg.github.io/audit-knowledge-graph/methods.html) has the scoring rule, both queries for every round and the data inventory. [docs/pages.md](docs/pages.md) explains how the page is published.

[![tests](https://github.com/neifertg/audit-knowledge-graph/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/neifertg/audit-knowledge-graph/actions/workflows/tests.yml)

A model wrote the descriptions in the data once, ahead of time, and they are committed. The warehouse, repeat-finding and stale-coverage findings and the Credit increase are planted test cases that check the queries; the ownership concentration was not planted.

### Cover the shared warehouse across units

Ylvara Data Warehouse reaches more auditable entities than any other shared system. If it fails, 44 controls that depend on it are affected, and those controls protect risks in 41 auditable entities across 20 business units. Plan the coverage as one review of the system across those units, not as a review owned by one of them.

### Escalate the repeat-control findings

6 controls failed in different years: 14 issues with different titles, linked through the control and the dates. Treat them as one escalating group.

### Review concentrated ownership

Dorothea Sandoval and Greer Kowalczyk each own 9 key controls whose risks reach 7 business units. Nobody planted this tie; it came out of the data. It calls for a key-person review.

### Fourth-party vendor exposure

A register of which vendors rely on which others puts 17 auditable entities in reach of Ivelle Financial Technology, the vendor that the most others rely on, directly or further out (ties broken by name). 5 of them perform a process that runs on a system Ivelle supplies. The other 12 are exposed only through another vendor's reliance.

### High risks with stale coverage

56 reconciled risks include a high-rated member and had no mitigating control tested by an audit ending on or after 2023-12-31, 24 months before the end of the data window. (A reconciled risk is the canonical item that groups the ERM and Internal Audit records for the same risk.) 41 of the 56 have no Internal Audit member, and audits here test only IA controls, so those 41 could never have been tested. The other 15 are the coverage candidates.

### Findings by ERM category

Counting regulator, self-identified and second-line issues by top-level ERM category and year (Internal Audit's own issues left out), Credit rose the most from 2023 to 2025: 8 issues in 2023, 10 in 2024 and 13 in 2025. The other categories were flat or down, and each year's total was 42.

### Graph or SQL

Both answered the same 7 planning questions over the same facts, and their answers were checked equal. On query size, SQL wins 1, the graph 3, and 3 are close. The comparison measures how much query each needs, not how fast it runs.

### What was merged, and what is waiting

The matcher merges a pair on its own only above a training-bank precision target of 0.95. Merged precision is 33/33 for risks and 68/68 for controls; merged recall is 33/103 for risks and 68/245 for controls. If a reviewer resolves the queue correctly, recall rises to 101/103 for risks and 240/245 for controls. The 482 pairs in the review queue wait for a person, which is where most true matches end up under these conservative thresholds.

## How to read these numbers

- Every figure comes from the committed results for seed 42, and `python -m akg build` reproduces them. On the page, each figure is marked with the file it came from.
- The rounds compare how much query each language writes. Nothing here measures speed or scale. Rounds 1, 3 and 7 sit within a point of the decision line, so one more clause would flip their verdict.
- The thresholds favour precision over recall on purpose: what the matcher does not merge goes to the review queue for a person to decide.

## Reproduce

Python 3.12:

```
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt      # Linux/macOS: .venv/bin/pip
python -m akg build                                # generate -> reconcile -> load -> rounds -> rounds.json, into data/
python -m unittest discover -s tests               # the full suite
```

The build never calls an API: the AI-written descriptions were generated once and are committed.

## Neo4j

The Neo4j tests skip unless `NEO4J_URI`, `NEO4J_USER` and `NEO4J_PASSWORD` are set; with `AKG_REQUIRE_NEO4J=1` a skip becomes a failure. Point them only at a database dedicated to this project, because a load replaces its contents. Locally (Neo4j 5.26 Community, see `research/r3-neo4j-local-and-ci-setup/decision.md`), the owner's helper bridges the connection from `~/.claude/secrets.yaml`:

```
python -m src.features.stores.with_neo4j -m unittest discover -s tests
```

CI runs every test, Neo4j included, on every push and pull request, against a Neo4j service container and with no secrets: see [docs/ci.md](docs/ci.md).

## Where things are

- `GOALS.md`: objectives, current milestone, non-goals.
- `docs/data-model.md`: entities, invariants, the reconciliation and the rounds, with measured figures.
- `src/features/`: `generator`, `reconciliation`, `stores`, `rounds`, `site` (each with its own README). The public brief is `src/features/site/template.html`; the methods page is `src/features/site/methods.html`.
- `src/features/rounds/rounds.json`: every round's queries, scores, verdicts and checks, as published.
