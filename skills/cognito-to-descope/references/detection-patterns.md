# Detection Patterns Reference

Use these patterns during Phase 1 to scan the codebase for all Cognito usage. Run every grep excluding `node_modules`, `.git`, `__pycache__`, `dist`, `.next`, and `build` directories.

---

## 1.1 Architecture Glob Patterns

Read these files first to understand overall system architecture before touching auth-specific files:

```
**/package.json                          (exclude node_modules)
**/requirements.txt
**/pyproject.toml
**/Pipfile
**/docker-compose.yml
**/docker-compose.*.yml
**/serverless.y*ml                       (Serverless Framework)
**/template.y*ml                         (SAM / CloudFormation)
**/*.tf                                  (Terraform)
**/cdk.json                              (CDK app root)
**/cdk/**/*.ts
**/lib/**/*.ts                           (CDK stacks, default layout next to cdk.json; exclude node_modules)
**/bin/**/*.ts                           (CDK app entry, default layout next to cdk.json; exclude node_modules)
**/amplify/auth/resource.ts              (Amplify Gen 2 auth definition)
**/.github/workflows/*.yml
**/Makefile
**/Dockerfile
```

Then find every infrastructure-as-code definition of a user pool:

```
Grep: AWS::Cognito::UserPool|aws_cognito_user_pool|aws-cdk-lib/aws-cognito|aws_cognito
```

`AWS::Cognito::UserPool` also matches `UserPoolClient`, `UserPoolDomain`, `UserPoolGroup`, and `UserPoolIdentityProvider` resources; `aws_cognito` covers Terraform (`aws_cognito_*`) and CDK Python (`aws_cdk.aws_cognito`). Each hit is a resource that the cutover plan must change or remove.

From these files, determine: architecture type (monolith / microservices / serverless / BFF / monorepo), tech stack, service boundaries, deployment model, and monorepo package structure.

---

## 1.2 Package Detection

**JavaScript/TypeScript** — read each `package.json`:

| Package | Stack | Notes |
|---|---|---|
| `aws-amplify` | React/Next.js frontend | `< 6.x` = v5 API, `>= 6.x` = v6 API |
| `@aws-amplify/auth` | React frontend | Usually alongside `aws-amplify` |
| `@aws-amplify/ui-react` | React frontend | Provides `<Authenticator>` component |
| `@aws-amplify/adapter-nextjs` | Next.js | Amplify v6 server-side auth (`runWithAmplifyServerContext`, `aws-amplify/auth/server`) |
| `@aws-amplify/backend` | Amplify Gen 2 | `defineAuth` in `amplify/auth/resource.ts` defines the user pool in code |
| `amazon-cognito-identity-js` | Frontend (lower-level) | Direct `CognitoUserPool`/`CognitoUser` usage |
| `aws-jwt-verify` | Node.js backend | `CognitoJwtVerifier` token validation |
| `jsonwebtoken` + `jwks-rsa` | Node.js backend | Manual JWKS verification — Cognito only if the JWKS URI or issuer points at `cognito-idp` |
| `react-oidc-context` / `oidc-client-ts` | React frontend | OIDC client used by the AWS managed-login quick start — Cognito if the authority is a `cognito-idp` or `amazoncognito.com` URL |
| `@aws-sdk/client-cognito-identity-provider` | Node.js backend | Direct Cognito API calls (`InitiateAuthCommand`, `AdminCreateUserCommand`, etc.) — admin user management or a custom auth UI |
| `@aws-sdk/credential-providers` | Node.js backend | Identity Pool usage |
| `@aws-sdk/client-cognito-identity` | Node.js backend | Identity Pool usage |
| `next-auth` | Next.js | Check for Cognito provider — different migration path |
| `passport` / `openid-client` | Node.js backend | Generic OIDC — Cognito if the issuer or discovery URL points at `cognito-idp` or `amazoncognito.com` |
| `react-native` or `expo` | Mobile | Alongside any Cognito package = Pattern K |

**Python** — read `requirements.txt`, `pyproject.toml`, `Pipfile`:

| Package | Notes |
|---|---|
| `cognitojwt` | Token decode/verify |
| `python-jose` | Manual JWKS-based verification |
| `PyJWT` | Manual JWKS verification (`PyJWKClient`) — Cognito only if the issuer or JWKS URL is a `cognito-idp` URL |
| `pycognito` | Cognito user pool client (sign-in, SRP, token verification) |
| `warrant` | Older predecessor of `pycognito`; same usage |
| `boto3` | Direct Cognito API calls via `client('cognito-idp')` — admin user management or custom auth (may also serve other AWS purposes) |

