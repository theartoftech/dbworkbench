# DB Workbench Phase and Sprint Execution Plan

Status: Proposed execution baseline  
Parent plan: [DB Workbench Development Plan](DB_WORKBENCH_DEVELOPMENT_PLAN.md)  
Two-developer order and ownership: [DB Workbench Two-Developer, Web-First Execution Plan](DB_WORKBENCH_TWO_DEVELOPER_PLAN.md)  
Product surfaces: DB Workbench Desktop and DB Workbench Cloud  
Security model: [DB Workbench Security Threat Model](SECURITY_THREAT_MODEL.md)
Web automated-test environment: GitHub Actions with service containers and Docker Compose
Kubernetes deployment target: Existing shared lab infrastructure with designated Test PostgreSQL database

## 1. Planning rules

### Cadence

- Standard sprint length is two weeks.
- Three-week phases use one two-week implementation sprint followed by one one-week stabilization sprint.
- Sprint IDs are stable work-package identities: `D` identifies Desktop/Kotlin-engine scope and `C` identifies Web/Cloud Spring Boot/Java scope. For example, `D3.2` is the second work package in Desktop Phase 3.
- With the adopted two-developer team, these work packages are executed in the `W0`–`W16` web-first and `E0`–`E7` Desktop order defined in the two-developer plan; they are not independent parallel team tracks.
- A sprint is accepted only when every listed acceptance criterion passes or a documented scope change is approved before the sprint review.

### Required sprint workflow

Every implementation task follows test-driven development:

1. Define typed contracts and write failing tests.
2. Implement the smallest behavior that passes.
3. Add representative failure, boundary, and adversarial cases.
4. Run the relevant unit, integration, adapter, UI, security, and end-to-end suites.
5. Inspect the running application or service using representative data.
6. Record performance, coverage, compatibility, and unresolved-risk evidence in the sprint report.

### Global definition of done

The following criteria apply to every sprint in addition to its sprint-specific criteria:

- TypeScript compiles with strict typing; Java and Kotlin compile with static analysis and configured compiler warnings treated as errors.
- Engine and Cloud server code maintain at least 90% line and statement coverage.
- Safety, generated DML, credential redaction, protocol validation, tenant scoping, authorization, secret boundaries, and audit fail-closed behavior maintain 100% branch coverage when touched.
- No silent fallback is introduced. Unsupported or failed behavior returns a typed error and a specific recovery path.
- New behavior has unit tests and the highest practical integration or end-to-end test.
- Secrets, credentials, database rows, and secret parameters do not appear in routine logs, traces, snapshots, or test artifacts.
- Accessibility checks cover keyboard operation, focus visibility, labels, and relevant contrast.
- Documentation, compatibility notes, migrations, and architecture decisions are updated in the same sprint.
- All changed workflows are run and visually inspected before sprint acceptance.

## 2. Desktop and Kotlin-engine track

## Phase D0 — Architecture and spikes

### Sprint D0.1 — Architecture proofs and risk retirement

Duration: 2 weeks

#### Tasks

- Write architecture decision records for Spring Boot/Java Web boundaries, the Electron/Kotlin-process split, cross-implementation contract testing, stdio protocol, contract generation, local persistence, grid abstraction, driver isolation, and ER layout engine.
- Define the canonical protocol envelope, handshake, version negotiation, request identity, deadlines, cancellation, event streaming, and typed errors.
- Write failing protocol tests for valid round trips, unknown versions, unknown operations, malformed messages, cancellation races, engine termination, and redaction.
- Build the smallest Electron main-process-to-Kotlin-engine lifecycle proof covering start, health, request, stream, cancel, graceful stop, crash detection, and one bounded restart.
- Build PostgreSQL and SQLite connection spikes using the proposed adapter interface.
- Stream a realistic 100,000-row fixture through the engine into a virtualized grid proof.
- Produce the initial threat model for renderer, IPC, engine, drivers, database content, credentials, exports, updates, and local persistence.
- Establish baseline startup, cancellation, throughput, memory, and grid-scroll measurements on reference Windows and macOS machines.

#### Acceptance criteria

- A typed request and multi-event response complete from renderer to engine on Windows and macOS.
- Unknown protocol versions and malformed messages fail with `ProtocolError`; the engine and desktop shell remain usable afterward.
- A cancellation request reaches the test adapter within 250 ms at p95 and resolves as cancelled, completed, or cancellation-not-supported without an orphaned busy state.
- Killing the engine marks sessions closed, preserves editor text, restarts the engine at most once, and does not replay a query or write.
- PostgreSQL and SQLite both pass connection, simple query, metadata, and explicit error proofs through the same adapter contract.
- The 100,000-row proof keeps renderer interaction responsive and records memory and scrolling results against the parent-plan targets.
- The threat model identifies trust boundaries, sensitive assets, abuse cases, mitigations, owners, and blocking Phase 1 actions.
- All protocol and engine spike code meets the 90% coverage gate or is explicitly isolated as disposable spike code that cannot enter production packages.

## Phase D1 — Foundations

### Sprint D1.1 — Monorepo, CI, contracts, and application shell

Duration: 2 weeks

#### Tasks

- Scaffold the monorepo directories defined in the development plan.
- Configure strict TypeScript plus Java and Kotlin compiler/static-analysis rules, formatting, linting, dependency checks, test runners, and coverage enforcement.
- Create Windows and macOS CI jobs for build, unit tests, contract tests, packaging smoke tests, and artifact retention.
- Generate TypeScript, Java, and Kotlin protocol types from the canonical schema and add serialization compatibility tests.
- Implement shared Light and Dark design tokens, typography, spacing, focus, status, and environment-color primitives based on the Figma POC.
- Build the Desktop shell, navigation rail, workspace frame, command routing, error boundary, typed notification model, and diagnostic correlation IDs.
- Define structured logging and redaction contracts before adding operational logs.
- Add deterministic database fixtures and lifecycle helpers for local development and CI.

#### Acceptance criteria

