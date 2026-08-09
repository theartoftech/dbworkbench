# DB Workbench Two-Developer, Web-First Execution Plan

Status: Proposed team operating plan  
Parent architecture: [DB Workbench Development Plan](DB_WORKBENCH_DEVELOPMENT_PLAN.md)  
Detailed work-package criteria: [DB Workbench Phase and Sprint Execution Plan](DB_WORKBENCH_SPRINT_PLAN.md)  
Team: Dan Secrest — Frontend Developer; Jeff Haynes — Backend Developer  
Delivery order: DB Workbench Web first, DB Workbench Desktop second  
Program baseline: 34 weeks Web plus 16 weeks Desktop, approximately 50 weeks  
Security model: [DB Workbench Security Threat Model](SECURITY_THREAT_MODEL.md)
Kubernetes deployment target: Existing infrastructure that also hosts CPQ
Lab database target: Existing Test PostgreSQL database

## 1. Execution decision

DB Workbench should build and stabilize the web product before packaging the desktop product.

The web application creates a clean separation between frontend and backend ownership, forces typed API contracts early, and allows both developers to work independently. After the web workbench is stable, the shared React workbench is reused in Electron while Jeff implements a separate Kotlin/JVM Desktop engine. Web and Desktop share schemas, fixtures, safety expectations, and adapter contract suites rather than backend implementation code.

The detailed `D*` and `C*` sprints remain the authoritative acceptance backlog. This document reorders those work packages into a two-developer, web-first program and assigns each deliverable to an owner.

## 2. Ownership buckets

### Dan Secrest — Frontend Developer — owns

- `apps/web`: browser application entry point, routing, session-aware navigation, error boundaries, and frontend configuration.
- `apps/renderer`: shared React workbench used by Web and later Electron.
- `packages/ui`: design tokens, components, themes, accessibility, layout, icons, and visual regression fixtures.
- Monaco integration, query tabs, schema navigator, result grid, data-editor interactions, explain-plan presentation, and ER workspace.
- Frontend state machines for loading, empty, denied, degraded, error, retry, cancellation, conflict, and recovery states.
- Generated API-client consumption, Mock Service Worker or equivalent mock handlers, Storybook/component fixtures, and frontend test scenarios.
- Frontend unit/component tests, browser E2E tests against mocks, accessibility tests, and visual regression tests.
- Later Desktop Electron renderer and shell UI, including platform menus and shortcuts.

### Jeff Haynes — Backend Developer — owns

- Canonical API, event, protocol, error, capability, authorization, and audit schemas.
- `apps/api`: Spring Boot BFF/API, browser sessions, request validation, authorization, query streaming, and export endpoints.
- `cloud/control-plane`, `cloud/data-plane`, `cloud/identity`, `cloud/audit`, and `cloud/deployment`.
- Spring Boot/Java API/BFF, control-plane services, Web query workers, Java/JDBC adapters, connection/session management, SQL classification, Safe Mode, generated DML, transactions, and concurrency.
- Kotlin/JVM Desktop engine, stdio protocol host, Kotlin/JDBC adapters, local sessions, metadata, execution, cancellation, transactions, plans, and ER metadata.
- PostgreSQL, SQLite, MySQL, MariaDB, SQL Server, and later adapter implementations.
- OIDC, organizations, workspaces, roles, grants, policies, approvals, auditing, Kubernetes Secrets, gateways, mTLS, and worker isolation.
- Backend unit/contract/integration/security tests and the 90% engine/server coverage gate.
- Docker images, Compose stacks, GitHub Actions backend/container jobs, lab deployment automation, and Kubernetes manifests.
- Deployment of the DB Workbench web container to the shared lab Kubernetes infrastructure and connectivity to the designated Test PostgreSQL database.
- Admin-only pilot access, Spring Security authentication/authorization, server-side SQL safety, SSRF controls, secret handling, audit, image hardening, and security release evidence.
- Secure Test PostgreSQL fixture contract; Jeff owns the backend seed/connection boundary and Dan owns population of the approved CPQ-derived schema/data scenarios.

### Joint ownership

- Product behavior, sprint scope, acceptance criteria, and architecture decisions.
- API and streaming contract review before implementation begins.
- Integration fixtures and stable test data.
- End-to-end acceptance of complete user workflows.
- Threat-model review, release gates, defect triage, and go/no-go decisions.
- Dan reviews usability and API ergonomics; Jeff reviews security, data semantics, and operational risk.

## 3. Repository boundaries and review policy

| Path | Primary owner | Required reviewer |
|---|---|---|
| `apps/web/**` | Dan | Jeff for authentication, security, or contract changes |
| `apps/renderer/**` | Dan | Jeff for query/safety semantics |
| `packages/ui/**` | Dan | Jeff optional unless behavior/security changes |
| `packages/contracts/generated/**` | Generated only | Both verify generation; no manual edits |
| `schemas/**` | Jeff | Dan for client usability and compatibility |
| `apps/api/**` | Jeff | Dan for public API changes |
| `web-backend/**` | Jeff | Dan optional |
| `desktop-engine/**` | Jeff | Dan optional |
| `cloud/**` | Jeff | Dan for user-visible behavior |
| `deployment/**`, `.github/workflows/**` | Jeff | Dan for frontend job impact |
| `apps/desktop/**` | Dan for shell/UI; Jeff for bridge/engine | Both |

Add a `CODEOWNERS` file matching these boundaries. A pull request that changes a shared schema, generated client, public event, error code, safety decision, or user-visible permission requires both developers.

## 4. Contract-first working agreement

The frontend must not wait for a running backend or access to the shared lab.

### Backend contract package

Jeff publishes the following before the corresponding frontend sprint begins:

- Versioned OpenAPI or equivalent request/response schemas.
- Versioned streaming-event schemas for query progress, metadata, row batches, messages, plans, warnings, completion, cancellation, and typed failures.
- Stable error codes with user-safe messages, retryability, and recovery actions.
- Adapter capability fixtures.
- Authorization and Safe Mode decision fixtures.
- Deterministic JSON examples for success, empty, loading, partial, denied, degraded, conflict, timeout, cancellation, and failure cases.
- Generated TypeScript types and client functions.
- Generated Java and Kotlin contract models used by their respective backend implementations.

