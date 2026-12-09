# DB Workbench Security Threat Model

Status: Initial architecture threat model for Web, Desktop, GitHub CI, and the Kubernetes lab deployment

## Scope

This model covers the DB Workbench Web application, Spring Boot/Java services, Kotlin/JVM Desktop engine, React/Electron renderer, database adapters, GitHub Actions and image registry, the shared Kubernetes lab infrastructure, and the dedicated Test PostgreSQL database populated from approved CPQ test-schema fixtures. It does not grant DB Workbench access to CPQ application services, CPQ credentials, or CPQ production data.

## Assets and privileges

- Administrator identities, OIDC sessions, session cookies, CSRF tokens, and authorization claims.
- Database credentials, TLS keys, SSH material, Kubernetes Secrets, registry credentials, and signing keys.
- Test database schemas, images, JSON documents, binary values, large strings, query results, exports, and saved SQL.
- Organization/workspace membership, connection grants, policies, approvals, audit records, and control-store data.
- Java/Spring Boot and Kotlin engine images, dependencies, generated clients, deployment manifests, and GitHub Actions credentials.
- Kubernetes namespaces, service accounts, network policies, ingress, and resource capacity shared with the CPQ-hosting infrastructure.

## Trust boundaries

1. Browser/Electron renderer to the Spring Boot Web API or Kotlin local-engine stdio boundary.
2. Browser/API to the OIDC provider and server-side session authority.
3. Spring Boot control/API services to Java query workers and database adapters.
4. Query workers to the designated target database over private network routes.
5. GitHub Actions, container registry, and deployment identity to the Kubernetes lab namespace.
6. Developer laptops, local JAR execution, Docker Desktop, and local PostgreSQL to shared source and fixture data.
7. Database content and query results to the UI renderer, logs, exports, clipboard, and diagnostics.

## Threat actors and capabilities

- Unauthenticated internet clients probing ingress, health endpoints, REST routes, WebSockets, and static assets.
- Authenticated but non-administrator users attempting to discover or use the application, API, connections, or database data.
- A compromised browser, stolen session, malicious extension, or forged client request.
- A user submitting SQL injection, SSRF, unsafe identifiers, malicious JSON/HTML, formula-injection, oversized values, or resource-exhausting queries.
- A compromised dependency, container image, GitHub Action, pull request, deployment token, or Kubernetes service account.
- A developer accidentally committing secrets or using unsanitized CPQ-derived fixture data.

## Security objectives and invariants

1. The Web UI and all non-health REST/WebSocket routes are unavailable unless the server validates an authenticated session and the required high-level role. The initial pilot allowlist is an OIDC group/claim such as `db-workbench-admin`; authorization fails closed when the identity provider, key set, role mapping, or policy store is unavailable.
2. UI route guards are usability controls only. Every REST endpoint, WebSocket handshake, export download, connection operation, query start, stream event, administrative action, and health detail performs server-side authentication and authorization.
3. Unauthenticated health endpoints expose only liveness/readiness state and never disclose version details, topology, database names, connection diagnostics, metrics, stack traces, or configuration.
4. The browser and Electron renderer never receive database credentials or open a database protocol connection. Secrets are resolved only by the authorized server/worker or the OS keychain boundary.
5. UI SQL checks provide early warnings and block obviously unsafe submission, but server-side parsing/classification, prepared statements, parameter binding, identifier allowlists, and policy decisions are the security authority. No user-controlled string is concatenated into executable SQL.
6. Dynamic identifiers, ordering, pagination, schema/object names, and generated DML use validated metadata tokens or allowlists; values use bound parameters. Unsupported or ambiguous SQL is rejected or requires an explicit governed path.
7. Database content is treated as hostile data. HTML, SVG, URLs, Markdown, terminal control characters, spreadsheet formulas, image metadata, JSON, and binary values are rendered, copied, exported, and logged safely.
8. Every authorization denial, authentication event, secret access decision, query start/finish/cancel, export, policy change, and administrative change is auditable without logging credentials, tokens, raw row data, or sensitive SQL by default.
9. Query, result, export, connection, worker, and request budgets prevent denial of service and guarantee cleanup on cancellation, disconnect, timeout, crash, and deployment interruption.
10. Images and deployment identities are least-privileged, immutable, signed or attestable, scanned, non-root, and limited to the DB Workbench namespace. They cannot read or mutate CPQ resources.
11. CPQ-derived fixtures are sanitized, access-controlled, versioned by schema/data manifest, and never committed with credentials, secrets, or unapproved personal/customer data.

## Required evidence

- Admin-only access tests cover anonymous, authenticated non-admin, expired-session, malformed-claim, revoked-session, and approved-admin paths for the UI, REST, WebSocket, exports, and health endpoints.
- SQL injection tests run in React UI tests, Spring Boot/Java API tests, Kotlin engine tests, adapter integration tests, and browser E2E. Payloads include quotes, comments, stacked statements, encoded input, Unicode confusables, identifier injection, JSON operators, wildcard abuse, and second-order saved-query input.
- SSRF tests cover connection profiles, DNS rebinding, private metadata addresses, loopback, link-local, unexpected schemes, redirects, proxy headers, and IPv4/IPv6 variants.
- Browser security tests cover CSP, CSRF, CORS, SameSite/secure cookies, clickjacking, token storage, WebSocket origin/session binding, XSS, formula injection, unsafe downloads, and clipboard/export redaction.
- Supply-chain tests verify pinned GitHub Actions, dependency lockfiles, SBOMs, image scanning, provenance/signatures, non-root/read-only containers, Kubernetes RBAC, network policies, and secret-redaction checks.
- CPQ-derived fixture tests cover images, JSON documents, large strings, binary values, wide rows, nulls, Unicode, malformed values, huge result sets, pagination, streaming, export, copy, filtering, editing, and cancellation. Dan owns fixture population; Jeff owns the secure seed/connection contract.
- Backend stories follow red-green-refactor. The server does not merge without failing tests first, passing tests, mutation/property/fuzz coverage where applicable, the 90% coverage gate, and 100% branch coverage for authorization, SQL-safety, secret, and redaction controls. UI work uses test-first state-machine, component, accessibility, and E2E checks for security-sensitive behavior.
- `scripts/build-test-image.sh` and `scripts/deploy-test.sh` are idempotent, fail fast, support dry-run, pin the image to a commit SHA, never accept secrets as build arguments, wait on health checks, run smoke tests, capture redacted diagnostics, and provide a tested rollback path.

## Assumptions and explicit non-claims

- The initial Web pilot is admin-only; lower-privilege roles are designed in the authorization model but cannot access the application until an explicit product decision and test matrix enable them.
- The lab is a Kubernetes deployment and Test PostgreSQL smoke target. It is not a CPQ application integration environment and is not used for unbounded load, resilience, or CPQ testing.
- Public-cloud provider certification, provider-native IAM, managed secret stores, KMS, and multi-zone behavior remain unvalidated until tested in those provider environments.

Repository: theartoftech/dbworkbench
Version: a8197d0ec7c210994788e92500b654e6c82969fc