- A clean checkout builds and tests through one documented command on supported development machines.
- Windows and macOS CI produce installable unsigned development artifacts and retain test and coverage reports.
- Deliberately incompatible TypeScript/Java/Kotlin protocol schemas fail CI.
- Engine packages fail CI below 90% line or statement coverage.
- The application shell runs in Light and Dark themes with keyboard-accessible navigation and visible focus.
- An injected renderer error displays a recoverable typed error state with a correlation ID and no raw stack trace.
- Redaction tests prove credentials, connection strings, and secret parameters are absent from logs.
- PostgreSQL and SQLite fixtures start from a documented command and reach a deterministic known schema.

### Sprint D1.2 — Local storage, keychain, and packaging foundation

Duration: 1 week

#### Tasks

- Define and test the local SQLite schema for profiles, workspaces, tabs, saved queries, history metadata, and application settings.
- Implement versioned migrations, backup-before-migration, rollback behavior, and corrupt-store recovery entry points.
- Define the `SecretReference` contract and write provider-contract tests for save, read, replace, delete, missing entry, locked keychain, and denied access.
- Implement macOS Keychain Access and Windows Credential Manager providers.
- Implement workspace autosave and restoration without replaying database operations.
- Add package metadata, application identity, icons/placeholders, and platform packaging configuration.

#### Acceptance criteria

- Plaintext credentials never appear in local SQLite, profile exports, renderer state snapshots, or routine logs.
- Both OS credential providers pass the shared contract suite on their native CI or test hosts.
- A missing or locked credential requests reauthentication and never retries with an empty password.
- Every migration passes forward, rollback where supported, interrupted-migration, and corrupt-input tests.
- Restart restores window, tabs, connection references, and editor text but does not reconnect or rerun queries without user action.
- Development installers launch and display the correct DB Workbench application identity on Windows and macOS.

## Phase D2 — Connections and first adapters

### Sprint D2.1 — Connection Hub, PostgreSQL, and SQLite

Duration: 2 weeks

#### Tasks

- Write UI and service tests for creating, testing, saving, editing, duplicating, searching, grouping, opening, and deleting connection profiles.
- Implement the Connection Hub using the POC layout and shared design tokens.
- Implement staged Test Connection diagnostics for configuration, DNS/path, TCP/file access, TLS, authentication, and database selection.
- Complete PostgreSQL and SQLite adapters for Tier 1 connection, session, metadata, query, cancellation where supported, type mapping, and error normalization.
- Add environment labels, Safe Mode defaults, favorites, last-used status, and read-only profile options.
- Implement credential resolution through `SecretReference` immediately before connection creation.
- Add connection lifecycle events, explicit disconnect, idle session cleanup, and redacted diagnostics.

#### Acceptance criteria

- A user can complete every Connection Hub profile operation without a credential entering renderer persistence.
- Test Connection reports the exact failing stage for invalid host/path, closed port, TLS failure, invalid credentials, and unknown database.
- PostgreSQL and SQLite pass the Tier 1 adapter contract subset assigned to this phase.
- A Production profile defaults to Safe Mode and displays a redundant text-plus-color environment indicator.
- Disconnect closes the engine session and database resources; repeated connect/disconnect tests show no connection leak.
- Connection Hub keyboard navigation, focus order, search, empty state, loading state, and typed error states pass UI tests.
- The implemented screen is visually compared with the Connection Hub POC at the sprint review.

### Sprint D2.2 — Driver, TLS, SSH, and connection hardening

Duration: 1 week

#### Tasks

- Implement driver manifests, allowlisted sources, checksums, installed-version health, incompatible-version handling, and repair actions.
- Add PostgreSQL TLS modes, certificate inspection, custom trust material, and explicit insecure-override warnings.
- Implement SSH tunnel configuration, host-key verification, key/password authentication boundaries, lifecycle, and failure reporting.
- Add profile import/export without credentials and with schema validation.
- Add connection timeouts, retry policy for safe pre-session failures, and cancellation during connection attempts.
- Exercise IPv4/IPv6, Unicode paths, reserved characters, expired certificates, changed host keys, and driver corruption.

#### Acceptance criteria

- A corrupt or checksum-mismatched driver is blocked before loading and offers a tested repair flow.
- TLS certificate failures never silently downgrade validation; insecure override is profile-specific and visibly persistent.
- A changed SSH host key blocks the connection and presents old and new fingerprints for manual review.
- Closing or cancelling a connection attempt terminates its SSH tunnel and pending driver work without leakage.
- Exported profiles contain no credential values and invalid imports produce field-specific typed errors.
- Representative TLS and SSH success/failure integration tests pass with redaction assertions.

## Phase D3 — Query workspace

### Sprint D3.1 — Metadata navigator and SQL authoring

Duration: 2 weeks

#### Tasks

- Define normalized identities for catalogs, schemas, tables, views, columns, keys, indexes, procedures, functions, and sequences.
- Implement lazy metadata loading, refresh, search, permission-aware partial results, and cache invalidation.
- Integrate Monaco Editor with PostgreSQL and SQLite dialect registration, statement boundaries, snippets, formatting, diagnostics, and keyboard commands.
- Implement completion context for active connection, catalog/schema, aliases, identifiers, functions, keywords, and cursor position.
- Add multi-tab query workspaces, dirty state, save, Save As, local recovery, and connection binding.
- Add unit and integration fixtures for mixed case, reserved identifiers, Unicode names, multiple schemas, and restricted metadata users.

#### Acceptance criteria

- Expanding a navigator node loads only the requested metadata scope and meets the 500 ms post-database-response target.
- Refresh invalidates the selected scope without discarding unrelated expanded state.
- Incomplete metadata permissions are identified as partial visibility rather than an empty schema.
- Completion resolves qualified and aliased identifiers correctly across the canonical fixtures.
- Run Selection, Run Statement, and Run Script have distinct tested commands and shortcuts.
- Restart recovers unsaved editor text but never executes it.
- Navigator and editor primary workflows pass keyboard and screen-reader-label tests.

### Sprint D3.2 — Execution, streaming results, cancellation, and export

Duration: 2 weeks

#### Tasks

