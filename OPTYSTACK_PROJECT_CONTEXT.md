# OptyStack --- Engineering Project Context

> **Purpose:** Interview reference for explaining the OptyStack product,
> architecture, engineering decisions, delivery workflow, and areas of
> personal ownership.
>
> **Confidentiality:** This is a high-level, sanitized project
> summary---not a source-code release or deployment guide. The
> underlying application repository is proprietary. Do not publish this
> document, its metrics, or any project details publicly unless the
> company/authorized owner has explicitly approved that disclosure.
> Never add credentials, customer names, tenant data, production URLs,
> internal hostnames, bucket names, exact infrastructure paths, private
> API endpoints, or screenshots from production.
>
> **Accuracy rule:** Distinguish what is implemented in the codebase
> from what is a reported product metric or personal experience. Do not
> claim that every capability is deployed for every customer or that you
> personally built every module.

------------------------------------------------------------------------

## 1. Product overview

OptyStack is a multi-tenant SaaS management and access-management
platform. It helps organizations get visibility into the cloud
applications their employees use, understand application spend and
license utilization, manage access, and automate parts of the
application lifecycle.

The product brings application inventory, usage and cost information,
identity/access workflows, reporting, and alerts into a single
administrative experience.

### Product capabilities represented in the codebase

-   **Application inventory and integrations:** Connect external SaaS
    providers and retrieve organization, account, user, license, and
    related metadata.
-   **Spend and license visibility:** Store subscription and license
    information, costs, quantities, and renewal dates; surface reporting
    and usage views.
-   **Application access management:** Manage connected applications,
    access policies, user lifecycle actions, and SSO-related
    configuration.
-   **SSO and identity controls:** SSO configuration and activity,
    access policies, conditional access concepts, and identity-provider
    integration.
-   **SaaS discovery:** Browser-agent-based discovery of application
    domains, supporting visibility into shadow IT and unapproved
    applications.
-   **Alerts and budgets:** Alert rules and alert records for events
    such as budget thresholds, renewals, license utilization, security,
    and discovery.
-   **Administration and tenancy:** Organization onboarding, user and
    role management, plan/billing administration, and
    organization-scoped data.
-   **Invoice-assisted subscription updates:** AI-assisted extraction of
    subscription information from invoice documents or invoice email
    content, with uncertain fields available for review.

### Product metrics --- use only if current and approved

My interview-preparation notes record **86 connected applications** and
**SSO for 25 applications** at the time those notes were prepared. These
are product figures, not counts derived from this repository snapshot.
The repository README contains an older "50+ integrations" description,
so use the latest company-approved figure when speaking externally.

------------------------------------------------------------------------

## 2. Technology stack

  -----------------------------------------------------------------------
  Layer                               Technologies evidenced in the
                                      project
  ----------------------------------- -----------------------------------
  Web framework                       Next.js App Router

  Language                            TypeScript

  UI runtime                          React 19

  Styling and UI                      Tailwind CSS 4, Radix UI, custom
                                      components

  Data visualisation                  Chart.js, Recharts

  Tables                              TanStack React Table

  Database                            PostgreSQL

  ORM and schema                      Prisma ORM

  Authentication                      NextAuth.js / Auth.js v4 patterns,
                                      Prisma adapter, credentials and
                                      OAuth providers

  Identity / SSO                      Keycloak integration and custom
                                      Keycloak extension code

  Cloud services                      AWS services including S3, SQS,
                                      Lambda, IAM and CloudTrail SDK
                                      integrations; EC2 is part of the
                                      reported deployment environment

  AI                                  OpenAI API / SDK for structured
                                      invoice extraction

  Monitoring                          Sentry

  Validation                          Zod

  Security utilities                  bcrypt, jose/JWT, OTP/TOTP tooling,
                                      IP/network policy helpers

  Delivery                            GitHub Actions, npm, TypeScript
                                      compiler, PM2, AWS-managed
                                      configuration and object storage
  -----------------------------------------------------------------------