### Frontend mock package

Dan owns mock handlers that implement the published contracts without inventing backend behavior:

- Each mock scenario is named and reusable by Storybook, component tests, and Playwright.
- Mock data uses canonical fixture identities and types.
- Mock handlers validate requests and responses against the same schemas used by the backend.
- Network delay, slow streaming, cancellation, partial metadata, permission denial, connector outage, and conflict scenarios are deterministic.
- A contract change fails frontend CI until generated types and affected mocks are updated.

### Integration rule

Each sprint reserves the final two working days for integration. GitHub-hosted containers are the normal integration target for both developers. The shared lab infrastructure is used only to deploy a release-candidate web image to Kubernetes and verify DB Workbench against the designated Test PostgreSQL database.

## 5. GitHub Actions and container testing strategy

Yes—GitHub Actions can create fresh Docker service containers for a workflow job and destroy them when the job completes. Service containers and container jobs require Linux; GitHub-hosted workflows should therefore use Ubuntu runners for database-backed integration tests. Jobs running directly on the runner reach mapped services through `localhost`, while container jobs reach them by service label.

### CI lane A — Frontend pull requests

Runs on GitHub-hosted Ubuntu and requires no backend or lab access:

- Install from the lockfile and verify dependency integrity.
- Type-check, lint, format-check, and enforce frontend coverage.
- Build the shared UI library and web SPA.
- Run unit/component tests with contract-validated mock handlers.
- Run accessibility and keyboard tests.
- Run Playwright workbench flows against the mock backend.
- Build Storybook and upload it as an artifact or preview.
- Produce visual-regression artifacts for review.

### CI lane B — Backend pull requests

Runs on a standard GitHub-hosted Ubuntu runner with fresh containers:

- Compile Spring Boot/Java server code and validate generated contracts.
- Run unit, protocol, authorization, safety, redaction, and migration tests.
- Start PostgreSQL, MySQL/MariaDB, Redis-compatible coordination, and other lightweight dependencies as service containers or through Docker Compose.
- Run adapter contract and API integration tests.
- Build OCI images and run container health/smoke tests.
- Enforce 90% engine/server coverage and 100% branch coverage for critical modules.
- Upload test, coverage, contract, image metadata, and failure artifacts.

SQLite runs in-process. SQL Server tests use an appropriately licensed GitHub-hosted or developer-controlled test environment; they are not a responsibility of the CPQ lab infrastructure.

### CI lane C — Contract compatibility

Runs whenever schemas, generated clients, mocks, API code, or shared UI change:

- Regenerate TypeScript/Java/Kotlin artifacts and fail on uncommitted generated differences.
- Validate every example and mock fixture against its schema.
- Run backend provider tests and frontend consumer tests.
- Detect incompatible API/event changes and require an explicit version transition.
- Publish a contract bundle artifact that both developers can use locally.

### CI lane D — Hosted integration stack

Runs after lanes A–C pass, using Docker Compose on GitHub-hosted Ubuntu:

- Start the web SPA, API/BFF, control PostgreSQL, coordination store, gateway/worker, and fixture database containers.
- Wait on health checks rather than fixed sleeps.
- Seed deterministic organizations, workspaces, users, roles, policies, connections, schemas, and rows.
- Run the highest-value browser E2E flows through the real API and database.
- Capture container logs and diagnostics on failure, with secret-redaction checks.
- Tear down containers and volumes after every job.

### CI lane E — Lab Kubernetes deployment smoke test

GitHub Actions builds and tests the image first. Jeff then promotes that immutable image to the shared lab Kubernetes infrastructure through the existing authorized deployment path. A self-hosted GitHub runner is optional and should be added only if GitHub-hosted runners cannot reach the cluster and automated deployment is worth maintaining.

- Trigger deployment only from a protected branch, release candidate, or controlled `workflow_dispatch`.
- Use a GitHub environment named `db-workbench-lab` for deployment configuration, credentials, branch restrictions, and approvals where supported.
- Give the deployment identity access only to the DB Workbench namespace and DB Workbench resources; it must not read CPQ Secrets or mutate CPQ workloads.
- Deploy the already-tested immutable web image from the registry; do not build source in the lab.
- Configure DB Workbench to connect only to the designated Test PostgreSQL database using a dedicated test credential.
- Run a small post-deployment smoke suite: pod readiness, web/API health, login if enabled, Test Connection, metadata browse, read query, and one controlled write/query workflow if the test database permits it.
- Do not run CPQ functional tests, CPQ database tests, load tests, failure injection, soak tests, or backup/restore qualification in this environment.

The lab is a deployment and PostgreSQL connectivity target, not DB Workbench's general CI system and not a test dependency for Dan.

### GitHub workflow inventory

| Workflow | Trigger | Runner | Owner |
|---|---|---|---|
| `frontend-pr.yml` | Frontend/shared PR changes | GitHub-hosted Ubuntu | Dan |
| `backend-pr.yml` | Backend/engine/schema PR changes | GitHub-hosted Ubuntu + services | Jeff |
| `contracts.yml` | Schema/client/mock changes | GitHub-hosted Ubuntu | Joint |
| `integration.yml` | Required after PR lanes or on main | GitHub-hosted Ubuntu + Compose | Jeff |
| `desktop-matrix.yml` | Desktop changes | GitHub-hosted Windows/macOS; Linux integration separately | Joint |
| `build-images.yml` | Main and release candidates | GitHub-hosted Ubuntu | Jeff |
| `deploy-lab.yml` | Protected main/tag/manual dispatch | Existing authorized deployment path; optional restricted runner | Jeff |
| `lab-smoke.yml` | After lab deployment | Existing authorized deployment path; optional restricted runner | Jeff |

## 6. Security, TDD, development environment, and deployment operating rules

### Admin-only access gate

