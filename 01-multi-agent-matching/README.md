# Multi-agent matching system

Every day it goes through new records from 700+ public sources and leaves me a short list to read. In the week of 21–27 December 2026 that was about 430 new records a day, cut down to about 7.

This is my own system, built for my own use and running daily. I wrote the spec and the acceptance criteria, AI coding agents wrote the code, and I test it, deploy it and keep it running. The write-up covers how it works. The data itself is private.

## Numbers

| | |
|---|---|
| Unique records collected | 60,000+ in two months |
| Duplicates removed | about 6,850 of 70,800 |
| Rated by a model | about 20,700 |
| Cost per new record (extraction and rating) | ~$0.001 |
| Running cost, server included | about $25 a month |
| Tests | 128+ |

Record counts are from 28 December 2026. Costs were measured in November.

## Problem

The records are scattered across websites, Telegram channels and public feeds. The same one often shows up several times, and details like location or date can be wrong. It's too much to read by hand, and running everything through a strong model would cost too much.

## How it works

```mermaid
flowchart LR
    S1[600+ websites] --> F1[Code filter<br/>no model call]
    F1 --> E[Extraction<br/>cheap model]
    S2[100+ Telegram channels] --> E
    S3[Public feeds] --> E
    E --> D[Dedup + storage]
    D --> F2[Code filter]
    F2 --> R[Rating against a profile<br/>cheap model]
    R --> U[Daily list in Telegram<br/>I label the results]
    U -->|labels| P[Profile update<br/>strong model]
    P --> R
```

Each model step has one narrow job. One turns raw posts into fields, another rates them against a profile, and a stronger model updates that profile from my labels.

## Key decisions

- **Rules in code, judgment in the model.** Websites are filtered before any model call: about 36,000 entries read, about 2,200 passed. Across all sources, about a third of the unique records get to the rating step.
- **The profile comes from real decisions.** I started with 84 records I had labelled myself, not with a list of keywords.
- **Changes are tested before release.** I replay a new rating rule on 317 labelled cases. One change would have hidden records I wanted to see, so I didn't ship it.
- **Cheap model for volume, strong model for expensive mistakes.** Routine work runs on the DeepSeek API. Profile updates and heavy re-checks go through Claude.
- **Limits by default.** There are daily limits on model calls and spend, alerts, and a one-command rollback.

## What broke

In December the nightly backup failed because old database copies had filled 95% of the server disk. No data was lost. Now the backup checks free space first, I get an alert when space runs low, and only the three newest copies are kept.

## Where else this works

The same setup would fit supplier search, lead lists or support tickets: rules first, a model for what needs judgment, and a person who makes the decision.
