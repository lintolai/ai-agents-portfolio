# Multi-agent matching system

A multi-agent system that collects records from many sources, filters them cheaply in code, and rates what is left with an LLM against a personal profile. A Telegram chat is only its interface.

## Problem

The relevant records are scattered across job boards, Telegram channels and the career pages of hundreds of companies. Aggregators that collect them are incomplete and often wrong about location and freshness. Reading everything by hand doesn't scale; sending everything to a strong model is too expensive.

## Architecture

```mermaid
flowchart LR
    S1[540+ company career pages<br/>Greenhouse, Lever, Ashby and others] --> C[Collectors]
    S2[Telegram channels] --> C
    S3[Boards] --> C
    C --> D[Dedup + storage<br/>34,600+ records]
    D --> F[Code filter<br/>no LLM call]
    F --> R[LLM rating against the profile<br/>cheap model]
    R --> U[Telegram interface<br/>daily list, labels]
    U -->|user decisions| P[Profile recalculation<br/>strong model]
    P --> R
```

## Key decisions

- **Go to the source, not the aggregator.** The system reads company career pages directly through their hiring systems (five systems supported) instead of relying on aggregators. Telegram sources were found by snowballing from channel to channel.
- **Code filter before any LLM call.** Everything that can be decided by a rule is decided in code; the model only sees records that passed.
- **A profile calibrated on real decisions.** The profile was built from the user's own labels (84 labels → a framework of target types), plus follow-up interviews. Recalculating the profile runs in a session with a heavier model.
- **Eligibility by region.** The system tracks from which countries an organisation actually works with people remotely, so records that look open but aren't are filtered out.
- **Cost routing.** Routine processing runs on the DeepSeek API; management and heavy re-assessment go through Claude.
- **Built to be operated safely.** Daily spend cap, alerts, 128+ tests and one-command rollback.

## Numbers

| | |
|---|---|
| Records in the database | 34,600+ |
| Duplicates removed | ~2,330 of 28,000 |
| Cost per assessed record | ~$0.001 |
| Full re-score of 8.4k records (batches of 400) | ~$3–4 |
| Run cost, server included | ≈ $25 / month |
| Tests | 128+ |

> TODO (Yana): server size. The source notes say "tiny VPS (457 MB)", but the project notes give 457 MB as the RAM of a different server. Confirm the figure for the server this system runs on, or leave it out.

## What I'd do next

- TODO (Yana): the system is personal and not replicated for other users yet. Write here what you'd do next (e.g. make it multi-user, which sources to add) — not stated in the source notes.