- Implement typed `QueryRequest`, parameter prompts, statement/script execution, deadlines, transaction selection, and ordered `QueryEvent` streaming.
- Implement bounded row batches, continuation/backpressure, column metadata, multiple result sets, server messages, notices, affected-row counts, and generated keys.
- Build the virtualized result grid with null/binary states, resizing, reordering, sorting, filtering, selection, copy, and keyboard navigation.
- Implement user cancellation, timeout, driver-cancel escalation, and explicit cancellation-not-supported behavior.
- Add CSV and JSON export with streaming, encoding selection, overwrite confirmation, cancellation, partial-file handling, and formula-injection protection.
- Implement query history metadata and configurable retention without recording values marked secret.
- Run 100,000-row, 1,000,000-row export, wide-row, large-text, slow-query, disconnect, and multiple-result-set tests.

#### Acceptance criteria

- The first row batch appears within 250 ms of the engine receiving database results on reference hardware.
- The renderer remains responsive with 100,000 streamed rows and meets the documented scrolling and memory targets.
- Cancellation produces exactly one terminal result and leaves no busy UI, worker, statement, or connection leak.
- A network loss or timeout produces a typed outcome and preserves editor text and already-received read-only results.
- Multiple result sets and server messages remain ordered and visually distinct.
- CSV/JSON exports match canonical golden files for nulls, Unicode, decimals, timestamps, binary values, delimiters, and injection-risk strings.
- The SQL Editor & Results workflow passes packaged Desktop E2E and visual review against the POC.

## Phase D4 — Data editor and safety

### Sprint D4.1 — Staged editing and generated DML

Duration: 2 weeks

#### Tasks

- Define the typed `ChangeSet` model for original, inserted, modified, deleted, invalid, and conflicted row states.
- Write change-set reducer and validation tests before integrating the grid.
- Implement editable-column discovery, verified row identity, type-aware input, null/default/generated-column behavior, and local validation.
- Implement staged inserts, updates, deletes, duplicate row, revert row, revert all, and unsaved-change navigation protection.
- Define adapter DML-generation contracts and generate parameterized PostgreSQL and SQLite statements without concatenating values.
- Build the generated SQL preview, affected-key summary, validation panel, and Review & Save entry point.
- Test composite keys, no-key tables, generated keys, decimals, timestamps, Unicode, binary/large values, and nullable unique keys.

#### Acceptance criteria

- Editing never sends DML before the user enters the review/save flow.
- Inserted, modified, invalid, deleted, and conflicted rows are visually and programmatically distinct.
- Generated DML is parameterized and passes golden tests for PostgreSQL and SQLite.
- Update and delete are blocked when no verified primary or unique key exists.
- Revert restores exact original values and clears only the intended changes.
- Navigating away with staged changes requires an explicit keep, discard, or stay decision.
- The table editor remains responsive with the agreed editable page size and representative wide tables.

### Sprint D4.2 — Transactions, Safe Mode, and concurrency

Duration: 2 weeks

#### Tasks

- Implement the parsed-SQL classification contract for read, write, DDL, transaction control, destructive, and unknown statements.
- Implement `SafetyDecision` evaluation using environment, profile policy, statement class, row identity, transaction choice, and affected-row estimate.
- Implement review confirmation, explicit transaction, commit, rollback, partial failure, uncertain outcome, and recoverable retry states.
- Implement optimistic concurrency using version columns or original-value predicates according to adapter capability.
- Add production typed confirmation and block direct Production writes through standard editor/table workflows.
- Add local audit history for safety decisions, write outcomes, and correlation IDs without credential or row-value leakage.
- Add concurrency, deadlock, timeout, constraint violation, trigger-modified row, disconnect-during-commit, and rollback-failure tests.

#### Acceptance criteria

- Safety classification does not rely on keyword-prefix matching and passes nested/commented/multi-statement adversarial fixtures.
- Production writes cannot execute without review, target confirmation, and explicit transaction under default policy.
- Destructive DDL and keyless update/delete are blocked with a specific recovery path.
- A concurrency conflict shows original, attempted, and current values without overwriting the newer database row.
- An uncertain commit outcome disables further writes on that session until reconciliation or reconnect.
- Failed commits preserve the staged change set and offer tested retry, edit, copy SQL, and discard actions.
- Safety policy and generated DML touched in this sprint achieve 100% branch coverage.
- The Table Data Editor workflow passes packaged Desktop E2E and visual review against the POC.

## Phase D5 — Broader Tier 1 database support

### Sprint D5.1 — MySQL and MariaDB adapters

Duration: 2 weeks

#### Tasks

- Add MySQL and MariaDB fixture environments using the canonical adapter schemas.
- Implement connection properties, TLS, cancellation behavior, catalogs/schemas, metadata, type mapping, query streaming, DML generation, optimistic concurrency, and explain-plan input.
- Normalize vendor errors into the shared taxonomy while preserving safe vendor codes and diagnostics.
- Add identifier quoting, SQL-mode, timezone, zero-date, unsigned numeric, JSON, generated-column, and auto-increment tests.
- Run the shared connection, metadata, execution, results, editing, safety, and ER-relationship contract suites against supported versions.
- Update the compatibility matrix and in-product capability/limitation display.

#### Acceptance criteria

- MySQL and MariaDB pass every Tier 1 contract assigned through Phase D5.
- Vendor-specific type fixtures round-trip or produce an explicit unsupported mapping; no silent coercion occurs.
- Cancellation and timeout behavior is documented and reflected accurately in adapter capability flags.
- Generated DML and concurrency checks pass composite-key and auto-increment fixtures.
- Supported server and driver versions appear in machine-readable manifests and the connection UI.
- PostgreSQL and SQLite regression suites remain green.

### Sprint D5.2 — Microsoft SQL Server and compatibility stabilization

Duration: 1 week

#### Tasks

- Add a SQL Server fixture environment and supported driver manifest.
- Implement SQL Server connection properties, TLS, catalogs/schemas, metadata, execution/cancellation, type mapping, DML generation, concurrency, and plan input.
- Cover bracketed identifiers, schemas, identity columns, `datetimeoffset`, `uniqueidentifier`, `nvarchar`, `varbinary`, `decimal`, `rowversion`, and multiple result sets.
- Run the full Tier 1 contract suite across PostgreSQL, SQLite, MySQL, MariaDB, and SQL Server.
- Classify and publish every remaining capability gap or compatibility limitation.

