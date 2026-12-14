# News Automation Pipeline

An end-to-end automation system that runs several French-language news sites:
it watches sources, drafts articles with an LLM, checks them against editorial
rules, creates WordPress drafts, produces illustrations, and schedules
publication through Telegram bots — with a human approving the key steps.

## Features

- **Source monitoring and alerts**: RSS and web sources in Hebrew, English and French,
  cross-language duplicate detection, one-click triage from Telegram.
- **LLM-assisted drafting** with strict editorial rules, a pre-publication
  quality gate and a sentence-by-sentence traceability check.
- **Image pipeline**: library first, then free photos (Wikimedia/Wikipedia) with
  licence and credit checks, AI image as a last resort; automatic rejection of
  tiny photos, tight face crops, flags and overlay text.
- **Scheduling**: time slots, free-time entry, WordPress `future` posts, timezone-aware.
- **Safety by design**: allow-listed SSH commands for automation, locked and
  atomic file writes, daily caps, resilient retry queues.
- **Telegram bots** for alerts, publication, visuals and photo-library tagging.

## How it works

```mermaid
flowchart LR
  A[Sources: RSS / pages] --> B[Alert triage on Telegram]
  B --> C[LLM drafting]
  C --> D[Quality gate + traceability]
  D --> E[WordPress draft]
  E --> F[Image queue]
  F --> G[Visual + social captions]
  G --> H[Scheduling bot]
  H --> I[Publication]
```

## Tech stack

Python (Pillow, requests), Bash, JavaScript, PHP (WordPress plugins), n8n (Docker),
systemd/cron, Telegram Bot API, WordPress REST/WP-CLI, Meta Graph API,
Cloudflare, Wikimedia/Wikipedia/Wikidata APIs, Claude and OpenAI models.

## Screenshots

Anonymised screenshots are in the [`screenshots/`](screenshots/) folder.

## Private repository – demo on request

The source code of this project is kept in a **private repository**: it runs
production sites and contains operational details that cannot be made public.
A live walkthrough or a demo is available on request — contact me through my
GitHub profile.

## License

Copyright (c) 2026 Sabrina-Fullstack. **All rights reserved.**

No permission is granted to use, copy, modify, merge, publish, distribute,
sublicense or sell any part of this repository without prior written consent
from the copyright holder.