**Important distinction:** The main application is TypeScript/Node.js.
Python is not the primary production backend language in this project.

------------------------------------------------------------------------

## 3. High-level architecture

``` mermaid
flowchart TD
    U[Organization users and admins] --> UI[Next.js / React application]
    UI --> API[Next.js route handlers and server-side services]
    API --> AUTH[Authentication and authorization]
    API --> DOMAIN[Product and integration services]
    AUTH --> DB[(PostgreSQL via Prisma)]
    DOMAIN --> DB
    DOMAIN --> PROVIDERS[External SaaS provider APIs]
    DOMAIN --> IDP[Keycloak / identity provider]
    DOMAIN --> AWS[AWS services: storage, queues and compute]
    DOMAIN --> AI[OpenAI API for invoice extraction]
    JOBS[Background and scheduled jobs] --> DB
    JOBS --> PROVIDERS
    JOBS --> AWS
    API --> OBS[Application monitoring / Sentry]
```

The UI is built with the Next.js App Router. Route handlers and
server-side modules implement application APIs and business logic.
Prisma provides typed database access to PostgreSQL. Provider-specific
integration modules communicate with external SaaS APIs. Background jobs
handle recurring ingestion, reconciliation, activity, and
billing-related work.

This is a logical overview. It intentionally omits internal network
topology, production endpoints, credentials, and deployment identifiers.

------------------------------------------------------------------------

## 4. Multi-tenant data model

The Prisma schema separates data into PostgreSQL schemas, including:

-   **`auth`:** users, sessions, linked accounts, and
    authentication-related records.
-   **`integration`:** connected integrations, integration users,
    credentials, groups, and integration-related metadata.
-   **`alerts`:** alert rules, alert instances, severity, status, and
    deduplication fields.
-   **`public`:** general application and organization/business data.

### Tenant isolation concepts

-   Organization records provide the tenant boundary.
-   Tenant-owned records carry an organization identifier (`orgId`)
    where applicable.
-   Integration records are indexed and constrained around
    organization/provider relationships.
-   API handlers should authenticate the caller and scope reads/writes
    to the caller's organization.
-   The invoice-extraction route checks that an uploaded object key
    belongs to the authenticated tenant before processing it.

### Prisma usage

Prisma is used for typed access to PostgreSQL and schema-driven data
modelling. The shared Prisma client also applies query extensions for
integration-token encryption/decryption and normalization of
integration-user names. Background job startup is guarded so jobs are
not started during the Next.js production build phase.

**How to explain the design:** "I use the organization as the tenant
boundary, carry that context through authenticated server-side
operations, and model provider data with organization-scoped
relationships and constraints. I pay attention to both application-level
authorization and database uniqueness/indexing so data from one tenant
is not accidentally mixed with another."

Do not claim that a database row-level security policy exists unless you
have separately verified it.

------------------------------------------------------------------------

## 5. Integrations architecture

A major part of the product is connecting to external SaaS applications.
Provider APIs differ in authentication, pagination, data shape, rate
limits, available permissions, and lifecycle operations.

The codebase uses provider-specific modules and route handlers for
operations such as retrieving user/account information and performing
supported write actions.

### Integration patterns

-   OAuth-based connections, API-key connections, and
    provider-specific/custom authentication flows.
-   Provider-specific API clients and transformation logic.
-   Persistence of connection metadata, token/credential fields, users,
    licenses, and health information.
-   Integration health states to represent conditions such as healthy,
    needs configuration, missing/expired tokens, scope mismatch, or
    provider/API errors.
-   Organization/provider indexes and uniqueness constraints to avoid
    duplicate connection records.
-   Shared data handling for integration token encryption/decryption in
    Prisma query extensions.

### Typical integration lifecycle

1.  An organization admin starts connecting a provider.
2.  The app performs the provider's supported
    authentication/configuration flow.
3.  The connection and relevant credential metadata are stored securely.
4.  Provider-specific code retrieves accounts, users, licenses, or other
    supported information.