#### Acceptance criteria

- SQL Server passes every Tier 1 contract assigned through Phase D5.
- `rowversion` optimistic concurrency and identity-key insertion pass integration tests.
- Multiple result sets, informational messages, cancellation, deadlock, and timeout states normalize correctly.
- The five Tier 1 adapters pass the complete shared regression suite with no database-specific UI branch for behavior covered by capabilities.
- No unresolved critical or high-severity adapter defect remains at sprint review.

## Phase D6 — Explain plans and ER diagrams

### Sprint D6.1 — Explain-plan normalization and presentation

Duration: 1 week

#### Tasks

- Define raw and normalized explain-plan contracts with explicit loss/unknown fields.
- Implement PostgreSQL, MySQL/MariaDB, and SQL Server plan adapters; expose SQLite text/tree information when available.
- Build plan summary, tree navigation, node cost/row/time details, warnings, raw-plan view, and copy/export.
- Add golden fixtures for scans, joins, sorts, aggregates, estimates versus actuals, missing indexes, and unsupported plan formats.
- Add safe execution rules so `EXPLAIN ANALYZE` or equivalent never runs implicitly.

#### Acceptance criteria

- Every supported adapter preserves raw plan output alongside normalized nodes.
- Unsupported or partially parsed nodes remain visible with explicit unknown fields rather than disappearing.
- Potentially executing plan modes require an explicit user choice and follow Safe Mode policy.
- Golden plan fixtures render deterministically and retain vendor-specific diagnostics.
- Keyboard navigation and accessible labels cover the plan tree and detail panel.

### Sprint D6.2 — Schema graph and ER workspace

Duration: 2 weeks

#### Tasks

- Define graph identities for tables, ordered composite keys, foreign keys, and incomplete metadata.
- Build scoped object selection, relationship discovery, graph filtering, search, pan, zoom, fit, focus related objects, and auto-layout.
- Implement incremental layout and configurable limits for large schemas.
- Build accessible table details and keyboard navigation independent of the visual canvas.
- Implement deterministic SVG and PNG export and compare exports with the visible model.
- Test composite/cyclic/self-referential relationships, duplicate names across schemas, missing permissions, 100-table, and 500-table fixtures.

#### Acceptance criteria

- All canonical foreign-key relationships, including composites and cycles, render with correct endpoints and column order.
- Missing relationship permissions produce an incomplete-metadata warning rather than “no relationships.”
- Layout meets the 100-table/150-relation and 500-table/800-relation timing targets from the parent plan.
- Search and focus identify the correct object across duplicate names in different schemas.
- SVG/PNG exports contain the selected scope and match the visible relationships.
- The Schema Explorer & ER Diagram workflow passes packaged Desktop E2E and visual review against the POC.

## Phase D7 — Desktop beta hardening and release

### Sprint D7.1 — Accessibility, recovery, and performance hardening

Duration: 2 weeks

#### Tasks

- Complete Light theme and validate both themes across all primary workflows.
- Audit keyboard operation, focus order, screen-reader labels, contrast, scaling, reduced motion, and error announcements.
- Run Windows scaling tests at 100%, 125%, 150%, and 200% plus macOS Retina tests.
- Complete renderer crash, engine crash, corrupted local state, interrupted migration, disk-full export, and workspace-recovery behavior.
- Profile startup, idle memory, streamed results, grid scrolling, metadata browsing, and ER layout against release targets.
- Resolve dependency, license, vulnerability, CSP, IPC allowlist, update, and export security findings.
- Complete onboarding, privacy, diagnostics-preview, recovery, compatibility, and driver-license documentation.

#### Acceptance criteria

- All primary workflows are operable by keyboard and meet WCAG 2.2 AA contrast targets in both themes.
- Supported scaling configurations have no blocking clipping, overlap, unreachable control, or illegible text defect.
- Crash and corrupted-state tests preserve user-authored SQL and do not replay database operations.
- Performance and memory targets in the parent plan pass on both reference operating systems.
- Zero unresolved critical or high-severity security finding remains.
- Diagnostics preview shows exactly what will be shared and redaction tests pass.

### Sprint D7.2 — Signed release candidate and Desktop gates

Duration: 1 week

#### Tasks

- Complete macOS signing/notarization, Windows signing, installers, update metadata, and signature verification.
- Test clean install, upgrade from the previous test version, failed upgrade, rollback, uninstall, and preservation of user state.
- Run all Tier 1 adapter suites on supported database/driver versions.
- Run the four packaged POC workflows on physical or representative Windows and macOS systems.
- Produce the release compatibility matrix, known limitations, support bundle procedure, recovery runbook, and release notes.
- Conduct final dogfood review and classify every open defect against release gates.

#### Acceptance criteria

- Signed Windows and notarized macOS packages install and launch without bypass instructions.
- Tampered update packages are rejected and the current version remains usable.
- Clean install, upgrade, rollback, and uninstall tests pass without credential or workspace loss outside documented behavior.
- All Tier 1 adapter, security, coverage, accessibility, performance, and packaged E2E gates pass.
- No unresolved data-loss, unsafe-write, critical/high security, or release-blocking compatibility defect remains.
- Release artifacts, checksums, compatibility matrix, licenses, notes, and runbooks are complete and reproducible.

## 3. Web/Cloud track with GitHub container testing and lab deployment

## Phase C0 — Architecture, CI, and deployment spikes

### Sprint C0.1 — Contract, GitHub container, and Kubernetes deployment proof

Duration: 2 weeks

#### Tasks

- Define the GitHub-hosted frontend, backend, contract, Compose integration, and image-build workflows.
- Define the DB Workbench Kubernetes deployment inputs: namespace, registry, ingress, service, configuration, deployment identity, Secret, and Test PostgreSQL endpoint.
- Create namespace-scoped Kubernetes manifests that do not reference CPQ application services, credentials, or data.
- Extend the threat model for browser sessions, OIDC, BFF, control store, cache, audit, connector, worker, Kubernetes API, Secrets, exports, and cross-tenant threats.
- Define typed Cloud API and internal streaming envelopes that reuse the shared query protocol.
- Prove a browser query stream through the API/worker to a GitHub-hosted PostgreSQL service container with bounded cancellation and no credential in the browser.
- Build the first OCI image and deploy it through the existing authorized path to the DB Workbench namespace.
- Prove Test Connection, metadata browse, and read query against the designated Test PostgreSQL database.