---

## 1.3 Cognito Pattern Detection (Patterns A–K)

Patterns are not mutually exclusive — multiple can be active simultaneously.

### Pattern A — Amplify v5 + Custom UI

```
Grep: Auth\.signIn\(|Auth\.signUp\(|Auth\.currentSession\(
Files: .ts .tsx .js .jsx
```

`Hub.listen` is not a version signal: v5 imports `Hub` from `aws-amplify`, v6 imports it from `aws-amplify/utils`. Use the `aws-amplify` version in `package.json` to decide between A and B.

### Pattern B — Amplify v6 + Custom UI

```
Grep: from ['"]aws-amplify/auth(/server)?['"]      (client API and Next.js server API)
Grep: fetchAuthSession\(|getCurrentUser\(|signInWithRedirect\(
Grep: runWithAmplifyServerContext|@aws-amplify/adapter-nextjs
Files: .ts .tsx .js .jsx
```

Find the Amplify configuration, wherever it lives:

```
Grep: userPoolClientId|loginWith                    (v6 Amplify.configure keys)
Grep: aws_user_pools_id|aws_user_pools_web_client_id   (aws-exports.js keys, v5 and v6)
Grep: defineAuth\(                                  (Amplify Gen 2, usually amplify/auth/resource.ts)
Glob: **/amplify_outputs.json                       (Gen 2 generated config)
Glob: **/amplifyconfiguration.json                  (Gen 1 config for v6)
Glob: **/aws-exports.js                             (Gen 1 config)
```

A Gen 2 `defineAuth` defines the user pool itself in code (login methods, `externalProviders`, groups, `triggers`) — read it alongside the IaC in 1.1.

### Pattern C — Amplify Authenticator Component (lowest migration complexity)

```
Grep: withAuthenticator\(|<Authenticator|useAuthenticator\(
```

### Pattern D — Cognito Hosted UI (OAuth PKCE redirect)

```
Grep: oauth:                                        (in Amplify.configure calls)
Grep: redirectSignIn|redirectSignOut|responseType.*code
Grep: Auth\.federatedSignIn\(\)                     (v5, no provider argument)
Grep: signInWithRedirect\(\)                        (v6, no provider argument)
Grep: amazoncognito\.com                            (direct hosted UI domain references)
Grep: /oauth2/authorize|/oauth2/token               (fallback for a custom Cognito domain)
```

A custom hosted UI domain (for example `auth.example.com`) does not contain `amazoncognito.com`; the `/oauth2/authorize` and `/oauth2/token` paths catch it. Confirm each hit points at Cognito and not another OAuth server.

**Sub-check for D2 (Cognito as OAuth Authorization Server)**:

```
Grep: ResourceServer|resource_server|customScopes|client_credentials
Grep: COGNITO_DOMAIN|cognitoDomain|auth\.[a-z0-9-]+\.amazoncognito\.com
```

- **D1 — Self-use only** (own login page): migrate to embedded Descope component
- **D2 — OAuth Authorization Server** (external clients redirect to Cognito): migrate to Descope as OIDC provider

### Pattern E — Federated Social / SAML through Cognito

```
Grep: federatedSignIn.*provider|signInWithRedirect\(\{|CognitoHostedUIIdentityProvider   (case-sensitive)
Grep: SignInWithApple|LoginWithAmazon|provider:\s*['"](Google|Facebook|Amazon|Apple)['"]|identity_provider=
Grep: provider:\s*\{\s*custom:                      (v6 SAML/OIDC provider by name)
Grep: externalProviders                             (Amplify Gen 2 defineAuth)
Grep: saml|SAML                                     (in amplify/backend/auth/**)
Glob: **/amplify/backend/auth/**/*.json
```

`SignInWithApple` and `LoginWithAmazon` are Cognito's identity provider names; `Google` and `Facebook` match only as a `provider:` value. Each hit is a social provider or IdP to re-create in Descope.

**Sub-check for E2 (multi-tenant SAML)**:

```
Grep: email\.split\('@'\)|getEmailDomain|identityProvider.*domain|tenant.*saml|saml.*tenant
Grep: identity_provider=                            (in redirect URLs or backend logic)
Grep: pre-signup|pre_signup                         (Lambda for IdP domain validation)
```

