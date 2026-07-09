# Building Agents

## Agent Studio

Agent Studio is the primary creation interface, reachable from the left sidebar
throughout the product. Two creation pathways, producing identical end results
(a fully configured agent in the Agents tab, ready to test and deploy):

- **Create From Scratch** — full control via a four-step structured process.
  Recommended when you want to understand what each component does.
- **Create with Zia AI** — describe the agent's purpose in a prompt; the system
  generates initial config (suggested instructions, tools, knowledge base).
  Faster when you're unsure of the structure, but review carefully before
  finalizing. Everything it generates is editable before you commit.

## The four creation steps

### Step 1 — Basic information
- **Agent name** — specific, searchable, reflects the function.
- **Agent description** — brief statement of purpose for org clarity.
- **Vendor configuration** — **ZKS** (Zoho-managed, e.g. OpenAI) or **BYOK**
  (bring your own API key, e.g. Claude). Choose based on capability, cost, and
  data-handling requirements.
- **Model selection** — pick the specific model based on task complexity and
  latency needs.
- **Role** — a concise statement of the agent's primary function.
- **Instructions** — detailed behavioral guidelines: what it should do, how it
  should behave, its expertise, and its restrictions. This field matters most.

### Step 2 — Knowledge base
Select the business documents that should ground responses (product guides,
FAQs, policies). Skip if the agent doesn't need grounding. See the Knowledge
base section below.

### Step 3 — Tools
Add **System Tools** (pre-built, organized by service) and/or **Custom Tools**
(your APIs) so the agent can act. Skip if the agent only needs to talk. See the
Tools section below.

### Step 4 — Guardrails / additional settings
Configure built-in guardrails and custom Do's / Don'ts. See the Guardrails
section below. Then create.

After creation, use **Test Agent** to evaluate responses in real time and adjust
instructions, knowledge, or tools before deploying.

## Writing good instructions

The single biggest quality lever. Guidance:
- **Be specific and detailed.** Longer, concrete instructions with clear
  expertise boundaries outperform terse ones. The agent has no other channel to
  learn the intended tone, scope, and restrictions.
- **Define precise outcomes.** "Summarize the deal's stage history, highlighting
  duration in each stage" beats "summarize the deal."
- **State restrictions explicitly**, but reserve true "never/always" safety
  rules for guardrails (see below).
- **Test with realistic scenarios** before deploying.

## Knowledge base

Grounds answers in the org's content via retrieval — when a user asks, the
system searches the knowledge base first and answers from the most relevant
material, rather than relying on the model's general knowledge alone.

**Supported formats:** PDFs (**under 500 KB**), text files, markdown. Content
performs best when structured with headings, concise paragraphs, and specific
information rather than long unformatted blocks.

**Four ways to add content:**
1. **Desktop upload** — pick files from your device.
2. **Zoho WorkDrive** — cloud storage, with configurable sync frequency.
3. **Zoho Learn** — pull articles from your learning hub, scheduled updates.
4. **Web scraping** — extract from URLs with configurable crawl depth and page
   limits.

**Management:** card or list views; search by name/owner (yours, shared, or
org-wide); sort by name/date/size; filter by type/date/creator. A file can be
deleted only when it's not associated with an active agent version.

**Don't over-load it** — irrelevant documents add noise. Load only what's
relevant to the agent's job.

## Tools

Tools are the action layer: "without tools, your agent is just answering
questions; with tools, it can take real action." Each tool wraps an API call —
a **method** (GET fetch / POST create / PUT update / DELETE remove) plus an
**endpoint** (e.g. `GET /crm/v8/Leads/{record_id}`).

### System tools
Pre-built and organized by service (CRM, Desk, Campaigns, Books). Ready to use
without configuration — browse the available APIs (name, description, method,
path) and select the ones the agent needs.

### Custom tools
For APIs not covered by system tools (specific endpoints or third-party
services). Built from **OpenAPI 3.0 YAML** schemas. Creation flow:
1. Create a **Tool Group** with a name and description.
2. Upload the YAML schema file(s) defining the APIs.
3. **Validate** the schema so the platform can parse the tools.
4. **Test** with real service connections and parameters.
5. Mark tested tools **Ready** to activate them.

**Best practices:** group related tools by workflow; grant minimal required
permissions rather than broad access; name groups and tools descriptively; test
against sample data before publishing; re-test when the underlying API changes.

## Guardrails

Hard boundaries that **override instructions** when the two conflict — that
priority is deliberate, so safety mechanisms stay reliable.

**Built-in (on by default):**
- **Fairness & Bias** — detects and adjusts responses that could reflect
  prejudicial treatment of groups or perspectives.
- **Toxicity check** — blocks harmful, offensive, or hostile language
  (profanity, hate speech).

**Custom guardrails** — org-specific, in two lists:
- **Do's** — behaviors the agent should always follow (e.g. "Include the ticket
  ID when referencing a case"; "Confirm before modifying records").
- **Don'ts** — hard lines it must never cross (e.g. "Never share employee
  contact details externally"; "Never give legal or medical advice").

**Best practices:**
- Be concrete. "Be professional" isn't enforceable; "Never disclose pricing for
  enterprise plans" is.
- Use guardrails for literal never/always compliance-and-safety rules; use
  instructions for guidance that needs contextual interpretation.