#### Acceptance criteria

- Frontend and backend PR workflows pass independently using GitHub-hosted runners and published contracts.
- DB Workbench deploys to its namespace using an immutable image that already passed GitHub CI.
- A browser-authenticated query reaches the GitHub PostgreSQL fixture in CI and the designated Test PostgreSQL database after lab deployment.
- Browser storage, browser network traces, control-plane persistence, logs, and traces contain no database credential.
- Cancelling or abandoning the proof releases the worker and database connection within 30 seconds.
- The deployment identity cannot read or modify CPQ application Secrets or workloads.
- Dan Secrest can run all frontend application scenarios through mocks and GitHub containers without lab access.
- The revised threat model has no unowned critical mitigation entering Phase C1.

## Phase C1 — Identity and workspace foundation

### Sprint C1.1 — Organizations, workspaces, and OIDC sessions

Duration: 2 weeks

#### Tasks

- Define typed `Organization`, `Workspace`, `Principal`, `Membership`, and session contracts.
- Write negative tenant-isolation tests before implementing repositories or endpoints.
- Implement OIDC Authorization Code with PKCE through the BFF using secure HTTP-only, same-site cookies.
- Implement organization/workspace creation, invitation, membership acceptance, selection, and removal.
- Derive organization and workspace scope from the authenticated server session rather than browser-provided identifiers.
- Add control-store migrations, tenant-scoped repository abstractions, and database row-level security where practical.
- Implement session rotation, logout, expiration, listing, and administrator termination.
- Add audit envelopes for authentication and membership lifecycle events.

#### Acceptance criteria

- Login, callback, session rotation, logout, expiration, and administrator termination pass in the GitHub-hosted integration environment using the approved test identity configuration.
- Only the approved `db-workbench-admin` group/claim can load the application or invoke protected REST/WebSocket routes; anonymous and authenticated non-admin matrices return the correct 401/403 response.
- Provider tokens are absent from browser storage and application URLs.
- Changing path, query, header, body, WebSocket, or cache-key tenant identifiers cannot access another organization/workspace.
- Removed members cannot start new operations within 30 seconds and active sessions follow the documented revocation policy.
- Every organization/workspace table and cache key is tenant-scoped and covered by negative isolation tests.
- Authentication and membership audit events include actor, target, outcome, tenant scope, time, and correlation ID without sensitive token content.
- Tenant scoping and session authorization code touched in this sprint achieves 100% branch coverage.

### Sprint C1.2 — Roles, grants, and audit foundation

Duration: 1 week

#### Tasks

- Define `Owner`, `Administrator`, `Developer`, `Analyst`, `Support Read Only`, and `Auditor` role permissions.
- Implement organization/workspace role assignments and connection-grant placeholders.
- Centralize authorization decisions with typed permit/deny reasons and policy-version identity.
- Implement append-only audit ingestion, integrity fields, retention metadata, and basic search by actor/action/outcome/time.
- Add authorization-cache invalidation for membership, role, session, and policy changes.
- Build initial workspace selector and access-denied UI states.

#### Acceptance criteria

- A role-permission matrix test covers every operation and every built-in role with explicit permit or deny.
- Authorization occurs before protected repository, secret, connector, worker, export, and audit operations.
- Role removal invalidates cached permits within 30 seconds.
- Auditors can search audit metadata but cannot execute queries or reveal credentials.
- Audit records are append-only through application roles; attempted update/delete is denied and recorded.
- Denied UI states identify the missing permission without exposing the existence or metadata of unauthorized resources.

## Phase C2 — Private data plane

### Sprint C2.1 — Gateway identity, registration, and Kubernetes Secrets

Duration: 2 weeks

#### Tasks

- Define typed `ConnectorRegistration`, assignment, attestation, health, version, certificate, and revocation contracts.
- Implement gateway registration with one-time bootstrap material, mTLS identity, certificate rotation, and minimum-version enforcement.
- Implement heartbeats and staged health for control reachability, DNS, route, TLS, secret access, database access, worker capacity, and version.
- Define the secret-provider contract and write tests for read, denied, missing, rotated, malformed, and stale-reference behavior.
- Implement the Kubernetes Secrets provider scoped to the DB Workbench namespace/service account.
- Implement shared connection definitions that reference secret locations but cannot read secret values through the control-plane API.
- Add GitHub-hosted PostgreSQL fixtures and the dedicated lab Test PostgreSQL connection definition without reusing CPQ credentials.

#### Acceptance criteria

- Only registered, assigned, compatible gateways with valid certificates receive work.
- Certificate rotation succeeds without losing healthy sessions; expired, revoked, and wrong-tenant certificates are rejected.
- The gateway health UI distinguishes each staged health failure with a tested recovery path.
- Kubernetes RBAC permits access only to approved DB Workbench Secrets and denies CPQ or other namespace Secrets.
- Rotating a database Secret affects the next new connection without exposing old or new values in logs, audit, or control storage.
- The control plane can create, grant, and diagnose a connection but cannot retrieve its credential.
- Connector registration, secret boundary, and tenant assignment branches achieve 100% coverage.

### Sprint C2.2 — Isolated workers, budgets, and private networking

Duration: 2 weeks

#### Tasks

- Implement query-worker allocation, typed `QueryLease`, lifecycle, health, cancellation, terminal cleanup, and one-operation ownership.
- Enforce per-operation CPU, memory, time, row, byte, and database-connection budgets.
- Run workers as non-root with read-only filesystems, restricted Linux capabilities, temporary writable storage, and explicit service identities.
- Generate or apply network policies restricting worker egress to its assigned database, gateway, DNS, and required services.
- Implement bounded connection pools with per-user/workspace/connection concurrency limits and fair scheduling.
- Add worker crash, database disconnect, slow consumer, deadline, cancellation escalation, connection leak, and noisy-neighbor tests.
- Keep crash, disconnect, quota, leak, and noisy-neighbor tests in GitHub-hosted CI or a separate developer-controlled test environment.