The initial Web pilot is deny-by-default and admin-only. Dan's UI guard is a user experience control; Jeff's Spring Boot/Java server is the authority.

- Require an approved OIDC group/claim such as `db-workbench-admin` for the application shell, REST endpoints, WebSockets, exports, connection diagnostics, and administrative functions.
- Return `401` for unauthenticated protected requests and `403` for authenticated non-admin requests without revealing database, connection, tenant, or capability details.
- Keep only minimal liveness/readiness endpoints unauthenticated; never expose topology, version, database names, metrics, configuration, or stack traces.
- Test expired sessions, revoked sessions, malformed claims, missing IdP keys, role changes, direct API calls, WebSocket handshakes, and static bootstrap access.
- Do not add a local-authentication bypass or client-controlled admin flag. Lower roles require a future capability matrix and explicit release decision.

### SQL injection and hostile-data rule

Dan adds UI SQL checks for immediate feedback and obvious unsafe submissions. These checks are deliberately advisory from a security perspective. Spring Boot/Java and the Kotlin engine parse/classify again, use prepared statements and parameter binding, validate identifiers against metadata allowlists, and reject unsafe or ambiguous statements. No user-controlled text is concatenated into executable SQL.

The contract suite includes quotes, comments, stacked statements, encoding, Unicode confusables, identifier injection, JSON operators, second-order saved queries, oversized values, and hostile database content. UI component tests, API tests, engine tests, adapter integration tests, and browser E2E all exercise the cases.

### TDD agreement

- Jeff uses red-green-refactor for Spring Boot/Java and Kotlin backend stories: write a failing contract, authorization, SQL-safety, migration, adapter, cleanup, or redaction test first; implement the smallest behavior; then refactor.
- Server/engine code must meet the 90% coverage gate; authorization, SQL safety, secrets, and redaction branches require 100% coverage.
- Dan uses test-first state-machine, route-guard, input-check, accessibility, and recovery tests for security-sensitive UI behavior. Pure visual changes may use component/visual review without strict red-green-refactor.
- A sprint is incomplete until negative cases and security evidence are linked in the sprint report.

### Minimum development environment

| Capability | Minimum | Recommended |
|---|---|---|
| Laptop | 4 physical cores, 8 GB RAM, 20 GB free SSD | 8 cores, 16 GB RAM, 40 GB free SSD |
| OS | Windows 11 or macOS 14+ | Current supported patch level |
| Web backend | Project-approved LTS JDK, Maven Wrapper, Spring Boot packaged JAR | IDE, local PostgreSQL, Docker Desktop |
| Frontend | Project-approved Node LTS, package manager, modern browser | Storybook, Playwright, accessibility tooling |
| Database | Local PostgreSQL or GitHub service container | Disposable CPQ-derived fixture copy |
| Security | Full-disk encryption, OS updates, screen lock, no secrets in source/build args | Separate development identity and endpoint protection |

Docker is optional for ordinary local Web development: `java -jar` can run the Spring Boot backend against a loopback-only PostgreSQL instance. Dan can use GitHub-hosted containers for integration without lab access.

### Required build/deploy scripts

- `scripts/build-test-image.sh` builds a commit-SHA-tagged Web image, uses pinned bases, emits an SBOM, runs dependency/image/secret scans, and never accepts credentials as build arguments.
- `scripts/deploy-test.sh` supports dry-run, validates the Kubernetes context/namespace/database target, deploys only immutable tested images, waits for health, runs Test PostgreSQL smoke checks, captures redacted diagnostics, and rolls back on failure.
- Both scripts are idempotent, fail fast, namespace-scoped, covered by shell/script tests, and callable from protected GitHub Actions workflows.
- Lab deployment uses a dedicated DB Workbench namespace/service account and cannot read or mutate CPQ resources.

## 6. Two-developer web-first sprint schedule

All program sprints are two weeks. Detailed acceptance tests from the referenced `D*` and `C*` work packages still apply.

### Sprint W0 — Contracts, repositories, mocks, and CI foundation

Mapped work packages: shared-contract portions of `D0.1` and `D1.1`, plus the contract portion of `C0.1`; the Kotlin lifecycle and engine portions of the Desktop work packages are completed in `E0`–`E5`

#### Dan Secrest tasks

- Scaffold `apps/web`, `apps/renderer`, and `packages/ui` with strict TypeScript.
- Establish design tokens, Light/Dark themes, Storybook, frontend testing, accessibility checks, and mock-service structure.
- Build the empty workbench shell and contract-driven loading/error demonstration page.
- Add frontend PR CI and verify generated client consumption.

#### Jeff tasks

- Scaffold schemas, Spring Boot/Java API/BFF and Web engine modules, reserve the Kotlin Desktop contract target, and establish monorepo build conventions.
- Define protocol/API/event/error/capability envelopes and publish initial fixtures.
- Implement backend unit/contract CI with PostgreSQL service container.
- Define GitHub branch protections, ownership, required checks, and the lab deployment-access ADR.

#### Joint acceptance

- A schema change regenerates TypeScript, Java, and Kotlin models and fails CI if generated output is stale.
- The frontend renders success and typed-error fixtures without a running backend.
- Backend and frontend PR lanes pass independently from a clean checkout.
- The first end-to-end typed mock request is demonstrated and documented.

### Sprint W1 — Web shell, authentication states, and deployment topology

Mapped work packages: remaining `C0.1` and the UI portion of `C1.1`

#### Dan Secrest tasks

- Build sign-in, signed-out, callback/loading, session-expired, access-denied, and global-error views.
- Build organization/workspace selector, navigation shell, responsive desktop-browser layout, and focus model.
- Add mock scenarios for multiple memberships, no memberships, expired session, and identity-provider outage.
- Add browser accessibility and visual tests for the shell.

#### Jeff tasks

