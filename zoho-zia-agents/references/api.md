# Zia Agents API

The API lets external systems, custom functions, and applications **trigger an
agent programmatically**. It uses **Zoho OAuth 2.0**, so authentication is set up
before any API calls.

## Credentials you need

- **Client ID & Client Secret** — from the Zoho API Console.
- **Grant token** — generated using the agent's OAuth scope; valid ~10 minutes.
- **Refresh token** — permanent; used to mint new access tokens.
- **Access token** — temporary; valid ~1 hour.

## OAuth token workflow

1. **Find the agent's OAuth scope** — on the agent's **Integrate** tab.
2. **Create a Self Client** at `api-console.zoho.com` to get the Client ID and
   Client Secret.
3. **Generate a grant token** via the API Console's "Generate Code" tab (using
   the agent scope).
4. **Exchange the grant token for a refresh token:**
   ```
   POST https://accounts.zoho.com/oauth/v2/token
     ?code=<grant_token>
     &client_id=<client_id>
     &client_secret=<client_secret>
     &grant_type=authorization_code
   ```
5. **Mint access tokens on demand** with the refresh token (same endpoint):
   ```
   POST https://accounts.zoho.com/oauth/v2/token
     ?refresh_token=<refresh_token>
     &client_id=<client_id>
     &client_secret=<client_secret>
     &grant_type=refresh_token
   ```

**Token base URL:** `https://accounts.zoho.com/oauth/v2/token`

> Data-center note: `accounts.zoho.com` is the US endpoint. Accounts hosted in
> other regions use the matching domain (e.g. `.eu`, `.in`, `.com.au`,
> `.jp`). Match the endpoint to the account's data center.

## Calling the agent

Once you have an access token, send it in the `Authorization` header as
`Zoho-oauthtoken <access_token>` on requests to the agent endpoint. For the exact
request formats, headers, and parameters, consult the **Agent API Reference** in
the developer documentation:
https://www.zoho.com/agents/resources/help/developer-documentation/api-reference.html

## Practical tips

- Access tokens are short-lived — cache the refresh token securely and generate
  a fresh access token when the current one nears expiry, rather than requesting
  one per call.
- The grant token expires in ~10 minutes, so complete step 4 promptly after
  generating it.
- Scope the grant token to only what the agent needs.
