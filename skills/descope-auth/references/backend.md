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

## DO NOT

- DO NOT decode JWTs manually with `jsonwebtoken` or `PyJWT`
- DO NOT skip validation on "internal" endpoints
- DO NOT cache validation results for too long (tokens expire)
- DO NOT trust client-provided user data without server-side validation