- Document the lab Kubernetes deployment inputs: DB Workbench namespace, image registry, ingress, service, configuration, and Test PostgreSQL endpoint.
- Implement OIDC/BFF session proof, secure cookie policy, and organization/workspace contracts.
- Enforce the initial `db-workbench-admin` group/claim at the Spring Boot boundary and add 401/403 tests for every protected route family.
- Create initial tenant-scoped control-store migrations and negative isolation tests.
- Create the initial Kubernetes deployment manifest and a dedicated Test PostgreSQL connection configuration.

#### Joint acceptance

- Dan can run and test every shell/auth state using mocks only.
- The web container starts in the DB Workbench lab namespace with no dependency on CPQ application services.
- Manipulating tenant identifiers cannot access another workspace.
- The deployment identity cannot read or modify CPQ application resources.
- Anonymous and authenticated non-admin requests cannot load the app or invoke protected REST/WebSocket routes; only minimal health probes are public.

### Sprint W2 — Identity, workspace roles, and shared navigation

Mapped work packages: `C1.1` and `C1.2`

#### Dan Secrest tasks

- Build membership, invitation, workspace switching, profile/session, and permission-denied interactions.
- Build role-assignment and session-administration screens against mock contracts.
- Create UI fixtures for Owner, Administrator, Developer, Analyst, Support Read Only, and Auditor.
- Test immediate UI response to session and membership revocation events.

#### Jeff tasks

- Complete OIDC login/logout, session rotation, expiration, listing, and administrator termination.
- Implement organizations, workspaces, invitations, memberships, built-in roles, and centralized authorization decisions.
- Implement base audit envelopes/search and authorization-cache invalidation.
- Run full cross-tenant endpoint, stream, repository, and cache negative tests.

#### Joint acceptance

- Each built-in role sees exactly its permitted navigation and actions in mocks and the real API.
- Revocation blocks new work within 30 seconds and updates the browser explicitly.
- Every identity and membership action produces a tenant-scoped audit outcome.
- Tenant and authorization critical branches retain 100% coverage.

### Sprint W3 — Connections, gateways, Secrets, and Connection Hub

Mapped work packages: `D2.1`, `D2.2`, and `C2.1`

#### Dan Secrest tasks

- Build the web Connection Hub, profile/connection forms, test diagnostics, environment indicators, grants summary, and connector-health details.
- Add UI SQL safety feedback for obvious injection/dangerous-statement patterns without treating the UI check as the authorization boundary.
- Implement loading, empty, partial health, denied, expired secret, connector offline, and version-incompatible states.
- Add keyboard, accessibility, component, and browser tests matching the POC.
- Consume adapter capability fixtures without vendor-specific UI guessing.

#### Jeff tasks

- Implement gateway registration, mTLS identity, certificate rotation, assignment, version enforcement, and staged health.
- Implement Kubernetes Secrets provider and shared connection definitions without credential retrieval through the control API.
- Complete PostgreSQL connection/metadata adapter behavior and staged Test Connection diagnostics.
- Add GitHub-hosted PostgreSQL integration containers and a lab Test PostgreSQL smoke test.
- Add SSRF protections for connection profiles: private-route allowlists, metadata/loopback/link-local denial, DNS-rebinding resistance, scheme restrictions, and redirect controls.

#### Joint acceptance

- Frontend Connection Hub tests require no backend or lab access.
- The real web workflow can create, test, grant, and open a lab PostgreSQL connection without revealing its credential.
- Health UI distinguishes control, DNS, route, TLS, secret, database, capacity, and version failures.
- The rendered Connection Hub passes visual review against the POC.

### Sprint W4 — Worker isolation and query execution foundation

Mapped work packages: `C2.2` and backend portions of `D3.2`

#### Dan Secrest tasks

- Define query-running, progress, cancelling, cancelled, timed-out, quota-exceeded, connector-lost, and terminal result state machines.
- Build a streaming-event development harness capable of controlled delays, bursts, disconnects, and malformed-event tests.
- Add query toolbar and status surfaces without yet completing the full result grid.
- Verify duplicate and out-of-order terminal events do not corrupt UI state.

#### Jeff tasks

- Implement query leases, isolated workers, lifecycle, cancellation, cleanup, resource budgets, network policy, and fair scheduling.
- Implement authenticated query start/event stream/cancel endpoints.
- Re-parse/classify every submitted query server-side, enforce prepared statements/parameter binding and identifier allowlists, and add injection regression tests before implementation changes merge.
- Enforce CPU, memory, time, row, byte, connection, user, and workspace limits.
- Add worker crash, slow-consumer, disconnect, cancellation-race, quota, and noisy-neighbor tests to GitHub-hosted CI.

#### Joint acceptance

- A query has exactly one terminal state in frontend and backend tests.
- Closing the browser releases the worker and database connection within 30 seconds.
- Unauthorized or expired leases cannot allocate a worker or resolve a secret.
- The lab smoke test executes only a bounded query against Test PostgreSQL; stress and resilience tests remain in CI or a separate test environment.

### Sprint W5 — Schema navigator and SQL editor

Mapped work packages: `D3.1` and metadata portions of `C3.2`

#### Dan Secrest tasks

- Build lazy schema navigator, search, refresh, partial-permission indicators, object details, and keyboard navigation.
- Integrate Monaco with query tabs, dirty state, snippets, formatting, diagnostics, completion, and run commands.
- Create fixtures for large schemas, duplicate names, restricted users, Unicode, reserved identifiers, and metadata errors.
- Add component and browser tests for authoring and navigator workflows.

#### Jeff tasks

- Implement normalized metadata identities, lazy metadata APIs, cache scoping/invalidation, and restricted-user behavior.
- Implement PostgreSQL metadata discovery and completion-context inputs.
- Implement saved tab/query draft contracts and query history metadata boundaries.
- Add metadata cache cross-tenant tests and hosted PostgreSQL integration coverage.

#### Joint acceptance

- Frontend development and tests run entirely against published fixtures.
- Real metadata expansion loads only the requested scope and reports partial permissions accurately.
- Completion resolves canonical aliases and qualified identifiers.
- The same query document model is suitable for later Electron reuse.

### Sprint W6 — Streaming result grid, cancellation, and export