- **E1 — Single SAML IdP**: one org, one IdP
- **E2 — Multi-tenant SAML**: email domain → tenant → IdP routing

### Pattern F — Low-level amazon-cognito-identity-js

```
Grep: CognitoUserPool\(|new CognitoUser\(|AuthenticationDetails\(|authenticateUser\(
```

### Pattern G — Cognito Identity Pools (AWS IAM credentials)

```
Grep: IdentityPoolId|CognitoIdentityCredentials|fromCognitoIdentityPool
Grep: identityPoolId                                (in Amplify.configure blocks)
```

### Pattern H — NextAuth.js with Cognito Provider

```
Grep: CognitoProvider|cognito.*next-auth|next-auth.*cognito   (case-insensitive)
Glob: **/pages/api/auth/*nextauth*                 (Pages Router: pages/api/auth/[...nextauth].ts)
Glob: **/app/api/auth/*nextauth*/route.*           (App Router: app/api/auth/[...nextauth]/route.ts)
Grep: NextAuth\(|authOptions                        (shared config, e.g. auth.ts or lib/auth.ts)
```

Square brackets in a glob are a character class, so a literal `[...nextauth]` pattern never matches; the `*nextauth*` form does.

### Pattern I — M2M / Service-to-Service (Client Credentials)

```
Grep: client_credentials|grant_type.*client_credentials
Grep: oauth2/token                                  (without user context)
```

### Pattern J — Multi-tenant

```
Grep: tenantId|tenant_id                            (near auth or user context)
Grep: cognito:groups                                (used for tenant routing, not just roles)
```

Also check `.env` files for multiple `COGNITO_USER_POOL_ID` variants → multiple pools.

### Pattern K — React Native / Mobile

Detected by: `react-native` or `expo` in `package.json` alongside any Cognito package.

---

## 1.4 Special Behaviors Detection

### App Client secret (affects JIT migration)

```
Grep: SECRET_HASH|secretHash|getSecretHash|HMAC    (near Cognito auth calls)
Grep: clientSecret|COGNITO_CLIENT_SECRET           (in .env files)
```

### Custom auth challenge Lambda triggers (complex manual migration)

```
Glob: **/define-auth-challenge*
Glob: **/create-auth-challenge*
Glob: **/verify-auth-challenge*
Grep: DefineAuthChallenge|CreateAuthChallenge|VerifyAuthChallengeResponse
```

### Pre-token-generation Lambda (custom JWT claims → Descope JWT Templates)

```
Grep: TokenGeneration_Authentication|claimsOverrideDetails|claimsToAddOrOverride
Glob: **/pre-token-generation*
```

### Device tracking / remembered devices (no Descope equivalent)

```
Grep: rememberDevice\(|forgetDevice\(|Auth\.rememberDevice|getDevice\(|fetchDevices\(
```

### FORCE_CHANGE_PASSWORD

Users an admin created with a temporary password who never signed in. Find the code that creates or handles them:

```
Grep: NEW_PASSWORD_REQUIRED|completeNewPassword|CONFIRM_SIGN_IN_WITH_NEW_PASSWORD_REQUIRED|TemporaryPassword|adminCreateUser|AdminCreateUser
```

The migration tool's dry run reports only user and group counts, so count these users separately:

```
aws cognito-idp list-users --user-pool-id <id> --filter 'cognito:user_status = "FORCE_CHANGE_PASSWORD"'
```

With JIT password migration, Cognito answers their temporary password with a `NEW_PASSWORD_REQUIRED` challenge (no tokens); the flow treats that as a correct password, collects a new one, sets it, and marks the user migrated. Without JIT they have no usable password in Descope and need a password reset or a passwordless (magic link / OTP) first sign-in. The import tool brings them in active regardless of status.

### Token lifetimes (carry into Descope session settings)

```
Grep: AccessTokenValidity|IdTokenValidity|RefreshTokenValidity|TokenValidityUnits
Grep: accessTokenValidity|idTokenValidity|refreshTokenValidity     (CDK)
Grep: access_token_validity|id_token_validity|refresh_token_validity   (Terraform)
```

If none are set, Cognito's defaults apply (access and ID tokens 60 min, refresh token 30 days). Record the values for the Session Management item in the plan's Manual Steps Checklist.

### Custom Cognito attributes

```
Grep: custom:                                       (catches custom:department, custom:role, etc.)
```

