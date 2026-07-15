# TravelLeads AI — AI-Powered Lead Generation Platform for Travel & MICE Businesses

TravelLeads AI is a multi-agent lead generation and CRM platform built for travel agencies, MICE
companies, corporate travel management companies (TMCs), tour operators, destination management
companies (DMCs), and hospitality businesses. It discovers public buying signals for travel-related
services, enriches and scores the resulting leads with Claude, and manages them through a full
CRM/pipeline workflow.

> **Compliance note:** the platform only uses officially supported APIs (Google Places, Apollo.io,
> a configurable web-search provider) and publicly accessible sources such as company websites,
> press releases, job boards, and government tender portals. It does **not** scrape LinkedIn,
> Instagram, Facebook, or any platform whose terms of service prohibit automated collection. See
> [`docs/COMPLIANCE.md`](docs/COMPLIANCE.md).

## Monorepo layout

```
travel-leadgen-platform/
├── backend/         # Node.js + Express + Prisma API, AI agents, job queue
├── frontend/        # Next.js 14 (App Router) + TypeScript + Tailwind dashboard
├── docs/            # Architecture, installation, deployment, compliance docs
├── scripts/         # Seed & testing scripts
├── sample-data/     # Example leads / companies for local development
└── docker-compose.yml
```

## Core capabilities

- **10 cooperating AI agents** (Search, Intent Detection, Lead Enrichment, Company Research,
  Contact Discovery, Lead Scoring, Duplicate Detection, Outreach Email, CRM Management, Analytics)
  orchestrated through a shared pipeline (`backend/src/agents/orchestrator.ts`).
- **Natural-language search** — "Find software companies in Dubai planning conferences" is parsed
  into structured filters, run across configured sources, enriched, scored, and returned as
  ranked leads.
- **Lead scoring & AI summaries** — every lead gets a 0–100 buying-intent score, a confidence
  score, and a plain-English AI explanation of why it matched.
- **CRM & pipeline** — Kanban pipeline, notes, tasks, team collaboration, notifications.
- **AI-generated outreach** — cold emails and WhatsApp drafts personalized to the lead and the
  detected intent signal.
- **Exports** — CSV / Excel export of any filtered lead view.
- **Role-based access, rate limiting, audit trail, GDPR-aware data handling.**

## Quick start

```bash
cp .env.example .env        # fill in the keys you have — everything degrades gracefully
docker compose up --build   # starts postgres, redis, backend, frontend
```

Then open http://localhost:3000.

See [`docs/INSTALLATION.md`](docs/INSTALLATION.md) for a from-scratch (non-Docker) setup and
[`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md) for deploying to Railway (backend/db) + Vercel (frontend).

## Tech stack

| Layer | Choice |
|---|---|
| Frontend | Next.js 14, React 18, TypeScript, Tailwind CSS |
| Backend | Node.js, Express, Prisma ORM |
| Database | PostgreSQL |
| Cache / queue | Redis (BullMQ) |
| AI | Anthropic Claude API (primary), OpenAI API (optional fallback) |
| Auth | Auth.js (NextAuth) with role-based access control |
| Deployment | Docker, Vercel (frontend), Railway (backend + Postgres + Redis) |

## Status of this scaffold

This repository is a **complete, runnable architecture** with working implementations of every
agent, the API surface, the database schema, and the dashboard shell. A handful of source
integrations (e.g. a specific news API, a specific job-board API) are stubbed behind a common
`Source` interface with a clear TODO and mock response, so you can plug in the specific vendor
your team has contracts with without restructuring anything. Search for `TODO(source)` to find
these.