Mapped work packages: remaining `D3.2` and export portions of `C3.2`

#### Dan Secrest tasks

- Complete the virtualized result grid, multiple result tabs, messages, null/binary states, sorting, filtering, column controls, selection, and copy.
- Complete query parameter prompts, cancellation UX, timeout UX, reconnect status, and query-history presentation.
- Build export request/progress/completion/failure interfaces.
- Run 100,000-row mock-stream performance and accessibility tests.

#### Jeff tasks

- Complete bounded row streaming, backpressure, parameters, multiple results, messages, affected rows, generated keys, cancellation, and timeouts.
- Implement bounded CSV/JSON export abstraction, authorization recheck, expiry, cleanup, and injection protection.
- Add hosted end-to-end Compose stack and canonical export golden tests.
- Run large-result, slow-client, disconnect, copied-link, expired-link, and cleanup tests.

#### Joint acceptance

- Hosted Compose E2E executes a real PostgreSQL query through the browser and renders streamed results.
- A 100,000-row result remains responsive within documented memory limits.
- Cancel, timeout, disconnect, and export failures leave no orphaned busy state or resource.
- SQL Editor & Results passes visual review against the POC.

### Sprint W7 — Saved queries, sharing, and collaboration boundaries

Mapped work packages: collaboration remainder of `C3.2`

#### Dan Secrest tasks

- Build private/workspace query lists, folders, tags, search, save, Save As, publish, unpublish, and conflict resolution.
- Build ownership, visibility, connection-binding, and secret-parameter warnings.
- Add fixtures for simultaneous edits, revoked access, deleted connection, and incompatible query version.
- Add browser tests for private versus shared visibility.

#### Jeff tasks

- Implement saved-query persistence, ownership, visibility, optimistic versioning, folders, tags, and retention.
- Enforce tenant, workspace, role, connection-grant, and secret-parameter publication rules.
- Emit audit events for sharing and visibility changes.
- Add cross-tenant, stale-version, unauthorized-connection, and secret-publication negative tests.

#### Joint acceptance

- Dan can demonstrate all collaboration states with contract fixtures.
- Publishing never reveals secret values or unauthorized connection identity.
- Concurrent edits produce an explicit conflict rather than silent overwrite.
- Real hosted integration passes private, shared, revoke, and conflict flows.

### Sprint W8 — Staged table editing

Mapped work packages: `D4.1`

#### Dan Secrest tasks

- Build editable grid interactions and inserted, modified, invalid, deleted, conflicted, and unchanged states.
- Build validation, generated-SQL preview, affected-key summary, revert, unsaved-navigation, and Review & Save UI.
- Create fixtures for composite keys, no key, generated values, type errors, null/default, and conflicts.
- Add reducer/state-machine, component, accessibility, and browser tests.

#### Jeff tasks

- Implement `ChangeSet`, editable-column discovery, verified row identity, validation contracts, and parameterized PostgreSQL DML generation.
- Implement staged-change review API without executing DML.
- Add composite-key, no-key, generated-key, decimal, timestamp, Unicode, and binary tests.
- Publish exact typed validation and unsupported-edit errors for frontend consumption.

#### Joint acceptance

- No edit sends DML before the explicit save workflow.
- Frontend state fixtures match backend change-set and validation contracts.
- Keyless update/delete is blocked with a usable recovery path.
- The staged Table Data Editor matches the POC before transaction execution is enabled.

### Sprint W9 — Safe Mode, transactions, and concurrency

Mapped work packages: `D4.2` and safety portions of `C4.1`

#### Dan Secrest tasks

- Build Safety Decision, production confirmation, transaction review, commit, rollback, uncertain outcome, and concurrency-conflict interfaces.
- Ensure environment and policy reasons are visible without relying on color alone.
- Add adversarial fixtures for unknown statement, destructive DDL, keyless write, policy change, deadlock, and uncertain commit.
- Test recovery paths for retry, edit, copy SQL, reconnect, and discard.

#### Jeff tasks

- Complete parsed SQL classification, Safe Mode decisions, transaction lifecycle, optimistic concurrency, and local/cloud audit outcomes.
- Enforce production policy before secret resolution or worker allocation.
- Add multi-statement, comments/obfuscation, stored procedure, deadlock, timeout, disconnect-during-commit, and rollback-failure tests.
- Maintain 100% branch coverage for classification, generated DML, and safety decisions.

#### Joint acceptance

- Production writes cannot bypass review, confirmation, and policy.
- Frontend displays the exact backend decision reason and recovery actions.
- Concurrency conflicts preserve both current and attempted values without overwriting.
- Table Data Editor passes real hosted integration and POC visual review.

### Sprint W10 — Policies, grants, and production governance

Mapped work packages: remainder of `C4.1`

#### Dan Secrest tasks

- Build connection-grant, effective-role, query-limit, environment-policy, Safe Mode, and policy-simulation screens.
- Add fixtures for permit, deny, approval-required, quota, stale policy, and unknown classification.
- Build clear permission explanations without exposing unauthorized resource metadata.
- Add administrator browser and accessibility tests.

#### Jeff tasks

- Implement versioned policies, grant precedence, deny-by-default authorization, limits, and simulation.
- Enforce policy before metadata, secret, worker, query, export, and edit operations.
- Add policy-version audit identity, cache invalidation, and bypass/stale-state tests.
- Publish deterministic decision fixtures shared by frontend mocks and backend tests.

#### Joint acceptance

- Mock policy results and real enforcement match the canonical fixture suite.
- Denied operations perform no secret, worker, connection, or database side effect.
- Policy updates affect new work within 30 seconds.
- Critical authorization and policy branches remain at 100% coverage.

### Sprint W11 — Approvals, auditing, and administration

Mapped work packages: `C4.2`

#### Dan Secrest tasks

- Build access request, approve, deny, expire, revoke, and active-approval interfaces.
- Build audit search/filter/detail and administrator session/worker/connector controls.
- Add separation-of-duty, audit-degraded, revoked-mid-session, and expired-approval fixtures.
- Add role-based browser tests for requester, approver, administrator, and auditor.

