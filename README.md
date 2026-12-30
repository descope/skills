# Descope Skills

A collection of AI agent skills for integrating Descope authentication into your applications. Skills follow the [Agent Skills](https://agentskills.io/) format and work with any compatible AI coding assistant.

## Available Skills

<details>
<summary><b>descope-auth</b> — Integrate Descope authentication into applications</summary>

Integrate Descope authentication into applications with support for passwordless auth, OAuth, SSO, and MFA. Uses a smart router pattern to detect your framework and provide targeted integration guidance.

**Use when:**
- "Add authentication to my app"
- "Implement login with Descope"
- "Set up passwordless auth"
- "Add OAuth/SSO to my application"
- "Integrate passkeys"

**Frameworks supported:**
- Next.js (App Router with middleware)
- React (SPA with protected routes)
- Kotlin / Android (Native Flows with session management)
- Swift / iOS (Native Flows with session management)
- React Native / Expo (Native Flows with session management)
- Express (login page, session middleware, and role checks)
- FastAPI (session dependency, role checks, and React API calls)
- Node.js (backend session validation)
- Python (backend session validation)

**Features:**
- **Framework detection** - Automatically routes to appropriate integration guide
- **Security guardrails** - Prevents common authentication mistakes
- **Skills.sh compliant** - Follows official specification
- **Copy-paste ready** - All code examples use correct SDK imports

**Authentication methods covered:**
- OTP (Email/SMS) - Quick verification codes
- Magic Link - Passwordless email links
- Passkeys - Biometric/WebAuthn (most secure)
- OAuth - Social login (Google, GitHub, etc.)
- SSO - Enterprise SAML/OIDC
- TOTP - Authenticator app MFA
- Passwords - Traditional auth (fallback)

</details>

<details>
<summary><b>auth-review</b> — Static security review for authentication and authorization vulnerabilities</summary>

Framework- and vendor-agnostic static review that enumerates every route/endpoint in a codebase, builds an authorization matrix, applies a vulnerability catalog (OWASP Web + API Top 10 identity categories), and writes a triage report ready to slice into GitHub issues or PRs.

**Use when:**
- "/auth-review"
- "Audit authentication in my app"
- "Find authorization bugs / IDOR / BOLA"
- "Review access control"
- "Identity security review before release"

**Covers:**
- Broken authentication (missing auth, weak password handling, SQLi-in-login, enumeration)
- JWT / token flaws (`alg:none`, algorithm confusion, unverified decode, missing claim validation)
- Session management (cookie flags, fixation, logout invalidation, predictable IDs)
- Broken access control (IDOR / BOLA, BFLA, tenant crossing, client-trusted input)
- Privilege escalation & mass assignment
- OAuth / OIDC / SAML (state/PKCE, open redirect, ID-token validation, SAML XSW)
- Password reset & account recovery (predictable/non-expiring tokens, host poisoning, MFA bypass)
- MFA bypass and step-up gaps
- Rate limiting & enumeration on auth surfaces
- CSRF, CORS, identity-adjacent SSRF

**Output:**
- Triage report in `./auth-review/report-YYYY-MM-DD.md`
- Endpoint inventory and authorization matrix
- Findings with severity (High/Medium/Low), CWE, `file:line`, evidence, remediation
- Pre-formatted issue bodies ready to paste into GitHub

**Scope:** static and read-only. Does not run the target application, make network probes, modify code, or file issues directly.

</details>

<details>
<summary><b>descope-terraform</b> — Manage Descope projects as infrastructure-as-code</summary>

Manage Descope projects as infrastructure-as-code using the official [Terraform provider](https://registry.terraform.io/providers/descope/descope/latest/docs). Generates valid HCL configurations for authentication methods, RBAC, connectors, and project settings.

**Use when:**
- "Set up Terraform for my Descope project"
- "Manage Descope authentication config as code"
- "Create roles and permissions with Terraform"
- "Add connectors to my Descope Terraform config"
- "Deploy Descope project settings across environments"

**Resources managed:**
- `descope_project` - Full project configuration (auth methods, RBAC, connectors, flows, settings)
- `descope_management_key` - Management keys with RBAC scoping
- `descope_descoper` - Console user accounts with role assignments

**Covers:**
- Provider setup and management key configuration
- Authentication methods (OTP, Magic Link, Passkeys, OAuth, SSO, Password, TOTP)
- Authorization (roles and permissions)
- 60+ connector types (email, SMS, HTTP, observability, fraud detection, CRM, etc.)
- Project settings, applications (OIDC/SAML), flows, JWT templates, and custom attributes

**Requirements:**
- Terraform CLI installed
- Paid Descope License (Pro +)
- Management Key from [Company Settings](https://app.descope.com/company)

</details>

<details>
<summary><b>auth0-to-descope</b> — Migrate applications from Auth0 to Descope</summary>

Guides self-service migrations from Auth0 to Descope across any language or framework. Analyzes auth touchpoints, produces a reviewed `MIGRATION-PLAN.md`, then executes the migration. Uses the Descope Docs MCP when available to verify SDK method names and option shapes.

**Use when:**
- "Migrate my app from Auth0 to Descope"
- "Replace Auth0 with Descope"
- "Our app uses nextjs-auth0 / express-openid-connect / auth0-fastapi — switch to Descope"
- "How do Auth0 Actions / Organizations / Token Vault map to Descope?"
- "We're moving off Auth0"

**Covers:**
- SDK replacement for all major frameworks (Next.js, React, Express, Python, etc.)
- Auth0 feature mappings: Actions → Descope flows, Organizations → Tenants, Token Vault, CIBA
- Descope Flow and Widget setup (console-first approach)
- SSO and OIDC compatibility
- Session validation patterns

**Output:**
- `MIGRATION-PLAN.md` for human review before any code changes
- SDK replacement across all auth touchpoints in the codebase
- Descope Flow and Widget integration

**Workflow:** MCP check → migration plan (human review) → execution. Never skips ahead.

</details>

<details>
<summary><b>okta-cis-to-descope</b> — Migrate applications from Okta CIS to Descope</summary>

Guides self-service migrations from Okta Customer Identity Service (CIS) to Descope across any language or framework. Detects whether the app uses hosted/redirect login or an embedded widget and defaults to the appropriate migration path. Analyzes auth touchpoints, produces a reviewed `MIGRATION-PLAN.md`, then executes the migration. Uses the Descope Docs MCP when available to verify SDK method names and option shapes.

**Use when:**
- "Migrate my app from Okta to Descope"
- "Replace Okta CIS with Descope"
- "Our app uses okta-auth-js / @okta/okta-react / @okta/oidc-middleware / okta-jwt-verifier — switch to Descope"
- "How do Okta Sign-On Policies / Authorization Servers / Authenticators / Log Streams map to Descope?"
- "We're moving off Okta"

**Covers:**
- SDK replacement for all major frameworks (React, Angular, Vue, Next.js, Express, Python, Java, and more)
- OIDC compatibility path for hosted/redirect login (swap issuer config, keep redirect flow intact)
- Okta CIS feature mappings: Sign-On Policies → Flows, Authorization Servers → Resources/Inbound Apps, Authenticators → Auth Methods, Identity Providers → Tenant SSO, Log Streams → Audit Connectors
- Inbound Apps vs. Federated Apps decision (scope-enforcing vs. identity-only)
- `scp` → `scope` claim migration
- Session validation patterns and dual-token validation for phased rollouts

**Output:**
- `MIGRATION-PLAN.md` for human review before any code changes
- SDK replacement across all auth touchpoints in the codebase
- Descope Flow and Console configuration guidance

**Workflow:** MCP check → migration plan (human review) → execution. Never skips ahead.

</details>

<details>
<summary><b>workos-to-descope</b> — Migrate applications from WorkOS to Descope</summary>

Guides self-service migrations from WorkOS to Descope across any language or framework. WorkOS is a B2B/enterprise-readiness platform — not just auth — so the skill first identifies which WorkOS features are in use, maps each to Descope, analyzes auth touchpoints, produces a reviewed `MIGRATION-PLAN.md`, then executes the migration. Uses the Descope Docs MCP when available to verify SDK method names and option shapes.

**Use when:**
- "Migrate my app from WorkOS to Descope"
- "Replace WorkOS with Descope"
- "Our app uses @workos-inc/node / @workos-inc/authkit-nextjs / AuthKit — switch to Descope"
- "How do WorkOS Organizations / Enterprise SSO / Directory Sync / Admin Portal map to Descope?"
- "We're moving off WorkOS"

**Covers:**
- SDK replacement for all major frameworks (Next.js, React, Express, Python, Go, Ruby, etc.)
- WorkOS feature mappings: AuthKit → Descope Flows, Organizations → Tenants, Enterprise SSO → Tenant SSO, Directory Sync/SCIM → Descope SCIM, Admin Portal → SSO Setup Suite / Widgets, RBAC, FGA → ReBAC/AuthZ, Audit Logs, Radar, Pipes → Outbound Apps
- Tenant routing / home realm discovery (domain-based vs. explicit tenant slug)
- Descope Flow, Widget, and SSO Setup Suite setup (console-first approach)
- OIDC compatibility path for incremental migration
- Session validation patterns and WorkOS-specific gotchas (JWT claims, sealed sessions, SCIM lifecycle)

**Output:**
- `MIGRATION-PLAN.md` for human review before any code changes
- SDK replacement across all auth touchpoints in the codebase
- Descope Flow, Widget, and Console configuration guidance

**Workflow:** MCP check → migration plan (human review) → execution. Never skips ahead.

</details>

<details>
<summary><b>stytch-to-descope</b> — Migrate applications from Stytch to Descope</summary>

Guides self-service migrations from Stytch to Descope across any language or framework. Stytch is an identity platform spanning consumer auth, B2B organizations, enterprise SSO, fraud/risk, and Connected Apps, so the skill first identifies which Stytch product surfaces are in use, maps each to Descope, analyzes auth touchpoints, produces a reviewed `MIGRATION-PLAN.md`, then executes the migration. Uses the Descope Docs MCP when available to verify SDK method names and option shapes.

**Use when:**
- "Migrate my app from Stytch to Descope"
- "Replace Stytch with Descope"
- "Our app uses stytch / @stytch/nextjs / Stytch UI / Stytch SSO / Connected Apps / SCIM — switch to Descope"
- "How do Stytch Organizations / Enterprise SSO / SCIM / Connected Apps / Admin Portal map to Descope?"
- "We're moving off Stytch"

**Covers:**
- SDK replacement for all major frameworks (Next.js, React, Python, Go, Ruby, etc.)
- Stytch feature mappings: Consumer/B2B Auth → Descope Flows, Stytch UI → Flows/Widgets, Organizations/Members → Tenants/Users, Enterprise SSO → Tenant SSO, SCIM → Descope SCIM, Admin Portal → SSO Setup Suite / Widgets, RBAC → Descope RBAC, Connected Apps (first-party → Federated Apps, third-party → Inbound Apps), M2M → Access Keys, Fraud & Risk / Protected Auth → Flow-based security connectors, Trusted Auth Tokens, webhooks → Audit Webhook
- Descope Flow, Widget, and SSO Setup Suite setup (console-first approach)
- User/org export from Stytch and password hash migration
- Session validation patterns and Stytch-specific gotchas (session_token vs. session_jwt, organization_id claims, Approved Domains)

**Output:**
- `MIGRATION-PLAN.md` for human review before any code changes
- SDK replacement across all auth touchpoints in the codebase
- Descope Flow, Widget, and Console configuration guidance

**Workflow:** MCP check → migration plan (human review) → execution. Never skips ahead.

</details>

<details>
<summary><b>pingone-to-descope</b> — Migrate PingOne CIAM to Descope</summary>

Guides self-service migrations from **PingOne for Customers / PingOne CIAM** to Descope. CIAM-only: it first confirms customer-identity scope, then inventories PingOne surfaces (apps, populations, policies, DaVinci, Protect, Verify, SSO/SCIM), analyzes the codebase, produces a reviewed `MIGRATION-PLAN.md`, and executes only after approval. Uses the Descope Docs MCP when available to verify SDK method names and option shapes. Stops for workforce IAM, PingFederate, PingDirectory, PingAccess, PingID, or ForgeRock/AIC unless those are explicitly in scope.

**Use when:**
- "Migrate PingOne to Descope" / "PingOne CIAM to Descope"
- "Replace PingOne for Customers with Descope"
- "Move DaVinci flows to Descope"
- "How do PingOne populations / Protect / Verify / customer SSO map to Descope?"
- "We're moving off PingOne"

**Covers:**
- Path selection: Federated App / protocol-config swap, Descope SDK + Flow, or journey/config (DaVinci/policies) migration — mixed paths supported
- Feature mappings: Applications → Federated Apps or SDK/Flow; Populations → Tenants / attributes / Flow branches (not automatic tenants); Auth policies & DaVinci → Descope Flows; MFA → Flow MFA/step-up; Protect → fingerprinting `riskInfo` + Fraud & Risk Connectors; Verify → external IDV (e.g. Incode) via Flow; Customer SSO/SCIM → tenant SSO / SCIM; Authorize → RBAC/FGA or app-side authz; Worker apps → Management API or Access Keys/M2M
- Client orchestration SDK replacement where present (Swift/iOS, Kotlin/Android, JS/TS, React Native) and protocol/token validation updates for backends without Ping SDKs
- User export/import with password cutover (no PingOne password/hash export — first-login reset or passwordless)
- Console-first setup: Flows, Widgets, JWT Templates, SSO Setup Suite, tenants

**Output:**
- `MIGRATION-PLAN.md` for human review before any code changes
- Code/config changes across confirmed auth touchpoints
- Descope Flow, Federated App, and Console configuration guidance

**Workflow:** MCP check → CIAM scope guard → migration plan (human review) → execution. Never skips ahead.

</details>

<details>
<summary><b>frontegg-to-descope</b> — Migrate applications from Frontegg to Descope</summary>

Guides self-service migrations from Frontegg to Descope across any language or framework. Frontegg is a B2B SaaS identity platform spanning hosted and embedded login, Accounts (tenants), Environments, Applications, a broad end-customer self-service portal, RBAC, ReBAC, entitlements, prehooks, and M2M — so the skill first identifies which Frontegg surfaces are in use, maps each to Descope, analyzes auth touchpoints, produces a reviewed `MIGRATION-PLAN.md`, then executes the migration. Uses the Descope Docs MCP when available to verify SDK method names and option shapes.

**Use when:**
- "Migrate my app from Frontegg to Descope"
- "Replace Frontegg with Descope"
- "Our app uses frontegg / @frontegg/react / @frontegg/nextjs / FronteggProvider / the Frontegg admin portal — switch to Descope"
- "How do Frontegg Accounts / entitlements / prehooks / the self-service portal map to Descope?"
- "We're moving off Frontegg"

**Covers:**
- Hosted vs. embedded login-box detection, driving the Descope-hosted login (`oidcConfig`) vs. embedded Flow decision
- Feature mappings: login box → Flows, self-service portal → Widgets + SSO Setup Suite, Accounts → Tenants, Environments → Projects, Applications → Projects/Federated Apps/Inbound Apps, RBAC → Descope RBAC, ReBAC (self-hosted SpiceDB) → managed Descope ReBAC, prehooks → Flow steps/Connectors/JWT Templates, security rules → Flow-based security, SCIM → Descope SCIM, M2M → Resources + Inbound Apps + Policies or Access Keys, Frontegg AI integrations → Outbound Apps
- User and account migration via an agent-written export/import script (with the Descope migration tool's Frontegg module as a reference), plus both JIT paths (Generic HTTP Connector to preserve passwords, or Frontegg as a custom OIDC provider) and dual token validation during cutover
- Detection patterns across Frontegg's frontend, backend, and mobile SDKs (React, Next.js, Vue, Angular, JS, Node, Python, Go, Java entitlements, iOS, Android, React Native, Flutter, Ionic) plus .NET apps with no Frontegg SDK
- Frontegg-specific gotchas: no password-hash export, `fe_refresh`/`fe_session` cookies, `tenantId`/`tenantIds` → `dct`/`tenants`, `aud` validation, `X-API-KEY` vs. `Authorization`, hardcoded public keys, role levels and sub-accounts with no Descope equivalent
- Scope guards for entitlements, plans, and feature flags — flagged, not silently rebuilt

**Output:**
- `MIGRATION-PLAN.md` for human review before any code changes
- Code/config changes across confirmed auth touchpoints
- Descope Flow, Widget, and Console configuration guidance

**Workflow:** MCP check → scope guard → migration plan (human review) → execution. Never skips ahead.

</details>

<details>
<summary><b>fusionauth-to-descope</b> — Migrate applications from FusionAuth to Descope</summary>

Guides self-service migrations from FusionAuth (self-hosted or FusionAuth Cloud) to Descope across any language or framework. FusionAuth is an OIDC-first identity server built from tenants, applications, registrations, application roles, and groups, extended with themes, lambdas, and webhooks — so the skill first settles what each FusionAuth tenant and application becomes in Descope, maps each feature in use, analyzes auth touchpoints, produces a reviewed `MIGRATION-PLAN.md`, then executes the migration. Uses the Descope MCP when available to verify SDK method names and option shapes.

**Use when:**
- "Migrate my app from FusionAuth to Descope"
- "Replace FusionAuth with Descope"
- "Our app uses @fusionauth/react-sdk / @fusionauth/typescript-client / next-auth with the FusionAuth provider — switch to Descope"
- "How do FusionAuth tenants / registrations / lambdas / identity providers map to Descope?"
- "We're moving off FusionAuth"

**Covers:**
- Integration-style detection (FusionAuth SDK + Hosted Backend, DPoP, generic OIDC libraries such as next-auth/Spring/ASP.NET, custom forms on the Login API), including keeping an OIDC library and repointing it at Descope
- Feature mappings: tenants → Projects or Tenants, applications/registrations/roles/groups → Descope RBAC, hosted pages and themes → Flows + Styles, lambdas → JWT Templates/Flow steps/Connectors, identity providers → tenant SSO + OAuth providers, webhooks → Audit Webhook/Connectors, entities → Inbound Apps + Resources + Policies, SCIM → Descope SCIM
- User migration with password hashes: database export (self-hosted) or support-provided export (Cloud), scheme-by-scheme hash mapping to Descope's import format, TOTP seed import, and a Generic HTTP Connector JIT path against FusionAuth's Login API for schemes Descope can't import
- FusionAuth-specific gotchas: same email across tenants, `sub` changes, HMAC-signed tokens on Kickstart installs, `app.at`/`app.rt` Hosted Backend cookies, `aud` = application ID, the user-search 10,000-result limit
- Infrastructure decommission: FusionAuth server, database, search cluster, Kickstart, and Terraform

**Output:**
- `MIGRATION-PLAN.md` for human review before any code changes
- Code/config changes across confirmed auth touchpoints
- Descope Flow, Widget, and Console configuration guidance

**Workflow:** MCP check → scope guard → migration plan (human review) → execution. Never skips ahead.

</details>


<details>
<summary><b>azure-ad-b2c-to-descope</b> — Migrate applications from Azure AD B2C to Descope</summary>

Guides self-service migrations from **Azure AD B2C** to Descope across any language or framework. Detects how the app reaches B2C (MSAL redirect/popup, server-side OIDC, embedded iframe sign-in, ROPC), replaces MSAL and `Microsoft.Identity.Web` with the Descope SDK or a standard OIDC library (hosted login by default), keeps B2C-style scoped API access via Inbound Apps + Resources, optionally reads the B2C tenant through read-only Microsoft Graph, produces a reviewed `MIGRATION-PLAN.md`, then executes the migration. Uses the Descope Docs MCP when available to verify SDK method names and option shapes.

**Use when:**
- "Migrate my app from Azure AD B2C to Descope"
- "We're moving off B2C" / "B2C end of sale"
- "Our app uses @azure/msal-react / @azure/msal-angular / Microsoft.Identity.Web with b2clogin.com — switch to Descope"
- "How do B2C user flows / custom policies / API connectors / identity providers map to Descope?"

**Covers:**
- MSAL replacement for React, Angular, Next.js, Vue, plain JS; server-side web apps (.NET, Node, Python, Java); native apps
- App registrations → Inbound Apps + Resources (same scope names, `scp` → `scope`), client-credentials apps → Inbound Apps
- User flows and custom policies → Flows; API connectors / REST technical profiles → HTTP Connectors
- Token claim mapping (`oid`, `emails`, `tfp`, `extension_*`) and JWT Templates
- User export via Microsoft Graph, password strategies (no hash export; JIT via ROPC), social and enterprise SSO user import without duplicates
- Enterprise IdPs → tenant SSO with a per-connection cutover inventory (custom domain, secrets, certificates, MFA behavior)

**Output:**
- `MIGRATION-PLAN.md` for human review before any code changes
- SDK replacement across all auth touchpoints in the codebase
- Descope Flow, Inbound App/Resource, tenant SSO, and Console configuration guidance

**Workflow:** MCP check → migration plan (human review) → execution. Never skips ahead.

</details>

<details>
<summary><b>cognito-to-descope</b> — Migrate applications from AWS Cognito to Descope</summary>

Guides migrations from **AWS Cognito** (User Pools, Identity Pools, and Amplify Auth) to Descope across frontend, backend, and infrastructure. Scans the codebase for every Cognito touchpoint, maps User Pools, App Clients, groups, Lambda triggers, and federated IdPs to Descope concepts, produces a reviewed `migration-plan.md`, then lets you choose plan-only or guided execution. Uses the Descope MCP when available to verify SDK methods, flows, and configuration.

**Use when:**
- "Migrate my app from AWS Cognito to Descope"
- "Replace Amplify Auth with Descope"
- "Our app uses aws-amplify / amazon-cognito-identity-js / aws-jwt-verify — switch to Descope"
- "How do Cognito Lambda triggers / groups / App Clients map to Descope?"

**Covers:**
- Amplify v5/v6 with custom UI or the Authenticator component, Cognito Hosted UI (OAuth PKCE), direct `amazon-cognito-identity-js`, NextAuth.js + Cognito, React Native
- Backend token validation (`CognitoJwtVerifier`, `cognitojwt`, API Gateway authorizers), M2M client credentials, and Identity Pools
- Federated social and SAML login → Descope OAuth and tenant SSO via the SSO Setup Suite; multi-tenant setups → Descope Tenants
- Lambda triggers → Flow steps and Connectors, `cognito:groups` → Descope roles, MFA enrollment
- User import, JIT migration, and Cognito edge cases (`SECRET_HASH`, `FORCE_CHANGE_PASSWORD`, env vars)

**Output:**
- `migration-plan.md` for human review before any code changes
- Optional guided code changes across confirmed auth touchpoints
- Descope Flow, Widget, and Console configuration guidance

**Workflow:** MCP check → codebase analysis → concept mapping → migration plan (human review) → plan-only or guided execution. Never modifies code until you choose guided mode.

</details>

<details>
<summary><b>descope-fga-schema</b> — Author and apply Descope FGA authorization schemas</summary>

Author, edit, and apply Descope FGA schemas using the ReBAC/ABAC DSL. Validates changes via dry run before applying, warns on data loss, and requires user confirmation before modifying live schema. Requires the Descope Management MCP.

**Use when:**
- "/descope-fga-schema"
- "Set up authorization / define roles and permissions"
- "Add team-based access control"
- "Create a new FGA schema"
- "Update my authorization model"
- "Add types/relations/permissions/conditions to my schema"

**Covers:**
- Full DSL grammar (`model AuthZ 1.0`, types, relations, permissions, conditions)
- ReBAC (relationship-based) and ABAC (attribute-based) patterns
- Dry-run validation before applying
- Data loss detection and warnings
- Reading current schema before edits

**Requirements:**
- Descope Management MCP installed and authorized

</details>

<details>
<summary><b>descope-byos-builder</b> — Build React BYOS custom UI on top of Descope flows</summary>

Translate Descope flow JSON exports into working React BYOS screens that call `state.next(interactionId, form)`. Parses real interaction IDs, form-key `name` props, screen names, and subflow loaders from your exported flow JSON — so every generated component is grounded in the actual flow, not guesswork. Includes a 19-entry failure catalog covering every silent-failure mode observed in real BYOS sessions.

**Use when:**
- "Build custom UI over my Descope flow"
- "My BYOS button does nothing" / "session is still anonymous after sign-in"
- "no handler for screen" errors at runtime
- "passkey ceremony aborts" / "WebAuthn hangs"
- Updating a BYOS implementation after the flow changed in the Descope console
- Adding post-auth promotion subflows (e.g. passkey enrollment after login)

**What the skill does:**
- Reads the main flow and every subflow through the Descope MCP Server when connected, otherwise asks for exported flow JSONs, before generating anything
- Runs `parse-flow.mjs` to extract screen names, interaction IDs, input `name` props, next-rules, and subflow loaders
- Generates per-screen React components with correct `state.next(interactionId, payload)` signatures
- Detects shared screen-name collisions and writes router components with documented disambiguation heuristics
- References the failure catalog before diagnosing any "doesn't work" symptom

**Required inputs (skill asks for these before starting):**
- Flow JSON exports — main flow + every invoked subflow, including post-auth promotion subflows
- Descope Project ID + base URL
- Mount point in the React app
- Existing BYOS code paths (if modifying)

**Iron rule:** Ground every BYOS component in the exported flow JSON. Do not guess interaction IDs, output key names, or screen names.

</details>

<details>
<summary><b>descope-flows</b> - Build new Descope flows with the Descope MCP</summary>

Builds a new Descope flow from a Descope flow template: asks what the request leaves open, looks up actions, context keys and connectors live through the Descope MCP, checks the flow with the server, shows what changed from the template, and imports it only after you confirm the project and the flow id. Builds new flows only; it doesn't edit existing ones.

**Use when:**
- "Build a sign-up or sign-in flow with email OTP and Google"
- "Add MFA with an authenticator app for admins only"
- "Sign in with SSO when the email domain has it, OTP otherwise"
- "Block bots with reCAPTCHA before sending the code, and fail closed if it's down"
- "After sign-up, post the new user to our Slack channel"

**What the skill does:**
- Asks about sign-up, failure handling, audience and values only you know before building
- Starts from the closest template and keeps what it does unless you ask otherwise
- Applies security defaults: no account enumeration, fail closed, SSO email binding
- Checks the flow with an `ImportFlow` dry run, diffs against the template, then asks before importing
- Reports what was built, changed, checked, assumed and what to review

**Requirements:**
- Descope MCP installed and authorized

</details>

## Installation

<details>
<summary><b>Using skills CLI</b></summary>

```bash
npx skills add descope/skills
```

</details>

<details open>
<summary><b>Using Claude Code</b></summary>

Add the marketplace and install the plugin:

```
/plugin marketplace add descope/skills
/plugin install descope-skills
```

</details>

<details>
<summary><b>Using Cursor</b></summary>

Install from the Cursor Marketplace. In Cursor, run:

```
/add-plugin descope-skills
```

Or open the Marketplace panel (or visit [cursor.com/marketplace](https://cursor.com/marketplace)), search for **Descope**, and install.

The repo ships a Cursor plugin manifest (`.cursor-plugin/`), so it installs as a single `descope-skills` plugin that bundles every skill under `skills/`.

</details>

## Usage

Skills are automatically loaded by compatible AI agents once installed. Simply describe what you need:

<details>
<summary><b>descope-auth examples</b></summary>

```
Add Descope authentication to my Next.js app
```

```
Help me implement passkey login with Descope
```

```
Set up backend session validation for my Node.js API
```

```
Add OAuth login (Google and GitHub) using Descope
```

</details>

<details>
<summary><b>auth0-to-descope examples</b></summary>

```
Migrate my Next.js app from nextjs-auth0 to Descope
```

```
How do I replace Auth0 Actions with Descope?
```

```
Help me migrate our Auth0 Organizations setup to Descope
```

```
Our Express API uses express-openid-connect — how do we switch to Descope?
```

</details>

<details>
<summary><b>okta-cis-to-descope examples</b></summary>

```
Migrate my React app from @okta/okta-react to Descope
```

```
Our Express app uses @okta/oidc-middleware — how do we switch to Descope?
```

```
How do Okta Sign-On Policies and Authorization Servers map to Descope?
```

```
Help me migrate our Okta Identity Providers (per-tenant SSO) to Descope
```

</details>

<details>
<summary><b>azure-ad-b2c-to-descope examples</b></summary>

```
Migrate my React app from @azure/msal-react and Azure AD B2C to Descope
```

```
Our ASP.NET Core API uses Microsoft.Identity.Web with AzureAdB2C — how do we validate Descope tokens instead?
```

```
How do our B2C custom policies and API connectors map to Descope Flows?
```

```
We have enterprise customers on SAML through B2C — what changes for their IT admins when we move to Descope?
```

</details>

<details>
<summary><b>cognito-to-descope examples</b></summary>

```
Migrate my Next.js app from AWS Amplify Auth to Descope
```

```
Our Express API validates Cognito tokens with aws-jwt-verify — how do we validate Descope sessions instead?
```

```
How do our Cognito Lambda triggers and cognito:groups map to Descope?
```

</details>

<details>
<summary><b>descope-terraform examples</b></summary>

```
Set up Terraform to manage my Descope project
```

```
Create a Descope project with password auth and RBAC using Terraform
```

```
Add an HTTP connector and S3 audit logging to my Descope Terraform config
```

</details>

<details>
<summary><b>descope-byos-builder examples</b></summary>

```
Build custom login screens over my Descope sign-up-or-in flow
```

```
My BYOS submit button does nothing — no errors in the console
```

```
Getting "no handler for screen" after the user clicks Forgot Password
```

```
Session is still anonymous after onSuccess fires
```

```
Add passkey promotion screens that run after the user logs in
```

</details>

<details>
<summary><b>auth-review examples</b></summary>

```
/auth-review
```

```
Audit my app for authentication and authorization vulnerabilities
```

```
Find IDOR and broken access control bugs in this repo
```

```
Run an identity security review before I ship
```

</details>

<details>
<summary><b>descope-fga-schema examples</b></summary>

```
/descope-fga-schema
```

```
Define an FGA schema with users, organizations, and resource-level permissions
```

```
Add a condition to my FGA schema that checks attribute values
```

```
Update my authorization model to support team-based access control
```

</details>

## Compatible Agents

Works with any agent supporting the Agent Skills format:

- [Claude Code](https://code.claude.com) (Anthropic)
- [OpenCode](https://opencode.ai) (OhMyOpenCode)
- [Cursor](https://cursor.com)
- [Cline](https://cline.bot)
- [GitHub Copilot](https://github.com/features/copilot)
- [Windsurf](https://windsurf.com)
- And [36+ more agents](https://github.com/vercel-labs/skills#supported-agents)

<details>
<summary><b>Skill Structure</b></summary>

```
skills/
├── descope-auth/
│   ├── SKILL.md - Main instructions with framework detection
│   └── references/
│       ├── nextjs.md - Next.js App Router patterns
│       ├── react.md - React SPA patterns
│       ├── kotlin.md - Kotlin / Android patterns
│       ├── swift.md - Swift / iOS patterns
│       ├── react-native.md - React Native / Expo patterns
│       ├── express.md - Express login page and middleware
│       ├── fastapi.md - FastAPI dependencies
│       └── backend.md - Node.js/Python validation
├── auth0-to-descope/
│   ├── SKILL.md - Three-phase migration workflow (MCP check, plan, execution)
│   └── references/
│       ├── implementation-nuances.md - Per-framework migration patterns and gotchas
│       └── flows-and-widgets.md - Descope terminology, Flow/Widget guides, console-vs-code
├── okta-cis-to-descope/
│   ├── SKILL.md - Three-phase migration workflow (MCP check, plan, execution)
│   └── references/
│       ├── implementation-nuances.md - Per-framework patterns, OIDC path, scp/scope, gotchas
│       ├── flows-and-widgets.md - Okta→Descope lingo map, Flow/Widget guides, console-vs-code
│       └── backend-sdks.md - Python and Java backend migration patterns
├── frontegg-to-descope/
│   ├── SKILL.md - Three-phase migration workflow (MCP check, plan, execution)
│   └── references/
│       ├── implementation-nuances.md - Per-framework patterns, user export/JIT paths, ReBAC and prehook mapping, gotchas
│       ├── flows-and-widgets.md - Frontegg→Descope lingo map, self-service portal mapping, Flow/Widget guides
│       └── frontegg-detection-patterns.md - Codebase search commands and known Frontegg env vars
├── fusionauth-to-descope/
│   ├── SKILL.md - Three-phase migration workflow (MCP check, plan, execution)
│   └── references/
│       ├── implementation-nuances.md - Per-framework patterns, export queries, password hash mapping, JIT path, gotchas
│       ├── flows-and-widgets.md - FusionAuth→Descope lingo map, self-service and admin surface mapping, Flow/Widget guides
│       └── fusionauth-detection-patterns.md - Codebase search commands and common FusionAuth env vars
├── azure-ad-b2c-to-descope/
│   ├── SKILL.md - Three-phase migration workflow (MCP check, plan, execution)
│   └── references/
│       ├── implementation-nuances.md - B2C feature mapping, claims, user/SSO migration, framework sections
│       ├── flows-and-widgets.md - B2C→Descope lingo map, Flow/Widget guides, console-vs-code
│       ├── backend-sdks.md - .NET, Node.js, Python, Java API validation patterns
│       └── b2c-detection-patterns.md - Code search, read-only Graph discovery, SSO inventory template
├── cognito-to-descope/
│   ├── SKILL.md - Five-phase workflow (analysis, mapping, plan, decision, guided execution)
│   └── references/
│       ├── implementation-guide.md - Amplify v5/v6, React, Next.js, Node.js, Python, and infrastructure patterns
│       ├── flows-widgets-console.md - Cognito→Descope lingo map, Lambda trigger mapping, console-vs-code
│       ├── detection-patterns.md - Codebase search patterns for Cognito usage
│       └── migration-plan-template.md - Structure for the generated migration-plan.md
├── descope-terraform/
│   ├── SKILL.md - Provider setup, common configurations, and guardrails
│   └── references/
│       ├── project-resource.md - Full descope_project schema
│       ├── other-resources.md - descope_management_key and descope_descoper schemas
│       └── connectors.md - All 60+ supported connector types
├── auth-review/
│   ├── SKILL.md - Four-phase workflow, severity scale, guardrails
│   └── references/
│       ├── enumeration.md - Entrypoint patterns across HTTP/GraphQL/WebSocket/RPC/serverless/queues
│       ├── vulnerability-catalog.md - AuthN, tokens, sessions, IDOR/BOLA, OAuth, recovery, MFA, CSRF/CORS
│       ├── authz-matrix.md - Matrix schema and expected-principal inference rules
│       └── report-template.md - Exact report structure and issue-ready finding format
├── descope-fga-schema/
│   └── SKILL.md - DSL grammar, dry-run workflow, data loss guards
├── descope-byos-builder/
│   ├── SKILL.md - Workflow, iron rule, critical rules, collision heuristics, red flags
│   ├── parse-flow.mjs - Node parser: extracts screen tasks, interaction IDs, form-key name props, subflow loaders
│   └── references/
│       ├── byos-component-patterns.md - Core wiring, screen router, skeleton, and common screen examples
│       └── gotchas.md - 19 silent-failure modes with symptom → root cause → fix, plus pre-ship checklist
└── descope-flows/
    └── SKILL.md - Template-first flow build workflow, security defaults, Flow JSON reference
```

</details>

## Getting Started with Descope

1. **Create a free account** on our [Sign Up page](https://www.descope.com/sign-up)
2. **Get your Project ID**: connect the [Descope MCP Server](https://docs.descope.com/mcp/mcp-server) (`https://mcp.descope.com`) and your agent can pick or create a project for you, or copy it from [Settings → Project](https://app.descope.com/settings/project)
3. **Install the skills** via `npx skills add descope/skills` or the `/plugin` command in Claude Code
4. **Ask your AI agent** to integrate Descope authentication or set up Terraform

## Documentation

- [Descope Documentation](https://docs.descope.com)
- [Descope Flows Guide](https://docs.descope.com/flows)
- [Authentication Methods](https://docs.descope.com/auth-methods)
- [API Reference](https://docs.descope.com/api)
- [Terraform Provider](https://registry.terraform.io/providers/descope/descope/latest/docs)
- [Managing Environments with Terraform](https://docs.descope.com/managing-environments/terraform)
- [BYOS (Bring Your Own Screen)](https://docs.descope.com/build/guides/byos/)
- [BYOS Sample App](https://github.com/descope-sample-apps/byos-sample-app)

## Contributing

Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

MIT License - see [LICENSE](LICENSE) file for details.

## About Descope

[Descope](https://www.descope.com) provides passwordless authentication and user management for developers. Build secure, frictionless authentication flows with our no-code Flow Builder and developer-friendly SDKs.

## Support

- [Descope Community Slack](https://www.descope.com/community)
- [Email Support](mailto:support@descope.com)

---

Made with 💜 by [Descope](https://www.descope.com)
