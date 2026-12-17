---
name: cognito-to-descope
description: >
  Migrate apps from AWS Cognito to Descope. Triggers on: AWS Cognito, Amplify Auth,
  CognitoJwtVerifier, aws-jwt-verify, amazon-cognito-identity-js, Auth.signIn,
  Auth.currentSession, fetchAuthSession, cognitojwt, User Pool, App Client,
  cognito:groups, NextAuth with Cognito, "migrating from Cognito", "replace Cognito",
  "switch to Descope". Covers all Cognito integration patterns: Amplify v5/v6 + custom UI,
  Amplify Authenticator component, Cognito Hosted UI (OAuth PKCE), federated
  social/SAML login, direct cognito-identity-js, Cognito Identity Pools,
  NextAuth.js + Cognito, M2M client credentials, React Native, and multi-tenant setups.
  Handles automated codebase scanning, package replacement, code transformation,
  user import, JIT migration, Lambda trigger flagging, API Gateway authorizer swap,
  env var updates, and SECRET_HASH / FORCE_CHANGE_PASSWORD edge cases.
---

# AWS Cognito → Descope Migration Skill

Follow a **deep analysis → planning → optional execution** workflow. Do not modify any code until the user explicitly selects Guided Migration Mode. Use the connected **Descope MCP** (the Descope MCP Server, or the Descope Docs MCP for docs only — see MCP Check) as the source of truth for all Descope-specific information throughout — do not guess at Descope APIs, flows, or configurations.

---

## Workflow Overview

| Phase | Name | Output |
|---|---|---|
| Phase 1 | Deep Codebase & Architecture Understanding | Internal architecture model |
| Phase 2 | Cognito → Descope Concept Mapping (via MCP) | Mapping tables |
| Phase 3 | Generate migration-plan.md | `migration-plan.md` at repo root |
| Phase 4 | Ask user: Plan-Only or Guided Migration Mode? | User decision |
| Phase 5 | Guided Execution (only if user selects it) | Transformed codebase |

Complete Phases 1–3 before asking the user how to proceed.

---

## Full-Stack SDK Model

> **Read this before touching any code.** Mixing up SDK responsibilities — or only migrating one side — is the most common cause of a broken migration.

### Frontend SDK: auth flows, not session validation

The frontend SDK (`@descope/react-sdk`, `@descope/nextjs-sdk/client`) handles:
- Rendering login/signup flows via the `<Descope>` component
- Storing and refreshing the session token on the client
- Exposing `useSession()` and `useUser()` hooks for components
- Triggering logout

> **WARNING: The frontend SDK does NOT validate tokens.** Never use frontend hooks or client-side session state as your authorization gate on the server. A user who manipulates client state would bypass all authorization.

### Backend SDK: session validation and all server-side trust

The backend SDK (`@descope/node-sdk`, `descope` Python package, `@descope/nextjs-sdk/server`) handles:
- Validating every incoming session token on every protected API request
- Extracting verified user identity (`sub`, `email`, `roles`, `tenants`, custom claims)
- All user management operations (create, update, delete; assign roles; manage tenants)
- Global sign-out

> **CRITICAL: Every protected endpoint must validate the session token using the backend SDK.** `descopeClient.validateSession(token)` verifies the JWT signature, expiry, and issuer. If this call does not throw, the token is valid. If it throws, reject the request immediately.

Required env vars:
- `DESCOPE_PROJECT_ID` — always required for session validation
- `DESCOPE_MANAGEMENT_KEY` — required only for management operations. Never expose in frontend code or client-accessible env vars.

### Token flow

```
[User] → signs in via <Descope> component (frontend SDK)
       ← receives session token (JWT) + refresh token

[Frontend] → attaches session token to every API request
             Authorization: Bearer <session_token>

[Backend middleware] → calls descopeClient.validateSession(token)
                     ← returns verified claims: { sub, email, roles, tenants, ... }
                     → sets req.user from verified claims only

[Route handler] → reads req.user (never re-reads the raw token)
               → applies authorization logic using verified claims
```