#### Acceptance criteria

- A worker cannot reach unauthorized Secrets, databases, the control store, or another tenant's worker; the lab deployment has no CPQ application permission.
- CPU, memory, time, row, byte, and connection limits terminate or throttle work with `QuotaExceededError` and reclaim resources.
- Every query reaches exactly one terminal state and releases its worker and connection within the defined cleanup window.
- Killing a worker never causes automatic replay of a query or write.
- Per-tenant fair-scheduling tests show a noisy tenant cannot starve a second tenant within the configured service target.
- Stress tests are never executed against the shared CPQ lab infrastructure.
- Worker isolation, lease authorization, budget enforcement, and cleanup branches achieve 100% coverage where identified as critical.

## Phase C3 — Cloud workbench alpha

### Sprint C3.1 — Browser connection hub and query streaming

Duration: 2 weeks

#### Tasks

- Package the shared React renderer as the Cloud SPA with Cloud-specific routing and session handling.
- Build organization/workspace context, shared Connection Hub, granted-connection list, environment policy indicators, and connector health summaries.
- Implement authenticated browser-to-BFF query start, ordered event streaming, backpressure, cancellation, deadline, reconnect status, and terminal cleanup.
- Add UI SQL injection/dangerous-statement checks for early feedback while keeping the backend parser, policy, parameter binding, and identifier validation authoritative.
- Reuse shared SQL editor, result grid, error taxonomy, adapter capabilities, and Safe Mode presentation.
- Add CSRF, origin, cookie, WebSocket/session binding, duplicate request, replay, and abandoned-browser tests.
- Run connection, query, large result, cancellation, connector outage, and revocation E2E flows against GitHub-hosted PostgreSQL.

#### Acceptance criteria

- A signed-in user sees only connections granted in the active server-derived workspace.
- The browser cannot select a different tenant or connection by modifying URL, API payload, headers, or stream parameters.
- First result batch reaches the browser within 500 ms of worker receipt in the GitHub-hosted reference path.
- A 100,000-row result remains responsive with bounded browser, API, gateway, and worker memory.
- Closing the tab or losing the browser stream cancels the query and releases resources within 30 seconds unless approved background execution is enabled.
- Session or grant revocation blocks new queries within 30 seconds and updates the active UI explicitly.
- Connection Hub and SQL workspace pass keyboard, accessibility, security, and visual regression tests.

### Sprint C3.2 — Metadata, saved queries, and bounded exports

Duration: 2 weeks

#### Tasks

- Implement tenant-scoped metadata requests, caching, refresh, permission-aware partial results, and connector routing.
- Add private and workspace-visible saved queries, folders, tags, ownership, publish/unpublish, and optimistic versioning.
- Prevent secret parameters and unauthorized connection bindings from being published with a query.
- Implement encrypted object-storage-compatible export abstraction using a containerized CI test target, short retention, authorization recheck, and single-purpose download.
- Implement export row/byte/time quotas, cancellation, content-disposition safety, CSV formula-injection protection, and cleanup jobs.
- Add metadata cache-poisoning, cross-tenant saved query, shared-edit conflict, copied-link, expired-link, replay, and storage-failure tests.

#### Acceptance criteria

- Metadata cache keys include tenant, workspace, connection, adapter, and metadata scope; cross-tenant cache tests return no data.
- Publishing a saved query never exposes a secret parameter value or an unauthorized connection.
- Concurrent saved-query edits produce an explicit conflict instead of silently overwriting.
- Export downloads recheck the authenticated user and grant; possession of the URL alone is insufficient.
- Expired, revoked, replayed, cross-user, and cross-tenant export links are denied and audited.
- Export objects and partial failures are removed according to tested retention/cleanup policy.
- Cloud connection, query, metadata, save/share, and export alpha workflows pass full GitHub-hosted Compose E2E.

## Phase C4 — Governance and production safety

### Sprint C4.1 — Connection grants, query policy, limits, and Safe Mode

Duration: 2 weeks

#### Tasks

- Define versioned `AccessPolicy` contracts for environments, statement classes, read/write permissions, timeouts, row/byte limits, concurrency, export, and approval requirements.
- Implement connection grants at role, user, and workspace scope with deterministic precedence and deny-by-default behavior.
- Implement the Spring Boot/Java SQL classifier and `SafetyDecision` behavior against the canonical decision fixtures also required by the Kotlin Desktop engine.
- Enforce policy before secret resolution, worker allocation, query start, export, and data editing.
- Add policy simulation/test UI showing representative decisions before publication.
- Implement policy cache invalidation, effective-policy display, and immutable policy-version references in query leases/audit events.
- Add bypass, stale policy, unknown SQL, mixed script, comment obfuscation, stored procedure, and concurrent policy-change tests.

#### Acceptance criteria

- Every query and export records the exact policy version and permit/deny reason used.
- Denied operations cannot resolve a secret, allocate a worker, or open a database connection.
- Production writes are blocked or require approval exactly as configured; unknown classifications fail closed.
- A published policy change affects new operations within 30 seconds and cannot retroactively alter recorded audit decisions.
- Policy simulation results match enforcement for the canonical decision fixture suite.
- Attempts to bypass policy through multi-statement scripts, comments, encodings, alternate endpoints, retries, or stale streams fail.
- Policy, tenant scope, and Safe Mode critical branches achieve 100% coverage.

### Sprint C4.2 — Approvals, audit search, and session administration

Duration: 2 weeks

#### Tasks

- Define time-bounded approval requests with requester, approver, target, allowed actions, reason, ticket reference, start/end, and revocation.
- Implement request, approve, deny, expire, revoke, and consume-on-use or duration-based approval behavior.
- Prevent self-approval unless an explicit tested organization policy permits it.
- Complete audit ingestion/search for authentication, membership, connection, policy, approval, query, cancellation, result metadata, export, and administration events.
- Implement administrator views and actions for browser sessions, database sessions, workers, connectors, approvals, and connection grants.
- Make governed writes and administrative changes fail closed when audit or approval state is unavailable.
- Add clock skew, race, duplicate approval, expired approval, revoked mid-query, audit partition, recovery ordering, and administrator termination tests.

