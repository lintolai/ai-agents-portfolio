# Networking agent with a draft-only AI secretary

A Telegram agent that keeps a relationship graph over an encrypted contact database, and a secretary that drafts replies to personal chats — but never sends anything without the owner's approval.

Status: working and long debugged; ready for beta users (pricing not decided yet). Built to be transferable to other users from the start.

## Problem

Keeping in touch with a wide network means remembering who matters, through whom, for what, and when there is a good reason to write. Birthday reminders cover a tiny part of that. And replying to personal chats on time is hard on a busy day, but handing your messages to an AI that sends on its own is not acceptable.

## Architecture

```mermaid
flowchart LR
    V[Voice notes, text,<br/>.txt / .md files] --> T[Transcription]
    T --> A[Agent: structures notes<br/>into contact cards]
    A --> DB[(Encrypted contact DB<br/>nightly encrypted backup)]
    DB --> RM[Reminders with a reason<br/>to reach out]
    TG[Unanswered personal chats] --> S[Secretary: drafts in two styles]
    DB --> S
    S --> H{Owner approves?}
    H -->|yes| Q[Send queue<br/>timed, cancellable]
    H -->|no| X[Draft dropped]
```

## Key decisions

- **A relationship graph, not a contact list.** Each card holds who the person is valuable through and for what, touchpoints, and the significant people around them. Reminders go beyond birthdays — e.g. the anniversary of an important contact's spouse — and suggest when and with what reason to reach out.
- **Voice-first input.** Notes are dictated on the go; transcription costs almost nothing, and the agent structures them into cards. A .txt or .md file counts as one note.
- **The audit line is written by code, not by the model.** Under every answer the agent shows what actually changed in the database, regardless of what the model said. Truncated answers don't produce silent half-saves. Merge, delete and alias operations, plus photo history.
- **Draft-only secretary.** Built on Telegram's official Secretary Mode. At 21:00 it sends a digest of unanswered personal chats, tagged by who should reply and when (based on the 24-hour reply window). Drafts come in two styles — wrap up or keep going — in the chat's language, using the person's card. **Approval is the only path into the send queue.**
- **Sending like a human would.** Close people get the approved reply immediately; others around 09:57 their local time, with jitter. One queued message per chat, a cancel button, and stale drafts are cancelled automatically. Deleted and edited messages are kept with timestamps.
- **Cost control.** Batching (up to ~10 people at once), an index plus only the relevant cards once there are more than 15 contacts, an hourly prompt cache, short confirmations.

## Numbers

- Voice transcription: almost free.
- TODO (Yana): any numbers you're happy to publish — monthly cost of this agent, number of contacts or notes handled, how long it has been in daily use. None are in the source notes.

## What I'd do next

- Open it to beta users; the pricing is the open question.
- TODO (Yana): anything else you'd add.
