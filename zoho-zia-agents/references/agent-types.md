# Agent Types & Selection

An agent's type is determined by combining two elements: a **knowledge base**
(your documents) and **tools** (API connections that let it act). That gives
four single-agent configurations, plus multi-agent as a fifth option.

## The four single-agent types

### 1. No tools, no knowledge base
**Use for:** general tasks — drafting, brainstorming, Q&A from the model's own
knowledge.

The advantage over a raw LLM is *consistency*: the agent keeps a defined role,
behavioral instructions, and guardrails across every session, and you get
performance observability.

**Examples:** email-drafting assistant, brainstorming tool that respects brand
guidelines, internal factual-lookup Q&A.

### 2. Knowledge base only
**Use for:** answering questions grounded in *your* business content.

The agent searches your documents before answering, so responses reflect your
specific information rather than general training data.

**Examples:** help-center support agent, customer product-FAQ assistant,
internal policy bot.

### 3. Tools only
**Use for:** operational tasks that require system actions, using general
reasoning without referencing proprietary documents.

**Examples:** lead scoring and assignment, support-ticket routing and status
updates.

### 4. Tools + knowledge base
**Use for:** when you need both business context *and* the ability to act on it.

The fullest configuration — the agent understands your processes, references
documentation, and executes actions.

**Examples:** sales assistant that updates deal records, support agent that
references guides while escalating, operations coordinator that triggers
workflows.

## Multi-agent workflows (the fifth option)

When a task spans multiple systems or decision types, split the work across
specialized agents coordinated by one orchestrator.

**Architecture — hierarchical:**
- **Master agent (orchestrator):** the *only* thing that talks to the user. It
  receives the request, decides what's needed, picks which sub-agents to engage,
  and synthesizes their outputs into one response.
- **Sub-agents (specialists):** each handles one narrow responsibility with its
  own tools, knowledge base, and permissions. Sub-agents never talk to the user
  directly and never talk to each other — everything flows through the master.

**Why it's worth the extra structure:**
- Tight permission scoping — each agent only accesses what it needs.
- Easier debugging — problems isolate to a specific sub-agent.
- Independent updates — changing one agent doesn't disturb others.
- Better security — a smaller access footprint per component.

**When to choose it:** cross-boundary workflows involving multiple systems or
distinct decision types. For a contained task within one system, stay
single-agent. Most teams start single and evolve into multi-agent as complexity
grows.

**Common use cases:** customer-support resolution (tickets, billing, refunds),
sales qualification + lead enrichment, travel booking (flights, policy checks,
validation, payment), account-health monitoring with consolidated reporting.

## Selection framework

Start from the agent's primary function:
- Conversational question-answering → lean toward a **knowledge base**.
- Operational actions → lean toward **tools**.
- Both → use **both**.
- Multiple systems + a coordinator → **multi-agent**.