> **Never decode the JWT manually on the backend** (e.g., `Buffer.from(token.split('.')[1], 'base64')`) as a substitute for validation. Manual decoding skips signature verification. The only exception is peeking at the `iss` claim for dual-validation routing during cutover — and even then the token must still be fully verified afterward.

> **AWS API Gateway authorizers**: Check which API type the Cognito authorizer is on.
> - **HTTP API** (JWT authorizer, e.g. `HttpUserPoolAuthorizer`): the JWT authorizer is not Cognito-specific, so keep it. First apply the **AWS API Gateway** JWT Template (Project Settings → JWT Templates): Descope doesn't set `aud` by default, and without a template `iss` may be the bare Project ID, which a JWT authorizer can't use. Then set the authorizer's issuer to the `iss` copied from a real session token issued after the change (for example `https://api.descope.com/<DESCOPE_PROJECT_ID>`) and its audience to the Descope Project ID.
> - **REST API** (`COGNITO_USER_POOLS` authorizer, `CognitoUserPoolsAuthorizer`): REST APIs have no JWT authorizer type. Replace it with a Lambda authorizer that validates the token with the Descope SDK.

### Next.js client/server split

Using the wrong import path in the wrong context fails silently or leaks server secrets. **This is the most common source of errors in Next.js migrations — read carefully.**

| Context | Correct hook/function | Wrong (do not use here) |
|---|---|---|
| Client components (`'use client'`) | `useSession()`, `useUser()` from `@descope/nextjs-sdk/client` | `session()` — that's server-only |
| Server components, API routes | `session()` from `@descope/nextjs-sdk/server` | `useSession()` — hooks don't run on the server |
| Next.js middleware (App Router) | `authMiddleware` from `@descope/nextjs-sdk/server` | — |

> **CRITICAL: `session()` is a server-only function. `useSession()` / `useUser()` are React hooks for client components.** Migrating a client component that calls `useSession()` by replacing it with `session()` will cause a runtime error or return stale/unvalidated data. Always check `'use client'` at the top of the file — if it's there, use hooks.

> **Never import from `@descope/nextjs-sdk/server` in a client component** — it will break the build or leak the management key.
> **Never import from `@descope/nextjs-sdk/client` in a server component or API route** — session state from the client bundle is not validated and cannot be trusted.

> **WARNING: If `DESCOPE_MANAGEMENT_KEY` is in a client-accessible env var (prefixed `NEXT_PUBLIC_`, `VITE_`, or `REACT_APP_`), flag it immediately as a critical security issue.** Management keys have full read/write access to all users in the project.

### Session refresh in Next.js

Descope session tokens **refresh automatically** — the SDK handles this transparently with no polling or manual setup needed. However, if a server action updates user attributes (name, email, custom claims) and the UI needs to reflect the change immediately without a page reload, the client must trigger a manual refresh:

```tsx
// Profile update pattern — client component
'use client';
import { useDescope } from '@descope/nextjs-sdk/client';

const { refresh } = useDescope();

async function handleProfileSave(formData: FormData) {
  await updateProfileServerAction(formData); // your server action
  await refresh(); // pull updated claims into session immediately
}
```

> **Note**: `appClient.updateSession()` (Cognito/NextAuth pattern) has no direct server-side equivalent in Descope. The correct pattern is either: (a) call `useDescope().refresh()` client-side after the server action returns, or (b) accept a lag until the next automatic session refresh (at most the Session Token Timeout set in Project Settings → Session Management). Plan profile-editing pages as client components when immediate token claim updates are required.

---

## MCP Check (BLOCKING — Run Before Everything Else)

Before doing anything else, check which Descope MCP is connected:
- **Descope MCP Server** — call `docs_search` with a simple query (e.g., "session validation").
  It searches the docs and can also read and change the Descope project.
- **Descope Docs MCP** (docs only) — call `search-descope-docs`.

**If the Descope MCP Server is connected:** continue to the pre-migration discovery questions.

**If it isn't**, show this message and use `AskUserQuestion`:

> **Connect the Descope MCP Server.** This skill uses it to check current SDK methods and
> features, and it can read your Descope project and make management changes to it with your
> approval. Without it, guidance may be stale. Server URL `https://mcp.descope.com` (other
> regions and client setup: https://docs.descope.com/mcp/mcp-server).
>
> For docs lookups only, you can connect the Descope Docs MCP instead:
> `https://docs-mcp.descope.com/mcp`.
>
> **Connect it before we continue, or proceed without it?**

- Connect: pause and wait. Once they confirm, re-check by calling `docs_search`, then
  `search-descope-docs` if that fails. If only the Docs MCP responds, continue as "Proceed with
  only the Docs MCP" below.
- Proceed with only the Docs MCP: use it for doc lookups; the Console setup stays manual.
- Proceed with neither: flag any SDK-specific answers as "based on last known documentation —
  verify against the current SDK."

**Changes through the Descope MCP Server.** Name the project on every call: `projectId` on the
`*_read` / `*_write` tools, `args.projectId` on `session` actions. Use the Project ID the user
confirmed for this migration (collected in the Phase 5 pre-flight, and the app's
`DESCOPE_PROJECT_ID` once set). Get the user's approval for each change before making it. If the
`session` tool lists the `selectProject` and `elevate` actions, also select the project before the
first change and elevate (`session` → `elevate`) after each approval. If the user declines, skip the
change. If any other step fails, leave it in the Manual Steps Checklist (section 10 of
`migration-plan.md`) for the user to do.

Do not continue until this step is resolved. Then ask the pre-migration discovery questions below before proceeding to Phase 1.

---

## Pre-Migration Discovery Questions

Before beginning Phase 1 analysis, use the **AskUserQuestion** tool to ask the following questions. These answers shape the entire migration plan — ask them all in a single prompt so the user can respond in one go.

Questions 1, 2 and 4 are **required** — always ask them. Ask question 3 too unless the user has already said they have no enterprise SSO: these questions come before the codebase scan, so you can't tell yet whether SSO is in use. `AskUserQuestion` takes at most four questions per call, so any question you add (tenancy, Descope project, password handling) goes in a **second** call — never drop a required question to make room.

```
I have a few quick questions before diving into the analysis — your answers will shape the migration plan:

1. **Auth UX preference**: Would you like to embed Descope flows directly in your app (users never leave your UI), or keep a redirect-based OIDC/OAuth experience (users redirect to Descope-hosted pages and back)?

2. **Low-code vs code changes**: Do you prefer configuring auth behavior through the Descope Console and pre-built widgets (less code, visual configuration), or do you want full programmatic control (more code, full flexibility)?

3. **Enterprise SSO** (skip if not applicable): Do you have SAML or OIDC-based enterprise SSO today? If yes, would you prefer a no-code setup via the Descope SSO Setup Suite, or do you want to configure it programmatically?

4. **User volume**: Roughly how many users will be migrated? Options: **Test/demo only** · **Under 50k** · **50k or more**
```

Record the answers in the architecture model and use them throughout:
- **Embed flow**: Use `<Descope flowId="..." />` everywhere (no OIDC endpoints needed). **OIDC redirect**: Use Descope as an OIDC provider — configure Applications in Console.
- **Low-code preferred**: Recommend Console-based flow configuration, Descope User Management Widget, and SSO Setup Suite wherever possible over programmatic equivalents.
- **User volume** — every plan must recommend a strategy for the bucket chosen:
  - **Test/demo only**: no import. Recreate the test users in Descope with a seed script (see "Cognito tooling during the transition" in Phase 5).
  - **Under 50k**: import users with the Descope migration tool. It keeps standard and `custom:*` attributes, turns groups into roles, and stores the Cognito `sub` and username in custom attributes named `sub` and `username`, which must be created in Descope before the import. Its limits (email-only login IDs, every user activated regardless of status, every group becomes a project-level role, no tenant logic) are in `references/implementation-guide.md`. For passwords, recommend **JIT migration** via a Generic HTTP Connector when password continuity matters (Cognito stays up for a transition window; the App Client must allow `ALLOW_USER_PASSWORD_AUTH`, and an App Client with a secret needs the `SECRET_HASH` handling in `references/implementation-guide.md`). The JIT Flow calls Cognito when the user is missing or a `passwordMigrated` custom attribute is not `true`. The import never sets that attribute, so treat unset as not migrated; branching on whether the user exists would mean no imported user ever reaches the Cognito check. Otherwise a password reset or passwordless sign-in on first login. No CSM involvement needed.
  - **50k or more**: same as above, plus flag early that they should reach out to their Descope CSM to coordinate the migration cutover. A Cognito Post authentication trigger can also create each user in Descope as they sign in during the cutover window (user record only: no trigger receives the password, so password continuity still needs JIT).

> **Opportunistic Console/flows prompting (throughout all phases)**: Whenever you find server-side code that generates emails, initiates SSO, or manages user journeys, ask whether it could instead be handled by a Descope Flow or Console configuration. Flows can replace custom code for OTP delivery, magic links, password reset, SSO routing, MFA enrollment, and more. Ask before assuming code-based migration is required.

---

## Phase 1: Deep Codebase & Architecture Understanding

Build a complete picture of the system's architecture and understand how authentication is woven through every layer of the codebase — not just the auth files.

Use the grep and glob patterns in `references/detection-patterns.md` for all scanning steps. That file contains every pattern for Phases 1.1–1.9.

### What to produce

Consolidate findings into this internal architecture model before moving to Phase 2:

```
ARCHITECTURE MODEL (internal — feeds into migration-plan.md)

System type: [monolith / microservices / serverless / BFF+SPA / etc.]
Services: [list each deployable unit with its role]
Auth flow: [describe login → token → API call path in plain English]
Token storage: [localStorage / httpOnly cookie / memory / secure storage]
Session model: [stateless JWT / server-side sessions / hybrid]

Cognito integrations: [plain-language description of each integration detected, with specific files — e.g., "Amplify v6 custom sign-in UI — src/auth.ts:12", "Cognito Hosted UI acting as OAuth Authorization Server for external clients — src/App.tsx:45", "NextAuth.js with Cognito provider — pages/api/auth/[...nextauth].ts:1"]
Special behaviors: [client secret / Lambda triggers / device tracking / etc.]

Cross-cutting auth dependencies:
  - Authorization middleware: [files and what they check]
  - Database user scoping: [tables/columns using Cognito sub or username]
  - Frontend auth state: [how user context flows through components]
  - Service-to-service: [how identity propagates between services]
  - Third-party integrations: [external services receiving user identity]
  - Token claim assumptions: [specific claims accessed in code]

Risk surface:
  - HIGH: [things that break silently if token structure changes]
  - MEDIUM: [things requiring code changes beyond auth files]
  - LOW: [things with clear automated migration paths]
```

Read each file found by search patterns. Understand the pattern — do not just collect file names.

**Pattern reference**: `references/detection-patterns.md` — Patterns A–K with all grep commands, special behaviors, full project scan, Lambda trigger detection, env var files, API Gateway config, and cross-cutting dependency analysis.

---

## Phase 2: Cognito → Descope Concept Mapping

Query the connected Descope MCP (`docs_ask_question` / `docs_search` on the Descope MCP Server, or `ask-question-about-descope` / `search-descope-docs` on the Docs MCP) for each concept found in Phase 1. Only include concepts actually present in this codebase — do not generate generic tables.

### Descope Tenant Model — Read Before Mapping Any Multi-Tenancy Pattern

This is the most commonly misunderstood concept in Cognito → Descope migrations. Internalize it before producing any concept mapping table.

**What a Descope Tenant is:**
A Tenant represents a customer organization inside a B2B multi-tenant application. Within a single Descope Project, each Tenant:
- Groups users who belong to the same organization
- Can carry its own SSO configuration (a per-tenant SAML or OIDC connection)
- Scopes roles and permissions per organization — a user can be `admin` in Tenant A and `viewer` in Tenant B simultaneously
- Appears in the validated JWT as `tenants: { "<tenantId>": { roles: [...], permissions: [...] } }`
- Enables per-org login flow customization and domain-based SSO routing

**Cognito has no direct equivalent.** The closest analog is a User Pool Group that is associated with an external IdP for a specific customer org — but even that is not a 1:1 mapping. Use this table to determine what to map to what:

| Cognito Pattern | What It Is | Descope Equivalent |
|---|---|---|
| User Pool | The entire auth namespace for the application | Descope **Project** (not a Tenant) |
| User Pool Group used for capabilities (`admin`, `editor`, `viewer`) | RBAC — describes what a user *can do* | Descope **Roles** |
| User Pool Group used for org identity (`acme-corp`, `tenant_123`, `org_456`) | Org isolation — describes *who the user belongs to* | Potentially a Descope **Tenant** — requires analysis |
| User Pool Group linked to a SAML/IdP for one customer org | Closest Cognito analog to a Descope Tenant | Descope **Tenant** with an SSO connection |
| Separate User Pool per customer org (Pool-per-tenant pattern) | Each pool is one org's namespace | One Descope **Tenant** per pool, all within a single Project |

**Decision rule — apply to every `cognito:groups` usage found in Phase 1:**

1. Group values are capability names (`admin`, `read-only`, `billing-admin`) → map to **Descope Roles**. Tenants are not involved.
2. Group values are organization identifiers (`acme`, `tenant_123`, a UUID, a company name) → analyze whether **Descope Tenants** are appropriate.
3. Multiple User Pools, one per customer org → map each pool to a **Descope Tenant** inside one Project.
4. A User Pool Group is linked to a per-customer SAML IdP → map to a **Descope Tenant** with an SSO connection configured.
5. A custom attribute holds an organization identifier (`custom:tenant_id`, `custom:org`, `custom:company`, `custom:account_id`) → recommend **Descope Tenants** by default when users are grouped by it or data is partitioned by it (it is stored on records, filtered on, or put into the token). Keep it as a plain custom attribute only if it is informational and nothing is scoped by it. Give the same recommendation every time for the same evidence.

**Signals in Phase 1 that indicate Descope Tenants are needed:**
- `cognito:groups` values that look like org names or IDs rather than permission levels
- Pre-signup or pre-auth Lambda that validates email domain to route to a per-org IdP
- `identity_provider=<orgName>` in Hosted UI redirect URLs
- Multiple `COGNITO_USER_POOL_ID` variants in env files (one per customer or environment)
- Adjacent code mapping group names to customer records in a database
- A custom attribute holding an org identifier (`custom:tenant_id`, `custom:org`, `custom:company`), especially when it is copied into tokens by a pre-token-generation Lambda or stored on database records

**If none of these signals are present:** all `cognito:groups` usage is capability-based → map everything to Descope Roles. Skip any Tenant-related steps in the migration plan.

**When capability groups and tenants are both present, ask — don't decide — the role scope.** Cognito groups are pool-wide, so an `admin` group today can act on every organization's users. Use `AskUserQuestion`:
- **Project-level roles** (recommended default — keeps Cognito parity): `admin` stays global; tenants only record membership.
- **Tenant-scoped roles**: `admin` becomes admin of one tenant only. This changes product behavior (a global admin loses access to other tenants), so it needs the user's explicit choice.

If the current behavior lets one organization's admin act on another organization's users, list that under trade-offs and considerations either way. Also ask how users join an existing tenant (invite, verified email domain, or free sign-up), since Cognito apps often derive it from a user-supplied value.

---

### What to Map

Map the following for each concept found:

- **Core identity concepts**: User Pool, App Client, User Pool Groups (resolve to Roles vs. Tenants using the decision rule above), custom attributes, `sub`, `cognito:username`, `cognito:groups`
- **Authentication methods**: Email+password, MFA (TOTP/SMS), Hosted UI, social providers, SAML (single and multi-tenant), custom auth challenges, client credentials (M2M), device tracking
- **Token and session model**: issuer change, audience change, claims that change / disappear / are added, validation SDK changes, session refresh
- **Lambda triggers → Descope equivalents**: query MCP for each trigger found in Phase 1; map to Flow conditions, webhooks, JWT Templates, or custom Flow steps
- **Infrastructure**: API Gateway authorizer, Identity Pools, Cognito as OIDC provider
- **System-level impact**: for each cross-cutting dependency from Phase 1.9, document what changes (middleware, DB scoping, frontend auth state, service-to-service, third-party integrations)

### SSO / Enterprise Federation — SSO Setup Suite First

> **Value prop**: Before mapping any SAML or OIDC SSO pattern to programmatic SDK calls (`management.sso.configureOIDCSettings()`, `management.sso.configureSAMLSettings()`, etc.), always present the **Descope SSO Setup Suite** as the recommended path.
>
> The SSO Setup Suite is a self-service portal where a customer's IT admin configures their own SAML/OIDC connection (and SCIM) for their tenant. You open it with a generated link from the tenant's page in the Console, the Tenant Profile widget, or the SDK — no code deployment required. This is especially valuable for B2B apps where each customer org manages their own IdP. It is a paid-plan feature: say so when you recommend it.
>
> Enterprise SSO in Descope always lives on a tenant, even with a single IdP: map each SAML/OIDC connection to a Tenant with an SSO configuration.
>
> - **When to recommend SSO Setup Suite**: Any time Cognito SAML or OIDC identity providers, or `management.sso.*` calls are detected.
> - **When programmatic config is still needed**: If SSO connections must be created/updated via API (e.g., automated provisioning in a multi-tenant onboarding flow), document both options and let the user choose.
>
> In the migration plan, under every SSO-related section, lead with: *"Descope's SSO Setup Suite handles this configuration through the Console with no code changes required. If you need automated/programmatic SSO provisioning, the management SDK can also do this — see below."*

**Domain verification and org routing**: If the codebase reads an organization identifier (a `custom:tenant_id`-style attribute, an org-named group, or a claim added by a pre-token-generation Lambda), map the org to a Descope Tenant. The user's tenant IDs are then in the `tenants` claim. The currently selected tenant is in `dct` (a tenant ID, not a domain), which is set only when the user belongs to a single tenant or after `selectTenant(tenantId)` or the Switch Tenant flow component. Don't compare `dct` with email domains: routing a user to a tenant by email domain comes from the tenant's configured domains and SSO settings. Flag this field change explicitly in the concept mapping table and in Section 6 (Code-Level Changes) of the migration plan.

### MFA Enrollment

When MFA is detected (TOTP, SMS, or device-based), do not default to mapping it as a separate standalone flow. Instead:

1. Ask the user (via **AskUserQuestion**): *"Your current setup has MFA as a separate step. Would you like to integrate MFA enrollment directly into the main sign-up/sign-in flow (recommended — fewer user journeys to maintain), or keep it as a separate enrollment flow or sub-flow?"*
2. If integrated: document MFA as a step inside the main "Sign-Up or In" flow in Descope.
3. If separate: document as a dedicated sub-flow that the main flow invokes after initial authentication.

> **TOTP enrollments cannot be migrated** (Cognito doesn't export the seeds), so users with an authenticator app must re-enroll after migration. **SMS OTP carries over** for users whose phone number is imported as verified, which the migration tool does when Cognito's `phone_number_verified` is `true`; never mark unverified numbers verified. Flag both prominently in Section 7 (Trade-offs, Considerations & Edge Cases).

**Reference**: `references/implementation-guide.md` for framework-specific before/after patterns and additional context per integration type.

---

## Phase 3: Generate Migration Plan

Write `migration-plan.md` at the root of the repository. This is a distribution-quality document — usable by any engineer on the team without additional context.

> **Output language rule**: Never reference internal pattern codes (A, B, C, D1, D2, E1, E2, F, G, H, I, J, K) in any user-visible output — not in the migration plan, not in step descriptions, not in summaries. Pattern codes are internal routing keys for this skill only. Describe what was found in plain English: instead of "Pattern D2 detected," write "Your Cognito User Pool is currently acting as an OAuth Authorization Server — external clients redirect to it for authorization."

The plan has 10 sections:

| Section | Content |
|---|---|
| 1. Executive Summary | Current state, target state, migration strategy, key trade-offs and considerations |
| 2. Current Architecture Analysis | System architecture, auth flow diagram, integration points table, dependencies |
| 3. Concept Mapping | Tables from Phase 2 — tailored to what was actually found; token claims before/after |
| 4. System Impact Analysis | APIs/auth layers, frontend apps, backend services, data layer, third-party integrations |
| 5. Step-by-Step Migration Plan | Phases A–H: project setup, user migration, backend, frontend, auth layers, data, infra, cutover |
| 6. Code-Level Changes | Files-to-modify table (file:line, change, complexity); cross-cutting patterns with before/after |
| 7. Trade-offs, Considerations & Edge Cases | Trade-offs and considerations table (consideration, severity, trigger, mitigation); hidden dependencies |
| 8. Testing Strategy | Unit tests, integration tests, manual auth flow checklist, regression areas |
| 9. Rollout Plan | Pre-cutover, cutover, post-cutover steps; monitoring; fallback |
| 10. Manual Steps Checklist | Console setup, connectors, attribute schema, Lambda triggers, JWT Templates, API Gateway, Identity Pools, M2M, email templates |

**Full template with all placeholder text and table structures**: `references/migration-plan-template.md`

After writing `migration-plan.md`, confirm its location to the user.

---

## Phase 4: Interactive Decision Point

After generating `migration-plan.md`, present this message to the user verbatim:

---

**Your migration plan is ready at `migration-plan.md`.**

It covers your full architecture, all Cognito patterns detected, concept mappings, code-level changes, trade-offs and considerations, and a phased rollout plan.

**What would you like to do next?**

**Option 1 — Plan-Only Mode**
You review and execute the migration yourself using the plan as your guide. Suggested approach:
- Open `migration-plan.md` alongside the Descope MCP for reference
- Work through the phases in order — the manual steps checklist is your primary driver
- The plan includes exact file paths and before/after patterns for each code change

**Option 2 — Guided Migration Mode**
I implement the migration with you step-by-step:
- Each step is explained before any code is changed
- I show you diffs and ask for confirmation before proceeding
- We work through phases in order, never making large blind changes
- I reference your codebase patterns and the Descope MCP throughout

Which would you like?

---

Do not make any code changes until the user explicitly selects Option 2.

---

## Phase 5: Guided Execution Rules

Only enter this phase if the user selects Option 2.

### Pre-execution clarification questions

Before writing any code, use **AskUserQuestion** to resolve the following — ask all applicable questions in a single prompt based on what was detected in Phase 1:

```
Before we start making changes, I want to confirm a few things so the migration fits your preferences:

[Ask only the questions relevant to what was found in Phase 1]

1. **User management UI** (if management API calls detected — updateUser, updateAttributes, etc.):
   Would you prefer to handle user profile management through Descope's pre-built User Management Widget (no code), or keep it code-based?

2. **MFA enrollment** (if MFA patterns detected):
   Would you prefer MFA to be part of the main sign-up/sign-in flow, or remain as a separate enrollment step?

3. **Server-side auth operations** (if server-side email sending, SSO initiation, or user lifecycle calls detected):
   Some of these operations might be replaceable with a Descope Flow step — would you like me to flag those before migrating them to SDK calls?

4. **Unfamiliar files** (if bootstrap, init, or setup scripts with auth config were found — e.g., bootstrap.mjs):
   [Name the specific file(s)] — what does this file do? Understanding its purpose will help me migrate it correctly.
```

**Write the answers back into the plan.** After the pre-execution questions are answered, and before Step 1, update `migration-plan.md` to match: the decisions table, the trade-offs and considerations, and the Section 10 Manual Steps Checklist (remove open items the answers settled). The plan is the checklist the user follows after you finish, so it must reflect every decision made in this session.

> **Never guess the intent of infrastructure or bootstrap files.** If a file like `bootstrap.mjs`, `seed.ts`, or `init-auth.js` contains auth configuration or management calls, ask what it does before migrating it.

> **SDK method accuracy**: Never hedge method names with phrases like "verify the exact method name in the SDK type declarations." Use the connected Descope MCP (`docs_ask_question` on the Descope MCP Server, or `ask-question-about-descope` on the Docs MCP) to look up the correct method name before writing any code that calls a Descope SDK method.

### Cognito tooling during the transition

Cognito keeps running until cutover is done (and through any JIT window). So during execution:
- **Don't delete or rewrite Cognito-side artifacts**: Lambda triggers, IaC (SAM, CDK, CloudFormation, Terraform), and Cognito seed, admin or ops scripts. List them in the plan's decommission step instead.
- **Add Descope equivalents alongside**, e.g. a new `seed-descope` script next to the Cognito seed script, not in place of it.
- **Keep fixture data consistent.** If app data is keyed by the Cognito `sub` and you write a Descope dev seed, give seeded users the same mapping the real import uses (e.g. the migration tool's `sub` custom attribute, which holds the Cognito `sub`), or state in the script and the plan that the mapping is left out and which records it orphans.

### Execution principles

1. Never make large blind changes. One step at a time. One file at a time where possible.
2. Before each step: state what you are about to do, which file(s) are affected, and why.
3. After each step: show the diff. Ask "Does this look right? Should I continue to the next step?"
4. If a step fails or produces unexpected output: stop. Diagnose before proceeding.
5. Continuously reference the existing codebase patterns and the Descope MCP.
6. Never skip the manual steps — flag them explicitly. They are not optional.

### Execution order

1. **Pre-flight**: Confirm the Descope Project ID with the user. Ask the user to put secrets (`DESCOPE_MANAGEMENT_KEY`, AWS access keys) into the `.env` files themselves; never ask them to paste secrets into the chat. Back up all `.env` files.
2. **User migration**: Create the custom attributes the import and JIT need (`sub`, `username`, `passwordMigrated`), then run the descope-migration dry run → confirm → live run (or deploy the JIT flow).
3. **Install the Descope SDK** alongside the Cognito packages.
4. **Session cutover prep**: Deploy dual-validation middleware (it still needs the Cognito verifier, e.g. `aws-jwt-verify`).
5. **Environment variables**: Add the Descope variables to the `.env` files; keep the Cognito ones until decommission.
6. **Code transformation**: Work through files from `migration-plan.md` in order.
7. **Verification**: Re-scan for remaining Cognito references; produce final checklist.
8. **After cutover and the JIT window**: Remove the dual-validation path, the Cognito packages and the Cognito env vars. List this in the plan's decommission step if it falls outside this session.

### Step format

```
[Step N of M] Updating [file]

What this step does:
[plain English description]

Changes:
[show the specific edit — before/after or diff]

This affects:
[downstream impact if any — e.g., "req.user.id is still available after this change"]

Ready to apply? (yes / skip / show me more context)
```

### Completion format

```
## Migration Complete

Integrations migrated: [for each, a plain-language description of what was migrated and its status — e.g., "Amplify v6 custom sign-in → Descope Flow component: AUTOMATED", "Cognito as OAuth Authorization Server for external clients → Descope OIDC Application: MANUAL"]
Files transformed: [N]
Packages removed: [list]
Packages added: [list]
Env files updated: [list] (.cognito-backup files preserved)
Users imported: [result from migration tool, or "JIT — no bulk import"]

Remaining manual items (from migration-plan.md Section 10):
[repeat the checklist with any already-completed items checked off]

Re-scan for remaining Cognito references:
[list any found with file:line]
```

**Full code reference for all execution steps**: `references/implementation-guide.md` — user migration commands and tool limits, dual-validation middleware (Node.js + Python), package replacement, all code transformation patterns, env var handling, hosted UI/federation paths, and infrastructure changes.

---

## References

| File | Contents |
|---|---|
| `references/detection-patterns.md` | All Phase 1 grep/glob patterns: architecture globs, package detection, Patterns A–K, special behaviors, full project scan, Lambda triggers, env vars, API Gateway, cross-cutting dependency analysis |
| `references/migration-plan-template.md` | Full `migration-plan.md` template with all 10 sections, placeholder text, table structures, and agent instructions |
| `references/implementation-guide.md` | Complete implementation reference: architecture & flow differences, 14 Cognito-specific gotchas, feature mapping (RBAC, multi-tenancy, Lambda triggers, MFA, user migration, M2M), framework-specific before/after patterns (Amplify v5/v6, React, Next.js, Node.js/Express, Python/Flask), dual-validation middleware, JIT migration with SECRET_HASH proxy, infrastructure changes, env var handling, and full migration checklist |
| `references/flows-widgets-console.md` | Cognito → Descope terminology mapping, Flows/Widgets/SSO Setup Suite overview, Lambda trigger → Flow step mapping, and Console-vs-code decision guide |
