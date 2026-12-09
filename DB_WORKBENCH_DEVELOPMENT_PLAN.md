# DB Workbench Development Plan

Status: Proposed multi-surface v1 plan  
Product name: **DB Workbench**  
Working directory: `DB Workbench` (legacy project folder name)  
Target surfaces: **DB Workbench Desktop** for Windows 11 and macOS 14+, and **DB Workbench Cloud** for modern desktop browsers  
Figma POC: [DB Workbench — Desktop Product Mockups](https://www.figma.com/design/0lVWYMXmyh885F2pZycq0B)
Security model: [DB Workbench Security Threat Model](SECURITY_THREAT_MODEL.md)

## 1. Product definition

DB Workbench is a secure database workbench delivered through two coordinated products:

- **DB Workbench Desktop** connects from a developer's Windows or macOS machine to local, private, and cloud databases.
- **DB Workbench Cloud** runs as a web application near databases in the same cloud network, allowing authorized users to work from a browser without exposing database ports to the public internet.

Both surfaces provide connection management, schema exploration, SQL authoring, result inspection, controlled data editing, explain plans, and ER diagrams. They share behavioral contracts, safety specifications, fixtures, a design system, and a compatibility suite. The Web backend is implemented in Spring Boot/Java; the Desktop engine is implemented in Kotlin/JVM.

The initial product will provide a consistent SQL workflow across databases without hiding vendor-specific behavior. Shared features use a common interface; database-specific capabilities are exposed explicitly through adapter capability flags.

### Product principles

1. **Safe by default.** Production writes, destructive statements, and large unbounded operations require visible guardrails.
2. **Fast for daily work.** Connections, navigation, editing, query execution, and result inspection must stay keyboard-friendly and responsive.
3. **Honest compatibility.** Unsupported features produce an explicit explanation; the app never silently degrades or pretends one database behaves like another.
4. **Deployment-appropriate security.** Desktop credentials stay in the operating-system keychain. The Kubernetes-deployed Web/Cloud release uses Kubernetes Secrets behind a replaceable secret-provider boundary.
5. **Progressive depth.** Common tasks are approachable, while advanced users retain access to explain plans, transactions, vendor syntax, and raw driver properties.
6. **Two implementations, one behavioral contract.** The Spring Boot/Java Web backend and Kotlin/JVM Desktop engine must pass the same adapter, safety, protocol, and compatibility fixtures so semantics cannot drift silently.

## 2. Figma POC translated into product scope

The dark-first POC establishes the shared information architecture and density target. Its four workflows apply to Desktop and Cloud, with Cloud adding organization, workspace, identity, sharing, audit, and connector administration. The Figma Starter plan limited the POC to one visual mode; production must support both Light and Dark themes.

| POC screen | Source artifact | Development epics | Key acceptance signals |
|---|---|---|---|
| Connection Hub | [PNG](design/exports/01-connection-hub.png) | Connection profiles, environment labels, driver health, secrets, recent activity | A user can create, test, save, search, group, open, duplicate, and delete profiles without exposing a password in app state or logs. |
| SQL Editor & Results | [PNG](design/exports/02-query-workspace.png) | Schema navigator, Monaco SQL editor, execution, parameters, result grid, explain plan | A user can author, format, run, cancel, parameterize, inspect, copy, and export a query while the UI remains responsive. |
| Table Data Editor | [PNG](design/exports/03-table-editor.png) | Virtualized table browsing, staged edits, validation, generated SQL preview, transaction controls | Edits remain staged until reviewed; unsafe or ambiguous updates are blocked with a specific recovery path. |
| Schema Explorer & ER Diagram | [PNG](design/exports/04-schema-erd.png) | Metadata discovery, dependency graph, ER layout, filtering, export | A user can generate and navigate an ER diagram for a selected schema and trace foreign-key relationships. |

Visual source: [db-workbench-poc.svg](design/db-workbench-poc.svg).

A second Figma POC should cover Cloud sign-in, workspace selection, shared connections, connector health, role administration, audit history, and approval workflows before the Cloud UI enters implementation.

### Typography note

The product direction uses IBM Plex Sans for interface text and IBM Plex Mono for SQL and tabular data. The browser-based Figma import substitutes Inter and Roboto Mono because local font access was unavailable. Production builds should bundle and validate the intended IBM Plex families before release.

## 3. Users and jobs to be done

### Primary users

- Application developers who need to inspect schemas, write queries, and correct development data.
- Data engineers and analysts who need fast SQL authoring, large result inspection, exports, and explain plans.
- Database administrators who need broad engine support, metadata depth, session visibility, and cautious production access.
- Support and operations engineers who need safe, read-heavy access across local, staging, and production environments.
- Platform and cloud engineers who need database access to remain inside private VPC/VNet boundaries.
- Engineering managers and security administrators who need centralized access policy, approvals, and audit evidence.

### Core jobs

- Configure a secure connection in less than two minutes.
- Find an object without knowing its exact schema location.
- Write and execute SQL with database-aware assistance.
- Inspect, filter, copy, and export large results without freezing the app.
- Make controlled row edits with a complete preview of the generated SQL.
- Understand schema relationships visually.
- Reproduce recent work through saved queries and local history.
- Open a browser, authenticate through company SSO, and access an authorized cloud database without installing a desktop client or opening a public database endpoint.
- Share a governed connection, query, or workspace with a team without sharing its credential.

## 4. Scope

### Shared v1 capabilities

- Connection profiles with environment labels, folders, favorites, color tags, test connection, duplicate, import, and export without credentials.
- Password, TLS, SSH tunnel, and common cloud connection properties.
- Lazy schema navigation for catalogs, schemas, tables, views, columns, indexes, keys, procedures, and functions when supported.
- Monaco-based SQL editing with syntax highlighting, formatting, autocomplete, snippets, diagnostics, multi-tab workspaces, and keyboard shortcuts.
- Selection, statement, and full-script execution with cancellation, configurable timeout, parameter prompts, and transaction state.
- Virtualized result grid with sorting, filtering, column resize/reorder, null visualization, copy, CSV/JSON export, and binary-value handling.
- Table data editor with staged inserts, updates, deletes, validation, SQL preview, rollback, and optimistic-concurrency checks.
- Safe Mode with environment-aware confirmation policies.
- Explain-plan viewer with a generic summary plus adapter-specific details.
- ER diagrams generated from metadata, with search, auto-layout, relationship tracing, and SVG/PNG export.
- Query history and saved queries with configurable retention appropriate to the selected product surface.
- Light and Dark themes, keyboard navigation, accessible focus states, and scalable type.

### Desktop v1 capabilities

- OS keychain storage through Keychain Access on macOS and Credential Manager on Windows.
- Local SQLite storage for workspace state, saved queries, and history.
- Direct, SSH-tunneled, and VPN-routed database connections from the user's machine.
- Signed and auto-updated Windows and macOS packages.

### Web/Cloud v1 capabilities

- Browser application with no direct database connectivity from browser code.
- OIDC/OAuth 2.0 sign-in, organization and workspace membership, role-based access control, and session revocation.
- A cloud data plane deployed in the same VPC/VNet, Kubernetes cluster, or peered network as the target databases.
- Shared connection definitions whose credentials are resolved only inside the data plane.
- Kubernetes Secrets as the validated v1 secret provider, behind a pluggable secret-provider contract.
- Per-user and per-workspace query policies for statement types, timeouts, row limits, byte limits, concurrency, and production approvals.
- Immutable audit events for authentication, connection use, query execution metadata, exports, approvals, policy changes, and administrative actions.
- Streaming results over authenticated HTTPS/WebSocket channels with bounded backpressure and no default server-side result persistence.
- Shared saved queries, folders, tags, and workspace-level query history subject to retention and access policy.
- Connector health, session visibility, connection-pool controls, and administrative diagnostics.
- Container images, Kubernetes manifests or Helm packaging, database migrations, health probes, and documented backup/restore procedures.

### Post-v1 capabilities

- Visual query builder.
- Data compare and schema compare.
- DDL diff and migration generation.
- Import wizard with mapping and validation.
- Team-shared profiles and saved queries.
- Approval workflows integrated with external ticketing or chat systems.
- Enterprise SAML, SCIM provisioning, and fine-grained attribute-based access controls.
- Managed SaaS control plane with customer-deployed outbound-only connectors.
- Provider-native secret managers, workload identities, database IAM authentication, private endpoints, and multi-zone deployment after they can be validated outside the lab.
- Plugin SDK for third-party adapters and panels.
- NoSQL-native workspaces for MongoDB, Redis, Elasticsearch/OpenSearch, and Cassandra.

### Explicit non-goals for v1

- Allowing browsers to connect directly to a database.
- Requiring public database endpoints for Cloud deployment.
- Becoming a general-purpose database proxy for non-DB Workbench applications.
- Full DBA administration parity across every vendor.
- Treating document, key-value, graph, and relational databases as one artificial query model.
- Persisting complete query results in Cloud by default.

## 5. Database support strategy

“Major databases supported” will be delivered in tiers so quality is measurable and vendor differences remain visible.

### Support tiers

| Tier | Meaning | Release requirement |
|---|---|---|
| Tier 1 | Full daily-workflow support | Connection, metadata, SQL editing, query execution/cancel, results, safe table editing, explain plan, and ER diagrams pass the adapter contract suite. |
| Tier 2 | Query and exploration support | Connection, metadata, editor, execution/cancel where supported, results, export, and read-only ER diagrams pass. Editing limitations are shown explicitly. |
| Tier 3 | Experimental or plugin support | Connection and core query workflows work, but capability gaps are documented in-product and the adapter is opt-in. |

### Planned rollout

| Release | Databases | Target tier |
|---|---|---|
| Alpha | PostgreSQL, SQLite | Tier 1 |
| Private beta | MySQL, MariaDB, Microsoft SQL Server | Tier 1 |
| Public beta | Oracle Database, IBM Db2 | Tier 2, promoted to Tier 1 only after write-safety tests pass |
| v1.x | CockroachDB, Amazon Redshift, Snowflake | Tier 2 |
| Later native workspaces | MongoDB, Redis, Elasticsearch/OpenSearch, Cassandra | Tier 2 using non-JDBC adapter contracts |

### Adapter capability contract

Every adapter must declare typed capabilities instead of relying on runtime guessing:

```ts
export interface DatabaseCapabilities {
  readonly catalogs: boolean;
  readonly schemas: boolean;
  readonly statementCancellation: boolean;
  readonly transactionalDdl: boolean;
  readonly savepoints: boolean;
  readonly explainPlan: "none" | "text" | "structured";
  readonly editableResults: boolean;
  readonly generatedKeys: boolean;
  readonly procedures: boolean;
  readonly erRelationships: boolean;
}
```

An adapter that cannot fulfill a requested operation must return a typed `UnsupportedCapabilityError` with the database, driver version, capability, and suggested alternative.

## 6. Architecture

### Chosen stack

- **Desktop shell:** Electron.
- **Shared renderer:** React and TypeScript with strict compiler settings, packaged by Electron for Desktop and served as a browser SPA for Cloud.
- **State and data fetching:** a small typed state layer plus TanStack Query for asynchronous engine calls.
- **Editor:** Monaco Editor with adapter-provided language metadata.
- **Grid:** a virtualized, accessible grid abstraction selected through a performance proof of concept.
- **Web backend:** Spring Boot and Java for the API/BFF, identity and workspace services, authorization, JDBC database adapters, connection management, query workers, query streaming, exports, and administration endpoints.
- **Desktop engine:** Kotlin/JVM using JDBC, packaged as a managed local child process owned by Electron. It independently implements the shared behavioral contracts for adapters, metadata, execution, cancellation, transactions, Safe Mode, plans, and ER metadata.
- **Desktop-to-engine protocol:** versioned, typed request/response/event messages over stdio.
- **Cloud edge/API:** a strictly typed Spring Boot API/BFF that authenticates browser sessions, authorizes every operation, and streams engine events over HTTPS/WebSocket.
- **Cloud internal transport:** mutually authenticated gRPC or an equivalent typed streaming protocol between the control plane and data-plane workers.
- **Cloud control store:** PostgreSQL for organizations, workspaces, memberships, policies, connection metadata, saved queries, and audit indexes.
- **Cloud ephemeral coordination:** Redis-compatible storage only for bounded session, rate-limit, and short-lived coordination data; it is not a source of truth.
- **Cloud exports:** encrypted object storage with short retention, malware/content checks where applicable, and single-purpose signed download links.
- **Local persistence:** SQLite for profile metadata, workspace state, saved queries, and history; secrets are references to OS keychain entries.
- **Diagram layout:** ELK or Dagre behind an interface selected through an ER performance spike.
- **Packaging:** Electron Builder with notarized macOS universal packages and signed Windows installers.
- **Cloud packaging:** OCI containers with Kubernetes as the primary production target and Docker Compose for local integration testing.

### Desktop process boundaries

```mermaid
flowchart LR
  UI[React renderer] -->|allowlisted typed IPC| MAIN[Electron main process]
  MAIN -->|versioned stdio protocol| ENGINE[Kotlin desktop engine]
  ENGINE --> ADAPTER[Database adapter]
  ADAPTER --> DRIVER[JDBC or native driver]
  DRIVER --> DB[(Database)]
  MAIN --> KEYCHAIN[OS keychain]
  MAIN --> STORE[(Local SQLite metadata)]
```

### Cloud process boundaries

```mermaid
flowchart LR
  BROWSER[Browser SPA] -->|HTTPS + OIDC session| EDGE[Spring Boot API / BFF]
  EDGE --> AUTHZ[Authorization + policy]
  EDGE --> CONTROL[Workspace control plane]
  CONTROL -->|mTLS typed stream| GATEWAY[Private data-plane gateway]
  GATEWAY --> WORKER[Isolated Java query worker]
  WORKER --> ADAPTER[Java JDBC adapter]
  ADAPTER --> DB[(Private cloud database)]
  CONTROL --> META[(Control PostgreSQL)]
  CONTROL --> AUDIT[Append-only audit sink]
  WORKER --> SECRETS[Cloud secret manager]
  EDGE --> OBJECTS[(Short-lived encrypted exports)]
```

The browser never receives a database credential and never opens a database protocol connection. Database traffic originates from the private data plane. The control plane stores governance metadata; query workers hold credentials and result batches only for the lifetime required by the operation.

### Cloud deployment models

| Model | Description | Recommended use |
|---|---|---|
| Customer-hosted single plane | The web app, control services, workers, and databases run in one customer-controlled VPC/VNet or cluster. | **Recommended Cloud MVP** because networking, tenancy, and compliance boundaries are easiest to prove. |
| Managed control plane + private connector | DB Workbench hosts identity/workspace services; an outbound-only connector and query workers run in the customer's private network. | Recommended enterprise SaaS evolution after the self-hosted model is hardened. |
| Fully managed shared data plane | Vendor-hosted workers reach customer databases through peering or private endpoints. | Later option; highest operational and cross-tenant risk. |
| Public database endpoint | Workers connect across the public internet with TLS and allowlisting. | Break-glass compatibility only, disabled by default. |

### Same-cloud connectivity model

- Each connection selects an explicit connector route; the control plane never discovers or scans arbitrary private networks.
- Supported private routes are same Kubernetes network, same VPC/VNet, private endpoint/service endpoint, approved peering, or an outbound-only customer connector.
- Security groups, firewall rules, and network policies allow only the assigned data-plane identity and database destination/port.
- Private DNS resolution occurs inside the data plane and its diagnostics distinguish DNS, route, firewall, TLS, authentication, and database-selection failures.
- Static passwords are supported through the validated secret-provider contract. Provider-native short-lived database identities remain an extension point until they can be tested in their actual provider environment.
- The first release is deployed to the existing lab Kubernetes infrastructure used by CPQ and smoke-tested against the designated Test PostgreSQL database. This proves the containerized deployment path, not CPQ integration or public-cloud certification.

### Shared lab deployment environment

The environment that also hosts CPQ is used only as Kubernetes infrastructure for DB Workbench Web.

- GitHub Actions is the authoritative automated test environment. It runs frontend tests, backend tests, contract tests, database-container integration tests, and browser E2E before an image is eligible for lab deployment.
- Jeff deploys the already-tested DB Workbench web image to a DB Workbench namespace using the existing authorized Kubernetes deployment path.
- DB Workbench uses its own deployment, Service, ingress, configuration, service account, and Secrets. It must not depend on CPQ application services, credentials, data, or test automation.
- The deployed application connects to the designated Test PostgreSQL database with a dedicated test credential.
- Lab acceptance is intentionally small: pod readiness, web/API health, Test Connection, metadata browse, a read query, and one controlled write/query workflow when permitted.
- The lab is not used for MySQL, MariaDB, SQL Server, load, resilience, failure-injection, soak, CPQ functional, or CPQ database testing.

This deployment does **not** validate provider-native IAM database authentication, AWS/Azure/Google secret managers, managed private endpoints, provider load balancers, KMS integration, multi-zone failover, managed Kubernetes differences, provider-specific backup services, or CPQ integration.

### Desktop boundary rules

- The renderer has no Node.js access, no direct filesystem access, and no driver access.
- Electron uses `contextIsolation: true`, sandboxed renderers, a narrow preload API, and an allowlist for every IPC message.
- The main process owns windows, updates, local files, keychain operations, and engine lifecycle.
- The engine owns connection pools, metadata, query execution, cancellation, transactions, SQL generation, and adapter behavior.
- Protocol payloads never include plaintext saved passwords. A connection request contains a short-lived secret value resolved by the main process only when opening the connection.
- Each request includes a protocol version, request ID, workspace ID, connection ID, deadline, and cancellation token.
- Unknown protocol fields, versions, operations, and error types fail explicitly.

### Cloud boundary rules

- Every request is bound to an authenticated user, organization, workspace, role set, connection grant, policy version, request ID, and deadline.
- The service derives tenant and workspace identity from the authenticated session; it never trusts tenant identifiers supplied by the browser.
- Authorization occurs before metadata lookup, secret resolution, worker allocation, query execution, export creation, or audit retrieval.
- A data-plane gateway accepts commands only from authenticated control-plane identities and only for its assigned organization/workspace scope.
- Query workers are short-lived or strongly isolated, have bounded CPU/memory/connections, and cannot reach control-plane databases directly.
- Database credentials are resolved just in time, kept only in worker memory, and never returned to the control plane or browser.
- Results are streamed with row and byte budgets. Abandoned browser sessions trigger cancellation and worker cleanup.
- Logs and traces contain query hashes and correlation IDs by default, not raw SQL or row data. Policy may opt into audited SQL text with explicit retention controls.
- Audit writes are append-only and fail closed for governed write operations when the audit sink is unavailable.

### Recommended repository structure

```text
db-workbench/
  apps/
    desktop/              Electron main, preload, packaging
    web/                  Cloud SPA entry point
    api/                  Spring Boot/Java API, engine, and browser streaming
    renderer/             Shared React workbench UI
  cloud/
    control-plane/        Organizations, workspaces, policy, connections
    data-plane/           Private gateway and query-worker orchestration
    identity/             OIDC integration, sessions, service identities
    audit/                Append-only events, retention, and export
    deployment/           Containers, Helm/Kubernetes, migrations
  web-backend/
    core/                 Java sessions, execution, metadata, and safety
    worker/               Spring Boot worker host and resource enforcement
    adapters/             Java JDBC adapters
      postgresql/
      mysql/
      mariadb/
      sqlserver/
  desktop-engine/
    protocol/             Kotlin stdio messages and protocol tests
    core/                 Kotlin sessions, execution, metadata, and safety
    adapters/             Kotlin/JDBC Desktop adapters
      postgresql/
      sqlite/
      mysql/
      mariadb/
      sqlserver/
  packages/
    ui/                   Tokens and reusable components
    contracts/            Canonical schemas and generated TypeScript/Java/Kotlin types
    authorization/        Shared policy types and decision fixtures
    test-fixtures/         Shared schemas and golden datasets
  design/                 Figma-derived POC assets
  docs/
    architecture/
    decisions/
    compatibility/
```

## 7. Core domain contracts

The implementation must define strict types for parameters and return values at every boundary.

### Essential entities

- `ConnectionProfile`: non-secret connection configuration and environment policy.
- `SecretReference`: opaque OS-keychain locator; never a credential value.
- `DriverDescriptor`: vendor, driver version, source, checksum, license metadata, and health.
- `DatabaseSession`: connection identity, transaction state, server metadata, and capabilities.
- `MetadataNode`: lazily loaded object with stable identity and adapter-specific attributes.
- `QueryRequest`: SQL, execution scope, parameters, page size, timeout, transaction choice, and safety context.
- `QueryEvent`: progress, result-set metadata, row batch, message, plan, warning, completion, or typed failure.
- `ResultPage`: schema plus a bounded row batch and continuation cursor.
- `ChangeSet`: inserts, updates, deletes, original values, validation state, and generated statement previews.
- `SafetyDecision`: allow, require confirmation, require read-only session, or block, including machine-readable reasons.
- `Organization`: top-level Cloud security and billing boundary.
- `Workspace`: scoped collaboration boundary for members, connections, policies, queries, and audit access.
- `Principal`: authenticated human or service identity with issuer and assurance context.
- `RoleAssignment`: principal-to-role binding at organization, workspace, or connection scope.
- `AccessPolicy`: versioned, testable rules for connection use, SQL classes, limits, approvals, and retention.
- `ConnectorRegistration`: identity, network location, version, capabilities, health, and assigned scopes for a private data-plane gateway.
- `QueryLease`: short-lived authorization for one worker operation with resource budgets and cancellation identity.
- `AuditEvent`: append-only, tenant-scoped record with actor, action, target, policy decision, outcome, and correlation ID.

### Error taxonomy

Errors must cross the protocol as typed values with a user-safe message and diagnostic metadata:

- `AuthenticationError`
- `AuthorizationError`
- `NetworkError`
- `TlsError`
- `SshTunnelError`
- `DriverError`
- `SyntaxError`
- `QueryTimeoutError`
- `QueryCancelledError`
- `TransactionError`
- `UnsupportedCapabilityError`
- `SafetyPolicyError`
- `OptimisticConcurrencyError`
- `ProtocolError`
- `TenantIsolationError`
- `PolicyDeniedError`
- `ConnectorUnavailableError`
- `QuotaExceededError`
- `AuditUnavailableError`

Unknown exceptions are converted to `InternalEngineError` with a correlation ID. Stack traces remain in redacted local diagnostic logs and are never shown as raw fallback UI.

## 8. UX requirements by workflow

### Connection Hub

- Profiles show vendor, database, host, environment, status, and last-used time.
- Environment color is redundant with a text label so status never relies on color alone.
- Test Connection reports DNS, TCP, TLS, authentication, and database-selection stages separately.
- Production profiles default to Safe Mode and a read-only session when the driver supports it.
- Driver health exposes installed version, recommended version, checksum, and an explicit update action.

### SQL workspace

- Object search filters a lazily loaded navigator without loading the entire database up front.
- Completion is scoped by the current database, catalog, schema, dialect, aliases, and cursor position.
- Run Selection, Run Statement, and Run Script are separate commands with distinct shortcuts.
- Multiple result sets appear in ordered tabs; server messages never overwrite result data.
- Cancellation remains available while the engine is working and reports whether the driver acknowledged it.
- The result grid streams bounded batches and never materializes an unbounded result in renderer memory.

### Table editor

- Data edits are staged locally and visually distinguish inserted, changed, invalid, and deleted rows.
- Review & Save shows generated SQL, affected keys, target profile, environment, transaction behavior, and warnings.
- Updates and deletes require a primary key or a verified unique key. Otherwise they are blocked by default.
- Optimistic concurrency compares original values or a version column before commit.
- Commit failure preserves the staged change set and gives explicit retry, edit, copy SQL, or discard actions.

### Schema and ER explorer

- Users can include or exclude objects before layout.
- The diagram supports pan, zoom, fit, search, focus related objects, and relationship highlighting.
- Composite keys and foreign keys are modeled as ordered column sets.
- Missing foreign-key permissions are reported as incomplete metadata, not as “no relationships.”
- Large schemas use incremental layout and configurable object limits.

### Cloud workspace and administration

- The application always displays the active organization, workspace, connection, and environment.
- Shared connections show who may use them, the governing policy, credential provider, connector route, and last health check without revealing a secret.
- Workspace roles begin with `Owner`, `Administrator`, `Developer`, `Analyst`, `Support Read Only`, and `Auditor`; custom roles are post-v1.
- A user can request time-bounded production access when policy requires approval. Approvers see the target, requested actions, duration, reason, and ticket reference.
- Saved queries have private and workspace visibility. Publishing a query never publishes parameters marked secret.
- Administrators can revoke a user session, database session, connector, connection grant, or approval independently.
- Audit search supports actor, workspace, connection, environment, action, decision, outcome, time range, and correlation ID.
- Connector health distinguishes control-plane reachability, secret-provider access, DNS/TLS/database reachability, worker capacity, and version compatibility.

## 9. Safety and security model

### Safe Mode policy

Safe Mode classifies operations using parsed SQL plus adapter metadata. It must not rely on simple keyword matching.

| Context | Default behavior |
|---|---|
| Local/development read | Allow |
| Local/development write | Allow in explicit transaction; show affected-row estimate when available |
| Staging write | Require review of target and generated statement |
| Production read | Allow with visible production indicator |
| Production write | Block direct execution; require review, typed confirmation, and explicit transaction |
| Destructive DDL | Require elevated confirmation in every environment |
| Update/delete without key predicate | Block unless an advanced override policy is enabled |

### Security requirements

- Store Desktop secrets only in the OS keychain. Store Cloud secrets only in an approved secret provider; encrypt sensitive control-plane metadata with envelope encryption.
- Redact credentials, tokens, connection strings, parameter values marked secret, and sensitive driver properties from logs.
- Validate TLS certificates by default; insecure overrides are profile-specific, visibly persistent, and never silently enabled.
- Verify SSH host keys and show changes as blocking security events.
- Download drivers only from allowlisted sources, verify checksums, and record provenance.
- Apply a restrictive renderer Content Security Policy and disallow arbitrary remote content.
- Validate export destinations and require confirmation before overwriting an existing file.
- Sign updates and verify signatures before installation.
- Provide a one-click diagnostic bundle preview so users can inspect exactly what will be shared.

### Cloud identity, tenancy, and network security

- Require OIDC Authorization Code flow with PKCE for browser sign-in and use secure, HTTP-only, same-site session cookies at the BFF boundary.
- Rotate sessions, signing keys, service identities, and connector certificates without downtime; revoke compromised identities centrally.
- Enforce organization and workspace filters inside repository/data-access abstractions and back them with database row-level security where practical.
- Use deny-by-default authorization. Cache permits only for a short bounded interval and invalidate them when membership, policy, or approval changes.
- Use mTLS for control-plane-to-connector traffic and workload identity for service-to-service calls.
- Prefer private endpoints, peering, service endpoints, or same-cluster networking. Egress from workers is allowlisted to assigned databases, secret providers, and required platform services.
- Run query workers under non-root identities with read-only filesystems, restricted capabilities, resource limits, network policies, and no cross-tenant reuse until isolation is proven.
- Separate control-plane metadata, audit storage, export storage, encryption keys, and runtime caches by environment; production never shares these resources with development.
- Encrypt all network traffic and all persistent stores. Export objects use per-object authorization and expire automatically.
- Rate-limit authentication, metadata enumeration, query starts, exports, and administrative actions by user, IP risk signal, organization, and workspace.
- Support optional raw-SQL audit capture only through explicit organization policy. Row data is never included in normal audit events.
- Define retention and deletion policies for saved SQL, query metadata, audits, exports, diagnostics, and inactive accounts.

## 10. Test-driven development strategy

Tests are written before production behavior for each feature. A story is not complete when only its happy path passes.

### Test layers

1. **Contract tests:** protocol schemas, versioning, error serialization, cancellation, paging, and capability declarations.
2. **Engine unit tests:** SQL classification, safety decisions, statement splitting, generated DML, redaction, transaction state, and metadata normalization.
3. **Adapter contract tests:** the same canonical behavioral suite runs against every supported database in both the Spring Boot/Java Web implementation and Kotlin/JVM Desktop implementation.
4. **Integration tests:** real containerized databases, TLS variants, connection loss, driver mismatch, permissions, and transaction failures.
5. **Renderer component tests:** interaction states, keyboard behavior, accessibility, virtualization, and error recovery.
6. **Desktop end-to-end tests:** packaged Electron flows on Windows and macOS for connection, query, cancellation, export, and staged edits.
7. **Web/Cloud service tests in GitHub Actions:** authentication, authorization, tenant scoping, connector routing, worker isolation, audit behavior, rate limits, quotas, secret-provider behavior, and policy invalidation.
8. **Kubernetes lab smoke tests:** deploy the tested web image and verify health, Test PostgreSQL connection, metadata browsing, querying, and the permitted controlled-write workflow. These tests do not exercise CPQ.
9. **Visual regression tests:** the shared workbench and Cloud administration workflows at supported themes, browsers, and display scales.
10. **Performance tests:** startup, metadata browsing, streaming results, grid scrolling, large scripts, large ER diagrams, concurrent cloud sessions, and connector failover.
11. **Security tests:** IPC allowlist, CSP, CSRF, SSRF, broken object-level authorization, cross-tenant access, secret redaction, unsafe URL handling, path traversal, malicious result content, and tampered updates.

### Coverage gates

- Engine and Cloud server code: **at least 90% line coverage and 90% statement coverage** on every merge.
- Safety policy, generated DML, credential redaction, and protocol validation: **100% branch coverage**.
- Tenant scoping, authorization decisions, secret-provider boundaries, and audit fail-closed behavior: **100% branch coverage**.
- Renderer shared packages: at least 85% line coverage.
- New or changed code may not reduce repository coverage.
- Coverage exclusions require a documented architecture decision and reviewer approval.

### Adapter test fixtures

Every Tier 1 adapter runs against the same canonical schemas covering:

- Composite primary and foreign keys.
- Reserved and mixed-case identifiers.
- Unicode names and data.
- Nulls, binary values, large text, decimals, timestamps, time zones, JSON, arrays where supported, and generated columns.
- Multiple catalogs and schemas where supported.
- Read-only users, partially privileged users, expired credentials, and revoked permissions.
- Concurrent row changes and deadlock/timeout behavior.

## 11. Measurable success criteria

### Functional

- 100% of Tier 1 adapter contract tests pass for every supported driver version in the compatibility matrix.
- The four POC workflows pass end-to-end on both Windows and macOS.
- No production update or delete can execute through the standard UI without the configured Safe Mode review.
- Query cancellation, timeout, disconnect, and retry states produce explicit outcomes with no orphaned busy indicator.
- No plaintext stored credential appears in renderer state, local SQLite, telemetry, crash reports, or logs.
- A Cloud browser session can reach only connections granted through its authenticated organization and workspace context.
- Revoking a Cloud user, grant, approval, or connector prevents new operations within 30 seconds and terminates affected active sessions according to policy.
- No Cloud database requires a public endpoint in the recommended customer-hosted deployment.
- Every Cloud query start, cancellation, completion, export, approval, and administrative change produces a tenant-scoped audit outcome.

### Performance

- Warm launch to interactive Connection Hub: p95 under 2 seconds on the reference machines.
- Renderer remains responsive while streaming at least 100,000 rows.
- Result grid maintains 55+ frames per second during sustained scrolling of 100,000 rows on reference hardware.
- First row batch appears within 250 ms of the engine receiving database results.
- Cancellation request reaches the driver within 250 ms of the user action.
- Navigator expands a typical object node within 500 ms after metadata is available.
- ER layout completes within 3 seconds for 100 tables/150 relationships and within 10 seconds for 500 tables/800 relationships.
- Idle renderer memory stays below 350 MB; a 100,000-row streamed result stays below 650 MB total app memory on reference hardware.
- Cloud API request overhead excluding database time is p95 under 150 ms within the deployment region.
- First Cloud result batch reaches the browser within 500 ms of the worker receiving database results.
- A standard data-plane deployment supports 100 concurrent active query streams and 500 connected browser sessions without violating latency or memory limits.
- An abandoned or disconnected Cloud query releases its worker and database connection within 30 seconds unless policy allows continued background execution.

### Quality and accessibility

- Zero critical or high-severity unresolved security findings at release.
- No known data-loss defect and no silent write-failure path.
- All primary workflows are usable by keyboard.
- Text and interactive controls meet WCAG 2.2 AA contrast targets in both themes.
- Windows display scales of 100%, 125%, 150%, and 200% and macOS Retina displays pass visual smoke tests.
- Crash-free session rate is at least 99.8% during public beta before v1 promotion.
- Cross-tenant authorization and data-isolation suites report zero violations across API, control store, cache, audit, export, and worker layers.
- The deployed web release candidate passes the Kubernetes and Test PostgreSQL smoke suite using the same immutable image that passed GitHub-hosted CI.

## 12. Delivery plan

The two-person team consists of Dan Secrest as Frontend Developer and Jeff Haynes as Backend Developer. The program is **web first**: both developers build DB Workbench Web through a contract-first frontend/backend split. The Desktop follow-on reuses the React workbench and canonical contracts, while Jeff implements the local engine separately in Kotlin/JVM.

Detailed sprint tasks and binary acceptance criteria are maintained in the [DB Workbench Phase and Sprint Execution Plan](DB_WORKBENCH_SPRINT_PLAN.md).

The authoritative ownership, GitHub Actions, and chronological schedule is the [DB Workbench Two-Developer, Web-First Execution Plan](DB_WORKBENCH_TWO_DEVELOPER_PLAN.md). The phase tables below describe scope and gates rather than the two-person execution order.

### Desktop and Kotlin-engine track

| Phase | Duration | Deliverables | Exit gate |
|---|---:|---|---|
| 0. Architecture and spikes | 2 weeks | ADRs, protocol prototype, Electron-to-engine lifecycle, grid benchmark, PostgreSQL/SQLite connectivity spikes | Typed round trip, cancellation proof, 100k-row grid benchmark, packaging skeleton on both OSes |
| 1. Foundations | 3 weeks | Monorepo, CI, signing placeholders, design tokens, shell/navigation, keychain abstraction, local metadata store, test fixtures | CI green on Windows/macOS; security boundary tests; coverage gates active |
| 2. Connections and first adapters | 3 weeks | Connection Hub, profile CRUD, test diagnostics, driver manager, PostgreSQL and SQLite adapters | Connection workflow E2E passes; credentials absent from stores/logs; adapter contracts green |
| 3. Query workspace | 4 weeks | Navigator, editor, completion foundation, execution protocol, parameters, streaming results, cancellation, export | Query POC workflow passes; performance targets met on PostgreSQL and SQLite |
| 4. Data editor and safety | 4 weeks | Staged row editing, generated SQL, optimistic concurrency, transactions, Safe Mode, audit history | All destructive-operation tests pass; no ambiguous update/delete allowed by default |
| 5. Broader Tier 1 support | 3 weeks | MySQL, MariaDB, SQL Server adapters; capability matrix; vendor-specific diagnostics | Full Tier 1 contract suite green for supported versions |
| 6. Explain plans and ER diagrams | 3 weeks | Plan normalization, visual plan summary, metadata graph, ER layout, filtering, export | Query-plan and ER POC workflows pass; large-schema performance targets met |
| 7. Beta hardening and release | 3 weeks | Light theme, accessibility, import/export polish, update channel, crash recovery, documentation, signed installers | Release checklist passes on physical Windows and macOS hardware |

If built independently, the original Desktop track is approximately **25 weeks**. In the adopted web-first plan, the Desktop follow-on reuses the finished React workbench, contracts, fixtures, and expected behavior but implements the engine in Kotlin/JVM. It is scheduled as eight two-week sprints after the web release.

### Web/Cloud track with Kubernetes lab deployment

During the web program, Dan Secrest owns the React workbench and browser experience while Jeff Haynes owns identity, backend services, database engine/adapters, containerization, and deployment. Automated validation runs in GitHub Actions. The shared lab is used only to deploy DB Workbench Web to Kubernetes and verify the designated Test PostgreSQL workflow.

| Cloud phase | Duration | Deliverables | Exit gate |
|---|---:|---|---|
| C0. Architecture and deployment spikes | 2 weeks | Trust boundaries, API/streaming contracts, GitHub container CI, Kubernetes manifest spike, Test PostgreSQL connectivity plan | Threat model approved; browser-to-worker typed stream proven in CI; lab deployment inputs documented |
| C1. Identity and workspace foundation | 3 weeks | Organizations, workspaces, OIDC sessions, membership, base roles, migrations, audit envelope | Cross-tenant authorization tests and session-revocation tests pass |
| C2. Private data plane | 4 weeks | Gateway registration, service identity, Kubernetes Secret provider, worker scheduling, health, resource budgets | Query reaches containerized fixture databases in CI; connector loss and secret denial fail explicitly |
| C3. Cloud workbench alpha | 4 weeks | Shared renderer, browser query streaming, metadata, cancellation, saved queries, bounded exports | Connection, query, cancel, and export Cloud E2E flows pass; row/byte/backpressure limits verified |
| C4. Governance and production safety | 4 weeks | Connection grants, policy engine integration, production approvals, quotas, audit search, session administration | Authorization, approval expiry, audit fail-closed, and administrator revocation suites pass |
| C5. Container and lab deployment | 3 weeks | OCI image, Helm/Kubernetes packaging, configuration, probes, protected promotion, post-deployment smoke automation | Tested image starts in the DB Workbench namespace and completes the Test PostgreSQL smoke workflow |
| C6. Web release hardening | 4 weeks | GitHub-hosted browser/accessibility, integration, security, and compatibility matrices; release documentation; lab smoke | Required CI gates and deployed Test PostgreSQL smoke tests pass |

The two-developer web-first baseline is **34 weeks for Web plus 16 weeks for the Kotlin Desktop follow-on**, or approximately **50 weeks**. Provider-specific production certification and the managed-control-plane SaaS model are separate future programs.

## 13. Milestone backlogs

### Phase 0: architecture and spikes

- Record ADRs for Spring Boot/Java Web boundaries, the Electron/Kotlin-process split, cross-implementation contract testing, protocol transport, grid library, local persistence, and diagram engine.
- Prove startup, graceful shutdown, crash restart, protocol version rejection, and cancellation.
- Benchmark a 100,000-row streamed dataset with realistic wide columns.
- Validate JDBC driver loading without polluting the application classpath.
- Produce threat model for renderer, IPC, engine, driver loading, exports, updates, and database content.

### Phase 1: foundations

- Build strict TypeScript, Java, and Kotlin projects with formatting, static analysis, compiler warnings treated as errors, unit tests, and coverage reporting.
- Generate TypeScript, Java, and Kotlin contracts from canonical schemas and verify cross-language compatibility in CI.
- Build shared design tokens for Light and Dark themes based on the POC.
- Implement error boundaries and explicit typed error presentation before feature screens.
- Add deterministic fixtures and database lifecycle scripts for local development and CI.

### Phase 2: connections

- Write credential-store contract tests before implementing macOS and Windows providers.
- Implement the staged Test Connection diagnostic pipeline.
- Add SSH tunneling, TLS configuration, certificate inspection, and host-key verification.
- Add driver manifest, checksum validation, installation, health, and upgrade behavior.
- Implement PostgreSQL and SQLite adapter contracts first to cover server and embedded patterns.

### Phase 3: query workspace

- Implement lazy metadata loading and normalized object identities.
- Add dialect registration, completion context, formatting, snippets, and diagnostics.
- Stream typed column metadata and bounded row batches.
- Support multiple result sets, server messages, notices, affected-row counts, and generated keys.
- Add CSV/JSON exports with cancellation, encoding selection, and overwrite protection.

### Phase 4: data editing and safety

- Build change-set state and validation independent of the grid component.
- Generate parameterized DML through adapters; never concatenate user data into SQL.
- Require verified unique identity for update/delete.
- Implement optimistic concurrency and recoverable partial-failure handling.
- Parse SQL for policy decisions and display the reason for every block or confirmation.

### Phase 5: broader adapters

- Run capability discovery and contract tests before exposing an adapter in the UI.
- Maintain supported server/driver version ranges in machine-readable manifests.
- Add vendor-specific type mapping, cancellation, metadata, identity, and explain-plan behavior.
- Publish known limitations in the connection dialog and compatibility documentation.

### Phase 6: plans and diagrams

- Preserve raw vendor explain output alongside normalized nodes.
- Add relationship discovery with incomplete-metadata warnings.
- Add diagram scoping, incremental layout, keyboard navigation, and accessible object details.
- Validate SVG/PNG exports against the visible canvas.

### Phase 7: release hardening

- Run physical-device tests, upgrade tests, crash recovery, and corrupted-state recovery.
- Complete code signing, macOS notarization, Windows signing, and signed update verification.
- Audit keyboard access, contrast, scaling, screen-reader labels, and reduced-motion behavior.
- Create onboarding, troubleshooting, privacy, driver licensing, and security documentation.

### Cloud backlog: identity and tenancy

- Write failing tests for organization/workspace derivation, role inheritance, revoked membership, session rotation, and cross-tenant identifiers before implementing repositories or endpoints.
- Integrate OIDC without storing provider access tokens in browser storage.
- Implement invitation, membership, role assignment, session listing, and administrator revocation.
- Make every control-plane table and cache key tenant-scoped; add database policies and negative isolation fixtures.

### Cloud backlog: private data plane

- Define a typed connector registration and attestation protocol with certificate rotation and minimum-version enforcement.
- Implement and fully test the Kubernetes Secrets provider; retain contract interfaces and disabled placeholders for future cloud secret managers.
- Allocate isolated workers with explicit CPU, memory, connection, row, byte, and time budgets.
- Add network policies and egress allowlists generated from authorized connection definitions.
- Prove disconnect cleanup, cancellation escalation, worker crash recovery, and uncertain transaction outcomes.

### Cloud backlog: governance and operations

- Implement the Java Web SQL classifier and Safe Mode policy against the same canonical decision fixtures later consumed by the Kotlin Desktop engine.
- Implement time-bounded approvals and fail closed when approval, audit, or policy state cannot be verified.
- Create append-only audit ingestion, search indexes, retention jobs, and integrity verification.
- Add metrics for authentication, authorization denial, query latency, worker saturation, pool usage, connector health, cancellations, exports, and audit lag without logging sensitive values.
- Document installation, private networking, identity setup, secret setup, scaling, upgrade, rollback, backup, restore, key rotation, and incident response.
- Document only the lab inputs needed to deploy DB Workbench: namespace, registry access, ingress, configuration, Kubernetes Secret, deployment identity, and Test PostgreSQL endpoint.
- Keep all routine frontend, backend, database-container, performance, resilience, and security testing in GitHub Actions or a separate developer-controlled environment.
- Add a focused post-deployment smoke test that never calls CPQ application services or uses CPQ credentials.

## 14. Failure modes and required behavior

| Failure mode | User-visible behavior | Required test |
|---|---|---|
| DNS/TCP/TLS/authentication failure | Test Connection identifies the failed stage and preserves entered non-secret settings. | Integration tests for each stage and redaction assertions |
| Driver missing, corrupt, or incompatible | Connection is blocked with exact driver health and repair action. | Checksum, version, class-load, and rollback tests |
| SSH tunnel cannot open or host key changes | Connection is blocked; the changed fingerprint is shown for manual verification. | Ephemeral SSH integration tests |
| Network drops during a transaction | Session becomes “transaction outcome unknown”; writes are disabled until reconnect/reconciliation. | Forced socket-close tests during commit and rollback |
| Driver ignores cancellation | UI shows cancellation requested, then escalates to close-session after a bounded wait and user confirmation. | Adapter cancellation timeout tests |
| Result is extremely large | Rows stream in bounded batches; UI offers limit/export and never freezes. | 100k, 1m, wide-row, and large-value performance tests |
| Update/delete lacks a verified unique key | Save is blocked with “copy SQL” and key-selection guidance. | Composite, nullable, and no-key fixture tests |
| Row changed after it was loaded | Commit is rejected as a concurrency conflict and both versions are shown. | Concurrent session integration tests |
| Metadata permission is incomplete | Navigator/ER indicates partial visibility and the missing permission category. | Restricted-user adapter tests |
| Saved credential cannot be read | Profile remains intact; reauthentication is requested; no blank-password retry occurs. | Keychain locked/deleted-entry tests |
| Engine crashes | Main process restarts it once, marks sessions closed, preserves editor content, and offers reconnect. | Process-kill desktop E2E test |
| Renderer crashes | Electron restores the workspace without replaying writes or queries. | Renderer reload/crash recovery test |
| Local metadata is corrupt | App opens a recovery flow, backs up the corrupt file, and never silently resets it. | Corrupt and partial-migration fixtures |
| Export disk becomes full or path is denied | Export stops, partial file is identified, and the user chooses retry or delete. | Filesystem quota and permission tests |
| Malicious database content contains markup/control characters | Grid renders inert text and copy/export preserves data safely. | XSS, ANSI control, formula-injection, and Unicode tests |
| Auto-update package is tampered with | Update is rejected and the current version continues running. | Invalid-signature update test |
| Cloud user alters an organization/workspace identifier | Request is denied using server-derived tenant context and a security audit event is emitted. | Cross-tenant BOLA/IDOR suite across every endpoint and stream |
| User membership, grant, or approval is revoked mid-session | New operations stop immediately; active work is cancelled or allowed to finish according to explicit policy. | Revocation propagation and race-condition tests |
| OIDC provider is unavailable | Existing valid sessions follow bounded policy; new sign-ins fail clearly; no local authentication bypass appears. | Provider outage, stale-key, and key-rotation tests |
| Private connector is offline or incompatible | Connections routed through it are unavailable with health details; no public fallback is attempted. | Connector partition, expired certificate, and version-skew tests |
| Secret provider denies access or rotates a secret | Operation fails before database connection; retry uses a newly resolved secret and never logs either value. | Denial, rotation, and stale-cache tests |
| Worker exceeds CPU, memory, row, byte, time, or connection budget | The operation is cancelled with a typed quota result and resources are reclaimed. | Resource-exhaustion and cleanup tests |
| Browser disconnects during query streaming | Backpressure closes the stream and the server cancels or transitions the query to approved background execution. | Abrupt close, slow consumer, reconnect, and duplicate-request tests |
| Audit sink is unavailable | Governed writes and administrative changes fail closed; permitted reads follow organization policy and surface degraded audit health. | Audit partition and recovery-order tests |
| Export link is copied to another tenant/user | Download is denied because authorization is rechecked; the URL alone is insufficient. | Cross-user, cross-tenant, expired, and replayed-link tests |
| One tenant attempts to exhaust shared capacity | Per-tenant quotas and fair scheduling protect other tenants; administrators see the throttling reason. | Noisy-neighbor load and fairness tests |
| Cloud control store restore is required | Recovery preserves tenant boundaries, policy versions, audit continuity, and connector assignments. | Encrypted backup restore and point-in-time recovery drill |
| The lab is unavailable | GitHub CI remains authoritative and continues normally; only Kubernetes deployment smoke is marked pending. | Lab-unreachable deployment-path test |
| Lab scope accidentally expands into CPQ testing | The smoke suite is allowlisted to DB Workbench health and the designated Test PostgreSQL workflow; CPQ endpoints and credentials are absent. | Deployment configuration and smoke-target review |
| A provider-specific feature is requested but unvalidated | The UI and documentation mark it unsupported; no generic fallback impersonates provider behavior. | Capability-flag and deployment-validation tests |

## 15. Release gates

A build may be promoted to its v1 channel only when all shared gates and the relevant surface-specific gates are true.

### Shared gates

- All Tier 1 adapter suites pass on every supported database/driver combination.
- Engine and Cloud server coverage meets the 90% gate and critical safety/authorization modules meet 100% branch coverage.
- Performance, memory, accessibility, scaling, and crash-recovery targets pass on reference hardware.
- Threat model is current and zero critical/high security findings remain.
- Secrets-redaction tests pass for logs, crashes, diagnostics, profile export, and renderer state.
- Compatibility limitations, privacy behavior, driver licenses, and recovery procedures are documented.
- A release candidate completes a two-week internal dogfood period with no unresolved data-loss or unsafe-write defect.

### Desktop gates

- The four POC workflows pass packaged E2E tests on current Windows and macOS release builds.
- Signing, notarization, installer upgrade, rollback, and update-signature tests pass.
- Keychain, offline operation, renderer/engine crash recovery, and local-state recovery suites pass.

### Web/Cloud release gates

- Cross-tenant isolation tests pass at API, database, cache, audit, export, connector, and worker boundaries.
- OIDC login/logout, key rotation, session rotation, revocation, and administrator termination tests pass.
- The four shared workbench workflows pass through the browser and private data plane in GitHub-hosted integration tests with no database credential in browser or control-plane state.
- The tested immutable image deploys to the DB Workbench Kubernetes namespace and passes readiness and health checks.
- Connector certificate rotation, version enforcement, outage handling, and private-network-only deployment tests pass.
- Resource budgets, rate limits, noisy-neighbor protection, audit fail-closed behavior, and export authorization tests pass.
- The deployed application connects to the designated Test PostgreSQL database and passes Test Connection, metadata, read-query, and permitted controlled-write smoke tests.
- No release test requires access to CPQ application services, credentials, or data.
- Provider-native features and public-cloud production certification are explicitly excluded from the release claim.

## 16. Initial decision log

| Decision | Rationale | Revisit trigger |
|---|---|---|
| Product name is DB Workbench. | Matches Jeff's development portfolio naming convention and describes the product clearly. | Trademark or distribution conflict |
| DB Workbench has Desktop and Cloud surfaces. | Users need both local tooling and governed browser access near cloud-hosted databases. | One surface cannot conform to the shared behavior or workbench contracts |
| Electron + React renderer. | Shared Windows/macOS implementation, strong desktop ecosystem, and Monaco compatibility. | Performance spike misses startup or memory gates |
| Spring Boot/Java for Web; Kotlin/JVM for Desktop. | Uses Jeff's Java backend stack for the hosted application while giving Desktop a purpose-built local engine. Shared fixtures enforce equivalent behavior without requiring shared implementation code. | Cross-language drift, packaging, startup, streaming, or driver-isolation gates fail |
| Versioned stdio protocol. | Keeps renderer isolated and engine lifecycle local without opening a network port. | Streaming or cancellation proof cannot meet targets |
| Tiered database support. | Prevents shallow “checkbox compatibility” and makes quality enforceable. | Customer demand changes release order |
| Dark-first POC, Light and Dark production themes. | POC constraint is practical; production accessibility and preference support remain required. | None; both themes are a v1 release gate |
| Visual editing is staged. | Prevents accidental writes and enables review, validation, and recovery. | None for v1 |
| Cloud MVP is customer-hosted in one private network boundary. | It minimizes public exposure, cross-tenant risk, and operational unknowns while the product is young. | Customer demand and security evidence justify a managed control plane |
| GitHub Actions is the authoritative automated test environment; the shared lab is a deployment target only. | Dan Secrest can use GitHub containers independently, while Jeff Haynes proves the web image on Kubernetes against Test PostgreSQL. | A dedicated DB Workbench staging environment replaces the shared lab |
| v1 makes no provider-specific certification claim. | Native IAM, secret managers, private endpoints, KMS, managed Kubernetes, and multi-zone behavior are not being tested in their real environments. | Provider-specific validation is funded and scheduled |
| Browsers never connect directly to databases. | Database protocols, credentials, and network trust belong in the private data plane. | None |
| Cloud query workers are isolated and budgeted. | Arbitrary queries and database content are untrusted workloads with noisy-neighbor and exfiltration risk. | A stronger verified isolation model replaces the worker boundary |

## 17. Immediate next actions

1. Approve the two-surface product model and web-first execution plan.
2. Record the Kubernetes namespace, registry, ingress, configuration, deployment identity, and designated Test PostgreSQL connection inputs.
3. Define the DB Workbench deployment resources and dedicated Test PostgreSQL credential without granting CPQ application access.
4. Create shared ADRs for engine packaging, protocols, tenant derivation, authorization, audit guarantees, worker isolation, Kubernetes Secrets, and lab deployment topology.
5. Produce the Cloud Figma POC for sign-in, workspace selection, shared connections, connector health, access administration, approval, and audit workflows.
6. Scaffold the monorepo with strict typing, 90% engine/server coverage gates, Windows/macOS CI, container builds, and lab deployment automation.
7. Define the canonical query protocol and write failing tests that run against both Desktop stdio and Cloud streaming transports.
8. Implement the Electron-to-engine lifecycle proof and the browser-to-private-worker proof with a GitHub-hosted PostgreSQL container, then repeat the web smoke flow against lab Test PostgreSQL.
9. Implement organization/workspace identity and negative cross-tenant tests before exposing any Cloud data endpoint.
10. Add the protected image-promotion and bounded post-deployment smoke path; keep load and resilience testing outside the shared lab.
11. Turn the POC palette and spacing into shared production Light/Dark tokens and reusable components for Desktop and Web.

## 18. Security architecture review and required updates

The original plan had strong database-safety and isolation goals, but it did not make the initial access boundary, UI/API authorization relationship, fixture-data governance, local development baseline, or repeatable lab deployment automation sufficiently explicit. These are now release-blocking plan requirements.

### 18.1 Initial access boundary: administrator-only pilot

The initial Web pilot is closed by default. Only users mapped from an approved OIDC group/claim such as `db-workbench-admin` may load the application or use its REST/WebSocket services. The authorization decision is made by Spring Boot/Java on the server, not by React route guards.

- Anonymous requests receive `401` for application/API routes.
- Authenticated users without the administrator entitlement receive `403` and no application data, connection metadata, schema metadata, or capability details.
- The same decision applies to REST, WebSockets, exports, query streams, administrative routes, static application bootstrapping when protected, and connection diagnostics.
- Liveness/readiness endpoints are the only unauthenticated endpoints, and they return no topology, version, database, secret, metrics, stack trace, or configuration detail.
- Role, group, issuer, audience, session age, key rotation, and revocation are validated server-side. Missing identity-provider data fails closed.
- There is no local-authentication bypass, default admin account, hidden route, or client-controlled `isAdmin` flag.
- Lower roles may be added later only through an explicit capability matrix, endpoint tests, and a release decision; they are not implicitly enabled by the current role model.

### 18.2 SQL injection and hostile input controls

The UI must perform SQL safety checks because it is the first place the user receives feedback, but UI checks are not a security boundary. A malicious client can bypass React entirely. Spring Boot/Java and Kotlin/JVM engines remain authoritative.

- React checks and classifies obvious injection/dangerous-statement patterns, displays warnings, and blocks clearly invalid submissions before network calls.
- Spring Boot/Java API and Kotlin Desktop engine parse/classify submitted SQL again, apply Safe Mode and role/policy decisions, and reject unsupported or ambiguous forms.
- Values use prepared statements/parameter binding. Identifiers, object names, sort fields, pagination clauses, and generated DML use validated metadata tokens or allowlists.
- No backend code concatenates untrusted strings into executable SQL. Raw SQL is preserved only as a controlled, explicitly governed execution path.
- Saved queries, imported SQL, URL parameters, clipboard text, JSON fields, and admin-provided policies are treated as untrusted on every replay.
- Injection tests cover UI, API, engine, adapters, and browser E2E with quotes, comments, stacked statements, encoding, Unicode confusables, identifier injection, JSON operators, second-order saved queries, and oversized inputs.
- Rendered database content is inert: HTML/SVG/URLs, formulas, terminal controls, image metadata, and JSON cannot execute code or alter navigation.

### 18.3 CPQ-derived Test PostgreSQL fixture strategy

The designated Test PostgreSQL database should use an approved copy of the CPQ schema and test data because it exercises realistic images, JSON documents, large strings, binary values, wide rows, nulls, Unicode, and edge-case relationships. It is a test fixture, not a CPQ integration dependency.

- Dan owns population and scenario coverage; Jeff owns the fixture connection contract, access controls, seed/restore procedure, and backend test hooks.
- The fixture source must be sanitized and approved before use. Credentials, tokens, secrets, personal/customer data, and production exports are prohibited.
- Store a versioned schema/data manifest and deterministic scenario identifiers, not uncontrolled database dumps in Git.
- Use a dedicated Test PostgreSQL credential with least privilege, bounded write scope, expiration/rotation, and no CPQ application or CPQ Secret access.
- Add scenarios for image/BLOB preview and export, JSON query/filter/edit, large-value streaming, wide rows, malformed encodings, nulls, Unicode, formula-like strings, pagination, cancellation, and memory limits.
- The lab smoke suite remains bounded. Large-result, fuzz, concurrency, resilience, and failure-injection tests run against disposable GitHub-hosted or developer-controlled databases.

### 18.4 TDD and security Definition of Done

Backend work follows red-green-refactor. Each Spring Boot/Java or Kotlin story starts with a failing test that expresses the contract, authorization invariant, error code, or safety decision before production implementation is merged.

- Contract, authorization, SQL-safety, secret-resolution, redaction, migration, cleanup, and adapter tests are written before implementation.
- Server and engine code maintains at least 90% line/statement coverage; authorization, SQL safety, secret handling, and redaction controls require 100% branch coverage.
- Add mutation/property/fuzz tests for parsers, classifiers, identifier validators, query limits, and serialization where the risk justifies it.
- UI work is not required to follow strict red-green-refactor for every visual change, but security-sensitive route guards, state machines, input checks, accessibility behavior, and recovery flows are test-first.
- A story is incomplete until tests pass in local and GitHub CI, negative cases are demonstrated, and the sprint evidence links the relevant security checks.

### 18.5 Minimum development environment

The application must remain usable on ordinary development laptops. Docker is optional for local Web development because Spring Boot can run from a packaged JAR against local PostgreSQL; GitHub-hosted containers remain available for Dan's integration scenarios.

| Capability | Minimum | Recommended |
|---|---|---|
| Operating system | Windows 11 or macOS 14+ | Current supported OS patch level |
| CPU | 4 physical cores | 8 physical cores |
| Memory | 8 GB RAM | 16 GB RAM |
| Disk | 20 GB free SSD space | 40 GB free SSD space |
| Backend | Project-approved LTS JDK, Maven Wrapper, Spring Boot JAR execution | IDE support, local PostgreSQL, Docker Desktop |
| Frontend | Project-approved Node LTS, package manager, modern Chromium/Firefox/Safari browser | Storybook, Playwright browsers, accessibility tooling |
| Database | Local PostgreSQL or GitHub service container | PostgreSQL plus a disposable CPQ-derived fixture copy |
| Security baseline | Full-disk encryption, OS updates, screen lock, Git, no credentials in source or build args | Endpoint protection and separate development identity |

Local defaults bind services to loopback, use a disposable database and test credentials, disable production connectors, and run with the admin test identity only. A developer may run `java -jar` for the Spring Boot Web backend without running Kubernetes.

### 18.6 Container build and lab deployment automation

Create two scripts and use them both locally and from protected GitHub workflows:

- `scripts/build-test-image.sh`: builds the Web image from the current commit, uses a pinned base image, emits an SBOM, runs vulnerability and secret scans, tags the image with the commit SHA, and never passes credentials through Docker build arguments.
- `scripts/deploy-test.sh`: supports `--dry-run`, applies the immutable image to the DB Workbench test namespace, injects only approved runtime configuration/Secrets, waits on readiness and dependency health, runs the bounded Test PostgreSQL smoke suite, captures redacted logs/diagnostics, and supports a tested rollback to the previous image.

Both scripts must be idempotent, fail fast, validate required tools and context, reject a non-test namespace or database target, and return non-zero on failed health or smoke checks. The lab deployment identity is namespace-scoped and cannot read CPQ resources. GitHub Actions builds and scans the image; the authorized lab path deploys that already-tested artifact.

### 18.7 Security gaps now closed by the plan

| Gap | Required update | Priority |
|---|---|---:|
| App/API exposure was not explicitly deny-by-default | Admin group/claim gate, server-side enforcement, 401/403 matrix, protected health details | P0 |
| UI SQL checks could be mistaken for sufficient protection | UI advisory checks plus authoritative Spring Boot/Kotlin parsing, parameter binding, and allowlists | P0 |
| SSRF from user-managed connection profiles was under-specified | Private-route allowlists, metadata/loopback/link-local denial, DNS-rebinding and redirect tests | P0 |
| Realistic CPQ-derived data was not part of the fixture contract | Sanitized CPQ schema/data manifest owned by Dan with large-value/media/JSON scenarios | P1 |
| Backend TDD was stated but not operationalized | Red-green-refactor, negative-first tests, coverage gates, mutation/fuzz cases, sprint evidence | P0 |
| Local developer requirements were missing | Laptop baseline, JAR workflow, local PostgreSQL, Docker optional, secure defaults | P1 |
| Lab deployment was described but not reproducible | Build/deploy scripts, immutable SHA tags, scans, namespace checks, smoke tests, rollback | P0 |
| Supply-chain and runtime hardening needed concrete evidence | Pinned actions, SBOM/provenance, scanning, non-root/read-only images, RBAC/network policies | P1 |
| Data rendering/export threats needed explicit coverage | Inert rendering, formula/XSS/URL controls, redaction, bounded exports and result handling | P1 |

### 18.8 Security release gates

- No anonymous or non-admin user can load the Web app or invoke protected REST/WebSocket routes.
- All role, session, endpoint, stream, export, and admin negative tests pass with zero authorization bypasses.
- UI and backend SQL injection suites pass; no unsafe string-built SQL path remains in release code.
- SSRF, XSS, CSRF, CORS, clickjacking, token-storage, secret-redaction, and dependency/image-supply-chain suites pass.
- Test PostgreSQL fixture scenarios pass for large images, JSON, binary values, large strings, malformed/hostile values, streaming, export, and controlled editing.
- `build-test-image.sh` and `deploy-test.sh` pass dry-run, clean deployment, smoke, failure, and rollback tests.
- The threat model is current, security evidence is linked in the release report, and zero critical/high security findings remain.
