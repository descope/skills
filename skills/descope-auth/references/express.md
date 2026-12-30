# Express Integration

Use this for an Express app that serves its own pages. If Express is only an API for a separate frontend, follow that frontend's reference for sign-in, then use sections 1, 3, 4, and 5 here.

Full guide: https://docs.descope.com/getting-started/express

## Install

```bash
npm install @descope/node-sdk express cookie-parser
```

`@descope/node-sdk` needs Node.js 20.19 or later on the 20 line, or 22.12 or later. The examples are ES modules, so set `"type": "module"` in `package.json`.

## 1. Create the Client

```js
// descope.js
import DescopeClient from '@descope/node-sdk';

export const projectId = process.env.DESCOPE_PROJECT_ID;
export const descopeClient = DescopeClient({ projectId });
```

`DescopeClient` is the default export. There is no named `Descope` export. With `require`, use `const DescopeClient = require('@descope/node-sdk')`.

## 2. Add the Login Page

`sessionTokenViaCookie` stores the session token in the `DS` cookie, so the browser sends it to Express with every request. Replace the `x.x.x` placeholders with the current versions from npm.

```html
<!-- public/login.html -->
<!DOCTYPE html>
<html>
  <head>
    <script src="https://descopecdn.com/npm/@descope/web-component@x.x.x/dist/index.js"></script>
    <script src="https://descopecdn.com/npm/@descope/web-js-sdk@x.x.x/dist/index.umd.js"></script>
  </head>
  <body>
    <div id="login"></div>

    <script>
      const projectId = '<project-id>';
      const sdk = Descope({ projectId, persistTokens: true, sessionTokenViaCookie: true });

      // Allow only paths inside this app. Anything else is an open redirect.
      function safeNext(value) {
        try {
          const url = new URL(value || '/', window.location.origin);
          if (url.origin === window.location.origin && !url.pathname.startsWith('//')) {
            return url.pathname + url.search + url.hash;
          }
        } catch {}
        return '/';
      }
      const next = safeNext(new URLSearchParams(window.location.search).get('next'));

      function showFlow() {
        const flow = document.createElement('descope-wc');
        flow.setAttribute('project-id', projectId);
        flow.setAttribute('flow-id', 'sign-up-or-in');
        flow.addEventListener('success', async () => {
          await sdk.refresh(); // Writes the DS cookie
          window.location.assign(next);
        });
        flow.addEventListener('error', (e) => console.error(e.detail));
        document.getElementById('login').append(flow);
      }

      // A returning user can have an expired session token and a valid refresh token.
      // Renew first, and show the flow only if Express does not accept the session.
      async function start() {
        const resp = await sdk.refresh();
        if (resp.ok && (await fetch('/api/profile')).ok) return window.location.assign(next);
        showFlow();
      }
      start().catch(showFlow);
    </script>
  </body>
</html>
```

## 3. Add the Session Middleware

```js
// auth.js
import DescopeClient from '@descope/node-sdk';
import { descopeClient, projectId } from './descope.js';

export async function requireSession(req, res, next) {
  const bearer = req.headers.authorization?.replace(/^Bearer /, '');
  const sessionToken = req.cookies[DescopeClient.SessionTokenCookieName] ?? bearer;
  // The DSR cookie exists only when Descope manages refresh tokens in cookies.
  const refreshToken = req.cookies[DescopeClient.RefreshTokenCookieName];

  let authInfo;
  try {
    authInfo = await descopeClient.validateAndRefreshSession(sessionToken, refreshToken, {
      audience: projectId,
    });
  } catch {
    return unauthorized(req, res);
  }

  // A refresh returns new cookies for the browser.
  if (authInfo.cookies?.length) res.append('Set-Cookie', authInfo.cookies);
  req.auth = authInfo;
  next();
}

function unauthorized(req, res) {
  // Browser page loads go to the login page. API clients, including curl, get a 401.
  if (req.method === 'GET' && req.accepts(['json', 'html']) === 'html') {
    return res.redirect(`/login?next=${encodeURIComponent(req.originalUrl)}`);
  }
  res.status(401).json({ error: 'Unauthorized' });
}

// Use after requireSession. A valid session without the role gets a 403.
export function requireRole(role) {
  return (req, res, next) => {
    if (descopeClient.validateRoles(req.auth, [role])) return next();
    res.status(403).json({ error: 'Forbidden' });
  };
}
```

For roles that belong to a tenant, use `validateTenantRoles(req.auth, tenantId, [role])`.

### Check the `aud` claim

`audience` needs an `aud` claim in the session token. Newer projects put the project ID there through the default JWT Template. Projects without that template issue session tokens with no `aud`, and then this check rejects every signed-in user with a `401`.

Before you finish, check the `aud` claim of a real session token on the local machine. A session token is a live credential, so do not paste it into an online decoder, print it, or commit it. Ask the user to set it as the `TOKEN` environment variable, then run this command, which prints only the `aud` claim:

```bash
node -e "console.log(JSON.parse(Buffer.from(process.env.TOKEN.split('.')[1], 'base64url')).aud)"
```

This check is for debugging only. App code must always validate tokens with the SDK.

If the command prints `undefined`, `aud` is missing. Tell the user to add `aud` with the project ID in a [JWT Template](https://docs.descope.com/management/token/jwt-templates), and keep `audience` in the code. Without `audience`, the API can also accept tokens that the project issued for other services, so leave it out only if the user accepts that risk.

## 4. Protect the Routes

```js
// server.js
import express from 'express';
import cookieParser from 'cookie-parser';
import { requireRole, requireSession } from './auth.js';

const app = express();
app.use(cookieParser());

app.get('/login', (req, res) => res.sendFile('login.html', { root: 'public' }));

app.get('/', requireSession, (req, res) => {
  res.sendFile('home.html', { root: 'public' });
});

app.get('/api/profile', requireSession, (req, res) => {
  res.json({ userId: req.auth.token.sub });
});

app.get('/api/admin', requireSession, requireRole('admin'), (req, res) => {
  res.json({ ok: true });
});

app.listen(3000, () => console.log('Listening on http://localhost:3000'));
```

Do not serve `public` with `express.static`, because that makes the protected pages public.

## 5. Renew the Session and Sign Out

Load the web SDK on every signed-in page. `autoRefresh` renews the session token before it expires.

```html
<!-- public/home.html -->
<script src="https://descopecdn.com/npm/@descope/web-js-sdk@x.x.x/dist/index.umd.js"></script>
<button id="logout">Sign out</button>
<script>
  const sdk = Descope({
    projectId: '<project-id>',
    persistTokens: true,
    sessionTokenViaCookie: true,
    autoRefresh: true,
  });
  sdk.refresh(); // Starts automatic renewal

  document.getElementById('logout').addEventListener('click', async () => {
    await sdk.logout();
    window.location.assign('/login');
  });
</script>
```

## Verify

1. `curl -i http://localhost:3000/api/profile` returns `401`.
2. Opening `/` in a browser goes to `/login?next=%2F` and shows the flow.
3. After sign-in, the browser returns to `/`, and `/api/profile` returns the user ID.

Safari does not store the `Secure` `DS` cookie from `http://localhost`. Test in another browser or use HTTPS.

## DO NOT

- DO NOT import `{ Descope }` from `@descope/node-sdk`
- DO NOT remove `audience` to fix a `401`. Add the missing `aud` claim instead
- DO NOT run role checks inside the `try` block that returns `401`, because a missing role must return `403`
- DO NOT build login forms or password storage in Express. The flow handles the login methods
