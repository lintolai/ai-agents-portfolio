# Course builder: plugin + MCP server

Pulls course content out of GetCourse (a hosted course platform) and reworks it into a far more convenient local system with a new architecture and UI. Done, and packaged as a plugin, plus an MCP server.

## Problem

Course content locked inside a hosted platform is awkward to use: TODO (Yana) — describe the concrete pain in one or two sentences (navigation, search, offline access, reuse?).

## Architecture

```mermaid
flowchart LR
    G[GetCourse<br/>course content] --> I[Import]
    I --> L[Local course system<br/>new architecture + UI]
    L --> PL[Packaged as a plugin]
    L --> MCP[MCP server<br/>gives AI agents access]
```

> TODO (Yana): check this diagram. The source notes only say "pulls from GetCourse → local system, plugin + MCP server". In particular: what the MCP server exposes, and which host the plugin is for.

## Key decisions

- **Local first:** the content is moved into a local system instead of being worked around inside the platform.
- **Packaged for reuse:** shipped as a plugin, plus an MCP server, so it can be installed and used by AI agents rather than run as a one-off script.
- TODO (Yana): any other decisions worth showing.

## Numbers

- TODO (Yana): who used it and at what scale (number of courses, lessons, users). Not in the source notes.

## What I'd do next

- TODO (Yana).
