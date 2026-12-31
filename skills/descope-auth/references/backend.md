# Backend Session Validation

Always validate sessions server-side. NEVER trust client-side auth alone.

## Node.js

Install the SDK:

```bash
npm install @descope/node-sdk
```

Validate session tokens:

```typescript
import DescopeClient from '@descope/node-sdk';

const descope = DescopeClient({ projectId: process.env.DESCOPE_PROJECT_ID });

async function validateRequest(req: Request) {
  const token = req.headers.get('Authorization')?.replace('Bearer ', '');
  if (!token) return null;
  
  try {
    const authInfo = await descope.validateSession(token);
    return authInfo; // Contains user info, permissions, etc.
  } catch {
    return null;
  }
}
```

### Checking roles and permissions (Node.js)

Roles and permissions are claims in the session token. Read them from the validated
session. No Management Key and no extra API call:

```typescript
import express from 'express';

const app = express();

app.delete('/records/:id', async (req, res) => {
  const token = req.headers.authorization?.replace('Bearer ', '');
  if (!token) return res.status(401).json({ error: 'Unauthorized' });

  let authInfo;
  try {
    authInfo = await descope.validateSession(token, {
      audience: process.env.DESCOPE_PROJECT_ID,
    });
  } catch {
    return res.status(401).json({ error: 'Unauthorized' });
  }

  // Project-level roles. For tenant roles use validateTenantRoles(authInfo, tenantId, [...]).
  if (!descope.validateRoles(authInfo, ['admin'])) {
    return res.status(403).json({ error: 'Forbidden' });
  }

  // ...delete the record
  return res.status(204).end();
});
```

## Using a User's Third-Party Token (Connections)

