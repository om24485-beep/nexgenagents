# NexGenAgents

> Build production AI agents in minutes — connect any cloud or local LLM, orchestrate multi-agent systems, ship code that runs anywhere.

[![Next.js](https://img.shields.io/badge/Next.js-15-black)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-blue)](https://www.typescriptlang.org)
[![Supabase](https://img.shields.io/badge/Supabase-RLS-green)](https://supabase.com)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

NexGenAgents is a SaaS platform for visually composing AI agents and exporting them as standalone, production-ready Node projects. No vendor lock-in, no glue code.

## Features

- **No-code agent builder** — wizard with templates (support, research, code review, data extraction, API automation).
- **14+ LLM providers** — OpenAI, Anthropic, Google, Mistral, DeepSeek, Groq, Together, OpenRouter, Ollama, LM Studio, llama.cpp, vLLM, TGI, plus any OpenAI-compatible endpoint.
- **Tool registry** — built-in HTTP, web search, calculator, fetch URL, time. Define your own with a JSON Schema.
- **Multi-agent orchestration** — sequential, parallel + reduce, router, and supervisor patterns out of the box.
- **Test playground** — every LLM call, tool invocation, latency, and token count is logged and inspectable.
- **Production harness** — retries, timeouts, fallback providers, max-step caps.
- **One-click export** — download a self-contained Node project (Dockerfile + README included). Deploy to any VPS, ECS, k8s, Lambda, or run on mobile via Termux + Ollama.
- **Encryption at rest** — provider API keys are encrypted with AES-256-GCM. Supabase RLS isolates every user's resources.

## Quick start

### 1. Prerequisites

- Node 20+
- A Supabase project ([free tier works](https://supabase.com))
- At least one LLM API key (any provider) **or** a local Ollama install

### 2. Install

```bash
git clone <this-repo> nexgenagents
cd nexgenagents
npm install
cp .env.example .env  # fill in Supabase + a 32-byte APP_ENCRYPTION_KEY
```

Generate an encryption key:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
```

### 3. Database

Paste `supabase/schema.sql` into the SQL editor of your Supabase project (or run `supabase db push` with the Supabase CLI). It creates tables, RLS policies, and a profile auto-create trigger.

### 4. Run

```bash
npm run dev    # http://localhost:3000
```

Sign up, add a provider on `/llm-providers`, create your first agent on `/agents/new`.

#### Dev login bypass

For local development, set `DEV_AUTH_BYPASS=true` in `.env.local`. The login page shows a **"Sign in as dev admin"** button that seeds and signs you in as `admin@nexgenagents.local` / `abc123` with email pre-confirmed. The bypass route returns 404 unless the env flag is set — never enable in production.

## Deployment

### Vercel

Push the repo and connect to Vercel. Add env vars from `.env.example`. Done.

### Docker

```bash
docker build -t nexgenagents .
docker run --env-file .env -p 3000:3000 nexgenagents
```

### Docker Compose (with bundled Ollama)

```bash
docker compose up
# UI:    http://localhost:3000
# Ollama: http://localhost:11434
```

## How agents work

1. **Provider** — credentials + base URL + model list. Stored encrypted, scoped to the user.
2. **Tools** — built-in or user-defined HTTP. Each tool has a JSON Schema describing its parameters.
3. **Agent** — system prompt + provider + model + sampling params + tool list + harness (timeout/retries/fallback).
4. **Run** — invoked via `/api/agents/[id]/run`. Streams NDJSON events: `llm_request`, `tool_call`, `tool_result`, `llm_response`, `error`, `final`. Persisted to `runs` + `run_events`.

## Multi-agent patterns

| Pattern | Behavior |
| --- | --- |
| **Sequential** | A → B → C, each consumes the previous output. |
| **Parallel + reduce** | Fan out the input to N agents in parallel, merge with a reducer agent. |
| **Router** | A classifier agent picks the right specialist for the input. |
| **Supervisor** | A coordinator delegates iteratively to specialists and synthesizes the final answer. |

## Exporting agents

Click the download icon on any agent. You get a zip with:

```
my-agent/
├── package.json
├── tsconfig.json
├── Dockerfile
├── .env.example
├── README.md
├── agent.config.json     # the entire agent definition
└── src/
    ├── index.ts          # CLI entry
    ├── server.ts         # HTTP /chat endpoint
    ├── runtime.ts        # core runner
    ├── gateway.ts        # multi-provider LLM gateway
    └── tools.ts          # tool implementations
```

Run anywhere Node 20 runs — including mobile via [Termux](https://termux.dev) on Android. For mobile inference, point the provider at a local Ollama server (or run Ollama directly under Termux).

## Architecture

```
┌────────────────────┐    ┌──────────────────────┐
│  Next.js 15 App    │    │  Supabase Postgres   │
│  (App Router)      │    │  + Auth + RLS        │
│                    │◄──►│                      │
│  /(marketing)      │    │  agents · tools      │
│  /(auth)           │    │  llm_providers       │
│  /(app)            │    │  agent_systems       │
│  /api              │    │  runs · run_events   │
└─────────┬──────────┘    └──────────────────────┘
          │
          │ Vercel AI SDK
          ▼
┌─────────────────────────────────────────────────┐
│  LLM Gateway                                    │
│  OpenAI · Anthropic · Google · Mistral · Groq   │
│  DeepSeek · Together · OpenRouter               │
│  Ollama · LM Studio · llama.cpp · vLLM · TGI    │
└─────────────────────────────────────────────────┘
```

## Project layout

See [`docs/architecture.md`](docs/architecture.md) for a deeper dive.

```
src/
├── app/                  # Next.js App Router
│   ├── (marketing)/      # landing page
│   ├── (auth)/           # login, signup
│   ├── (app)/            # authed app surfaces
│   └── api/              # REST + streaming endpoints
├── components/           # UI + builder + landing
├── lib/
│   ├── llm/              # provider catalog + gateway
│   ├── tools/            # built-in + user-tool registry
│   ├── runtime/          # single + multi-agent runners
│   ├── supabase/         # SSR / browser clients
│   ├── crypto.ts         # AES-256-GCM for API keys
│   └── utils.ts
├── server/
│   └── export.ts         # zip builder for downloads
└── middleware.ts         # auth gate
```

## Roadmap

- [ ] Hosted production endpoints with API keys + rate limits
- [ ] Team workspaces, roles, audit log
- [ ] Vector store + RAG tool
- [ ] MCP tool import
- [ ] Visual graph editor for multi-agent flows
- [ ] Stripe billing
- [ ] Embeddable chat widget
- [ ] Cron-scheduled agent runs

## License

MIT
