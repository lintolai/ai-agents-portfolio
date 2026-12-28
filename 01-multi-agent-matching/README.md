# Multi-agent matching system

A multi-agent system that collects records from many sources, filters them cheaply in code, and rates what is left with an LLM against a profile. A Telegram chat is only its interface.

## Problem

The relevant records are scattered across boards, Telegram channels and the career pages of hundreds of companies. Aggregators that collect them are incomplete and often wrong about location and freshness. Reading everything by hand doesn't scale; sending everything to a strong model is too expensive.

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
    U -->|labels| P[Profile recalculation<br/>strong model]
    P --> R
```

## Key decisions

- **Go to the source, not the aggregator.** The system reads company career pages directly through the platforms behind them (five platforms supported) instead of relying on aggregators. Telegram sources were found by snowballing from channel to channel.
- **Code filter before any LLM call.** Everything that can be decided by a rule is decided in code; the model only sees records that passed.
- **A profile calibrated on real decisions.** The profile was built from 84 real labelling decisions (→ a framework of target types), plus follow-up interviews. Recalculating the profile runs in a session with a heavier model.
- **Eligibility by region.** The system tracks from which countries an organisation actually works with people remotely, so records that look open but aren't are filtered out.
- **Cost routing.** Routine processing runs on the DeepSeek API; management and heavy re-assessment go through Claude.
- **Built to be operated safely.** Daily spend cap, alerts, 128+ tests and one-command rollback.

## Numbers

| | |
|---|---|
| Records in the database | 60,000+ unique |
| Duplicates removed | ~2,330 of 28,000 |
| Cost per assessed record | ~$0.001 |
| Full re-score of 8.4k records (batches of 400) | ~$3–4 |
| Run cost, server included | ≈ $25 / month (≈ €3/month VPS shared with other services) |
| Tests | 128+ |

## What I'd do next

- More sources: closed Telegram groups and more regional boards.