5.  The data is normalized into the product's common data model.
6.  The UI displays the resulting inventory and status.
7.  Refresh, health checks, or user-triggered actions update the stored
    state.
8.  Errors are represented as actionable connection/health states rather
    than silently treated as successful data.

### Engineering challenges

-   Provider APIs are inconsistent, and documentation may not cover all
    real responses.
-   Access scopes and permissions differ by provider.
-   Tokens expire or become invalid; refresh behaviour is not uniform.
-   Pagination, rate limits, transient errors, and partial data must be
    handled.
-   A provider failure should not make unrelated integrations or the
    whole dashboard unavailable.
-   Normalization must preserve provider-specific fields where the
    common schema is insufficient.

**Interview answer direction:** Explain one integration you personally
implemented in detail: authorization flow, API calls, pagination,
normalization, database writes, error handling, testing, and production
verification. Avoid saying every integration follows exactly the same
flow.

------------------------------------------------------------------------

## 6. Authentication, SSO, and access controls

The codebase contains application authentication and a separate
SSO/access-management area.

### Application authentication

The NextAuth configuration includes: - Credentials-based
authentication. - Google and Microsoft identity providers. -
Prisma-backed persistence. - Password hashing utilities. - OTP and
MFA-related flows. - Session context that includes organization and
permission-related fields. - Sign-in checks that evaluate
organization/user IP access policies.

The schema includes user, account, session, MFA, recovery-code, and
organization-related fields.

### SSO / Keycloak

The repository includes Keycloak integration modules and custom Keycloak
extension code. The application has SSO configuration, client/realm
operations, policy and activity modules, and background jobs for event
ingestion and reconciliation.

The SSO job module shows two recurring responsibilities: - Ingesting SSO
login events for organizations with ready SSO configuration. -
Reconciliation to detect and correct drift between configured state and
identity-provider state.

The source also includes custom authentication-provider code for
conditional-access and fresh-session behaviours.

### How to discuss SSO

"I worked on the product's SSO capability and its integration with
Keycloak. The engineering work involves provisioning and configuring
identity-provider resources, managing application/client configuration,
enforcing access policy, and keeping application state aligned with the
identity provider. I also worked on the operational side---capturing
login activity and reconciling configuration so drift can be detected."

Only describe the exact part you personally implemented when asked for
ownership. Do not imply that you authored all Keycloak functionality if
some of it existed before your work.

------------------------------------------------------------------------

## 7. Browser-based SaaS discovery

The product includes a browser-agent discovery capability intended to
help organizations identify SaaS applications being used in their
environment.

The source includes a scoped browser-agent token helper. It signs and
verifies JWTs with a dedicated discovery scope and includes an agent and
organization identifier. The server-side lifecycle also considers
revocation and whether the organization/agent is enabled.

The discovery concept is to collect limited application-use signals,
classify domains against application information, and make discovered
applications available for review and governance.

**Privacy and security principle:** Explain the data minimisation and
organization-control intent. Do not claim that the extension captures
page content, credentials, full URLs, or keystrokes. The intended
discovery signal discussed in my interview notes is the website domain,
not page contents.

------------------------------------------------------------------------

## 8. AI-assisted invoice extraction

The codebase contains an invoice-extraction module using the OpenAI API.

### What it extracts

The structured result can include: - Vendor name. - Plan name. - Billing
frequency. - Total cost and currency. - License quantity. - Renewal
date. - A high/low confidence indicator for each extracted field.

### Processing flow visible in the code

1.  An authenticated user submits a reference to an uploaded document.
2.  The server verifies the session and organization context.
3.  The route checks that the requested object belongs to the tenant's
    upload prefix.
4.  The file is read from object storage.
5.  PDF text is extracted with a PDF parser, or an image is sent as
    image input.
6.  The OpenAI model is instructed to return structured JSON.
7.  The extracted values and confidence indicators are returned for
    downstream handling/review.