When users connect an external service (Google Drive, Slack, HubSpot...) and your
backend calls it on their behalf, store the token in a Descope
[Connection](https://docs.descope.com/agentic-identity-hub/core-components/connections) and fetch
it with the **user's access token**, not a Management Key. A fetch with the user's
token runs your [policies](https://docs.descope.com/agentic-identity-hub/policies) and only returns that user's token. A Management Key skips
policies and can read any user's token.

The fetch accepts a token the user **consented** to: an
[Inbound App](https://docs.descope.com/identity-federation/inbound-apps) access token from
the authorization code flow (or device / CIBA), or the access token an MCP server
received. A session token from a Descope Flow login and a token from a token exchange
carry no consent, so the fetch rejects them. No `outbound.token.fetch` scope is needed:
policies and the Resource-to-Connection scope mapping decide what comes back.

When the Descope MCP Server is connected, do steps 1 to 4 through it instead of
sending the user to the Console. Get the user's approval before each change:

| Step | Tool | Operation |
|---|---|---|
| 1. Connection | `connect_write` | `CreateOutboundAppByTemplate` or `CreateOutboundApp` |
| 2. Resource | `connect_write` | `CreateResource`, with the scope mapping in `connectionsScopes` |
| 3. Inbound App | `connect_write` | `CreateThirdPartyApp` |
| 4. Existing policies | `access_control_read` | `SearchPolicyRules` and `LoadPolicyRuleSettings` |
| 4. New policies | `access_control_write` | `CreatePolicyRule`, once for each rule |

Call `list_operations` with the `operationId` to get the parameters. Never ask the user
to paste the provider's client secret into the chat. Have them enter it in the Console.

Setup:

1. [Create the Connection](https://docs.descope.com/agentic-identity-hub/core-components/connections/create-connections) (e.g. `google-drive`) in Agentic Identity Hub → Connections,
   with the scopes your app needs.
2. Register your API as a [Resource](https://docs.descope.com/resources) (Connect → Resources), and map its scopes to the
   Connection's scopes. The API sits between the browser and the vault, so the
   third-party token never reaches the client.
3. [Create an Inbound App](https://docs.descope.com/identity-federation/inbound-apps/creating-inbound-apps) for your frontend. The user signs in through it with the
   authorization code flow and PKCE, requesting your API as the `resource`, and
   consents once. The resulting access token has your API in `aud`.
4. Allow both requests with [policies](https://docs.descope.com/agentic-identity-hub/policies). **Check the
   existing rules first.** Creating a project's first rule sets its Default rule to
   **Block All**, which denies every app and agent request that no rule allows. If the
   project has no rules yet, warn the user and agree on rules for their existing apps
   and agents before you create one. Then add two Allow rules:
   - **User access (user consent)** for your API's Resource and its scopes, so the user
     can sign in through the Inbound App.
   - A **Connection** rule for your Connection and its scopes, so your API can connect the
     user and fetch the token. In the Console, choose the Connection as the target.

   `CreatePolicyRule` takes these values. The Connection rule needs
   `fetch_outbound_token`. An `exchange_token` rule (token exchange) doesn't cover it, and
   both the connect and fetch calls return `403` with `E113301`.

   | Field | User access rule | Connection rule |
   |---|---|---|
   | `ruleFamily` | `resource_access` | `outbound_access` |
   | `actionKinds` | `["user_access"]` | `["fetch_outbound_token"]` |
   | `effect` | `permit` | `permit` |
   | `enabled` | `true` | `true` |
   | `principalType` | `client` | `client` |
   | `principalSelector` | `["<Inbound App ID>"]` | `["<Inbound App ID>"]` |
   | `resourceTargets` | `[{"type": "api", "ids": ["<Resource ID>"]}]` | `[{"type": "outbound_app", "ids": ["google-drive"]}]` |
   | `grants` | `[{"scopes": ["<Resource scope>"]}]` | `[{"scopes": ["<Connection scope>"]}]` |

   The Inbound App ID starts with `TPA`. It is not the client ID.
5. Let each user connect the service once. The user has an Inbound App access token, not
   a client SDK session, so don't call `sdk.outbound.connect` here. Your backend
   [requests the connect URL](https://docs.descope.com/agentic-identity-hub/core-components/connections/storing-connections)
   with that access token, and the frontend sends the user to it.

The connect route validates the access token for your API's audience, then returns the URL:

```typescript
const API_AUDIENCE = process.env.API_RESOURCE_URL!; // your Resource's identifier

app.post('/drive/connect', async (req, res) => {
  const accessToken = req.headers.authorization?.replace('Bearer ', '');
  if (!accessToken) return res.status(401).json({ error: 'Unauthorized' });

  try {
    await descope.validateSession(accessToken, { audience: API_AUDIENCE });
  } catch {
    return res.status(401).json({ error: 'Unauthorized' });
  }

  const resp = await fetch('https://api.descope.com/v1/mgmt/outbound/app/connect', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      Authorization: `Bearer ${process.env.DESCOPE_PROJECT_ID}:${accessToken}`,
    },
    body: JSON.stringify({
      appId: 'google-drive',
      options: { redirectUrl: process.env.CONNECT_REDIRECT_URL }, // a fixed page in your app
    }),
  });
  if (!resp.ok) return res.status(502).json({ error: 'Could not start the connection' });
  const { url } = await resp.json();
  return res.json({ url }); // frontend: window.location.assign(url)
});
```

At request time, validate the access token for your API's audience, then
[fetch the Connection token](https://docs.descope.com/agentic-identity-hub/core-components/connections/fetching-connection-tokens) with it:

```typescript
app.get('/drive/files', async (req, res) => {
  const accessToken = req.headers.authorization?.replace('Bearer ', '');
  if (!accessToken) return res.status(401).json({ error: 'Unauthorized' });

  let authInfo;
  try {
    authInfo = await descope.validateSession(accessToken, { audience: API_AUDIENCE });
  } catch {
    return res.status(401).json({ error: 'Unauthorized' });
  }

  const resp = await fetch('https://api.descope.com/v1/mgmt/outbound/app/user/token/latest', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      Authorization: `Bearer ${process.env.DESCOPE_PROJECT_ID}:${accessToken}`,
    },
    body: JSON.stringify({ appId: 'google-drive', userId: authInfo.token.sub }),
  });
  if (!resp.ok) return res.status(403).json({ error: 'Google Drive not connected or not allowed' });
  const { token } = await resp.json();

  const files = await fetch('https://www.googleapis.com/drive/v3/files', {
    headers: { Authorization: `Bearer ${token.accessToken}` },
  });
  return res.json(await files.json()); // return results, never the Google token
});
```

Use your custom domain instead of `api.descope.com` if the project has one. Inside an
MCP server, the MCP SDKs do the fetch for you (e.g. `extra.getOutboundToken('google-drive')`
in `@descope/mcp-express`).

## Python

Install the SDK:

```bash
pip install descope
```

Validate session tokens:

```python
from descope import DescopeClient
import os

descope = DescopeClient(project_id=os.environ["DESCOPE_PROJECT_ID"])

def validate_session(token: str):
    try:
        jwt_response = descope.validate_session(token)
        return jwt_response  # Contains user info
    except Exception:
        return None
```

## DO NOT

- DO NOT decode JWTs manually with `jsonwebtoken` or `PyJWT`
- DO NOT skip validation on "internal" endpoints
- DO NOT cache validation results for too long (tokens expire)
- DO NOT trust client-provided user data without server-side validation
- DO NOT use a Management Key to fetch a user's Connection token for a request that user made
