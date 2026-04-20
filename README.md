# NightAI_public# NightAI

www.getnightai.com

> **The AI voice assistant that books appointments 24/7 — while your staff sleeps.**

[![Node.js](https://img.shields.io/badge/node-%3E%3D20-brightgreen.svg)](https://nodejs.org)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Production Ready](https://img.shields.io/badge/status-production%20ready-success.svg)](https://getnightai.com)

---

## The Problem

Appointment-based businesses face a critical gap after hours. Customers call, text, or email but reach a voicemail box. Staff are overwhelmed during peak times. Existing scheduling tools demand clunky forms and rigid interfaces — they don't understand natural language requests from a person on the phone.

The result: **lost revenue, frustrated customers, and missed growth.**

Until recently, solving this at scale was impossible. New LLM technology now makes a genuinely intelligent AI front desk viable for the first time — one that listens, understands context, checks real availability, and completes bookings in seconds.

---

## What NightAI Does

NightAI is a **production-grade voice and SMS automation system** for appointment-based businesses. It answers every inbound call with a conversational AI agent, books appointments in real time, sends confirmations, and automates the entire client lifecycle — 24/7, without human intervention.

The AI understands natural speech, navigates schedules intelligently, and escalates to humans only when needed. It works for dental offices, medical spas, HVAC contractors, salons, veterinary clinics, auto shops, and any business that takes appointments.

**Result:** Businesses capture 100% of inbound calls, reduce scheduling admin to zero, and free staff to focus on service delivery.

---

## Core Capabilities

### Voice Intelligence
- **Conversational AI agent** powered by Retell AI + OpenAI (gpt-4o-mini)
- **Natural language booking** — no keypads, no forms, just human-like conversation
- **Live schedule awareness** — checks real availability, prevents double-bookings at the database level
- **Smart fallback** — transfers to your team seamlessly when needed, or uses lead capture as backup

### Automation
- **SMS booking & status** — customers text `BOOK`, `CANCEL`, `STATUS` and get instant replies
- **24-hour reminders** — automatic SMS reminders the day before each appointment (BullMQ queue)
- **Google Calendar sync** — reads your real schedule, auto-adds Zoom links
- **Confirmation .ics files** — emailed immediately after booking
- **Lead discovery** — captures and enriches leads for future follow-up

### Platform
- **Multi-tenant SaaS** — every business has isolated data, config, and phone number
- **Clerk authentication** — secure, passwordless sign-up and login
- **Stripe billing** — automated subscription management
- **Mobile apps** — iOS and Android via Capacitor (coming soon)
- **RAG knowledge base** — custom AI trained on your business docs (service menus, policies, FAQs)
- **Dashboard** — configure agents, view transcripts, manage bookings and billing

---

## Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Runtime** | Node.js 20 | Fast, async I/O |
| **Framework** | Express 4 | REST API server |
| **Voice AI** | Retell AI + OpenAI | Conversational phone agent |
| **Phone & SMS** | Twilio | Inbound/outbound voice + text |
| **Database** | PostgreSQL 16 | Multi-tenant data storage |
| **Job Queue** | Redis + BullMQ | 24h reminders, lead enrichment |
| **Calendar** | Google Calendar API | Schedule sync, Zoom integration |
| **Auth** | Clerk | Passwordless sign-up + JWT |
| **Payments** | Stripe | Subscription billing |
| **Email** | SendGrid + Resend | Confirmations, reminders, campaigns |
| **Logging** | Winston + Sentry | Structured logs, error monitoring |
| **Containerization** | Docker + Docker Compose | Local dev + Railway production |
| **Testing** | Jest + Supertest + nock | Unit, integration, E2E |

---

## Architecture

```
Twilio (inbound call)
    ↓
Retell AI (conversational agent)
    ↓
OpenAI (gpt-4o-mini language model)
    ↓
Express API (custom functions)
    ↓
PostgreSQL (bookings, schedule, tenants)
Redis + BullMQ (reminders, lead enrichment)
Google Calendar (live availability check)
```

Each business is a separate `businesses` row in PostgreSQL. All timestamps stored as UTC; displayed in local timezone. Sensitive fields (API keys, Twilio tokens) encrypted via AES-256-GCM.

---

## Quick Start (Developers)

### Prerequisites
- Node.js 20+
- Docker Desktop (PostgreSQL + Redis)
- Twilio account with a phone number
- [ngrok](https://ngrok.com) (expose localhost to Twilio webhooks)

### 1. Clone and install
```bash
git clone https://github.com/yourusername/nightai.git
cd nightai
npm install
```

### 2. Set up environment
```bash
cp .env.example .env
# Edit .env with Twilio credentials, PostgreSQL URL, Redis URL
```

### 3. Start services
```bash
docker-compose up -d
```

### 4. Run migrations
```bash
npm run db:migrate
```

### 5. Start dev server
```bash
npm run dev
# Starts on http://localhost:3000
```

### 6. Expose to Twilio (ngrok)
```bash
ngrok http 3000
# Copy https://xxxx.ngrok.io URL
# Paste into Twilio Console:
# - Voice webhook: https://xxxx.ngrok.io/retell/custom-function
# - SMS webhook: https://xxxx.ngrok.io/sms/incoming
```

For full setup and API docs, see [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

---

## Deployment

### Railway (recommended)
```bash
npm install -g @railway/cli
railway link
railway up
```

Configuration: [`nixpacks.toml`](nixpacks.toml) auto-configures Node.js, PostgreSQL, Redis.

### Docker
```bash
docker-compose --file docker-compose.prod.yml up --build
```

### Environment Variables
See [`.env.example`](.env.example). Key variables:

| Variable | Required | Description |
|---|---|---|
| `TWILIO_ACCOUNT_SID` | ✅ | Twilio Account SID |
| `TWILIO_AUTH_TOKEN` | ✅ | Twilio Auth Token |
| `TWILIO_PHONE_NUMBER` | ✅ | Your Twilio number (E.164 format) |
| `DATABASE_URL` | ✅ | PostgreSQL connection string |
| `REDIS_URL` | ✅ | Redis connection string |
| `OPENAI_API_KEY` | ✅ | OpenAI API key (gpt-4o-mini) |
| `CLERK_SECRET_KEY` | ✅ | Clerk.com secret key |
| `STRIPE_SECRET_KEY` | ✅ | Stripe secret key |
| `OFFICE_TIMEZONE` | — | Scheduling timezone (default: `America/New_York`) |
| `ENCRYPTION_KEY` | ✅ | 32-byte hex AES-256 key for field encryption |
| `NODE_ENV` | — | `development` / `production` / `test` |

---

## Security

- **AES-256-GCM encryption** for sensitive fields (API keys, Twilio tokens, business secrets)
- **Twilio signature validation** on every webhook request
- **Clerk JWT authentication** for dashboard access
- **Parameterized SQL queries** — no string interpolation, zero SQL injection risk
- **PII redaction** in logs — phone numbers, names, emails never logged plaintext
- **Rate limiting** (Redis-backed) — prevents abuse
- **Sentry error monitoring** — real-time alerts for production issues

**Compliance note:** Not HIPAA-certified (no BAA with OpenAI). Azure OpenAI integration planned for healthcare verticals.

Full details: [`docs/SECURITY.md`](docs/SECURITY.md).

---

## Testing

```bash
# All tests
npm test

# Unit tests only
npm run test:unit

# With coverage
npm run test:coverage

# Pentest script
npm run pentest
```

Uses Jest, Supertest, and nock to mock external APIs.

---

## Documentation

| File | Contents |
|---|---|
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | System design, data flow, deployment diagrams |
| [`docs/SECURITY.md`](docs/SECURITY.md) | Security controls, audit checklist, compliance notes |
| [`docs/COSTS.md`](docs/COSTS.md) | Twilio + infrastructure cost breakdown by volume |
| [`docs/PITFALLS.md`](docs/PITFALLS.md) | Known failure modes and prevention strategies |
| [`docs/LEARNING_PATH.md`](docs/LEARNING_PATH.md) | Feature roadmap and skill progression |
| [`docs/SCALING_PLAYBOOK.md`](docs/SCALING_PLAYBOOK.md) | Multi-tenant scaling, Redis optimization |
| [`docs/ONBOARDING.md`](docs/ONBOARDING.md) | Customer onboarding flow |
| [`docs/PRICING_MODEL.md`](docs/PRICING_MODEL.md) | Pricing strategy and justification |

---

## Sales & Go-to-Market

- **Invite-only onboarding** — dedicated setup for each business
- **Pricing:** ~$4K setup + $499/mo per business
- **ROI guarantee:** Most customers recover costs in 2–3 months

Sales materials: [`sales/`](sales/) directory contains pitches, email templates, demo scripts, and ROI calculator.

---

## Vision

In three years, NightAI is the **infrastructure for business automation** — not just booking, but the complete client lifecycle:

- Appointment scheduling and management
- Billing and invoicing
- Reminders and follow-up sequences
- Performance analytics and reporting
- Patient/client portals

Every appointment-based business, from solo practitioners to enterprise health systems, runs critical automation on NightAI.

---

## Contributing

This is a closed-source commercial product. External contributions are not accepted.

For bugs or feature requests: [contact@getnightai.com](mailto:contact@getnightai.com)

---

## License

MIT — see [LICENSE](LICENSE) for details.

---

## Contact

- **Email:** [getnightai@gmail.com](mailto:getnightai@gmail.com)