#### Jeff tasks

- Implement time-bounded approvals, separation of duty, consumption rules, expiry, and revocation.
- Complete append-only audit ingestion/search and administrator termination operations.
- Fail governed writes and administrative changes closed when audit/approval state is unavailable.
- Add race, clock-skew, duplicate, outage, recovery-order, and termination tests.

#### Joint acceptance

- Approvals grant only the intended user, connection, actions, and duration.
- Default policy prevents self-approval.
- Governed writes have correlated approval, decision, query, and outcome audits.
- Administrator actions affect only the selected tenant/session/connector.

### Sprint W12 — MySQL and MariaDB compatibility

Mapped work packages: `D5.1`

#### Dan Secrest tasks

- Verify capability-driven Connection Hub, navigator, editor, grid, editing, plan, and error states for MySQL/MariaDB.
- Add vendor type/rendering fixtures without vendor conditionals where shared capabilities suffice.
- Add compatibility/limitation display and regression tests.
- Run shared workflows against the hosted containerized adapters.

#### Jeff tasks

- Implement MySQL/MariaDB connection, TLS, metadata, type mapping, execution, cancellation, DML, concurrency, and plan support.
- Add GitHub Actions MySQL/MariaDB service-container matrices.
- Cover SQL mode, timezone, zero dates, unsigned values, JSON, generated columns, and auto-increment.
- Publish capability manifests and limitations.

#### Joint acceptance

- Shared web workflows pass for PostgreSQL, MySQL, and MariaDB without divergent UI logic beyond capabilities.
- Unsupported mappings are explicit and never silently coerced.
- Hosted adapter suites and web E2E remain green.
- Compatibility information is visible before connection use.

### Sprint W13 — SQL Server and explain plans

Mapped work packages: `D5.2` and `D6.1`

#### Dan Secrest tasks

- Complete capability-driven SQL Server states and explain-plan tree/detail/raw views.
- Add fixtures for multiple results, informational messages, unsupported nodes, estimates, actuals, and warning states.
- Add keyboard and accessibility behavior for plan navigation.
- Run SQL Server UI scenarios against published fixtures/contracts and the approved SQL Server test environment when available.

#### Jeff tasks

- Implement SQL Server adapter, type mappings, cancellation, `rowversion` concurrency, identity insertion, and multiple results.
- Implement raw/normalized plan contracts for PostgreSQL, MySQL/MariaDB, SQL Server, and available SQLite plan data.
- Run SQL Server integration in an appropriately licensed GitHub-hosted or developer-controlled environment; keep GitHub CI to unit/contract coverage if the database is unavailable.
- Add golden plan and plan-safety tests.

#### Joint acceptance

- SQL Server passes the assigned Tier 1 contracts in its designated test environment.
- Plan views preserve raw vendor output and explicit unknown nodes.
- Potentially executing plan modes require explicit consent and safety policy.
- Dan can test all plan states without SQL Server access.

### Sprint W14 — ER diagrams and schema visualization

Mapped work packages: `D6.2`

#### Dan Secrest tasks

- Build object selection, graph canvas, search, pan/zoom/fit, relation focus, auto-layout, legend, and accessible object details.
- Implement deterministic SVG/PNG export UI and large-schema progress/limit states.
- Create 100-table and 500-table visual fixtures plus composite/cyclic/self-reference cases.
- Add interaction, accessibility, performance, and visual regression tests.

#### Jeff tasks

- Implement graph identities and relationship APIs for ordered composite keys, foreign keys, scopes, and incomplete metadata.
- Add canonical large-schema, cyclic, duplicate-name, and permission-restricted fixtures.
- Implement deterministic export model inputs and relationship validation tests.
- Verify all Tier 1 adapters provide honest ER capabilities.

#### Joint acceptance

- Canonical relationships render with correct endpoints and column order.
- Missing permissions produce incomplete-metadata warnings, not false absence.
- Layout meets documented 100-table and 500-table targets.
- Schema Explorer & ER Diagram passes POC visual review.

### Sprint W15 — Repeatable Kubernetes lab deployment

Mapped work packages: `C5.1` and `C5.2`

#### Dan Secrest tasks

- Complete operationally useful degraded, maintenance, connection-health, and service-unavailable screens.
- Validate the production web build, asset caching, CSP, error reporting, and configuration injection.
- Add browser smoke tests used immediately after lab deployment.
- Document how Dan runs the same smoke scenarios with GitHub containers.

#### Jeff tasks

- Complete OCI image, SBOM, scan, Kubernetes/Helm deployment, configuration, and readiness/liveness probes.
- Implement GitHub `build-images` plus the authorized `deploy-lab` and `lab-smoke` path.
- Configure namespace-scoped deployment access and the dedicated Test PostgreSQL credential.
- Implement and test `scripts/build-test-image.sh` and `scripts/deploy-test.sh` with commit-SHA image tags, dry-run, health waits, smoke checks, redacted diagnostics, and rollback.
- Deploy the immutable image and run readiness, API health, Test Connection, metadata browse, query, and controlled-write smoke tests.

#### Joint acceptance

- A protected promotion deploys an immutable artifact into the DB Workbench lab namespace.
- Post-deployment browser smoke tests pass without Dan needing lab credentials.
- DB Workbench connects to the designated Test PostgreSQL database and can browse metadata and execute the approved smoke queries.
- No test requires CPQ application access, CPQ credentials, or the CPQ database.

### Sprint W16 — Web release-candidate acceptance

Mapped work packages: `C6.1` and `C6.2`

#### Dan Secrest tasks

- Run supported-browser, theme, accessibility, slow-client, reconnect, long-session, and visual matrices.
- Triage UI canary failures and verify all primary workbench/admin workflows.
- Complete frontend operations, troubleshooting, accessibility, and known-limitations documentation.
- Verify the release candidate in GitHub-hosted E2E and the post-deployment lab smoke suite.

#### Jeff tasks