#### Acceptance criteria

- Approval grants only the requested actions, target, user, and time window; reuse outside those bounds is denied.
- Default policy prevents self-approval and separation-of-duty tests pass.
- Expired or revoked approval blocks new work within 30 seconds and active work follows documented policy.
- Every governed write has correlated request, decision, query, transaction outcome, and approval audit events.
- When audit storage is unavailable, governed writes and administrative changes fail before side effects occur.
- Administrators can terminate a selected browser/database session or connector without affecting unrelated tenants.
- Auditors can search and export authorized audit metadata but cannot execute database operations.

## Phase C5 — Container packaging and Kubernetes deployment

### Sprint C5.1 — Repeatable image build and Kubernetes deployment

Duration: 2 weeks

#### Tasks

- Build versioned OCI images with non-root users, minimal runtime content, health metadata, software bill of materials, and vulnerability scanning.
- Create Helm/Kubernetes deployment assets for the DB Workbench web/API runtime and required supporting DB Workbench components.
- Implement idempotent database migrations, preflight validation, backup-before-upgrade hooks, and explicit rollback compatibility.
- Add readiness, liveness, startup, and dependency health probes with staged/degraded health reporting.
- Add DB Workbench metrics and diagnostics for authentication, API/query latency, pool usage, connection health, cancellation, and errors.
- Add redacted structured logs and trace correlation without raw SQL or row data by default.
- Build and test the image in GitHub Actions, then promote it through the existing authorized path to the DB Workbench lab namespace.
- Implement and test `scripts/build-test-image.sh` and `scripts/deploy-test.sh` with immutable SHA tags, dry-run, health waits, Test PostgreSQL smoke checks, redacted diagnostics, and rollback.

#### Acceptance criteria

- A documented command deploys a clean, healthy DB Workbench environment into its lab namespace.
- Images run non-root, pass the vulnerability policy, include an SBOM, and contain no build credentials or unnecessary package managers.
- Migration preflight blocks incompatible or unsafe upgrades before changing the control store.
- Probes distinguish application health from dependency degradation and do not create restart loops during recoverable outages.
- Diagnostics show DB Workbench health without exposing credentials, SQL text, or row data.
- A failed deployment or migration leaves the prior version serving or enters an explicit recoverable maintenance state.
- Clean-namespace deployment and smoke tests run automatically from CI artifacts.

### Sprint C5.2 — Deployment smoke testing and rollback

Duration: 1 week

#### Tasks

- Implement post-deployment checks for pod readiness, web/API health, Test Connection, metadata browse, read query, and one controlled write/query workflow when permitted.
- Test application rollback to the prior immutable web image.
- Verify configuration and database credentials come from DB Workbench-owned Kubernetes resources.
- Restrict the deployment identity to the DB Workbench namespace.
- Capture redacted logs and Kubernetes diagnostics when a smoke check fails.
- Document the manual fallback when GitHub cannot reach the lab cluster.
- Explicitly exclude CPQ functional, CPQ database, load, resilience, failure-injection, soak, and backup/restore tests from the lab smoke suite.

#### Acceptance criteria

- The tested image deploys and all bounded Test PostgreSQL smoke checks pass.
- Rolling back restores the prior image and readiness without changing the Test PostgreSQL fixtures unexpectedly.
- The deployment identity cannot list or modify CPQ application Secrets or workloads.
- Smoke artifacts contain no database credential, raw SQL, or returned row data.
- A lab outage does not block frontend work or GitHub-hosted CI; it only defers deployment smoke acceptance.
- No acceptance criterion requires CPQ application access or testing.

## 3.1 Cross-cutting security, TDD, fixtures, and environment gates

These gates apply to every relevant Web, Desktop, backend, and deployment sprint; they are not optional polish work.

### Access and API exposure

- The initial pilot is admin-only through an approved OIDC group/claim such as `db-workbench-admin`.
- Spring Boot/Java enforces authentication and authorization on every REST endpoint, WebSocket handshake, stream, export, connection diagnostic, and administration operation. React route guards do not grant access.
- Anonymous requests return 401; authenticated non-admin users return 403 without application data or capability details. Only minimal liveness/readiness probes are public.
- Add negative tests for missing identity, invalid audience/issuer, stale keys, expired/revoked sessions, malformed role claims, direct API calls, WebSocket origin/session mismatch, and role changes.

### SQL injection and hostile data

- Dan's UI checks catch obvious dangerous patterns and provide immediate feedback; they are explicitly not the security boundary.
- Spring Boot/Java and Kotlin engines parse/classify again, use prepared statements/parameter binding, validate identifiers through metadata allowlists, and reject unsafe/ambiguous statements.
- Run injection regression tests across UI, API, engine, adapters, and browser E2E for quotes, comments, stacked statements, encoding, Unicode confusables, identifier injection, JSON operators, second-order saved queries, and oversized values.
- Render database content inert and test XSS, SVG/URL handling, formula injection, terminal controls, JSON, images, binary values, and copy/export behavior.

### CPQ-derived Test PostgreSQL fixture

- Dan populates an approved, sanitized CPQ-derived schema/data fixture; Jeff owns the secure seed/connection contract and access boundary.
- Version schema/data manifests and scenario identifiers, not uncontrolled dumps or credentials.
- Cover images/BLOBs, JSON documents, large strings, binary values, wide rows, nulls, Unicode, malformed values, large result streaming, pagination, export, controlled edits, and cancellation.
- Use a dedicated least-privilege, rotatable Test PostgreSQL credential. Do not access CPQ application services, CPQ Secrets, or CPQ production data.

### TDD and development baseline

- Backend stories use red-green-refactor: failing contract/security test first, minimal implementation, then refactor.
- Server/engine code must meet 90% line/statement coverage; authorization, SQL safety, secret, and redaction controls require 100% branch coverage.
- UI security state machines, route guards, input checks, accessibility, and recovery flows are test-first; purely visual changes may use component/visual review.
- Minimum laptop: 4 physical cores, 8 GB RAM, 20 GB free SSD, supported Windows/macOS, project-approved LTS JDK, Maven Wrapper, Node LTS, Git, and a modern browser. Docker is optional for local Web development because Spring Boot runs from a JAR against loopback PostgreSQL.

