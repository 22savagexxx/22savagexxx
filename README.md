### Backend developer · Python · Telegram platforms · LLM tooling

Writing backend software since 2022, in teams of 8–10 and solo from spec to
deploy. Most of that work lives in private client repositories, so this page
describes it and the pinned repositories show how I build.

#### What I have shipped

- **Telegram client platform on TDLib.** HTTP + WebSocket gateway, a session
  orchestrator with exclusive session ownership, idempotent commands.
  TypeScript monorepo on Postgres and Redis.
- **Game backend for a Telegram Mini App.** Billing, shop, quests, guilds,
  seasons, referrals, Telegram WebApp auth. FastAPI, Tortoise ORM, Celery,
  deployed to Kubernetes with autoscaling. Main contributor.
- **Affiliate platform.** Deals, finance, postbacks, statistics. Django/DRF,
  Celery, Postgres, in a team with code review, pre-commit and CI.
- **Multi-account userbot platform.** Scripted LLM dialogues, image OCR,
  voice transcription, per-account rate-limited queues, webhooks into n8n.
  Async Python on Telethon. Sole developer.
- **Prompt-tooling SaaS.** Django, Celery and OpenAI behind a Next.js front,
  with separate staging and production pipelines on GitHub Actions.
- **Internal tooling.** A task tracker with RBAC and a Telegram bot, an
  HTML-to-PDF service, a video-processing service, a code-execution sandbox.

#### Stack

| | |
|---|---|
| Languages | Python, TypeScript, C# |
| Backend | FastAPI, Django/DRF, aiogram 3, ASP.NET Core, asyncio, Celery, APScheduler |
| Telegram | Bot API, MTProto (Telethon, Pyrogram), TDLib, Mini Apps |
| Data | PostgreSQL, Redis, SQLite, S3/MinIO, SQLAlchemy 2, Tortoise ORM, Alembic |
| LLM | Tool-calling agents, MCP servers, RAG (FAISS, llama-index), OpenAI / Anthropic / OpenRouter APIs |
| Infra | Docker Compose, Kubernetes, nginx / Caddy / Traefik, GitHub Actions, Sentry |
| Frontend | Next.js, React, Tailwind — enough to ship my own admin panels |

#### Open source

- [**ad-agent**](https://github.com/22savagexxx/ad-agent) — an LLM agent for
  paid-acquisition campaigns where the model makes the judgement calls and a
  Thompson-sampling optimizer does the math. Ships as a web app and as an
  MCP server.
- [**claude-remote**](https://github.com/22savagexxx/claude-remote) — drive
  Claude Code from Telegram. Every tool call passes a policy check, shell
  commands wait for approval on your phone, credentials are off limits.
- [**telegram-ask-mcp**](https://github.com/22savagexxx/telegram-ask-mcp) —
  an MCP server that lets any agent message you on Telegram, ask a question
  with buttons and wait for the answer.
- [**vidlint**](https://github.com/22savagexxx/vidlint) — a linter for
  video files: checks a video against a platform's upload spec (Reels,
  Shorts, Telegram) and fixes what it can with the least re-encoding.
- [**vidlint-mcp**](https://github.com/22savagexxx/vidlint-mcp) — the same
  checks and fixes as MCP tools, plus a contact sheet so an agent can see
  the video it is working on.
