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
    authInfo = await descope.validateSession(token);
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

## Using a User's Third-Party Token (Connections)

When users connect an external service (Google Drive, Slack, HubSpot...) and your
backend calls it on their behalf, store the token in a Descope Connection and fetch
it with the **user's JWT**, not a Management Key. A fetch with the user's token runs
your policies and only returns that user's token. A Management Key skips policies
and can read any user's token.

Setup:

1. Create the Connection (e.g. `google-drive`) in Agentic Identity Hub → Connections,
   with the scopes your app needs.
2. Users connect once with their own session: `sdk.outbound.connect('google-drive', ...)`
   from the client SDK, or the connect action in a Flow.
3. Register your API as a Resource (Connect → Resources). It sits between the browser
   and the vault, so the third-party token never reaches the client.
4. Add a policy with the **Delegated access (token exchange)** grant type that targets
   the Connection. Without it the fetch is denied.

At request time, validate the user's JWT, then fetch with it:

```typescript
app.get('/drive/files', async (req, res) => {
  const userJwt = req.headers.authorization?.replace('Bearer ', '');
  if (!userJwt) return res.status(401).json({ error: 'Unauthorized' });

  let authInfo;
  try {
    authInfo = await descope.validateSession(userJwt);
  } catch {
    return res.status(401).json({ error: 'Unauthorized' });
  }

  const resp = await fetch('https://api.descope.com/v1/mgmt/outbound/app/user/token/latest', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      Authorization: `Bearer ${process.env.DESCOPE_PROJECT_ID}:${userJwt}`,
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

Use your custom domain instead of `api.descope.com` if the project has one. If
policies should target your API rather than the user's session, register the API as a
confidential Inbound App, exchange the user's JWT for a Resource token
(`grant_type=urn:ietf:params:oauth:grant-type:token-exchange` with `resource=<your API>`),
and fetch with that token instead. Inside an MCP server, the MCP SDKs do the fetch
for you (e.g. `extra.getOutboundToken('google-drive')` in `@descope/mcp-express`).

## DO NOT

- DO NOT use a Management Key to fetch a user's Connection token for a request that user made
- DO NOT decode JWTs manually with `jsonwebtoken` or `PyJWT`
- DO NOT skip validation on "internal" endpoints
- DO NOT cache validation results for too long (tokens expire)
- DO NOT trust client-provided user data without server-side validation
