# Dental-lab image-matching pipeline with human review

An agent pipeline that picked the best image for every slot of a 116-page dental-lab website, with a human finding candidates and checking the result. Client project (US company), 2026; accepted.

## Problem

The site's catalog had 53 product pages and 31 service pages, and every slot needed a realistic, clinically correct image. The hard parts:

- in some categories the products look nearly identical;
- some product types had no illustrations at all, or only low-quality, watermarked or wrong ones;
- the candidate set included AI-generated images, which had to be accounted for.

Doing this by hand takes about 5 minutes per image on average and up to ~1.5 hours in the hardest cases.

## Architecture

```mermaid
flowchart LR
    H1[Human: finds candidate images] --> P[(Shared candidate pool)]
    P --> S[Agents score each candidate<br/>realism + clinical fit]
    S --> D[Dedup across the whole site]
    D --> M[Pick / swap the best image per slot]
    M --> H2[Human review]
    H2 -->|reject| M
    H2 -->|accept| OUT[349 images placed<br/>146 kept in reserve]
```

## Key decisions

- **One shared candidate pool for the whole site,** so an image is never used twice and the best candidate can move to the slot where it fits best.
- **Score on two axes:** realism and clinical fit — a good-looking image of the wrong product is a failure.
- **Semi-manual orchestration.** A human finds candidates and feeds them to the agents, then checks the result. Agents do the scoring, dedup and placement; the human owns the final call.
- **Automate the judgement, not the search.** Automating the candidate search was the obvious next step and I had the design for it, but for a single ~350-image project the build and debugging would have cost more time than sourcing by hand and letting the agents do the scoring and selection. So I automated the judgement, not the search.

## Numbers

| | |
|---|---|
| Site size | 116 pages (53 product + 31 service in the catalog) |
| Images placed, one per slot | 349 |
| — main product shots | 90 |
| — material-matrix thumbnails | 131 |
| — service shots | 59 |
| — hub tiles | 69 |
| Good candidates kept in reserve | 146 |
| Manual effort saved | ≈ 30 hours (349 images × ~5 min, plus hard cases) |

The work was accepted; the company launched the site on its own, so there are no conversion metrics.

## What I'd do next

- For a repeat project at larger volume: automated candidate search on the same scoring pipeline.