The shared extraction module also supports extracting from email-body
text. The code is designed to handle uncertainty explicitly rather than
treating every model-generated value as certain.

### Reliability and safety considerations

-   Treat model output as untrusted data and validate it before
    persistence.
-   Keep the model from deciding authoritative prices or business rules.
-   Preserve missing/uncertain values for human review.
-   Enforce tenant authorization before reading uploaded documents.
-   Handle unsupported file types and unreadable/scanned PDFs.
-   Avoid logging invoice contents or sensitive customer data.

**Interview answer direction:** "I used the model for document
understanding and structured extraction, but the application remains
responsible for authorization, validation, and deciding what gets
persisted. Confidence values make uncertain fields visible for review."

------------------------------------------------------------------------

## 9. Background jobs and asynchronous work

The project includes background job modules for areas such as: - SSO
event ingestion and reconciliation. - Activity ingestion. -
Billing-related recurring work. - Provider login/activity ingestion for
supported identity providers.

The SSO job implementation uses recurring timers and processes
organizations whose SSO configuration is ready. Reconciliation is used
to catch state drift and changes that may not have been observed through
an event alone.

### Design considerations

-   Make recurring jobs idempotent where possible.
-   Scope every operation to an organization.
-   Handle one provider/tenant failure without stopping unrelated work.
-   Log failures with useful context but without secrets or sensitive
    payloads.
-   Avoid starting background jobs during a production build.
-   Consider retries, backoff, duplicate events, concurrency, and job
    observability.

Do not claim a dedicated queue-based worker architecture for every job;
the repository contains both job modules and AWS queue-related
dependencies, and the implementation differs by workflow.

------------------------------------------------------------------------

## 10. CI/CD and deployment

The repository contains GitHub Actions workflows for pull-request
typechecking and production deployment.

### Pull-request typecheck workflow

The typecheck workflow: 1. Runs for pull requests targeting the main
branch. 2. Checks out the repository. 3. Sets up Node.js 22 with npm
caching. 4. Installs dependencies using `npm ci`. 5. Generates the
Prisma client. 6. Runs `tsc --noEmit` with an increased Node.js memory
limit.

The workflow is intended to catch TypeScript errors before changes reach
the production deployment path.

### Production deployment workflow

The deployment workflow is triggered by pushes to the main branch and
uses a self-hosted runner. At a high level, it: 1. Checks out the
repository and prepares a clean build workspace. 2. Installs
dependencies reproducibly with `npm ci`. 3. Rebuilds a native CSS
dependency where needed. 4. Retrieves runtime configuration from managed
AWS parameter storage. 5. Updates the application checkout. 6. Builds
the Next.js application with a configured Node.js memory limit. 7.
Publishes generated static assets to object storage. 8. Restarts the
Node.js application using PM2 and persists the process state.

**Security note:** This document intentionally omits runner identity,
exact AWS region, bucket names, deployment paths, environment parameter
paths, and host details.

### How to explain CI/CD in an interview

"Our workflow separates pull-request validation from production
deployment. On PRs, GitHub Actions installs dependencies, generates the
Prisma client, and runs TypeScript typechecking. The production workflow
runs on a self-hosted runner after a push to the deployment branch. It
prepares a clean workspace, installs dependencies, builds the Next.js
app, publishes static assets to object storage, and restarts the Node
process through PM2. Runtime configuration is retrieved from managed
parameter storage rather than committed to the repository."

### Potential improvements to discuss

If asked what you would improve: - Add automated unit and integration
tests around critical business logic. - Add smoke tests after deployment
and a clear rollback strategy. - Add deployment concurrency controls and
explicit health checks. - Separate build and deploy artifacts where
appropriate. - Add dependency/security scanning and secret scanning. -
Improve structured logs, metrics, traces, and alerting. - Make
migrations and background-job compatibility part of the release plan. -
Keep a documented recovery procedure for failed deployments.

Be clear about which improvements are already implemented and which are
recommendations.

------------------------------------------------------------------------