### Build/deploy automation

- `scripts/build-test-image.sh` builds the Web image from the commit SHA, scans dependencies/secrets/images, emits an SBOM, and never places credentials in build arguments.
- `scripts/deploy-test.sh` supports dry-run, validates cluster/namespace/database target, deploys immutable artifacts, waits on health, runs Test PostgreSQL smoke checks, captures redacted diagnostics, and rolls back on failure.
- Both scripts are idempotent, fail fast, namespace-scoped, tested in CI, and used by the protected lab deployment workflow.

## Phase C6 — Web release hardening

### Sprint C6.1 — GitHub-hosted security, browser, performance, and resilience qualification

Duration: 2 weeks

#### Tasks

- Run supported-browser, viewport, keyboard, accessibility, Light/Dark, slow-client, reconnect, and long-session matrices.
- Run authentication, CSRF, SSRF, injection, broken object-level authorization, cross-tenant, cache poisoning, export, secret, mTLS, and worker-isolation security suites.
- Run concurrency tests for 100 active query streams and 500 connected browser sessions in GitHub-hosted or separate developer-controlled infrastructure, or record an approved lower hardware-normalized target.
- Inject pod termination, node drain where safe, connector restart, database restart, DNS failure, network-policy denial, secret rotation, storage pressure, slow audit, and control-plane interruption.
- Verify fair scheduling, rate limits, quotas, backpressure, cancellation, recovery, alerting, and absence of leaked workers/connections.
- Run dependency/license/image scans and resolve critical/high findings.
- Confirm all load and failure scenarios target only CI or the separate test environment, never the shared lab.

#### Acceptance criteria

- Supported browsers complete primary workbench and administration workflows without blocking visual or functional defects.
- Cross-tenant suites report zero unauthorized access across API, control database, cache, audit, export, connector, and worker boundaries.
- No credential, secret parameter, row data, or raw SQL appears in prohibited logs, traces, metrics, browser storage, or diagnostic artifacts.
- Performance meets the parent-plan CI/reference targets or an approved hardware-normalized baseline with documented capacity limits.
- Every injected failure produces the expected typed state, alert, cleanup, and recovery behavior.
- No performance or failure-injection test is sent to the shared lab deployment.
- Zero unresolved critical or high-severity security finding remains.

### Sprint C6.2 — Web release candidate and lab smoke acceptance

Duration: 2 weeks

#### Tasks

- Complete the release-candidate GitHub-hosted contract, backend, database-container, integration, browser, accessibility, security, and compatibility matrices.
- Deploy the immutable release-candidate image into the designated DB Workbench lab namespace.
- Run the bounded Test PostgreSQL smoke suite from the deployed web application.
- Verify Dan Secrest can reproduce all UI acceptance scenarios using mocks and GitHub-hosted containers.
- Test rollback to the prior immutable image and the lab-unavailable deployment outcome.
- Complete installation, configuration, identity, networking, Secrets, security, privacy, compatibility, and troubleshooting documentation.
- Publish explicit non-claims for provider IAM, cloud secret managers, managed private endpoints, KMS, provider load balancers, multi-zone failover, and managed Kubernetes behavior.
- Conduct final release review against shared, Web/Cloud, and lab-smoke release gates.

#### Acceptance criteria

- All required GitHub-hosted checks pass against the immutable release candidate.
- The deployed web application passes readiness, health, Test Connection, metadata, read-query, and permitted controlled-write smoke tests against Test PostgreSQL.
- Frontend acceptance requires neither lab access nor a locally running backend.
- Rollback and lab-unavailable behavior are explicit and tested.
- All service, CI E2E, security, coverage, accessibility, performance, resilience, and compatibility gates pass.
- Provider-specific capabilities are visibly documented as unvalidated and are not enabled or marketed as release features.
- Release images, manifests, checksums, SBOMs, migrations, runbooks, known limitations, and release notes are complete and reproducible.

## 4. Program sequencing and release checkpoints

The Cloud track can overlap the Desktop/shared track after the shared protocol proof is accepted.

| Checkpoint | Required sprints | Demonstrable outcome |
|---|---|---|
| Architecture baseline | D0.1 and C0.1 | Spring Boot/Java Web and Kotlin Desktop protocol proofs conform to the same schemas and PostgreSQL fixtures with documented trust boundaries. |
| Desktop foundation | D1.1–D2.2 | Installable Desktop shell with secure profiles and Tier 1 PostgreSQL/SQLite connections. |
| Desktop query alpha | D3.1–D3.2 | Complete editor, metadata, streaming result, cancellation, and export workflow. |
| Cloud workbench alpha | C1.1–C3.2 plus D3.2 | Authenticated browser workbench reaches granted GitHub-hosted fixture databases through isolated workers. |
| Governed data workflow | D4.1–D4.2 and C4.1–C4.2 | Desktop and Cloud share staged editing, Safe Mode, policy, approval, and audit semantics. |
| Tier 1 compatibility beta | D5.1–D6.2 | Five relational adapters, plans, and ER diagrams pass their contracted scope. |
| Desktop release candidate | D7.1–D7.2 | Signed Windows/macOS packages pass Desktop release gates. |
| Web release candidate | C5.1–C6.2 | GitHub-hosted gates pass and the immutable web image deploys to Kubernetes and queries designated Test PostgreSQL. |

## 5. Sprint review evidence

Every sprint review must include:

- A running demonstration of each accepted user-visible workflow.
- Links to test runs, coverage, security scans, compatibility results, and performance measurements.
- The sprint's acceptance checklist with pass/fail evidence for every criterion.
- New or changed failure modes and the tests that exercise them.
- Updated architecture decisions, diagrams, migrations, runbooks, and user documentation.
- Known defects classified as release blocking, scheduled, accepted risk, or out of scope.
- For deployment sprints, immutable image identity plus Kubernetes and Test PostgreSQL smoke evidence; no CPQ application evidence is required.