- Run the complete GitHub-hosted backend, contract, integration, security, and supported-database suites.
- Deploy the final web image to Kubernetes and verify the Test PostgreSQL workflow.
- Execute Dan's approved CPQ-derived Test PostgreSQL fixture scenarios for images, JSON, large strings, binary values, wide rows, malformed values, streaming, export, and controlled editing.
- Complete deployment, configuration, identity, networking, Secrets, privacy, security, and troubleshooting documentation.
- Publish the final image, manifests, compatibility statement, and test evidence.

#### Joint acceptance

- All required GitHub-hosted checks pass with linked evidence.
- The Kubernetes deployment and Test PostgreSQL smoke suite pass from the deployed web application.
- The web application is accepted before Desktop implementation begins.
- Release images, manifests, contracts, SBOMs, migrations, tests, notes, and runbooks are reproducible.

## 7. Desktop follow-on schedule

Desktop starts after Sprint W16. The React workbench, schemas, fixtures, and behavioral expectations are reused. The backend implementation is not: Jeff builds a Kotlin/JVM Desktop engine that must pass the same canonical adapter and safety cases as the Spring Boot/Java Web backend. This follow-on is eight two-week sprints, or 16 weeks.

### Sprint E0 — Desktop architecture and Kotlin engine foundation

#### Dan Secrest tasks

- Extract browser-specific dependencies behind platform interfaces.
- Build Electron shell, preload boundary, navigation, menus, shortcuts, and window lifecycle.
- Reuse shared workbench components without forking their behavior.
- Add Electron renderer smoke/component tests.

#### Jeff tasks

- Scaffold the strictly configured Kotlin/JVM Desktop engine and generated Kotlin contract models.
- Implement the managed local child-process host with versioned stdio transport.
- Implement preload/main-process allowlists and local engine lifecycle contracts.
- Add crash, restart, cancellation, protocol mismatch, and redaction tests.
- Define Desktop threat-model and cross-implementation conformance strategy.

#### Joint acceptance

- The same query workspace renders in Web and Electron from shared packages.
- Electron renderer has no direct Node, filesystem, credential, or driver access.
- A typed Kotlin engine round trip and cancellation pass through stdio on Windows and macOS.
- Desktop changes do not regress Web CI.

### Sprint E1 — Local profiles, keychain, and workspace state

#### Dan Secrest tasks

- Adapt Connection Hub and profile forms for direct, file, VPN, TLS, and SSH connections.
- Build local preferences, driver-health, import/export, and recovery UI.
- Add macOS/Windows-specific interaction and keyboard tests.

#### Jeff tasks

- Implement local SQLite migrations, SecretReference, macOS Keychain, Windows Credential Manager, SSH, TLS, and driver manager.
- Implement the Kotlin/JDBC PostgreSQL and SQLite connection adapters and local profile diagnostics test-first.
- Add corruption, locked keychain, missing credential, tunnel, certificate, and driver tests.
- Run the canonical connection and type-mapping fixtures against both Kotlin adapters.

#### Joint acceptance

- Profiles and secrets satisfy all `D1.2`, `D2.1`, and `D2.2` criteria.
- Restart restores workspaces but never reconnects or executes automatically.
- The Connection Hub retains shared behavior with Desktop-only connection options.

### Sprint E2 — Kotlin query, metadata, and result workflows

#### Dan Secrest tasks

- Validate navigator, editor, grid, query status, parameter, and export workflows in Electron.
- Adapt filesystem save/export dialogs and desktop progress/error states.
- Add packaged Electron E2E for metadata, query, cancellation, and export.

#### Jeff tasks

- Implement Kotlin metadata discovery, query execution, ordered streaming, parameter binding, cancellation, and export behind stdio.
- Implement local file operations through allowlisted main-process commands.
- Run PostgreSQL and SQLite query/metadata contract suites through the local-engine transport.
- Add slow-consumer, engine-crash, malformed-result, cancellation-race, and cleanup tests.

#### Joint acceptance

- Connection Hub plus SQL Editor & Results workflows pass in the packaged desktop app.
- Spring Boot/Java Web and Kotlin Desktop produce equivalent metadata and query outcomes for canonical PostgreSQL fixtures.
- Filesystem and export operations cannot escape user-selected/allowlisted boundaries.
- Engine/server code remains above the 90% coverage gate.

### Sprint E3 — Kotlin staged editing, Safe Mode, and transactions

#### Dan Secrest tasks

- Validate staged insert, update, delete, revert, SQL preview, conflict, and transaction interactions in Electron.
- Adapt production warnings and Desktop-specific confirmation/recovery states.
- Add packaged table-editor and transaction E2E coverage.

#### Jeff tasks

- Implement the Kotlin SQL classifier, Safe Mode decisions, generated DML, transaction state, savepoints, and optimistic concurrency test-first.
- Port every canonical safety-decision fixture used by the Spring Boot/Java backend to the Kotlin conformance suite.
- Add composite-key, no-key, generated-key, partial-failure, uncertain-commit, and rollback tests.

#### Joint acceptance

- Table Data Editor and transaction workflows pass in the packaged Desktop application.
- Java Web and Kotlin Desktop return the same decision code for every canonical safety fixture.
- Ambiguous updates/deletes and unconfirmed destructive operations are blocked.
- Failure never appears as a successful commit.

### Sprint E4 — Kotlin Tier 1 adapters and explain plans

#### Dan Secrest tasks

- Validate MySQL, MariaDB, and SQL Server capability-driven UI states in Electron.
- Complete explain-plan summary, tree, detail, raw, warning, and unsupported-node views.
- Add adapter capability and explain-plan packaged UI tests.

#### Jeff tasks

- Implement Kotlin/JDBC MySQL, MariaDB, and SQL Server adapters against the canonical adapter suite.
- Implement Kotlin plan acquisition/normalization while preserving raw vendor output.
- Add vendor type, identifier, generated-key, cancellation, concurrency, multiple-result, and plan golden tests.

#### Joint acceptance

