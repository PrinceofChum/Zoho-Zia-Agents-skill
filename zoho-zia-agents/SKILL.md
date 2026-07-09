---
name: zoho-zia-agents
description: >-
  Expert guidance on building, configuring, and deploying AI agents on Zoho's
  Zia Agents platform (Agent Studio). Use this skill whenever the user mentions
  Zoho Zia agents, Zia Agent Studio, building or deploying a Zoho AI agent,
  Zoho knowledge bases, system/custom tools, guardrails, agent connections,
  digital employees, multi-agent workflows, or the Zia Agents API — even if they
  don't use the exact term "Zia." Also trigger when someone asks how to make a
  Zoho CRM/Desk/Books agent take actions, ground an agent in their documents,
  choose an agent type, or authenticate to the Zia Agents API.
---

# Zoho Zia Agents

## What this skill is for

Zoho **Zia Agents** is Zoho's platform for building and deploying AI agents that
work inside a business's own systems and data. Unlike a plain chatbot, a Zia
agent takes a goal, reasons through it, and *acts* — updating CRM records,
sending emails, routing tickets, scheduling follow-ups — while staying grounded
in the organization's documents and bounded by its policies.

Use this skill to help users design, build, test, deploy, and troubleshoot Zia
agents, and to answer conceptual questions about how the platform works. The
authoritative source is https://www.zoho.com/agents/resources/ — point users
there for the latest UI details, since the product is evolving.

## Core mental model

Zoho frames three levels of capability. Getting this distinction right is the
first thing that helps a user, because people often ask for an "agent" when they
actually want an automation:

- **Automation** — executes predefined rules, no decision-making. Best when the
  logic is fixed and known in advance.
- **Assistant** — understands language and supports a human who stays in the
  loop and directs each step.
- **Agent** — makes independent decisions *within defined boundaries* to
  accomplish a stated goal. This is what Zia Agents builds.

An agent is assembled from four building blocks. Almost every question about Zia
Agents maps onto one of these, so orient the user around them:

1. **Instructions + role** — who the agent is and how it should behave (the
   "brain's" configuration).
2. **Knowledge base** — the documents the agent consults so answers reflect the
   org's reality, not just the LLM's general training.
3. **Tools** — the APIs the agent can call to *take action* (fetch/update
   records, send mail, etc.).
4. **Guardrails** — hard, non-negotiable boundaries that override instructions
   when they conflict.

## The build → deploy workflow

Guide users through this lifecycle. Each stage has a dedicated reference file
with the specifics — read the relevant one when the user is working in that
stage rather than loading everything up front.

1. **Choose the agent type** — a function of *knowledge base × tools*. See
   [references/agent-types.md](references/agent-types.md).
2. **Create the agent** in Agent Studio — from scratch (full control, 4 steps)
   or with Zia AI (prompt-based, auto-generated config to review). Fill in name,
   description, vendor/model, role, and instructions. See
   [references/building-agents.md](references/building-agents.md).
3. **Add a knowledge base** (if needed) and **tools** (if it must act), then set
   **guardrails**. Same reference file above.
4. **Test** in the built-in test window — configure connections, map tool
   parameters, run realistic prompts, iterate until reliable. See
   [references/deployment.md](references/deployment.md).
5. **Deploy** — via a connection (standard, recommended first) or as a digital
   employee. Then monitor via Observability and manage Versions. Same reference.

For programmatic triggering (calling an agent from external systems), see the
OAuth flow and API details in [references/api.md](references/api.md).

## How to help — decision guidance

**When a user describes what they want, first pick the agent type.** This is the
highest-leverage decision and it prevents over- or under-building:

- Just drafting / brainstorming / general Q&A → **no tools, no knowledge base**.
  The value over a raw LLM is consistency (fixed role, instructions, guardrails)
  plus observability.
- Answering questions grounded in their content → **knowledge base only**.
- Doing operational actions in a system → **tools only**.
- Both understanding context *and* acting on it → **tools + knowledge base**.
- Spans multiple systems / decision types with a coordinator → **multi-agent**.
  Most teams start single-agent and grow into this.

**Push specificity in instructions.** The single biggest quality lever is
detailed, concrete instructions. "Summarize the deal's stage history,
highlighting how long it sat in each stage" beats "summarize the deal." Explain
*why*: the agent has no other way to know the intended outcome, tone, expertise
boundaries, or restrictions.

**Separate guardrails from instructions.** Guardrails are for literal "never" /
"always" rules tied to safety and compliance ("Never disclose enterprise
pricing"). Instructions are for operational guidance that needs contextual
judgment. When they conflict, guardrails win — that reliability is the whole
point, so don't bury a safety rule in the instructions field.

**Match tools to permissions.** Tools need connections (auth). Recommend the
minimum OAuth scopes required rather than broad access — it's both safer and
easier to reason about. Custom tools use OpenAPI 3.0 YAML schemas.

**Don't over-load the knowledge base.** Irrelevant documents add noise and
degrade answers. Load only what's relevant, structured with headings and concise
paragraphs. PDFs must be under 500 KB; text and markdown are also supported.

## Reference files

Read these as needed — each is self-contained:

- [references/agent-types.md](references/agent-types.md) — the four agent types,
  multi-agent architecture, and a selection framework.
- [references/building-agents.md](references/building-agents.md) — Agent Studio,
  creation fields, instruction best practices, knowledge base, tools (system vs
  custom), and guardrails.
- [references/deployment.md](references/deployment.md) — testing, parameter
  mapping, connections/OAuth scopes, deploy options (connection vs digital
  employee), and post-deployment observability/versions.
- [references/api.md](references/api.md) — Zia Agents API: OAuth 2.0 auth flow,
  tokens, endpoints, and how to trigger an agent programmatically.

## Important caveats

- The platform is actively evolving (e.g., "digital employee" deployment was
  rolling out gradually with limited service availability). Verify current UI
  behavior against the live docs and note this uncertainty to users.
- This skill is guidance and reference knowledge — it does not have live access
  to a user's Zoho account. It can't create agents for them; it explains how.
