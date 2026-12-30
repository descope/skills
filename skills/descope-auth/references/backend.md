# Backend Session Validation

For Express, use `express.md`. For FastAPI, use `fastapi.md`.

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
    const authInfo = await descope.validateSession(token, {
      audience: process.env.DESCOPE_PROJECT_ID,
    });
    return authInfo; // Contains user info, permissions, etc.
  } catch {
    return null;
  }
}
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
        jwt_response = descope.validate_session(
            token, audience=os.environ["DESCOPE_PROJECT_ID"]
        )
        return jwt_response  # Contains user info
    except Exception:
        return None
```

## Check the `aud` Claim

`audience` needs an `aud` claim in the session token. Newer projects put the project ID there through the default JWT Template. Projects without that template issue session tokens with no `aud`, and then this check rejects every signed-in user with a `401`.

Before you finish, check the `aud` claim of a real session token on the local machine. A session token is a live credential, so do not paste it into an online decoder, print it, or commit it. Ask the user to set it as the `TOKEN` environment variable, then run this command, which prints only the `aud` claim. For Python, use the command in [fastapi.md](fastapi.md).

```bash
node -e "console.log(JSON.parse(Buffer.from(process.env.TOKEN.split('.')[1], 'base64url')).aud)"
```

This check is for debugging only. App code must always validate tokens with the SDK.

If the command prints `undefined`, `aud` is missing. Tell the user to add `aud` with the project ID in a [JWT Template](https://docs.descope.com/management/token/jwt-templates), and keep `audience` in the code. Without `audience`, the API can also accept tokens that the project issued for other services, so leave it out only if the user accepts that risk.

## DO NOT

- DO NOT remove `audience` to fix a `401`. Add the missing `aud` claim instead
- DO NOT decode JWTs in app code with `jsonwebtoken` or `PyJWT`
- DO NOT skip validation on "internal" endpoints
- DO NOT cache validation results for too long (tokens expire)
- DO NOT trust client-provided user data without server-side validation
