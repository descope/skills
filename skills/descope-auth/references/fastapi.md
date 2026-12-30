# FastAPI Integration

Use this for a FastAPI backend. FastAPI validates sessions, and the frontend signs users in. For a React frontend, do the FastAPI sections here and follow `react.md` for `AuthProvider`, the login page, and protected routes.

Full guide with React: https://docs.descope.com/getting-started/fastapi

## Install

```bash
pip install descope fastapi uvicorn
```

Set `DESCOPE_PROJECT_ID` in the environment of the API.

## 1. Add the Session Dependency

Use a dependency, not a decorator, so FastAPI reads the token and documents the endpoint as protected.

```python
# auth.py
import os
from typing import Optional

from descope import DescopeClient
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPAuthorizationCredentials, HTTPBearer

PROJECT_ID = os.environ["DESCOPE_PROJECT_ID"]
descope_client = DescopeClient(project_id=PROJECT_ID)

bearer = HTTPBearer(auto_error=False)


def require_session(
    credentials: Optional[HTTPAuthorizationCredentials] = Depends(bearer),
) -> dict:
    if credentials is None:
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Missing session token")
    try:
        return descope_client.validate_session(credentials.credentials, audience=PROJECT_ID)
    except Exception:
        # A wrong audience or a bad signature raises a PyJWT error, not AuthException.
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Invalid session token")


def require_role(role: str):
    def dependency(session: dict = Depends(require_session)) -> dict:
        if not descope_client.validate_roles(session, [role]):
            raise HTTPException(status.HTTP_403_FORBIDDEN, "Insufficient permissions")
        return session

    return dependency
```

Keep these functions as plain `def`. FastAPI then runs them in a worker thread while the SDK fetches signing keys. In `async def` code, use `DescopeClientAsync` and `await` the validation call instead.

For roles that belong to a tenant, use `validate_tenant_roles(session, tenant_id, [role])`.

### Check the `aud` claim

`audience` needs an `aud` claim in the session token. Newer projects put the project ID there through the default JWT Template. Projects without that template issue session tokens with no `aud`, and then this check rejects every signed-in user with a `401`.

Before you finish, check the `aud` claim of a real session token on the local machine. A session token is a live credential, so do not paste it into an online decoder, print it, or commit it. Ask the user to set it as the `TOKEN` environment variable, then run this command, which prints only the `aud` claim:

```bash
python3 -c "import base64, json, os; p = os.environ['TOKEN'].split('.')[1]; print(json.loads(base64.urlsafe_b64decode(p + '=' * (-len(p) % 4))).get('aud'))"
```

This check is for debugging only. App code must always validate tokens with the SDK.

If the command prints `None`, `aud` is missing. Tell the user to add `aud` with the project ID in a [JWT Template](https://docs.descope.com/management/token/jwt-templates), and keep `audience` in the code. Without `audience`, the API can also accept tokens that the project issued for other services, so leave it out only if the user accepts that risk.

## 2. Protect the Endpoints

```python
# main.py
from fastapi import Depends, FastAPI
from fastapi.middleware.cors import CORSMiddleware

from auth import require_role, require_session

app = FastAPI()

# Needed only when the frontend runs on a different origin.
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],
    allow_headers=["Authorization"],
    allow_methods=["GET", "POST"],
)


@app.get("/api/profile")
def profile(session: dict = Depends(require_session)):
    return {"userId": session["userId"]}


@app.get("/api/admin")
def admin(session: dict = Depends(require_role("admin"))):
    return {"ok": True}
```

Run it with `uvicorn main:app --reload --port 8000`.

To protect every endpoint in a router, use `APIRouter(dependencies=[Depends(require_session)])`.

## 3. Call the API from React

Send the session token in the `Authorization` header. Renew an expired token first, so an idle user does not get a `401`.

```jsx
import { getSessionToken, isSessionTokenExpired, refresh } from '@descope/react-sdk';

export async function apiFetch(path, options = {}) {
  const token = getSessionToken();
  if (token && isSessionTokenExpired(token)) await refresh().catch(() => {});
  return fetch(`http://localhost:8000${path}`, {
    ...options,
    headers: { ...options.headers, Authorization: `Bearer ${getSessionToken()}` },
  });
}
```

`getSessionToken()` returns an empty string when Descope manages the session token in an `HttpOnly` cookie. In that setup, read the token from the `DS` cookie in FastAPI instead.

## Verify

1. `curl -i http://localhost:8000/api/profile` returns `401`.
2. After sign-in, `apiFetch('/api/profile')` returns the user ID.
3. A signed-in user without the `admin` role gets `403` from `/api/admin`.

## DO NOT

- DO NOT decode tokens in app code with `PyJWT` or `python-jose`
- DO NOT remove `audience` to fix a `401`. Add the missing `aud` claim instead
- DO NOT catch only `AuthException` around `validate_session`, because a wrong audience or a bad signature then returns a `500`
- DO NOT put a role check inside that `try` block, because that turns a `403` into a `401`
- DO NOT set `allow_origins=["*"]` in production