- All Tier 1 adapters meet their declared Kotlin Desktop contract scope.
- Unsupported behavior is explicit and never silently coerced.
- Explain-plan UI handles canonical and unknown nodes without losing raw output.
- Cross-implementation differential reports contain no unexplained behavior mismatch.

### Sprint E5 — ER diagrams and complete Desktop workflows

#### Dan Secrest tasks

- Validate ER selection, layout, navigation, relationship tracing, details, and export in Electron.
- Run all four Figma POC workflows in packaged Windows and macOS builds.
- Resolve shared-renderer regressions without forking Web and Desktop components.

#### Jeff tasks

- Implement Kotlin relationship graph metadata for composite, cyclic, self-referencing, and permission-restricted schemas.
- Complete local-engine transport for plans, graphs, editing, transactions, and all Tier 1 adapters.
- Run the full Kotlin adapter, safety, protocol, and differential conformance suites.

#### Joint acceptance

- All four Figma POC workflows pass in packaged Desktop builds.
- Canonical ER relationships retain correct endpoints and column ordering.
- Web and Desktop differences are either eliminated or declared through capability contracts.
- Kotlin engine/server coverage remains at least 90% with critical safety branches at 100%.

### Sprint E6 — Platform hardening and packaging

#### Dan Secrest tasks

- Complete Windows/macOS scaling, accessibility, theme, menu, shortcut, and recovery matrices.
- Finish icons, installer experience, onboarding, and desktop documentation.
- Triage visual/platform defects on packaged builds.

#### Jeff tasks

- Complete signing, notarization, installers, update signatures, migration safety, diagnostic bundle, and rollback behavior.
- Run physical/representative platform, keychain, engine crash, state corruption, update tampering, and resource tests.
- Produce compatibility and license artifacts.

#### Joint acceptance

- Desktop passes `D7.1` accessibility, recovery, security, and performance criteria.
- Signed/notarized artifacts install and launch without bypasses.
- Tampered updates fail safely.
- No critical/high security, data-loss, or unsafe-write defect remains.

### Sprint E7 — Desktop release candidate

#### Dan Secrest tasks

- Run final packaged UI/E2E and visual suites on Windows and macOS.
- Complete end-user release notes and known UI limitations.
- Participate in final dogfood and defect review.

#### Jeff tasks

- Run complete adapter, packaging, upgrade/rollback, recovery, signing, and security gates.
- Publish release artifacts, checksums, licenses, compatibility matrix, and operational notes.
- Classify every open defect against release gates.

#### Joint acceptance

- All Desktop gates in the parent and detailed sprint plans pass.
- Four packaged POC workflows pass on Windows and macOS.
- Artifacts and release evidence are reproducible from the tagged commit.
- Both developers approve the release candidate.

## 8. Frontend developer handoff package

Before Dan starts a sprint, Jeff provides:

- Approved UX scope and linked Figma frame or interaction specification.
- Current generated TypeScript contract package.
- Required success, loading, empty, denied, degraded, conflict, timeout, cancellation, and error fixtures.
- Adapter capability and role/policy fixtures relevant to the sprint.
- The sprint's acceptance checklist and backend availability date.

Dan can complete the frontend portion when:

- Mock-driven unit, component, accessibility, visual, and Playwright tests pass.
- Every contracted state is demonstrated in Storybook or the component harness.
- The generated client is used without handwritten duplicate transport types.
- No backend behavior is invented in frontend code.
- The frontend PR passes its independent CI lane.
- The final two-day integration window is reserved for the real API.

## 9. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Frontend blocked by backend availability | Contract/fixture package is the first backend deliverable; mocks are schema-validated. |
| Backend API is hard to use | Dan reviews every public contract before implementation. |
| Mock and real behavior drift | Provider/consumer contract CI and hosted Compose E2E are required checks. |
| Spring Boot/Java and Kotlin database behavior drifts | Both implementations run the same versioned adapter, type-mapping, safety-decision, error, and protocol fixtures; unexplained differential results block release. |
| Frontend developer lacks Docker or lab access | All normal frontend work runs with Node, mocks, Storybook, and GitHub-hosted CI. |
| GitHub-hosted runner resources are insufficient | Keep PR suites focused; use a separate developer-controlled test environment for heavyweight database or concurrency suites. |
| Deployment credentials expose the shared cluster | Use protected promotion, namespace-scoped RBAC, immutable images, and no CPQ Secret or workload access. |
| Lab expectations expand into CPQ testing | Keep the lab acceptance suite limited to DB Workbench deployment health and the designated Test PostgreSQL workflow. |
| Non-admin user reaches the application or API | Enforce the admin group/claim in Spring Boot for every protected route and test anonymous/non-admin 401/403 paths. |
| UI SQL check is bypassed | Treat UI checks as advisory; repeat parsing, policy, parameter binding, and identifier validation in Spring Boot and Kotlin engines. |
| CPQ-derived fixture leaks sensitive data | Sanitize before population, keep secrets out of Git, use a dedicated credential, and version only manifests/scenario identifiers. |
| Lab deployment is manual or drifts | Use idempotent SHA-pinned build/deploy scripts with dry-run, health checks, smoke tests, redacted diagnostics, and rollback. |
| Web-first UI forks from Desktop later | Shared renderer and platform interfaces are required from W0; Electron must consume shared packages. |
| Two developers create integration batches | Two-day integration window every sprint and contract changes merge before implementation. |
| Jeff becomes the bottleneck | Frontend mocks, stable contracts, generated clients, and independent CI allow frontend progress without lab/backend access. |

## 10. GitHub Actions references

- [GitHub service containers](https://docs.github.com/en/actions/tutorials/use-containerized-services/use-docker-service-containers)
- [GitHub-hosted runners](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)
- [Self-hosted runners](https://docs.github.com/en/actions/concepts/runners/self-hosted-runners)
- [Managing self-hosted runner access](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/manage-access)
- [Deployment environments and protection rules](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments)
- [Actions Runner Controller](https://docs.github.com/en/enterprise-cloud@latest/actions/concepts/runners/actions-runner-controller)