## 11. Reliability, monitoring, and failure handling

The project integrates Sentry for application error monitoring. Provider
integrations and recurring jobs need to deal with external-system
failures, expired credentials, rate limits, malformed responses, and
partial results.

Useful engineering principles for this product: - Use timeouts for
external network calls. - Distinguish authentication/configuration
errors from transient provider failures. - Avoid allowing one slow
provider to block unrelated dashboard data. - Return explicit
status/error states that users can act on. - Use retries selectively; do
not retry permanent authorization or validation errors indefinitely. -
Make background operations observable and safe to repeat. - Do not log
secrets, access tokens, or customer document contents.

When discussing a real incident, use a specific incident you personally
handled and explain detection, root cause, mitigation, and prevention.
Do not invent uptime, latency, throughput, or scale numbers.

------------------------------------------------------------------------

## 12. API and backend design

The application uses Next.js route handlers under the App Router.
Backend responsibilities include: - Authenticating the request. -
Establishing the user's organization/tenant context. - Validating
request data. - Checking authorization and resource ownership. - Calling
domain or provider-specific service modules. - Persisting normalized
data through Prisma. - Returning structured responses and appropriate
HTTP status codes.

Zod is included in the stack for schema validation. The architecture
separates route handlers from reusable modules for integrations, SSO,
billing, jobs, and other domain logic.

### API design points to be ready to explain

-   Authentication vs authorization.
-   Tenant scoping and object-level access checks.
-   Request validation and safe error responses.
-   Pagination and filtering for large lists.
-   Idempotency for actions that may be retried.
-   Provider rate limiting and retry/backoff.
-   Database transactions and unique constraints.
-   API versioning and backward compatibility.
-   Observability and correlation IDs.

------------------------------------------------------------------------

## 13. Database and data-modelling topics

Be prepared to discuss: - Relational modelling for organizations, users,
integrations, licenses, and alerts. - Foreign keys and cascade
behaviour. - Unique constraints for tenant/provider combinations. -
Indexes for common organization-scoped queries. - JSON fields for
provider-specific metadata. - Token encryption and safe credential
storage. - Migrations and Prisma client generation. - Transactions for
multi-step state changes. - Avoiding N+1 queries and over-fetching. -
Handling provider data that changes shape over time.

A useful explanation: "I try to keep common fields queryable and typed,
while using JSON metadata for provider-specific attributes that do not
fit a universal schema. I add organization/provider indexes and
uniqueness constraints around the access patterns and relationships the
product relies on."

------------------------------------------------------------------------

## 14. Interview question bank

Use these as prompts to practise. Answer from the actual implementation
and your own contribution.

### Product and architecture

1.  What problem does OptyStack solve?
2.  Walk me through the high-level architecture.
3.  How is the application multi-tenant?
4.  How do you isolate organization data?
5.  How do you model integrations and provider-specific metadata?
6.  What happens when one provider API is unavailable?
7.  How would you scale the integration sync process?

### Integrations

8.  Walk me through an OAuth integration you built.
9.  How do you handle access-token expiry and refresh?
10. How do you handle pagination and rate limits?
11. How do you normalize inconsistent provider responses?
12. How do you prevent duplicate integration records?
13. How do you debug a provider integration that works locally but fails
    in production?

### Authentication and SSO

14. Explain the authentication flow.
15. What is the difference between authentication and authorization?
16. How does the Keycloak integration fit into the product?
17. What is SSO reconciliation and why is it needed?
18. How would you design conditional access?
19. How do you protect credentials and tokens?

### Database

20. Why PostgreSQL and Prisma?
21. How would you choose indexes for tenant-scoped queries?
22. How do you handle schema migrations safely?
23. When would you use JSON/JSONB versus relational columns?
24. How would you troubleshoot a slow query?

### AI and invoice extraction

25. How does invoice extraction work?
26. How do you handle hallucinated or uncertain model output?
27. Why return field-level confidence?
28. How do you secure uploaded invoice access?
29. What should happen when a PDF is scanned or unreadable?
30. Where should deterministic business rules live?