A custom attribute that holds an organization identifier (`custom:tenant_id`, `custom:org`, `custom:company`, `custom:account_id`) is a tenancy signal. Apply decision rule 5 in SKILL.md Phase 2.

---

## 1.5 Full Project Scan

Run all patterns below across the full project:

```
Grep: aws-amplify|@aws-amplify|amazon-cognito-identity-js|aws-jwt-verify|CognitoJwtVerifier|cognitojwt|python-jose|pycognito|from warrant|import warrant

Grep: cognito-idp|amazoncognito\.com|AdminCreateUser|InitiateAuth|admin_create_user|initiate_auth
    (direct Cognito API: boto3 client('cognito-idp'), AWS SDK v3 @aws-sdk/client-cognito-identity-provider
     commands, and issuer / JWKS URLs like https://cognito-idp.<region>.amazonaws.com/<poolId>)

Grep: jwks-rsa|jwksUri|PyJWKClient|jwks\.json       (manual JWKS verification; Cognito if the URL is cognito-idp)

Grep: react-oidc-context|oidc-client-ts|openid-client|passport-openidconnect
    (generic OIDC clients; Cognito if the authority/issuer is cognito-idp or amazoncognito.com)

Grep: Auth\.signIn|Auth\.signOut|Auth\.signUp|Auth\.currentAuthenticatedUser|Auth\.currentSession|Auth\.forgotPassword|Auth\.changePassword|Auth\.updateUserAttributes|Auth\.deleteUser|Auth\.resendSignUp|Auth\.confirmSignUp

Grep: fetchAuthSession|getCurrentUser|signInWithRedirect|useAuthenticator|aws-amplify/auth
Grep: signIn\(|signOut\(
    (generic names also used by next-auth, Firebase, and others: count a hit only if the
     file imports them from aws-amplify/auth)

Grep: Hub\.listen|Amplify\.configure|withAuthenticator|<Authenticator

Grep: federatedSignIn|CognitoHostedUI               (also matches CognitoHostedUIIdentityProvider)

Grep: CognitoUserPool|CognitoUser|AuthenticationDetails|authenticateUser

Grep: cognitoVerifier\.verify|CognitoJwtVerifier\.create

Grep: cognitojwt\.decode|python_jose|from jose

Grep: cognito:groups|cognito:username|cognito:roles

Grep: USER_POOL_ID|UserPoolId|userPoolId|user_pool_id|COGNITO_APP_CLIENT_ID|COGNITO_CLIENT_ID|USER_POOL_CLIENT_ID|userPoolClientId|userPoolWebClientId|aws_user_pools_id|aws_user_pools_web_client_id

Grep: IdentityPoolId|CognitoIdentityCredentials|fromCognitoIdentityPool
```

Read each file found. Understand the pattern — do not just collect file names.

---

## 1.6 Lambda Trigger Files

```
Grep: exports\.handler\s*=|export\s+const\s+handler\s*=|export\s+(async\s+)?function\s+handler\(
    (CommonJS and ESM handlers, in cognito/, triggers/, lambda/, functions/, amplify/)
Grep: def (lambda_)?handler\(event                  (Python handlers, same directories)
Glob: **/cognito-triggers/**
Glob: **/lambda-triggers/**
```

Confirm a handler is a Cognito trigger by the `triggerSource` values it checks:

```
Grep: PreSignUp_|PostConfirmation_|PreAuthentication_|PostAuthentication_|PreTokenGeneration_|TokenGeneration_|CustomMessage_|UserMigration_|DefineAuthChallenge_|CreateAuthChallenge_|VerifyAuthChallengeResponse_|CustomEmailSender_|CustomSMSSender_
```

Then find the infrastructure that wires each trigger to the user pool:

```
Grep: LambdaConfig                                  (CloudFormation / SAM)
Grep: lambda_config                                 (Terraform aws_cognito_user_pool)
Grep: lambdaTriggers|addTrigger\(UserPoolOperation  (CDK)
Grep: cognitoUserPool:                              (Serverless Framework event)
Grep: triggers:                                     (Amplify Gen 2, in amplify/auth/resource.ts)
```

The IaC is the authoritative list: a handler with no wiring is dead code, and a wired trigger may live in another repo. Record each trigger type and what it does.

An existing `UserMigration` trigger means Cognito itself is still migrating users in from a legacy store. Users who have not signed in since it was added are not in Cognito yet and will not appear in a Cognito export. Flag it: those users need a separate import from the legacy store, or JIT against it.

---

## 1.7 Environment Variable Files

