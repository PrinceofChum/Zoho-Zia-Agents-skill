# Testing, Connections & Deployment

## Testing an agent

Before going live, use the test window on the agent details page to validate how
the agent responds. Goal: iterate on prompts, parameters, and instructions until
outputs are consistently reliable — that reliability is your signal it's ready.

**Parameter value sources** (how a tool parameter gets its value):
1. **Model** — the agent infers the value from instructions and context.
2. **On-Trigger** — the value is passed in dynamically at deployment time.
3. **Constant** — a fixed value defined up front for parameters that never
   change.

**Testing steps:**
1. Open the agent details page → **Test Agent**.
2. Configure the necessary service **connections** (see below).
3. In the **Tools Param Mapping** panel, map each tool parameter to its source.
4. Enter test values for any On-Trigger parameters via **Edit Parameters**.
5. Submit a test prompt aligned with your configured tools.
6. Inspect the response for accuracy.
7. **Clear Chat** to reset and try alternative scenarios.
8. Refine instructions, parameter mapping, or prompts and repeat.

## Connections (authentication)

A connection is how you give a tool permission to access a specific service.
Each connection combines three things: the **target service**, the **OAuth
scopes** (what it's allowed to do), and the **credentials** for API calls. A tool
only works when its connection's service and scopes match what the tool needs.

**Where to create them (all produce the same connection type — only timing
differs):**
1. **Settings > Connections** — the main hub, for pre-configuration and
   troubleshooting.
2. **Custom-tool testing** — select an existing connection, auto-generate one,
   or create on demand.
3. **Agent configuration** — during testing or deployment.

**Connection categories on the Connections page:**
- **My Connections** — created by you/an admin; green status = active.
- **Shared Connections** — available org-wide.
- **System Connections** — platform-level.

Services split into **Default Services** (built-in Zoho products — e.g. Zoho
CRM, Books, Bookings, Payroll, Voice, Bigin) and **Custom Services** (your own
non-Zoho integrations).

**Creation process:** Settings > Connections → pick the service (Default or
Custom) → provide details incl. a descriptive name → set the "Use Credentials of
Login User" toggle → select the OAuth scopes → complete authorization via the
Deluge consent prompt.

**Scope strategy:** scopes control what a connection may do. Use the *Required
Scopes* info button during tool testing to find exactly what's needed, and grant
the minimum. Examples for CRM: `ZohoCRM.modules.ALL` for broad module access,
`ZohoCRM.send_mail.all.CREATE` for sending mail.

## Deploying

From the **Deploy** dropdown:

### 1. Deploy using connection (standard — recommended first)
- Review the parameter mapping.
- Associate the required service connections (CRM, Desk, or other dependencies).
- Set connections up beforehand via **Manage Connections** on the agent details
  page or in Settings.
- Faster and more adjustable — the best choice for a first deployment.

### 2. Deploy as a digital employee
- The agent operates as its own *user* within Zoho products.
- Define its name, email, and role; authorize access and configure permissions
  for its operational needs.
- Note: was rolling out gradually with potentially limited service availability
  — verify current availability.

## After deployment

The agent details page shows deployment status. Manage it with:
- **Observability tab** — monitor performance.
- **Versions tab** — every configuration change creates a new version, so you
  can track what changed and roll back if needed.
