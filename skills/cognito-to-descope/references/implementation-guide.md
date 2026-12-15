# AWS Cognito → Descope: Implementation Guide

Comprehensive technical reference for migrating apps from AWS Cognito to Descope.
Covers AWS Amplify v5/v6, React, Next.js, Node.js/Express, Python/Flask, and infrastructure patterns.

> **See also:** `flows-widgets-console.md` in this directory — Cognito→Descope terminology map, Flows/Widgets/SSO Setup Suite overview, Lambda trigger → Flow step mapping, and the Console-vs-code decision guide. Read it before migrating any auth UI, MFA enrollment, user management pages, or SSO configuration.

---

## Contents

**Architecture & Flow**
- [How auth is structured differently](#how-auth-is-structured-differently)
- [OIDC compatibility path](#oidc-compatibility-path)
- [Token differences](#token-differences)
- [Session management](#session-management)

**Common Gotchas**
- [Passwords cannot be exported from Cognito](#passwords-cannot-be-exported-from-cognito)
- [FORCE_CHANGE_PASSWORD users](#force_change_password-users)
- [cognito:groups → roles claim (and use the SDK helper)](#cognitogroups--roles-claim-and-use-the-sdk-helper)
- [cognito:username → sub](#cognitousername--sub)
- [User claims differ — email and name not in Descope JWT by default](#user-claims-differ)
- [Custom attributes need schema pre-creation](#custom-attributes-need-schema-pre-creation)
- [Amplify v5 vs v6 APIs differ significantly](#amplify-v5-vs-v6-apis-differ-significantly)
- [App Client secret requires SECRET_HASH for JIT migration](#app-client-secret-requires-secret_hash-for-jit-migration)
- [Hosted UI redirect flows need explicit handling](#hosted-ui-redirect-flows)
- [Identity Pools are not replaced by Descope](#identity-pools-are-not-replaced-by-descope)
- [API Gateway Cognito authorizer must be swapped explicitly](#api-gateway-cognito-authorizer-must-be-swapped)
- [Session refresh after profile changes](#session-refresh-after-profile-changes)
- [Logout requires two steps](#logout-requires-two-steps)
- [Dual-validation during cutover](#dual-validation-during-cutover)

**Feature Mapping: Cognito → Descope**
- [Social login / federated identity](#social-login--federated-identity)
- [RBAC: Cognito User Groups → Descope Roles](#rbac-cognito-user-groups--descope-roles)
- [Multi-tenancy](#multi-tenancy)
- [Lambda Triggers → Flows and Connectors](#lambda-triggers--flows-and-connectors)
- [MFA enrollment](#mfa-enrollment)
- [User migration](#user-migration)
- [M2M: client credentials → Descope Access Keys](#m2m-client-credentials--descope-access-keys)
- [Testing checklist](#testing-checklist)

**Framework Sections**
- [React / Amplify v5](#react--amplify-v5)
- [React / Amplify v6](#react--amplify-v6)
- [amazon-cognito-identity-js (low-level)](#amazon-cognito-identity-js)
- [Next.js standalone](#nextjs-standalone)
- [Next.js: Migration Bug Catalog](#nextjs-migration-bug-catalog)
- [Next.js + Express API server](#nextjs--express-api-server)
- [NextAuth.js + Cognito](#nextauthjs--cognito)
- [Node.js / Express backend](#nodejs--express-backend)
- [Python / Flask backend](#python--flask-backend)

**Infrastructure**
- [User migration commands and JIT setup](#user-migration-commands-and-jit-setup)
- [AWS API Gateway authorizer swap](#aws-api-gateway-authorizer-swap)
- [Cognito Identity Pools](#cognito-identity-pools)
- [Hosted UI and federation paths](#hosted-ui-and-federation-paths)
- [M2M: Access Keys](#m2m-access-keys)

**Reference**
- [Environment variables](#environment-variables)
- [Migration checklist](#migration-checklist)
- [Useful links](#useful-links)

---

## General Insights

**— Architecture & Flow —**

### How auth is structured differently

Cognito's auth model depends on which pattern the app uses:

- **Amplify + custom UI** (`Auth.signIn()`, `Auth.signUp()`): The Amplify SDK manages the auth ceremony client-side, issuing an ID token and access token stored in localStorage or memory. The backend validates tokens against Cognito's JWKS. No server-side OAuth callback routes required.
- **Cognito Hosted UI** (OAuth PKCE redirect): The browser redirects to Cognito's hosted page. Cognito returns an authorization code. Amplify exchanges it for tokens automatically — there are no explicit `/callback` routes to write — but the app depends on the redirect flow.

Descope supports both approaches:

- **Embedded (recommended for most migrations)**: Use the `<Descope>` component to run the auth ceremony inside your app. You can use Descope-built Flows as the UI, or build your own custom UI using the Descope SDK while Flows handle the logic underneath. Token storage depends on the SDK: the React SDK keeps the session token in localStorage by default (set `sessionTokenViaCookie` on `AuthProvider` to use the `DS` cookie) and puts the refresh token in the `DSR` cookie only when Project Settings → Session Management is set to "Manage in cookies"; the Next.js SDK uses the `DS` (session) and `DSR` (refresh) cookies. No redirect, no code exchange, no server-side callback route.
- **Hosted page + Federated Apps (redirect path)**: Use Descope's hosted authentication page. Your app redirects users to Descope's hosted domain, which runs the Flow there, and redirects back with an authorization code — the same model as Cognito Hosted UI. This path is configured via Federated Applications in the Descope Console and suits cases where you need a fully hosted experience or are acting as an OIDC Authorization Server for external clients.

Every Cognito→Descope migration:
- Removes `Amplify.configure({ Auth: {...} })` and all Amplify auth imports
- Adds `<AuthProvider projectId="...">` at the app root
- Replaces sign-in UI (`<Authenticator>`, custom `Auth.signIn` forms) with `<Descope flowId="sign-up-or-in" />`
- Replaces backend JWT validation (`aws-jwt-verify`, `cognitojwt`) with `descopeClient.validateSession()`

**Exception**: If you want to preserve an existing OIDC redirect flow, Descope exposes standard OIDC endpoints. See [OIDC compatibility path](#oidc-compatibility-path) below.

### OIDC compatibility path

Descope exposes standard [OIDC endpoints](https://docs.descope.com/getting-started/oidc-endpoints):

| Endpoint | URL |
|---|---|
| Authorization | `https://api.descope.com/oauth2/v1/authorize` |
| Token | `https://api.descope.com/oauth2/v1/token` |
| UserInfo | `https://api.descope.com/oauth2/v1/userinfo` |
| JWKS | `https://api.descope.com/v2/keys/<projectId>` |
| End Session | `https://api.descope.com/oauth2/v1/logout` |
| Revocation | `https://api.descope.com/oauth2/v1/revoke` |

Apps that use Cognito Hosted UI with PKCE can swap the Authorization Server to Descope and keep most redirect-based OIDC client code intact. Claim shape differences (`cognito:username` vs `sub`, `cognito:groups` vs `roles`) still require code updates. It's a viable incremental path: swap the IdP first, then refactor to Descope-native SDKs.

### Token differences

- **Cognito**: Two tokens per session — an **ID token** (identity: `sub`, `email`, `cognito:username`, `cognito:groups`, custom attributes) and an **access token** (authorization: scopes, client). JWKS at `https://cognito-idp.{region}.amazonaws.com/{userPoolId}/.well-known/jwks.json`. Issuer: `https://cognito-idp.{region}.amazonaws.com/{userPoolId}`.
- **Descope**: One **session token** (JWT) plus a **refresh token** (localStorage by default in the React SDK; the `DSR` cookie with the Next.js SDK or in "Manage in cookies" mode). JWKS at `https://api.descope.com/v2/keys/{projectId}`. **Issuer: never hardcode it.** Decode a real Descope session token from your project and copy its `iss`. Its form depends on the project's JWT settings: the bare project ID (`<projectId>`) by default in some projects, or a URL such as `https://api.descope.com/<projectId>` when an OIDC-style JWT Template such as **AWS API Gateway** is applied. Either way it ends with the project ID (also on a custom domain). Use that exact value when configuring any JWT authorizer or `iss` validation.

Key claim differences:

| Claim | Cognito | Descope |
|---|---|---|
| User ID | `sub` (UUID) | `sub` (new Descope UUID — different value) |
| Username | `cognito:username` | Not present; use `sub` |
| Groups/roles | `cognito:groups` (array) | `roles` array (embedded by default) |
| Permissions | Not a first-class concept | `permissions` array (embedded by default) |
| Email | `email` | Not in JWT by default — add via [JWT Templates](https://docs.descope.com/management/token/jwt-templates) |
| Email verified | `email_verified` | Not in JWT by default; available on user object as `verifiedEmail` |
| Tenant ID | Not a first-class concept | `dct` (active tenant ID), `tenants` (per-tenant roles/permissions object) |
| Issuer | `https://cognito-idp.{region}.amazonaws.com/{poolId}` | Copy `iss` from a real token: the bare `{projectId}`, or a URL ending in it such as `https://api.descope.com/{projectId}`, depending on the JWT Template |
| Audience | App Client ID | Not set by default; configure via JWT Templates if needed |

### Session management

- **Amplify v5**: `Auth.currentAuthenticatedUser()` for current user, `Auth.currentSession()` for tokens, `Hub.listen('auth', callback)` for auth events.
- **Amplify v6**: `getCurrentUser()` and `fetchAuthSession()`, imported directly from `aws-amplify/auth` rather than the top-level `aws-amplify` package (Amplify v6 split its API into subpath imports so bundlers can strip unused modules from the final build).
- **Descope React SDK**: `useSession()` provides `isAuthenticated`, `isSessionLoading`, `sessionToken` (the session JWT) and `claims` (its decoded claims). `useUser()` provides user attributes. Tokens auto-refresh transparently. No event listener setup needed.

---

**— Common Gotchas —**

### Passwords cannot be exported from Cognito

**AWS Cognito does not expose user password hashes.** This is a hard technical limitation. It means:
- Full migration always results in users needing to reset their password or switch to passwordless on first sign-in.
- JIT (Just-In-Time) migration is the preferred path when preserving the password sign-in experience is required.

### FORCE_CHANGE_PASSWORD users

Cognito users with `UserStatus: FORCE_CHANGE_PASSWORD` have never completed their initial sign-in after admin creation. With JIT migration, Cognito doesn't reject their temporary password: it answers with HTTP 200 and a `NEW_PASSWORD_REQUIRED` challenge instead of tokens, so the Flow needs its own branch for that response (see [User migration commands and JIT setup](#user-migration-commands-and-jit-setup)). With a bulk import and no JIT, mark them with a `mustResetPassword` custom attribute set to `true` and route them through a password-set or magic-link step in your Descope Flow on first sign-in.

**Before running the migration**, create the `mustResetPassword` custom attribute (Boolean) in Descope — either via the Console (Users page → Custom Attributes tab), or via the Management API. The migration tool doesn't set it, so add a post-import step that sets it to `true` for each `FORCE_CHANGE_PASSWORD` user: list them with `aws cognito-idp list-users --user-pool-id <id> --filter 'cognito:user_status = "FORCE_CHANGE_PASSWORD"'` and update each user's custom attribute with the management SDK (for example `management.user.updateCustomAttribute(loginId, 'mustResetPassword', true)`; confirm the signature via the Descope MCP). Once a user completes the reset step, set the attribute to `false` with the Update User (custom attribute) flow action. A Scriptlet can't update a user; it only writes flow context.

### `cognito:groups` → `roles` claim (and use the SDK helper)

Cognito embeds group membership as a `cognito:groups` array directly in the JWT. Code like `token['cognito:groups'].includes('admin')` is common.

Descope surfaces roles in the JWT `roles` array. How you check them depends on context:

**Backend** — after `validateSession()`, use the SDK helper rather than reading the array directly. This is the authoritative server-side check:

```js
// Before (Cognito — backend)
const groups = decoded['cognito:groups'] || [];
if (groups.includes('admin')) { ... }

// After (Descope — backend)
const authInfo = await descopeClient.validateSession(token);
const isAdmin = descopeClient.validateRoles(authInfo, ['admin']);
// Tenant-scoped roles (multi-tenant apps):
const isTenantAdmin = descopeClient.validateTenantRoles(authInfo, tenantId, ['admin']);
```

**Frontend** — read from the session hook. Do not use this as an authorization gate; it is display-only:

```js
// After (Descope — frontend, React)
const { claims } = useSession();
if (claims?.roles?.includes('admin')) { /* show admin UI */ }
```

### `cognito:username` → `sub`

Cognito's `cognito:username` is a username string. Descope has no username concept in the JWT — the user identifier is `sub` (a new Descope UUID). Replace all `token['cognito:username']` reads with `token.sub`. If `cognito:username` or Cognito `sub` was used as a database foreign key, a DB remapping script is needed after migration.

### User claims differ

Descope's default session JWT contains `sub`, `amr`, `drn`, `tenants`, `roles`, and `permissions`. It does **not** include `email`, `name`, or `picture` unless added via [JWT Templates](https://docs.descope.com/management/token/jwt-templates). Configure a JWT Template before cutover — without it, all profile claim reads return `undefined` silently.

### Custom attributes need schema pre-creation

Cognito custom attributes (`custom:department`, `custom:role`, etc.) migrate to Descope custom attributes. Descope requires the attribute schema to be defined **before** importing users with those attributes — otherwise the batch import will silently drop those fields. The Descope migration tool auto-creates schema only for `custom:*` attributes (names keep the `custom:` prefix). It also stores each user's Cognito `sub` and `Username` in custom attributes named `sub` and `username`, which it does **not** create: add `sub` and `username` (String) yourself before importing, or they are dropped. You can create the schema in two ways:

- **Console**: Users page → Custom Attributes tab → add each attribute manually.
- **Management API**: call the REST endpoint `POST /v1/mgmt/user/customattribute/create` to create attribute definitions programmatically — useful if you have many attributes or want this step scripted as part of a repeatable migration pipeline. There is no `customAttributes.set` SDK method.

### Amplify v5 vs v6 APIs differ significantly

Amplify v6 moved from class-based to function-based imports:

```js
// v5: class-based
import { Auth } from 'aws-amplify';
await Auth.signIn(email, password);

// v6: function imports with tree-shaking
import { signIn } from 'aws-amplify/auth';
await signIn({ username: email, password });
```

Check `package.json` for `aws-amplify` version before writing migration code. Both versions map to the same Descope patterns, but the Cognito `before` code in your edits must match the version actually in use.

### App Client secret requires SECRET_HASH for JIT migration

If a Cognito App Client has a client secret, the `USER_PASSWORD_AUTH` flow requires a `SECRET_HASH` = `HMAC-SHA256(clientSecret, username + clientId)`. The Descope Generic HTTP Connector cannot compute this hash itself. Options:

1. **(Recommended) Deploy a proxy service** — yes, this is a developer task. Because the `SECRET_HASH` is computed from your App Client secret (which must never leave your infrastructure), Descope cannot do this on your behalf. You deploy a small Lambda or Express endpoint that receives `{ username, password }`, computes the hash server-side, calls Cognito's `InitiateAuth`, and returns only whether the password was correct. Because it checks passwords, it must accept requests only from the Descope Connector (a shared secret in a header), rate-limit, never log credentials, and never return Cognito's tokens. See [User migration commands and JIT setup](#user-migration-commands-and-jit-setup) for a sample. The Descope Generic HTTP Connector calls your proxy, not Cognito directly. This proxy is only needed during the JIT migration window — decommission it once all users have migrated.
2. **Create a new public App Client** — no client secret, used only for JIT migration, deleted after all users have migrated.

### Hosted UI redirect flows

Apps using Cognito Hosted UI with OAuth PKCE (triggered by `Auth.federatedSignIn()` in Amplify v5, `signInWithRedirect()` in Amplify v6, or an `oauth: {}` block in `Amplify.configure`) have a redirect-based auth flow. Descope Flows are embedded by default. Options:

- **Embedded (recommended)**: Remove the `oauth:` config block. Replace the login trigger with `<Descope flowId="sign-up-or-in" />`. Add the domains of the original `redirectSignIn` URLs to Approved Domains (Console → Project Settings → General → Security). Approved Domains takes domains, not full redirect URLs.
- **Redirect (OIDC path)**: Keep existing redirect client code, swap the Authorization Server endpoint to Descope. See [Hosted UI and federation paths](#hosted-ui-and-federation-paths).

If Cognito Hosted UI was acting as an **OAuth Authorization Server for external clients** (other apps redirected to your Cognito domain for authorization), configure Descope as an OIDC Application in the Console and update external clients' authorization endpoint URLs.

### Identity Pools are not replaced by Descope

Cognito Identity Pools grant users temporary AWS IAM credentials for direct AWS service access (S3, DynamoDB, etc.). Descope replaces the User Pool (authentication) layer, not the Identity Pool (AWS credential federation) layer.

If your app uses Identity Pools, configure Descope as a federated OIDC provider in the existing Identity Pool after migration. See [Cognito Identity Pools](#cognito-identity-pools).

### API Gateway Cognito authorizer must be swapped

AWS API Gateway Cognito User Pool authorizers validate tokens against Cognito's JWKS automatically. After switching to Descope tokens, API calls will return 401 until the authorizer is updated. Swap the backend authorizer before the frontend cutover. See [AWS API Gateway authorizer swap](#aws-api-gateway-authorizer-swap).

### Session refresh after profile changes

Profile updates via the Management SDK do not update the JWT already in the browser. To immediately reflect changes after a profile update:

```ts
// @descope/react-sdk or @descope/nextjs-sdk/client
const { refresh } = useDescope();
await refresh();
```

Alternatively, subscribe to auth state changes via the [auth-helpers event system](https://docs.descope.com/client-sdk/auth-helpers#handling-authentication-state-changes) if session updates can originate from multiple places (admin role grant, tenant assignment, profile edit).

`POST /v1/mgmt/user/jwt/update` does not persist claims for future refreshes: it returns an updated JWT that your backend must hand back to the client, and the next refresh issues a token without those claims. For claims that should stay on every token, configure them in a [JWT Template](https://docs.descope.com/management/token/jwt-templates) (or the Custom Claims flow action) and call `refresh()` to pick them up.

### Logout requires two steps

Descope logout requires two explicit actions:

1. Call `descopeClient.logout(refreshToken)` (server-side) or `sdk.logout()` (client-side) to invalidate the refresh token on Descope's servers.
2. Clear the locally stored tokens. With the React SDK, `logout()` clears its localStorage tokens and the `DS` cookie (if `sessionTokenViaCookie` is set); in "Manage in cookies" mode the `DSR` cookie is httpOnly, so only `logout()` can clear it. With a server that sets its own `DS`/`DSR` cookies (Next.js, Express), clear them in the logout response.

Clearing cookies without calling logout → the refresh token stays valid. Calling logout without clearing cookies → the client holds a stale session that confuses auth-state hooks.

### Dual-validation during cutover

During a gradual rollout where both Cognito and Descope tokens may be in circulation, peek at the unverified `iss` claim to route to the right validator. See the dual-validation middleware in the [Node.js](#nodejs--express-backend) and [Python](#python--flask-backend) sections. Monitor `source: 'cognito'` log entries — remove the Cognito validation branch once entries reach zero for a full business day.

---

**— Feature Mapping: Cognito → Descope —**

### Social login / federated identity

Cognito Social Connections (Google, Facebook, Apple via Hosted UI, `Auth.federatedSignIn({ provider: 'Google' })` in Amplify v5, or `signInWithRedirect({ provider: 'Google' })` in Amplify v6) map to Descope [social auth methods](https://docs.descope.com/auth-methods/oauth):

1. Configure each provider in Console → Authentication Methods → Social Login.
2. Add the provider to the Sign-Up or In Flow.
3. Replace `Auth.federatedSignIn({ provider: 'Google' })` / `signInWithRedirect({ provider: 'Google' })` calls with `<Descope flowId="sign-up-or-in" />` — configured providers render automatically.

**Social OAuth callback URL** (register with each provider): `https://api.descope.com/v1/oauth/callback`

**SSO Setup Suite**: For B2B apps with per-tenant SAML/OIDC IdPs, the SSO Setup Suite lets tenant admins configure their own IdP through a guided Console wizard — no SDK calls or code deployment needed. Present this before migrating any `management.sso.*` code. See `flows-widgets-console.md` → SSO Setup Suite.

### RBAC: Cognito User Groups → Descope Roles

Cognito User Groups used for capabilities (`admin`, `editor`, `read-only`) map to **Descope Roles**. The migration tool automatically converts them during user import. It converts **every** group into a project-level role, including groups that represent organizations, so decide how to handle org groups before running it.

Cognito User Groups used as **organization identifiers** (`acme-corp`, `tenant_123`, a UUID) may map to **Descope Tenants** instead. See [Multi-tenancy](#multi-tenancy) below.

SDK methods:
```js
descopeClient.management.permission.create(name, description)
descopeClient.management.role.create(name, description, permissionNames, tenantId)
await descopeClient.management.user.setRoles(loginId, ['admin'])
```

Backend code checking `payload['cognito:groups'].includes('admin')` changes to:
```js
const isAdmin = descopeClient.validateRoles(authInfo, ['admin']);
const canWrite = descopeClient.validatePermissions(authInfo, ['content:write']);
```

### Multi-tenancy

| Cognito Pattern | Descope Equivalent |
|---|---|
| Single User Pool — groups for capabilities only | Descope Roles (no Tenants needed) |
| Single User Pool — groups as org identifiers | Descope Tenants (one per org group) |
| Multiple User Pools, one per customer org | Descope Tenants (one per pool, all in one Project) |
| User Pool Group linked to per-customer SAML IdP | Descope Tenant with an SSO connection |

**Key difference**: Cognito's `cognito:groups` is a flat array. Descope's `tenants` is a nested object: `{ "tenantId": { "roles": [...], "permissions": [...] } }`. Use `dct` when you only need the active tenant ID; use `tenants` when you need per-tenant roles.

Switching active tenants does not require re-authentication — call `selectTenant(tenantId)` from the SDK (or use the Switch Tenant flow component) to set `dct` on the session, rather than tracking the active tenant in your own cookie. `dct` is set only when the user belongs to a single tenant (with auto-set) or after `selectTenant(tenantId)` / the Switch Tenant component; otherwise it is absent.

When a user is added to a new tenant via the Management SDK, the existing JWT is stale — the `tenants` claim doesn't include the new tenant yet. Call `refresh()` (see [Session refresh after profile changes](#session-refresh-after-profile-changes)) to pick up the new tenant membership; re-authentication is not required.

**Finding a user's tenants**: use `management.user.load(loginId)` and read `.userTenants` — it lists only that user's tenants. Avoid `management.tenant.loadAll()` + client-side filter; it scans every tenant in the project.

### Lambda Triggers → Flows and Connectors

| Cognito Lambda Trigger | Descope Equivalent |
|---|---|
| Pre Sign-up | Flow condition or HTTP Connector for blocklist / domain validation |
| Post Confirmation | Connector or action after Create User in the sign-up branch of the Flow |
| Pre Token Generation | [JWT Templates](https://docs.descope.com/management/token/jwt-templates) for static or attribute-based claims; a Connector step followed by the Custom Claims flow action for live lookups |
| Custom Authentication | Custom Flow with conditional branching + HTTP Connectors |
| Post Authentication | Connector step after sign-in in the Flow |
| User Migration | JIT migration via Generic HTTP Connector. Note: this Cognito trigger pulls users into Cognito from a legacy store, so users it hasn't migrated yet are not in Cognito or its export |
| Verify Auth Challenge | Custom Flow step |
| Define Auth Challenge | Custom Flow with conditional branching |

> **Pre-Token Generation → JWT Templates** is the most impactful trigger to migrate. If the trigger adds claims to tokens, recreate those claims in a JWT Template **before cutover**. Without this, backend code reading those custom claims will break silently on the first Descope token.

### MFA enrollment

MFA enrollment is managed through Flows, not app code — Cognito's client-side enrollment calls (`AssociateSoftwareToken` / `VerifySoftwareToken`, Amplify v5 `Auth.setupTOTP()`, Amplify v6 `setUpTOTP()` / `updateMFAPreference()`) have no SDK equivalent to port. Add an MFA step to the Sign-Up or In Flow in the Console; users enroll in-browser.

**MFA migration:**
- **TOTP does not migrate.** Cognito doesn't export TOTP seeds, so users who had TOTP MFA must re-enroll after migration. Plan user communication before cutover.
- **SMS OTP carries over** for users whose phone number is imported as verified (`phone_number_verified = true` in Cognito). Never mark unverified numbers as verified.

Factor deletion SDK support:
- Passkeys: `descopeClient.management.user.removeAllPasskeys(loginId)` — SDK-supported
- TOTP: No SDK method; use Console → User Management → [user] → Delete TOTP Seed
- SMS/OTP: No documented SDK method — may require direct REST API calls

### User migration

**Full migration** (bulk import — users reset password or go passwordless on first sign-in):

Cognito does not expose password hashes. All migrated users must use magic link, OTP, or set a new password on first sign-in. Mark them with a `freshlyMigrated` custom attribute to trigger this step in the Descope Flow. If JIT runs alongside the import, use the `passwordMigrated` Boolean attribute instead (see the JIT Flow steps). The import tool does not set `passwordMigrated`, so imported users have it unset, which the JIT Flow treats as not migrated.

**JIT migration** (preserves passwords — recommended when password continuity matters):

Keep Cognito running during a transition window. On each user's first Descope sign-in, a Generic HTTP Connector checks their password against Cognito in real time, then the Flow creates the user if needed and saves the password in Descope. This works whether or not users were bulk-imported first: the Flow calls Cognito when the user is missing **or** `passwordMigrated` is not `true` (unset counts as not migrated). See [User migration commands and JIT setup](#user-migration-commands-and-jit-setup).

**User ID mapping**: Cognito `sub` values and Descope `sub` values are different UUIDs. The migration tool stores the original Cognito `sub` and `Username` in Descope custom attributes named `sub` and `username`. It does not create those attributes, so create both (String) in Descope before importing, along with `passwordMigrated` (Boolean) if you use JIT. If Cognito `sub` is used as a database foreign key, a DB remapping script is needed after migration.

### M2M: client credentials → Descope Access Keys

| Cognito | Descope |
|---|---|
| App Client with `client_credentials` grant | Access Key in Console → Company → Access Keys |
| `POST /oauth2/token` with `grant_type=client_credentials` | `descopeClient.exchangeAccessKey(accessKey)` |
| Token scoped to `audience` | JWT with tenant/role claims (configure via Access Key settings) |
| Token validated via JWKS | Token validated via `descopeClient.validateSession()` — same as user tokens |

### Testing checklist

**Compile first — no env vars needed.** Run `npx tsc --noEmit` (or `go build ./...`, etc.) immediately after code changes, before setting env vars or starting the server. Do not treat the migration as done until this exits clean.

After migrating, verify:
- Session tokens are stored where the SDK puts them after login (DevTools → Application): Next.js SDK → `DS` and `DSR` cookies; React SDK → localStorage by default, `DS` cookie with `sessionTokenViaCookie`, `DSR` cookie only in "Manage in cookies" mode
- Protected routes redirect to `/login` when no session token is present
- Protected routes render when the session token is present and valid
- Logout removes the stored session and refresh tokens (localStorage entries or `DS`/`DSR` cookies)
- Logout invalidates the refresh token (re-login requires re-authentication)
- User claims (`name`, `email`) display correctly — confirm JWT Template is configured
- API routes return 401 when no token is provided
- Role/group-based access control works (`validateRoles()` returns expected results)
- Session persists across page refresh
- `FORCE_CHANGE_PASSWORD` users are routed to a reset step
- MFA enrollment works (if MFA was enabled in Cognito)
- API Gateway authorizer accepts Descope tokens (if applicable)
- If dual-validation deployed: both Cognito and Descope tokens accepted during transition window

---

## Framework Sections

### React / Amplify v5

**Changes:**
```bash
npm remove aws-amplify @aws-amplify/auth @aws-amplify/ui-react amazon-cognito-identity-js
npm install @descope/react-sdk
```

Replace `Amplify.configure` + Provider setup:
```jsx
// Before
import { Amplify } from 'aws-amplify';
Amplify.configure({ Auth: { region: '...', userPoolId: '...', userPoolWebClientId: '...' } });

// After — main.jsx / index.jsx
import { AuthProvider } from '@descope/react-sdk';
root.render(
  <AuthProvider projectId={process.env.REACT_APP_DESCOPE_PROJECT_ID}>
    <App />
  </AuthProvider>
);
```

Replace auth state + Hub listener:
```jsx
// Before
import { Auth, Hub } from 'aws-amplify';
const [user, setUser] = useState(null);
useEffect(() => {
  Auth.currentAuthenticatedUser().then(setUser).catch(() => setUser(null));
  const unsub = Hub.listen('auth', ({ payload }) => {
    if (payload.event === 'signIn') Auth.currentAuthenticatedUser().then(setUser);
    if (payload.event === 'signOut') setUser(null);
  });
  return unsub;
}, []);

// After
import { useSession, useUser } from '@descope/react-sdk';
const { isAuthenticated, isSessionLoading } = useSession();
const { user } = useUser(); // user.name, user.email, user.customAttributes, user.roleNames
```

Replace sign-in UI (`withAuthenticator`, `<Authenticator>`, or manual `Auth.signIn` forms):
```jsx
// Before (Authenticator HOC)
export default withAuthenticator(App);
// Before (manual)
await Auth.signIn(email, password);

// After — render at the /login route
import { Descope } from '@descope/react-sdk';
<Descope
  flowId="sign-up-or-in"
  onSuccess={() => navigate('/dashboard')}  // required — component does not auto-navigate
  onError={(e) => console.error('Auth error', e)}
/>
```

Replace token retrieval for API calls:
```jsx
// Before
const session = await Auth.currentSession();
const token = session.getIdToken().getJwtToken();
fetch('/api/data', { headers: { Authorization: `Bearer ${token}` } });

// After
import { useSession } from '@descope/react-sdk';
const { sessionToken } = useSession();
// sessionToken is the current session JWT, auto-refreshed by the SDK
fetch('/api/data', { headers: { Authorization: `Bearer ${sessionToken}` } });
```

Replace sign-out:
```jsx
// Before
await Auth.signOut();
await Auth.signOut({ global: true }); // revokes all sessions

// After
import { useDescope } from '@descope/react-sdk';
const { logout } = useDescope();
await logout(); // revokes current session's refresh token
// Global sign-out (all of the user's sessions): on the backend, descopeClient.management.user.logoutUserByUserId(userId)
```

Replace protected routes:
```jsx
// Before
const PrivateRoute = ({ children }) => {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  useEffect(() => {
    Auth.currentAuthenticatedUser().then(setUser).catch(() => {}).finally(() => setLoading(false));
  }, []);
  if (loading) return <Spinner />;
  return user ? children : <Navigate to="/login" />;
};

// After
import { useSession } from '@descope/react-sdk';
const PrivateRoute = ({ children }) => {
  const { isAuthenticated, isSessionLoading } = useSession();
  if (isSessionLoading) return <Spinner />;
  return isAuthenticated ? children : <Navigate to="/login" />;
};
```

**Notes:**
- `Auth.forgotPassword()`, `Auth.confirmSignUp()`, `Auth.resendSignUp()`, `Auth.confirmForgotPassword()` — remove entirely. These flows are handled inside the Descope Flow component.
- `Auth.changePassword()` → let the user change it in a Descope Flow (for example a password-update flow, or the user profile widget). `descopeClient.password.update(loginId, newPassword, refreshToken)` is an end-user call that needs the user's refresh token, not a management call. For an admin reset, use the management password methods (`management.user.setTemporaryPassword` / `setActivePassword`); confirm the signatures via the Descope MCP.
- `user.attributes.email` → `user.email`; `user.attributes['custom:*']` → `user.customAttributes['custom:*']` (the migration tool keeps the `custom:` prefix; use the new name if you renamed the attribute); `user.username` → `user.userId` or `claims.sub` from `useSession()`.
- `Hub.listen` listeners for `signIn`/`signOut` are no longer needed — `isAuthenticated` from `useSession()` is reactive.

---

### React / Amplify v6

Amplify v6 uses tree-shaking imports. The Descope migration target is identical to v5 — only the Cognito `before` patterns differ.

```jsx
// Before (Amplify v6 imports)
import { signIn, signOut, getCurrentUser, fetchAuthSession } from 'aws-amplify/auth';
import { Hub } from 'aws-amplify/utils';

// Check current user
try { const user = await getCurrentUser(); } catch { /* not signed in */ }

// Sign in
const { isSignedIn, nextStep } = await signIn({ username: email, password });

// Get token
const session = await fetchAuthSession();
const token = session.tokens?.idToken?.toString();

// Sign out
await signOut();
await signOut({ global: true });

// After — same as Amplify v5 above
```

**Notes:**
- Amplify v6's `signIn` may return `{ isSignedIn: false, nextStep: { signInStep: 'CONFIRM_SIGN_IN_WITH_...' } }` for MFA or custom auth challenges. These multi-step flows are handled entirely within the Descope Flow component — no equivalent conditional branching needed in your code.

---

### amazon-cognito-identity-js

```jsx
// Before
import { CognitoUserPool, CognitoUser, AuthenticationDetails } from 'amazon-cognito-identity-js';

const userPool = new CognitoUserPool({ UserPoolId: '...', ClientId: '...' });
const authDetails = new AuthenticationDetails({ Username: email, Password: password });
const cognitoUser = new CognitoUser({ Username: email, Pool: userPool });

cognitoUser.authenticateUser(authDetails, {
  onSuccess: (session) => { const idToken = session.getIdToken().getJwtToken(); },
  onFailure: (err) => console.error(err),
  newPasswordRequired: (attrs) => { /* FORCE_CHANGE_PASSWORD handling */ }
});

// After — replace entirely with the Descope component at the /login route
import { Descope } from '@descope/react-sdk';
<Descope
  flowId="sign-up-or-in"
  onSuccess={() => navigate('/dashboard')}
  onError={(e) => console.error(e)}
/>
```

**Notes:**
- The `newPasswordRequired` callback handled Cognito's `FORCE_CHANGE_PASSWORD` flow. In Descope, route these users through a password-set step in the Flow (see [FORCE_CHANGE_PASSWORD users](#force_change_password-users)).
- `amazon-cognito-identity-js` was often used to compute `SECRET_HASH`. Once migrated, this concern disappears entirely.

---

### Next.js standalone

**Changes:**
```bash
npm remove aws-amplify @aws-amplify/auth
npm install @descope/nextjs-sdk
```

Root layout (replaces `Amplify.configure`):
```tsx
// app/layout.tsx
import { AuthProvider } from '@descope/nextjs-sdk';

export default function RootLayout({ children }) {
  return (
    <html><body>
      <AuthProvider projectId={process.env.NEXT_PUBLIC_DESCOPE_PROJECT_ID!}>
        {children}
      </AuthProvider>
    </body></html>
  );
}
```

Middleware:
```ts
// middleware.ts
import { authMiddleware } from '@descope/nextjs-sdk/server';

export default authMiddleware({
  projectId: process.env.NEXT_PUBLIC_DESCOPE_PROJECT_ID!,
  redirectUrl: '/login',
  publicRoutes: ['/login', '/signup', '/api/public'],
});
export const config = { matcher: ['/((?!_next/static|_next/image|favicon.ico).*)'] };
```

Login page:
```tsx
// app/login/page.tsx
'use client';
import { Descope } from '@descope/nextjs-sdk/client';
import { useRouter } from 'next/navigation';

export default function LoginPage() {
  const router = useRouter();
  return (
    <Descope
      flowId="sign-up-or-in"
      onSuccess={() => router.push('/dashboard')}  // required — does not auto-navigate
      onError={(e) => console.error(e)}
    />
  );
}
```

Server components:
```tsx
// app/dashboard/page.tsx
import { session } from '@descope/nextjs-sdk/server';
import { redirect } from 'next/navigation';

export default async function DashboardPage() {
  const s = await session();
  if (!s) redirect('/login');
  // email is not in the session token by default: add it with a JWT Template, or load the user
  return <div>Hello {s.token.email} — User ID: {s.token.sub}</div>;
}
```

Client components:
```tsx
'use client';
import { useSession, useUser, useDescope } from '@descope/nextjs-sdk/client';

const { isAuthenticated, isSessionLoading } = useSession();
const { user } = useUser();
const { logout } = useDescope();
```

**Notes:**
- `NEXT_PUBLIC_` prefix is required: `AuthProvider` runs client-side and cannot access server-only env vars.
- **Critical client/server split**: `session()` from `@descope/nextjs-sdk/server` is for server components, server actions, and API routes **only**. In `'use client'` components, use `useSession()` + `useUser()` from `@descope/nextjs-sdk/client`. Using `session()` in a client component compiles but throws at runtime. Always check for `'use client'` at the top of the file before deciding which to use.
- **Never import from `@descope/nextjs-sdk/server` in a client component** — it will break the build or leak the management key. **Never import from `@descope/nextjs-sdk/client` in a server component** — unvalidated session state cannot be trusted.
- No `withAuthenticator` HOC equivalent. Protect pages server-side with `authMiddleware` or a `session()` check in the server component (redirect when it returns `undefined`); in client components, check `isAuthenticated` from `useSession()` and redirect manually.

---

### Next.js: Migration Bug Catalog

Every error below traces to incorrect assumptions about the `@descope/nextjs-sdk` API surface. Each stems from not verifying the SDK's `.d.ts` before writing imports and wrapper types.

---

**Bug 1: `getServerSession` doesn't exist — correct export is `session`**

```ts
// Wrong — getServerSession does not exist in @descope/nextjs-sdk
import { getServerSession } from '@descope/nextjs-sdk/server';
const s = await getServerSession();

// Correct
import { session } from '@descope/nextjs-sdk/server';
const s = await session();  // returns AuthenticationInfo | undefined

// For API routes (explicit req object):
import { getSession } from '@descope/nextjs-sdk/server';
const s = await getSession(req);
```

---

**Bug 2: Return type is `AuthenticationInfo`, not an `{isAuthenticated, claims}` object**

Migrations often invent a `DescopeSession` interface shaped like NextAuth's session:

```ts
// Wrong assumption — none of these properties exist on what session() returns
interface DescopeSession {
  isAuthenticated: boolean   // ✗ does not exist
  claims: { sub: string; email?: string }  // ✗ does not exist; decoded claims are on "token"
  token: string              // ✗ misleading — the raw JWT string is on "jwt", not "token"
}
```

`session()` returns `AuthenticationInfo` from `@descope/node-sdk`:

```ts
interface AuthenticationInfo {
  jwt: string     // raw session JWT string
  token: Token    // decoded JWT claims: { sub?, exp?, iss?, [claim: string]: unknown }
  cookies?: string[]
}
```

Because incorrect casts like `session as unknown as DescopeSession` bypass TypeScript, these bugs fail silently at runtime: every `!session?.isAuthenticated` check evaluates as `true` (property doesn't exist), making every auth guard fail open.

Build a typed adapter that wraps `sdkSession()` and maps it to a shape your app understands — adding an `isAuthenticated: true` flag, exposing `jwt` (raw string) and `token` (decoded claims). Do not invent a `claims` property or a `token: string` shorthand; both diverge from the SDK's actual shape.

---

**Bug 3: `cookies()` from `next/headers` is async in Next.js 15**

```ts
// Wrong in Next.js 15+ — cookies() returns Promise<ReadonlyRequestCookies>
const cookieStore = cookies();   // ✗ synchronous call; compiles but throws at runtime

// Correct for Next.js 15+
const cookieStore = await cookies();
```

Check `package.json` for `next >= 15` before generating any `cookies()` or `headers()` reads.

---

**Bug 4: Making a helper async cascades to all callers — trace the full chain**

When any shared helper that reads cookies/headers becomes async, every function that calls it must also become async and add `await`. This can cascade through 20+ files. TypeScript accepts `await` on non-Promise values without error, so missing `await` calls fail silently at runtime.

**Practice**: After making any shared auth helper async, immediately grep all call sites and propagate `async`/`await` before finishing the edit.

---

### Next.js + Express API server

**Changes:**
```bash
# Next.js frontend
npm install @descope/nextjs-sdk
# Express API server
npm remove aws-jwt-verify express-jwt jwks-rsa
npm install @descope/node-sdk
```

Next.js API route forwarding the token to the Express server:
```ts
import { session } from '@descope/nextjs-sdk/server';

export async function GET() {
  const s = await session();
  if (!s) return Response.json({ error: 'Unauthorized' }, { status: 401 });
  const response = await fetch('http://api-server/data', {
    headers: { Authorization: `Bearer ${s.jwt}` },
  });
  return Response.json(await response.json());
}
```

Express API server — replace `CognitoJwtVerifier` or `express-jwt` + `jwks-rsa`:
```js
import DescopeClient from '@descope/node-sdk';
const descopeClient = DescopeClient({ projectId: process.env.DESCOPE_PROJECT_ID });

async function verifySession(req, res, next) {
  const token = req.headers.authorization?.split('Bearer ')[1];
  if (!token) return res.status(401).json({ error: 'Unauthorized' });
  try {
    const authInfo = await descopeClient.validateSession(token);
    req.user = authInfo.token;
    next();
  } catch {
    res.status(401).json({ error: 'Invalid or expired token' });
  }
}
```

**Notes:**
- `COGNITO_APP_CLIENT_ID` and audience env vars disappear from the API server. The token carries no `aud` claim by default. To replicate audience validation: configure `aud` in [JWT Templates](https://docs.descope.com/management/token/jwt-templates) and pass `audience` to `validateSession()`.
- `jwks-rsa` fetched and cached JWKS from Cognito's endpoint. Descope's Node SDK does the same from `https://api.descope.com/v2/keys/{projectId}` automatically — no configuration needed.

---

### NextAuth.js + Cognito

```bash
npm remove next-auth
npm install @descope/nextjs-sdk
```

1. Delete `pages/api/auth/[...nextauth].ts` (or `app/api/auth/[...nextauth]/route.ts`)
2. Replace `SessionProvider` with `AuthProvider` from `@descope/nextjs-sdk`
3. Replace `useSession()` from `next-auth/react` with `useSession` from `@descope/nextjs-sdk/client`
4. Replace `signIn()` / `signOut()` with Descope equivalents
5. Replace `getServerSession(authOptions)` with `session()` from `@descope/nextjs-sdk/server`

**Notes:**
- NextAuth's `getServerSession(authOptions)` takes an argument. Descope's `session()` takes no required argument — remove the `authOptions` import entirely.
- NextAuth's session object shape (`session.user.name`, `session.user.email`) differs from Descope's `AuthenticationInfo`. Rebuild any session type wrappers using the typed adapter in the [Bug Catalog](#nextjs-migration-bug-catalog) above.

---

### Node.js / Express backend

**Changes:**
```bash
npm remove aws-jwt-verify @aws-sdk/client-cognito-identity-provider
npm install @descope/node-sdk
```

Initialize:
```js
// Before
import { CognitoJwtVerifier } from 'aws-jwt-verify';
const verifier = CognitoJwtVerifier.create({
  userPoolId: 'us-east-1_XXXXXXXXX',
  tokenUse: 'id',
  clientId: 'xxxxxxxxxx',
});

// After
import DescopeClient from '@descope/node-sdk';
const descopeClient = DescopeClient({ projectId: process.env.DESCOPE_PROJECT_ID });
// Add managementKey only for admin operations:
// DescopeClient({ projectId: '...', managementKey: process.env.DESCOPE_MANAGEMENT_KEY })
```

Session middleware:
```js
// Before (aws-jwt-verify)
async function verifyToken(req, res, next) {
  const token = req.headers.authorization?.split('Bearer ')[1];
  if (!token) return res.status(401).json({ error: 'Unauthorized' });
  try {
    const payload = await verifier.verify(token);
    req.user = payload; // sub, email, cognito:username, cognito:groups
    next();
  } catch { res.status(401).json({ error: 'Invalid token' }); }
}

// After (Descope)
async function verifySession(req, res, next) {
  // A React SPA keeps the session token in localStorage by default and sends it as a Bearer header.
  // The DS/DSR cookies exist only with the Next.js SDK, with sessionTokenViaCookie (DS),
  // or in "Manage in cookies" mode (DSR, httpOnly; requires a custom domain).
  const sessionToken = req.headers.authorization?.split('Bearer ')[1] || req.cookies?.DS;
  const refreshToken = req.cookies?.DSR;
  if (!sessionToken) return res.status(401).json({ error: 'Unauthorized' });
  try {
    const authInfo = await descopeClient.validateAndRefreshSession(sessionToken, refreshToken);
    // sub, roles, permissions, tenants, custom claims (email only if added via a JWT Template)
    req.user = authInfo.token;
    next();
  } catch { res.status(401).json({ error: 'Invalid or expired session' }); }
}
```

User management (replaces AWS SDK admin calls):
```js
// Before (AWS SDK)
import { CognitoIdentityProviderClient, AdminGetUserCommand,
         AdminAddUserToGroupCommand, AdminUserGlobalSignOutCommand } from '@aws-sdk/client-cognito-identity-provider';
await client.send(new AdminGetUserCommand({ UserPoolId: '...', Username: email }));
await client.send(new AdminAddUserToGroupCommand({ UserPoolId: '...', Username: email, GroupName: 'admin' }));
await client.send(new AdminUserGlobalSignOutCommand({ UserPoolId: '...', Username: email }));

// After (Descope)
await descopeClient.management.user.load(loginId);
await descopeClient.management.user.setRoles(loginId, ['admin']);
await descopeClient.management.user.logoutUser(loginId); // or logoutUserByUserId(userId)
```

Dual-validation middleware (deploy during cutover when both token types circulate):
```js
const DESCOPE_PROJECT_ID = process.env.DESCOPE_PROJECT_ID;
// Pool IDs start with their region (us-east-1_XXXXXXXXX), so the issuer can be built from the pool ID alone
const COGNITO_POOL_ID = process.env.COGNITO_USER_POOL_ID;
const COGNITO_ISSUER = `https://cognito-idp.${COGNITO_POOL_ID.split('_')[0]}.amazonaws.com/${COGNITO_POOL_ID}`;

async function verifyAnyToken(req, res, next) {
  const token = req.headers.authorization?.split('Bearer ')[1];
  if (!token) return res.status(401).json({ error: 'Unauthorized' });

  try {
    // Peek at the unverified issuer only to pick a verifier; each verifier does the real check.
    // Compare against the exact expected issuers. Substring checks miss regional hosts
    // (cognito-idp.us-east-1.amazonaws.com, api.euc1.descope.com) and custom domains.
    // Decoding inside the try means a malformed token returns 401 instead of throwing.
    const unverifiedIss = JSON.parse(
      Buffer.from(token.split('.')[1], 'base64url').toString()
    ).iss ?? '';

    if (unverifiedIss === DESCOPE_PROJECT_ID || unverifiedIss.endsWith(`/${DESCOPE_PROJECT_ID}`)) {
      const authInfo = await descopeClient.validateSession(token);
      req.user = { ...authInfo.token, source: 'descope' };
    } else if (unverifiedIss === COGNITO_ISSUER) {
      const payload = await verifier.verify(token); // the CognitoJwtVerifier created above
      req.user = { sub: payload.sub, email: payload.email, source: 'cognito' };
    } else {
      throw new Error('Unknown issuer');
    }
    next();
  } catch { res.status(401).json({ error: 'Invalid token' }); }
}
```

Cookie clearing for Next.js / SSR cutover (force re-authentication by clearing Cognito cookies):
```ts
// middleware.ts
const cognitoCookiePattern = /^CognitoIdentityServiceProvider\./;
const cookieNames = request.cookies.getAll().map(c => c.name);
const hasCognitoCookie = cookieNames.some(k => cognitoCookiePattern.test(k));
if (hasCognitoCookie) {
  const response = NextResponse.redirect(new URL('/login', request.url));
  cookieNames
    .filter(k => cognitoCookiePattern.test(k))
    .forEach(k => response.cookies.delete(k));
  return response;
}
```

**Notes:**
- Remove the Cognito verifier from dual-validation middleware once `source: 'cognito'` log entries reach zero for a full business day.
- `validateAndRefreshSession(sessionToken, refreshToken)` auto-refreshes if the session token is expired and a valid refresh token is provided. Use `validateSession(token)` when no refresh token is available.

---

### Python / Flask backend

**Changes:**
```bash
pip uninstall cognitojwt python-jose --yes
pip install descope
# Update requirements.txt: remove cognitojwt, python-jose; add descope
```

Initialize:
```python
# Before (cognitojwt)
import cognitojwt
claims = cognitojwt.decode(token, COGNITO_REGION, COGNITO_USER_POOL_ID)

# Before (python-jose — manual JWKS)
from jose import jwk, jwt as jose_jwt
jwks = requests.get(f'https://cognito-idp.{region}.amazonaws.com/{pool_id}/.well-known/jwks.json').json()
claims = jose_jwt.decode(token, jwks, algorithms=['RS256'], audience=client_id)

# After (Descope)
from descope import DescopeClient, AuthException
descope_client = DescopeClient(project_id=os.environ['DESCOPE_PROJECT_ID'])
# With management operations:
# DescopeClient(project_id='...', management_key=os.environ['DESCOPE_MANAGEMENT_KEY'])
```

Auth decorator:
```python
from functools import wraps
from flask import request, jsonify
from descope import DescopeClient, AuthException

def require_auth(f):
    @wraps(f)
    def decorated(*args, **kwargs):
        session_token = request.headers.get('Authorization', '').replace('Bearer ', '')
        if not session_token:
            session_token = request.cookies.get('DS', '')
        if not session_token:
            return jsonify({'error': 'Unauthorized'}), 401
        try:
            jwt_response = descope_client.validate_session(session_token=session_token)
            request.user = jwt_response  # dict: sub, roles, custom claims (email only via a JWT Template)
        except AuthException:
            return jsonify({'error': 'Invalid or expired token'}), 401
        return f(*args, **kwargs)
    return decorated

@app.route('/api/profile')
@require_auth
def profile():
    return jsonify({'id': request.user['sub'], 'email': request.user.get('email')})
```

**Dual-validation (cutover)**: same `iss`-peek pattern as the Node.js section above — base64-decode the JWT payload, read `iss`, compare it to the exact expected issuers (not a substring), route to `descope_client.validate_session()` or `cognitojwt.decode()` accordingly. Add `'source': 'descope'` / `'source': 'cognito'` to `request.user` for log monitoring.

User management:
```python
# Before (boto3)
import boto3
cognito = boto3.client('cognito-idp', region_name='us-east-1')
cognito.admin_get_user(UserPoolId=pool_id, Username=email)
cognito.admin_add_user_to_group(UserPoolId=pool_id, Username=email, GroupName='admin')
cognito.admin_user_global_sign_out(UserPoolId=pool_id, Username=email)

# After (Descope)
resp = descope_client.mgmt.user.load(login_id='user@example.com')
resp_by_id = descope_client.mgmt.user.load_by_user_id(user_id='U2abc...')
descope_client.mgmt.user.set_roles(login_id='user@example.com', role_names=['admin'])
descope_client.mgmt.user.logout_user_by_user_id(user_id='U2abc...')  # or logout_user(login_id=...)
```

**Notes:**
- `validate_session()` returns a `dict` with JWT claims. `sub`, `roles`, `permissions` are present by default; `email` and `name` require a JWT Template.
- Descope's Python SDK requires Python 3.9+.

**Limitation:**
- The Python SDK's `validate_session()` return type is underdocumented — a `dict` with JWT claims in practice, but type annotations lag. Verify against the [Python SDK](https://github.com/descope/python-sdk) for current signatures.

---

## Infrastructure

### User migration commands and JIT setup

**Full migration** — Descope migration tool:
```bash
git clone https://github.com/descope/descope-migration.git /tmp/descope-migration
cd /tmp/descope-migration
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt --quiet
```

Write `.env` for the tool:
```
DESCOPE_PROJECT_ID=<your project ID>
DESCOPE_MANAGEMENT_KEY=<your management key>
AWS_ACCESS_KEY_ID=<IAM key with cognito-idp:DescribeUserPool, ListUsers, ListGroups, ListUsersInGroup>
AWS_SECRET_ACCESS_KEY=<IAM secret>
COGNITO_USER_POOL_ID=<e.g. us-east-1_XXXXXXXXX>
COGNITO_REGION=<e.g. us-east-1>
```

The IAM key needs `cognito-idp:DescribeUserPool`, `ListUsers`, `ListGroups`, and `ListUsersInGroup`. Without `DescribeUserPool` the schema read fails silently and no attributes (not even email) get mapped.

**Before importing**, create these custom attributes in Descope (Users page → Custom Attributes tab): `sub` (String) and `username` (String), which the tool writes but does not create, plus `passwordMigrated` (Boolean) if you will run JIT. The tool auto-creates only `custom:*` attributes.

```bash
python3 src/main.py cognito --dry-run   # preview: user count and group count only
python3 src/main.py cognito             # live import — confirm dry-run output before running
```

The dry run does not count `FORCE_CHANGE_PASSWORD` users. Count them separately:
```bash
aws cognito-idp list-users --user-pool-id <id> --filter 'cognito:user_status = "FORCE_CHANGE_PASSWORD"'
```

The tool automatically: converts Cognito User Groups → Descope Roles, imports standard attributes and `custom:*` attributes (names keep the `custom:` prefix), imports `email_verified` / `phone_number_verified` as verified email/phone, and stores the original Cognito `sub` and `Username` in the `sub` and `username` custom attributes. It does **not** set `passwordMigrated`.

**Tool limitations** — review before a live run:
- **Email-only login ID.** The login ID is the user's `email` attribute. Users without an email fail to import; phone-only or username-only pools need the tool modified.
- **Activates every user** regardless of Cognito `UserStatus` / `Enabled`: `UNCONFIRMED`, `FORCE_CHANGE_PASSWORD` and disabled users all come in active. **Required before cutover:** disabled Cognito users must stay disabled in Descope, since accounts are usually disabled for offboarding, compromise or abuse, and an active Descope user can sign in by magic link or OTP. Skip them in the tool, or deactivate them after import (`management.user.deactivate(loginId)`). Do the same for `UNCONFIRMED` users unless the team decides otherwise. Count both before and after: `aws cognito-idp list-users --user-pool-id <id> --filter 'status = "Disabled"'` and `--filter 'cognito:user_status = "UNCONFIRMED"'`.
- **Every group becomes a project-level role**, including groups that represent organizations. Decide which groups are capabilities (roles) and which are organizations (tenants) per [Multi-tenancy](#multi-tenancy) before running, and handle org groups separately (for example, create tenants and assign users after import, or modify the tool).
- **No tenant logic.** Importing multiple pools, or importing into tenants, requires modifying the tool's source code (the Descope Cognito migration docs note you can modify the source code of the tool).

**Multiple pools**: Create a Descope Tenant per pool in Console → Tenants before importing, and modify the tool so each pool's users are assigned to their tenant. Run the modified tool once per pool.

**JIT migration** — preserves user passwords via Generic HTTP Connector:

0. Enable `ALLOW_USER_PASSWORD_AUTH` on the Cognito App Client used for JIT (Cognito Console → User pool → App clients → [client] → Authentication flows). Amplify clients often allow only SRP, which makes every JIT call fail.

1. Create a **Generic HTTP Connector** in Descope Console:
   - Base URL: `https://cognito-idp.<REGION>.amazonaws.com`
   - Headers: `Content-Type: application/x-amz-json-1.1`, `X-Amz-Target: AWSCognitoIdentityProviderService.InitiateAuth`
   - Method: POST
   - Body template:
   ```json
   {
     "ClientId": "<COGNITO_APP_CLIENT_ID>",
     "AuthFlow": "USER_PASSWORD_AUTH",
     "AuthParameters": { "USERNAME": "{{form.email}}", "PASSWORD": "{{form.password}}" }
   }
   ```

2. **If App Client secret is present** (`COGNITO_CLIENT_SECRET` in env files), deploy a proxy and point the Descope Connector at it instead of Cognito. The proxy checks passwords, so lock it down:
   - Accept only requests from the Descope Connector: require a shared secret in a header that the Connector sends (stored as a Connector secret, compared in constant time).
   - Rate-limit by IP and by username, and never log request bodies or passwords.
   - Return only the outcome to the Flow. Never pass Cognito's access, ID or refresh tokens back.
   ```js
   const crypto = require('crypto');
   const { CognitoIdentityProviderClient, InitiateAuthCommand } = require('@aws-sdk/client-cognito-identity-provider');
   const cognito = new CognitoIdentityProviderClient({ region: process.env.COGNITO_REGION });
   // rateLimit: any per-IP and per-username limiter, e.g. express-rate-limit

   // Refuse to start without a strong shared secret. An empty secret would match a request
   // with no header, and anyone could use the proxy to check Cognito passwords.
   const PROXY_SECRET = process.env.MIGRATION_PROXY_SECRET ?? '';
   if (PROXY_SECRET.length < 32) throw new Error('MIGRATION_PROXY_SECRET must be at least 32 characters');
   const expected = Buffer.from(PROXY_SECRET);

   const secretHash = (username) => crypto
     .createHmac('sha256', process.env.COGNITO_CLIENT_SECRET)
     .update(username + process.env.COGNITO_APP_CLIENT_ID)
     .digest('base64');

   app.post('/cognito-check', rateLimit, async (req, res) => {
     const sent = Buffer.from(req.get('x-migration-secret') ?? '');
     if (sent.length !== expected.length || !crypto.timingSafeEqual(sent, expected)) {
       return res.status(401).end();
     }
     const { username, password } = req.body;
     try {
       const out = await cognito.send(new InitiateAuthCommand({
         ClientId: process.env.COGNITO_APP_CLIENT_ID,
         AuthFlow: 'USER_PASSWORD_AUTH',
         AuthParameters: { USERNAME: username, PASSWORD: password, SECRET_HASH: secretHash(username) },
       }));
       // Correct temporary password for a FORCE_CHANGE_PASSWORD user: 200 with a challenge, no tokens
       if (out.ChallengeName === 'NEW_PASSWORD_REQUIRED') return res.json({ result: 'new_password_required' });
       if (out.AuthenticationResult) return res.json({ result: 'ok' });
       return res.json({ result: 'failed' }); // MFA or other challenge: fall back to another method
     } catch {
       return res.json({ result: 'failed' }); // wrong password, unknown user, disabled user
     }
   });
   ```
   Configure the Connector for the proxy, not with the Cognito settings from step 1:
   - Base URL: the proxy's URL (for example `https://<your-proxy>/cognito-check`)
   - Headers: `Content-Type: application/json` and `x-migration-secret: <MIGRATION_PROXY_SECRET>` (keep the value in the Connector's secret storage). No `X-Amz-Target`.
   - Method: POST
   - Body template:
   ```json
   { "username": "{{form.email}}", "password": "{{form.password}}" }
   ```
   In the Flow, branch on the response's `result` field: `ok`, `new_password_required` or `failed`.

   Even without a client secret, a proxy like this is the safer choice: it keeps Cognito tokens out of the Flow and gives one place to rate-limit.

3. Build the JIT Flow in Descope Console. Branch on whether the user's **password** has been migrated, not on whether the user exists. After a bulk import every user exists in Descope but has no Descope password, so a "user exists → normal sign-in" branch would skip Cognito for everyone and break password continuity.
   - Create a Boolean custom attribute `passwordMigrated` in Descope. The import tool never sets it, so imported users have it unset, and unset counts as not migrated.
   - Sign-in branch: collect email + password → if the user is missing **or** `passwordMigrated` is not `true`, call the Cognito Connector; otherwise use normal Descope password sign-in.
   - Cognito says the password is correct (`AuthenticationResult` present, or `result: ok` from the proxy): create the user if missing, set that password in Descope, and set `passwordMigrated = true`.
   - Cognito answers with a `NEW_PASSWORD_REQUIRED` challenge (HTTP 200, no tokens; `result: new_password_required` from the proxy): the temporary password was correct but this is a `FORCE_CHANGE_PASSWORD` user. Collect a new password in the Flow, set it in Descope, and set `passwordMigrated = true`. Don't complete the challenge in Cognito.
   - Cognito rejects the password: show the error, and offer magic link or OTP as a fallback.
   - Sign-up branch (users new to Descope, not in Cognito): set `passwordMigrated = true` when creating the user so they never hit the Cognito check.
   - Set attributes with the Update User (custom attribute) flow action. A Scriptlet can't update a user; it only writes flow context.

---

### AWS API Gateway authorizer swap

**Step 1** — Enable the API Gateway-compatible JWT template in Descope:

Console → Project Settings → JWT Templates → select the **AWS API Gateway** template. `aud` is not set by default; this template sets `aud` to your Project ID, which the API Gateway JWT authorizer checks.

**Step 2** — HTTP API (`HttpUserPoolAuthorizer`, `AWS::ApiGatewayV2::Authorizer` of type JWT): keep a JWT Authorizer and point it at Descope:

- **Issuer URL**: the `iss` of a real Descope session token issued after Step 1 — don't hardcode it. With the AWS API Gateway template it is a URL such as `https://api.descope.com/<YOUR_PROJECT_ID>` (Project ID starts with `P`); a bare Project ID can't be used as an issuer URL
- **Audience**: `<YOUR_PROJECT_ID>` (requires the AWS API Gateway JWT Template from Step 1)
- **Token source**: `$request.header.Authorization`

**REST API** (`COGNITO_USER_POOLS` authorizer, `CognitoUserPoolsAuthorizer`, `AWS::ApiGateway::Authorizer`): JWT authorizers don't exist on REST APIs, so replace it with a Lambda authorizer that validates with the Descope SDK. For dual-validation during cutover:

```js
const { CognitoJwtVerifier } = require('aws-jwt-verify');
const DescopeClient = require('@descope/node-sdk');

const DESCOPE_PROJECT_ID = process.env.DESCOPE_PROJECT_ID;
const COGNITO_POOL_ID = process.env.COGNITO_USER_POOL_ID;
const COGNITO_ISSUER = `https://cognito-idp.${COGNITO_POOL_ID.split('_')[0]}.amazonaws.com/${COGNITO_POOL_ID}`;

// Accept the token type the API receives today. A COGNITO_USER_POOLS authorizer accepts ID tokens,
// and Amplify frontends usually send the ID token. tokenUse: null accepts ID and access tokens;
// set 'id' or 'access' if you know which one the frontend sends.
const cognitoVerifier = CognitoJwtVerifier.create({
  userPoolId: COGNITO_POOL_ID,
  tokenUse: null,
  clientId: process.env.COGNITO_APP_CLIENT_ID,
});
const descopeClient = DescopeClient({ projectId: DESCOPE_PROJECT_ID });

exports.handler = async (event) => {
  const token = event.authorizationToken?.replace('Bearer ', '');
  if (!token) return generatePolicy('anonymous', 'Deny', event.methodArn);

  try {
    // Decode inside the try so a malformed token gets Deny, not an error.
    // Route on the exact expected issuer (same rule as the Express dual-validation middleware).
    const iss = JSON.parse(Buffer.from(token.split('.')[1], 'base64url').toString()).iss ?? '';
    let context;
    if (iss === COGNITO_ISSUER) {
      const p = await cognitoVerifier.verify(token);
      context = { sub: p.sub, email: p.email ?? '', roles: (p['cognito:groups'] ?? []).join(','), source: 'cognito' };
    } else if (iss === DESCOPE_PROJECT_ID || iss.endsWith(`/${DESCOPE_PROJECT_ID}`)) {
      const { token: t } = await descopeClient.validateSession(token);
      // If data is keyed by the Cognito sub, add the imported `sub` custom attribute to the JWT
      // with a JWT Template and pass that claim instead of t.sub
      context = { sub: t.sub, email: t.email ?? '', roles: (t.roles ?? []).join(','), source: 'descope' };
    } else {
      throw new Error('Unknown issuer');
    }
    // Use the verified user as principalId and pass claims in context (values must be strings, numbers or booleans)
    return generatePolicy(context.sub, 'Allow', event.methodArn, context);
  } catch {
    return generatePolicy('anonymous', 'Deny', event.methodArn);
  }
};

function generatePolicy(principalId, effect, resource, context) {
  return {
    principalId,
    policyDocument: {
      Version: '2012-10-17',
      Statement: [{ Action: 'execute-api:Invoke', Effect: effect, Resource: resource }]
    },
    ...(context && { context }),
  };
}
```

**Routes with OAuth scopes need their scope check back.** A `COGNITO_USER_POOLS` authorizer can require scopes per method (`AuthorizationScopes`). On those routes it accepts only access tokens that carry one of the scopes. A Lambda authorizer has no per-route scope setting, and `tokenUse: null` accepts any valid token from the client, so check the scopes yourself for those routes:
```js
// For routes that had AuthorizationScopes: access tokens only, with the required scope
const scopedVerifier = CognitoJwtVerifier.create({
  userPoolId: COGNITO_POOL_ID,
  tokenUse: 'access',
  clientId: process.env.COGNITO_APP_CLIENT_ID,
  scope: ['orders/read'], // the route's AuthorizationScopes
});
// Descope branch: require the matching permission (or role) instead of a scope.
// authInfo is the result of descopeClient.validateSession(token)
if (!descopeClient.validatePermissions(authInfo, ['orders:read'])) throw new Error('Missing permission');
```
Pick the verifier and the required permission from `event.methodArn` (method and resource path), or use one authorizer per scope set. List every scoped route in the migration plan with its Descope permission.

**Handlers must change how they read the user.** A Cognito User Pools authorizer exposed token claims as `event.requestContext.authorizer.claims.*` (for example `claims.sub`, `claims['cognito:groups']`). A Lambda authorizer exposes its `context` as `event.requestContext.authorizer.*` (`authorizer.sub`, and `authorizer.roles` as a comma-separated string). Update every handler that reads `authorizer.claims`.

---

### Cognito Identity Pools

Descope does not replace Identity Pools. Configure Descope as a federated OIDC identity provider in the existing Identity Pool:

- Descope OIDC provider URL: the `iss` of a real Descope session token from your project after enabling the AWS API Gateway JWT Template, which makes it a URL such as `https://api.descope.com/{projectId}` — don't hardcode it
- The IAM OIDC provider checks `aud`, which Descope doesn't set by default: enable the AWS API Gateway JWT Template (sets `aud` to the Project ID) or add `aud` via Custom Claims, and register the Project ID as the client ID / audience
- Register Descope as an IAM OIDC identity provider, then add it to the Identity Pool's authentication providers (OpenID Connect providers). Keep the IAM roles' existing trust policy on `cognito-identity.amazonaws.com`, with its conditions on the pool ID (`cognito-identity.amazonaws.com:aud`) and `amr: authenticated`. Don't add a direct `sts:AssumeRoleWithWebIdentity` trust on the Descope issuer: that bypasses the Identity Pool and its role mapping
- Users authenticate via Descope, then exchange the Descope session token for temporary AWS IAM credentials through the Identity Pool as before

---

### Hosted UI and federation paths

**Self-use only** (Cognito Hosted UI used only for the app's own login, no external clients):

Remove the `oauth:` block from `Amplify.configure`. Replace the login redirect trigger with:
```jsx
import { Descope } from '@descope/react-sdk';
<Descope
  flowId="sign-up-or-in"
  onSuccess={() => navigate('/dashboard')}
  onError={(e) => console.error(e)}
/>
```

Manual: add the domains of the original `redirectSignIn` URLs to Approved Domains (Console → Project Settings → General → Security). It takes domains, not full redirect URLs.

**Cognito as OAuth Authorization Server** (external clients redirect to your Cognito domain for authorization):

External clients must update their authorization endpoint to Descope. Configure in Console → Applications → Create OIDC Application. Descope endpoints:
- Authorization: `https://api.descope.com/oauth2/v1/authorize`
- Token: `https://api.descope.com/oauth2/v1/token`
- JWKS: `https://api.descope.com/v2/keys/<PROJECT_ID>`

> `https://api.descope.com/oauth2/v1/callback` does **not** exist — do not use it as a callback URL when configuring an IdP.

**Single SAML IdP**:

Remove `Auth.federatedSignIn({ provider: '<SAMLProviderName>' })` (v5) / `signInWithRedirect({ provider: { custom: '<SAMLProviderName>' } })` (v6). Replace with `<Descope flowId="sign-up-or-in" />`.

Manual: enterprise SSO is configured per tenant, even for a single IdP. Create one tenant, then Console → Tenants → [tenant] → SSO → configure SAML with the IdP metadata. Update the IdP with the Descope ACS URL and Entity ID shown in that tenant's SSO settings (**tenant-specific, not a global URL**). "SSO Applications" in the Console is for Descope acting as the IdP, not for inbound SSO.

**Multi-tenant SAML** (email domain → tenant → IdP routing):

Remove domain-routing logic and any pre-signup Lambda domain validation. Replace with `<Descope flowId="sign-up-or-in" />`.

Manual: Create Descope Tenant per customer org, configure SAML connection per tenant, set email domain(s) per tenant. Add an SSO step to the Sign-Up or In Flow.

**SSO Setup Suite**: For B2B apps where tenant admins configure their own IdP, the SSO Setup Suite (a paid-plan feature) replaces `management.sso.configureSAMLSettings()` / `configureSAMLByMetadata()` / `configureOIDCSettings()` calls with a guided self-service portal opened through a generated link. Surface this option before migrating any Management SDK SSO code.

---

### M2M: Access Keys

Replace Cognito's App Client client credentials flow with Descope Access Keys:

```js
// Before (Cognito client credentials)
const response = await fetch(`https://${COGNITO_DOMAIN}/oauth2/token`, {
  method: 'POST',
  headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
  body: new URLSearchParams({
    grant_type: 'client_credentials',
    client_id: CLIENT_ID,
    client_secret: CLIENT_SECRET,
  }),
});

// After (Descope Access Key)
import DescopeClient from '@descope/node-sdk';
const descopeClient = DescopeClient({ projectId: process.env.DESCOPE_PROJECT_ID });
const authInfo = await descopeClient.exchangeAccessKey(process.env.DESCOPE_ACCESS_KEY); // throws on failure
// authInfo.jwt is the session JWT — validate on the receiving service with validateSession()
```

Create Access Keys: Console → Company → Access Keys, or programmatically:
```js
await descopeClient.management.accessKey.create(name, expireTime, roles, keyTenants);
```

---

## Reference

### Environment variables

Back up all `.env` files before modifying:
```bash
for f in <all .env files found>; do cp "$f" "$f.cognito-backup"; done
```

Comment out Cognito vars (prefix with `# REMOVED - Cognito migration`):
```
COGNITO_USER_POOL_ID
COGNITO_APP_CLIENT_ID
COGNITO_CLIENT_SECRET
COGNITO_REGION
AWS_USER_POOL_ID
AWS_USER_POOL_CLIENT_ID
NEXT_PUBLIC_USER_POOL_ID
NEXT_PUBLIC_USER_POOL_CLIENT_ID
NEXT_PUBLIC_AWS_REGION
REACT_APP_USER_POOL_ID
REACT_APP_USER_POOL_CLIENT_ID
VITE_USER_POOL_ID
VITE_USER_POOL_CLIENT_ID
```

Add only the vars relevant to the detected stack:
```bash
VITE_DESCOPE_PROJECT_ID=Pxxx...           # React/Vite
NEXT_PUBLIC_DESCOPE_PROJECT_ID=Pxxx...   # Next.js (client-side)
REACT_APP_DESCOPE_PROJECT_ID=Pxxx...     # Create React App
DESCOPE_PROJECT_ID=Pxxx...               # Backend / server-side
DESCOPE_MANAGEMENT_KEY=Kxxx...           # Only for admin/management operations
```

**Project ID** (starts with `P`): Console → Project Settings → Project ID
**Management Key** (starts with `K`): Console → Company → Management Keys → Create New Key

> **NEVER** expose `DESCOPE_MANAGEMENT_KEY` in a client-accessible env var (`NEXT_PUBLIC_`, `VITE_`, `REACT_APP_`). Management keys have full read/write access to all users in the project.

---

### Migration checklist

**Pre-migration**
- [ ] Audit all Cognito Lambda triggers — document business logic for each
- [ ] Identify if Identity Pools are used (separate concern from User Pool migration)
- [ ] Identify Amplify v5 vs v6 in frontend codebase
- [ ] Check if App Client has a client secret (`COGNITO_CLIENT_SECRET` in env files)
- [ ] Count users with `FORCE_CHANGE_PASSWORD` status (the dry run doesn't): `aws cognito-idp list-users --user-pool-id <id> --filter 'cognito:user_status = "FORCE_CHANGE_PASSWORD"'`
- [ ] Before importing, create custom attributes in Console (Users page → Custom Attributes tab): `sub` and `username` (String) — the tool writes them but auto-creates only `custom:*` attributes — plus `passwordMigrated` (Boolean) if using JIT
- [ ] Decide which Cognito groups are roles and which are organizations (tenants) — the tool turns every group into a project-level role
- [ ] Review the tool's limitations: email-only login ID, activates all users regardless of status, no tenant logic (modify the tool for multi-pool or tenant imports)
- [ ] Count disabled and `UNCONFIRMED` Cognito users, and plan to skip or deactivate them in Descope (required for disabled users)
- [ ] Enable `ALLOW_USER_PASSWORD_AUTH` on the Cognito App Client used for JIT
- [ ] Create Descope project and configure auth flows in Console
- [ ] Configure social login providers (Google, Apple, etc.) in Console → Authentication Methods → Social Login
- [ ] If Pre-Token Generation Lambda: recreate claims in JWT Templates before cutover
- [ ] Plan password strategy: JIT migration (preserve) vs full migration (force reset)

**User migration**
- [ ] Run `python3 src/main.py cognito --dry-run` — verify user count and group count
- [ ] Run live import and verify user count in Descope Console
- [ ] Deactivate users who were disabled in Cognito (and `UNCONFIRMED` users unless decided otherwise); verify the counts match
- [ ] Set `mustResetPassword = true` for `FORCE_CHANGE_PASSWORD` users if not using JIT
- [ ] Confirm Cognito Groups → Descope Roles mapping is correct
- [ ] Plan DB remapping if Cognito `sub` is stored as a FK in any table

**Backend**
- [ ] Replace Cognito JWT validation (`aws-jwt-verify` / `cognitojwt`) with Descope SDK
- [ ] Replace `cognito:groups` claim checks with `descopeClient.validateRoles()`
- [ ] Replace all `cognito:username` reads with `sub`
- [ ] Replace AWS SDK admin operations with Descope management SDK
- [ ] Update AWS API Gateway: HTTP API → JWT authorizer with the token's `iss` and the Project ID as audience; REST API → Lambda authorizer using the Descope SDK
- [ ] Recreate Lambda trigger logic in Flows/Connectors/Webhooks
- [ ] Update environment variables
- [ ] Deploy dual-token validation middleware if running a gradual cutover

**Frontend**
- [ ] Remove Amplify/Cognito packages; install Descope SDK
- [ ] Replace `Amplify.configure()` with `<AuthProvider projectId="...">`
- [ ] Replace `Auth.currentAuthenticatedUser()` / `getCurrentUser()` with `useSession()` + `useUser()`
- [ ] Replace `Auth.currentSession()` / `fetchAuthSession()` with `sessionToken` from `useSession()`
- [ ] Replace `<Authenticator>` / custom sign-in forms with `<Descope flowId="sign-up-or-in" />`
- [ ] Replace `Auth.signOut()` with `logout()` from `useDescope()`
- [ ] Remove all `Hub.listen('auth', ...)` listeners
- [ ] Update all environment variables

**Go-live**
- [ ] Deploy dual-validation middleware to production
- [ ] Deploy frontend with Descope SDK
- [ ] Monitor `source: 'cognito'` log entries — remove dual-validation once zero for a full business day
- [ ] Decommission Cognito User Pool
- [ ] Remove Cognito packages and commented-out env vars

---

### Useful links

| Resource | URL |
|---|---|
| Descope Cognito migration guide | https://docs.descope.com/migrate/guides/cognito |
| Descope migration tool | https://github.com/descope/descope-migration |
| React SDK | https://docs.descope.com/getting-started/react |
| Next.js SDK | https://docs.descope.com/getting-started/nextjs |
| Node.js SDK | https://github.com/descope/node-sdk |
| Python SDK | https://github.com/descope/python-sdk |
| Go SDK | https://github.com/descope/go-sdk |
| Backend session validation | https://docs.descope.com/sessions/validation/backend |
| JWT Templates | https://docs.descope.com/management/token/jwt-templates |
| AWS API Gateway JWT authorizer | https://docs.descope.com/sessions/validation/jwt-authorizers/aws-jwt-authorizer |
| Generic HTTP Connector (JIT) | https://docs.descope.com/connectors/connector-configuration-guides/network/generic-http |
| Descope Console | https://app.descope.com |
| User Attribute Schema | https://app.descope.com/users/attributes |
| OIDC endpoints reference | https://docs.descope.com/getting-started/oidc-endpoints |