```
Glob: **/.env*                                     (includes .env.example / .env.sample)
Glob: **/amplify/team-provider-info.json
Glob: **/amplify/backend/auth/**
Glob: **/amplify_outputs.json
Glob: **/amplifyconfiguration.json
Glob: **/aws-exports.js
```

Read all `.env` files. Note whether `COGNITO_CLIENT_SECRET` is present. Include `.env.example` and `.env.sample`: they hold no secrets to back up, but they list the variable names (`COGNITO_USER_POOL_ID`, `COGNITO_CLIENT_ID`, `USER_POOL_CLIENT_ID`, etc.) that must be renamed to their Descope equivalents.

---

## 1.8 API Gateway Configuration

```
Grep: CognitoUserPoolsAuthorizer|UserPoolArn|CognitoAuthorizer
Files: the IaC files found in 1.1 (serverless.y*ml, template.y*ml, *.tf, CDK lib/ bin/ cdk/)
```

Record which API Gateway type each authorizer belongs to — the migration differs:

```
Grep: COGNITO_USER_POOLS|CognitoUserPoolsAuthorizer|AWS::ApiGateway::Authorizer|aws_api_gateway_authorizer
    (REST API)
Grep: HttpUserPoolAuthorizer|HttpJwtAuthorizer|AWS::ApiGatewayV2::Authorizer|aws_apigatewayv2_authorizer|JwtConfiguration
    (HTTP API)
Grep: x-amazon-apigateway-authorizer               (OpenAPI definition; check its type: cognito_user_pools = REST, jwt = HTTP)
```

- **REST API**: JWT authorizers don't exist on REST APIs, so the Cognito authorizer must be replaced with a Lambda authorizer that validates the Descope session token with the Descope SDK.
- **HTTP API**: keep a JWT authorizer; change its issuer to the `iss` from a real Descope session token and its audience to the Project ID (requires the AWS API Gateway JWT Template, which sets `aud`).

---

## 1.9 Cross-Cutting Dependency Analysis

Go deeper than the auth files themselves. For every auth-related pattern found above, trace its downstream impact.

### Authorization layers

Find all middleware, guards, decorators, or filters that consume Cognito tokens or user context:

```
Grep: req\.user|request\.user|currentUser|getUser
Path: middleware/, guards/, filters/, interceptors/

Grep: roles|permissions|can\(|authorize\(
Context: near auth context

Grep: @UseGuards|@Roles|@AuthGuard|requireAuth
Context: NestJS/Express decorators
```

### Database access patterns

Find how user identity scopes data:

```
Grep: userId|user_id|ownerId|owner_id|createdBy|created_by
Context: database queries, ORM models, migrations

Grep: sub\b
Context: SQL queries or ORM filters (Cognito sub used as FK)

Grep: row.level.security|RLS|policy.*user
Context: Postgres migrations or SQL files
```

### Frontend auth state management

Find how auth state propagates through the UI:

```
Grep: AuthContext|authContext|useAuth\b|AuthProvider
Files: .tsx .jsx
Context: custom implementations

Grep: localStorage.*token|sessionStorage.*token|cookie.*token
Context: token storage location

Grep: redux.*auth|zustand.*auth|recoil.*auth|jotai.*auth
Context: state management integration
```

### Backend service-to-service auth

Find if services pass user identity between themselves:

```
Grep: x-user-id|x-user-email|x-forwarded-user|x-auth-user
Context: HTTP headers

Grep: propagat.*token|forward.*token|pass.*token
Context: service client code

Grep: serviceToken|service_token|internal.*auth
Context: backend code
```

### Third-party integrations relying on identity

Find external services that receive or validate user tokens:

```
Grep: stripe|twilio|sendgrid|segment|mixpanel|amplitude
Context: near auth context or user IDs

Grep: webhook.*user|user.*webhook
Context: identity passed to webhooks

Grep: identityId|identity_id
Context: often Cognito Identity Pool IDs used in third-party calls
```

### Token structure assumptions

Find code making assumptions about JWT claims structure:

```
Grep: \.sub\b|token\.sub|payload\.sub|claims\.sub

Grep: \.email\b|token\.email|payload\.email
Context: backend validation code

Grep: cognito:|token\['cognito
Context: Cognito-specific claim namespacing

Grep: iss\b.*cognito|cognito.*iss\b
Context: issuer checks

Grep: aud\b|audience
Context: token validation (client ID used as audience)
```
