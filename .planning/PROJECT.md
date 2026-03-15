# AI Healthcare Chatbot (Capstone Demo MVP)

## What This Is

An AI-powered healthcare chatbot demo for a capstone presentation. Users interact with a conversational AI (Gemini Flash via LangChain) that provides structured health advice, collects health questionnaire data, and displays a simple health report dashboard. Built on Next.js frontend, NestJS backend, and FastAPI AI microservice.

## Core Value

The AI chatbot must deliver structured, coherent health responses in JSON format — if the chat doesn't work end-to-end (user sends message → AI responds with structured output → UI renders it), nothing else matters.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] User can sign up and log in with email/password (JWT auth)
- [ ] User can send health-related chat messages and receive AI responses
- [ ] AI responds with structured JSON (text answer + optional UI control commands)
- [ ] User can fill in a basic health questionnaire (symptoms, vitals, concerns)
- [ ] User can view a simple health report dashboard based on their data
- [ ] AI pipeline: LangChain + Gemini Flash with structured output enforcement
- [ ] Chat history is persisted per user session

### Out of Scope

- Admin page — demo MVP focuses on user experience, not operator tooling
- Full CI/CD pipeline — manual deployment is sufficient for demo
- Advanced monitoring (Datadog, ELK, LangSmith) — overkill for demo scope
- OAuth / social login — email/password is sufficient for demo
- Real-time streaming responses — polling or simple REST sufficient for MVP
- Mobile app / native clients — web only for demo
- Email verification / password reset — basic auth only for demo

## Context

- Capstone 2-team demo project — needs to look polished for presentation
- Architecture defined in `architecture_guide.md`: 3-service architecture (FE + BE + AI)
- AI flow: FE → NestJS (auth + user context) → FastAPI (LangChain + Gemini Flash) → back
- Key differentiator: structured JSON output from AI (`action_type`, `ui_components`) that the frontend parses to dynamically control UI state
- Team split: Frontend engineer, Backend engineer, AI engineer (roles defined in architecture guide)
- Stack is confirmed — no evaluation needed

## Constraints

- **Tech Stack**: Next.js + React (FE), NestJS + PostgreSQL (BE), FastAPI + LangChain + Gemini Flash (AI) — confirmed, non-negotiable
- **Scope**: Demo MVP only — capstone presentation quality, not production hardening
- **Timeline**: Capstone demo presentation deadline drives all prioritization
- **Database**: PostgreSQL for user data, health data, chat history
- **AI Model**: Gemini Flash API — key must be managed via environment variable

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| NestJS over Express | Structured, module-based — suits team-based development | — Pending |
| FastAPI as separate AI microservice | Decouples AI from backend — matches architecture guide | — Pending |
| Structured JSON output (not plain text) | Core differentiator — enables dynamic UI control from AI | — Pending |
| PostgreSQL over NoSQL | Relational data (users, health records, chat history) fits RDBMS | — Pending |
| JWT auth (no OAuth) | Simplest viable auth for demo scope | — Pending |

---
*Last updated: 2026-03-16 after initialization*