### CI/CD and cloud

31. Explain the PR typecheck workflow.
32. Explain the production deployment workflow.
33. Why use `npm ci` in CI?
34. Why generate the Prisma client before typechecking?
35. Why might a Next.js build need a larger Node memory limit?
36. What is the role of object storage in the deployment?
37. What does PM2 do?
38. How would you add health checks and rollback?
39. How would you deploy safely with database migrations?
40. What is the difference between a build-time and runtime environment
    variable?
41. How would you design a pipeline for tests, security checks, build,
    deploy, and post-deploy verification?

### Reliability and system design

42. How would you design a resilient integration sync service?
43. How do you prevent a single slow provider from blocking the
    dashboard?
44. Explain retries, exponential backoff, and idempotency.
45. How would you make background jobs observable?
46. How would you design an alerting system without duplicate alerts?
47. How would you handle partial failures in a multi-provider dashboard?
48. How would you introduce a queue if job volume increased?

### Ownership and collaboration

49. What parts did you personally own?
50. Describe a difficult production issue you resolved.
51. How do you balance shipping quickly with reliability?
52. How do you review AI-generated code?
53. What would you improve first if you joined a larger engineering
    team?

------------------------------------------------------------------------

## 15. Be precise about your personal experience

Based on my interview notes, the following is the safe way to describe
my experience:

-   I am the sole engineer at OptyStack and work directly with the CEO.
-   I have worked on a multi-tenant SaaS management platform.
-   My work includes application integrations, backend services,
    PostgreSQL/Prisma, SSO-related functionality, browser-based
    discovery, and invoice automation.
-   My interview notes record 86 connected applications and SSO for 25
    applications; confirm that these figures remain current and approved
    before using them.
-   My daily backend stack is TypeScript and Node.js.
-   I have production experience with AWS and Docker.
-   I have used Python for a sign-language detection / machine-learning
    project, but not as my production backend language.
-   I have not claimed production Kubernetes experience.
-   I use AI coding tools, but I remain responsible for reviewing,
    testing, and releasing the code.

When asked about a technology not used in production, say what you know,
identify the gap, and explain how you would approach learning or
implementing it. Do not turn familiarity into hands-on production
experience.

------------------------------------------------------------------------

## 16. Suggested concise project introduction

"OptyStack is a multi-tenant SaaS management and access platform. It
gives organizations visibility into the applications their employees
use, application spend and licenses, and access-management workflows. I
work as the sole engineer and work directly with the CEO. My work spans
the Next.js and TypeScript application, Node.js backend routes and
services, PostgreSQL with Prisma, external SaaS integrations,
SSO-related capabilities, and AWS-based deployment. One technically
interesting area is handling the differences between provider APIs while
keeping the data normalized and scoped to each organization. I have also
worked on AI-assisted invoice extraction, where the model extracts
structured subscription fields but the application still validates and
controls what is persisted."

------------------------------------------------------------------------

## 17. Source-grounding notes

This document was prepared from a supplied OptyStack application source
archive and the candidate's interview-preparation notes.

Implementation details verified in the source snapshot include: -
Next.js App Router, TypeScript, React, PostgreSQL, Prisma, NextAuth,
Keycloak integration, Sentry, and AWS SDK usage. - Multi-schema Prisma
data modelling for authentication, integrations, alerts, and general
application data. - Provider-specific integration routes and modules. -
Integration token encryption/decryption in shared Prisma query
extensions. - SSO event ingestion and scheduled reconciliation job
modules. - OpenAI-based invoice extraction with structured JSON and
field-level confidence. - GitHub Actions workflows for PR typechecking
and production deployment. - PM2 process restart and static asset
publication as part of the deployment workflow.

The repository's own README contains some older product descriptions and
integration counts. The personal interview notes contain newer product
figures. Confirm all public-facing metrics, current deployment details,
and personal ownership claims before using them in an interview or
publishing this document.
