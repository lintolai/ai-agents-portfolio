# AI agents portfolio — Yana Melnikova

AI agents and multi-agent systems in production, built solo with AI coding agents (Claude Code, Cursor, DeepSeek).

This repository describes four projects. Each write-up covers the problem, the key decisions and the results. It holds no source code from the project repositories and no real data.

| Project | Status | In one line |
|---|---|---|
| [Dental-lab image-matching pipeline](03-dental-image-pipeline/) | Client project (US company), accepted | 349 images placed across a 116-page site, 146 good candidates in reserve, ≈ 30 h of manual work saved |
| [Multi-agent matching system](01-multi-agent-matching/) | In production | Collects records from 540+ sources, filters them in code, then rates them with an LLM against a profile — ~$0.001 per assessed record |
| [Networking agent with a draft-only AI secretary](02-networking-agent/) | Built multi-user from the start; open to beta testers | Relationship graph over an encrypted contact database; the secretary drafts replies, a human approves every send |
| [Course builder: plugin + MCP server](04-course-builder/) | Done; used on another course author's courses | Pulls course content from GetCourse and other sources and rebuilds it into a local system with a new structure and UI |

## How I work

```mermaid
flowchart LR
    A[Spec + acceptance criteria<br/>written by me] --> B[AI coding agents build<br/>Claude Code · Cursor · DeepSeek]
    B --> C[I verify against<br/>the acceptance criteria]
    C -->|fails| B
    C -->|passes| D[Ship]
```

- **The spec is the anchor.** I write the spec and the acceptance criteria; the agents build; I verify before anything ships. A written spec is what keeps agents from drifting off the goal over a long build.
- **Several agents, one workspace.** Claude, Cursor and DeepSeek work in one shared project folder with common rules, files and action logs, so one agent can hand work to another without losing context.
- **Code before models.** Wherever a rule can be written in code (filters, dedup, audit lines, send queues), it is code, not a prompt. The model gets only the part that needs judgment.
- **Humans approve anything irreversible.** Outgoing messages, final image choices and other actions that can't be undone go through a human approval step.

## Cost routing

Model and reasoning effort are chosen by task type and by the cost of an error:

- **Routine, high-volume work** (bulk extraction, rating thousands of records) runs on a cheap model via API.
- **Work where a mistake is expensive** (profile recalculation, heavy re-assessment, system management) goes to a strong model.

What that looks like in numbers, for the matching system: ~$0.001 per assessed record, a full re-score of 8.4k records for about $3–4, and a total run cost of about $25 a month including the server. Details in [01-multi-agent-matching](01-multi-agent-matching/).

## Contact

[linkedin.com/in/yaamelnikova](https://www.linkedin.com/in/yaamelnikova)
