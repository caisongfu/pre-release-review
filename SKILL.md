---
name: pre-release-review
description: Review a release candidate, pull request, iteration, or entire project before testing or production rollout. Check business rules, security and reliability, affected workflows, database changes, reference data and enums, API permissions, and maintainability. Recommend whether to release, fix and re-review, hold for evidence, or block the release. Use for pre-release reviews, go/no-go decisions, and release readiness checks.
---

# Pre-release code review

Use the language of the user's request for the review and report, unless the user explicitly requests a different language. Keep technical identifiers, including class names, fields, and APIs, in their original form.

## Purpose and scope

Determine whether the candidate meets confirmed business requirements, which changes affect the release, and whether the available evidence supports a release decision. For an iteration, review the changes and the paths they affect. For a whole project, review in phases and consolidate the findings into one recommendation.

## Sources of authority

Identify mandatory security constraints and release gates first. Check behavior against confirmed requirements, business rules, and API contracts. Treat existing code as evidence of current behavior. Use project conventions and engineering practices to supplement the assessment. If a requirement conflicts with authentication, authorization, tenant isolation, or another confirmed hard constraint, document the conflict and block release of the affected paths.

## Finding severity

| Severity | Impact | Default release effect |
| --- | --- | --- |
| Critical | Incorrect core business behavior, data loss, severe unauthorized access, a security incident, system unavailability, or inability to deploy | Block |
| High | Affects a major workflow, data consistency, permission boundaries, API compatibility, or production stability | Block |
| Medium | Localized failures, missed edge cases, inadequate error handling, or a meaningful loss of maintainability | Recommend a fix |
| Suggestion | An opportunity to improve consistency, maintainability, performance, or extensibility | Allow follow-up |

## Review modes

- **Change review.** For specified commits, a branch diff, a pull request, or a feature iteration, apply the two-step review below to the changes and affected paths.
- **Whole-project review.** For a system, project, or repository, establish scope and plan the phases first. If no historical baseline exists, record the current code snapshot, configuration, versions, and exclusions.

## Phased review of a whole project

### 1. Establish the baseline and plan

Inventory the candidate, repositories and submodules, services and entry points, roles and data partitions, core workflows, data stores, upstream and downstream dependencies, deployment units, and target environment. Record exclusions and their rationale. Identify high-risk paths, shared controls, and gaps in evidence. Complete independent checks while listing open questions that could change scope or the decision.

Choose phases based on size, trust boundaries, workflows, and dependencies. Combine adjacent phases for small projects or split complex ones by module, service, or deployment unit.

| Phase | Focus |
| --- | --- |
| Shared security controls | Sessions and authentication, shared authorization, tenant and data isolation, external entry points, sensitive data, and secrets. Prioritize risks that span modules. |
| Business domains and data | For each workflow, check requirements, states, transactions, idempotency, permissions, APIs, migrations, and historical data. Include related entry points, services, and storage together. |
| Build and deployment | Dependencies, artifacts, pipeline permissions, production settings, gateway and network exposure, environment isolation, rollback, and health checks. |
| Cross-phase verification | Trace service calls, asynchronous jobs, shared components, and inherited permissions. Review regression evidence, coverage, and residual risk before deciding. |

Record each phase's ID, scope, dependencies, priority, mandatory paths, evidence, and completion criteria. Check high-risk entry points early when helpful and attribute the results to their phase. For each module or path and each review area, mark coverage as complete, sampled, unverified, or not applicable. Explain the sample or exclusion.

### 2. Review each phase and retain progress

Use the two-step process, seven review dimensions, and applicable security checks in each phase. Track status, coverage, evidence locations, findings and severity, outstanding checks, fixes, and the next phase. Record shared findings once and list the phases and paths that need rechecking.

A confirmed blocker can stop release immediately. Mark checks with unmet dependencies as unverified and continue independent work. Limit each phase's conclusions to its scope. When resuming, match the evidence to the candidate again. If source, artifacts, environment, or effective configuration changed, reset affected checks to unverified and recheck the relevant phases and upstream and downstream paths. Reuse evidence only where its applicability is established.

### 3. Consolidate the decision

Combine phase coverage, cross-phase verification, evidence of fixes, and justified exclusions. Apply the release decision rules below. Completed phase counts measure progress only.

## Two-step review

### Step 1. Establish context

Identify the following inputs. **List gaps explicitly. Never invent a business rule.**

1. Original requirements.
2. The intended change.
3. Affected workflows.
4. Related UI screens, backend endpoints, tables, lookup data, and enums.
5. Candidate version, comparison baseline, and changes including migrations, dependencies, configuration, and deployment scripts.
6. Known constraints and areas that must stay intact.

Use the first available source of requirements in this order.

| Available source | How to proceed |
| --- | --- |
| Requirements or product specification supplied by the user | Use it as the review baseline. |
| Only a pull request description or commit messages | Infer intent and label it **inferred**. |
| Neither | Check internal consistency and state **business correctness unverified**. Continue security, reliability, and deployment checks. If business correctness is critical, treat the missing evidence as a reason to hold, subject to any confirmed blocker taking precedence. |

Record scope, sources, and gaps. For any ambiguity, complete independent checks and explain what must be confirmed and how the answer affects release.

### Step 2. Review and report

Work through all seven dimensions. Apply security checks at the relevant trust boundaries. Split key acceptance criteria into independently verifiable cases for each entry point, role, mode, or control layer. Use the critical-path verification format below. Inspect actual assertions, coverage, and the candidate behind each traceability matrix or test report.

For example, a catalog may require delisted products to be invisible to guests in listings, search, and detail pages. A passing listing test covers only the listing. Verify search and details separately.

## Seven review dimensions

### 1. Business logic

1. Compare the implementation with the original requirements and workflows.
2. Check that optimizations preserve core logic, operation order, state transitions, and business boundaries.
3. Look for missing requirements, branches, edge cases, and failure paths.
4. Identify unconfirmed assumptions, default rules, and implicit behavior.
5. Trace effects on existing workflows, historical records, reporting definitions, and other modules.

### 2. Security and reliability

1. Check null handling, type errors, uncaught exceptions, infinite loops, duplicate submissions, transaction failures, and resource cleanup.
2. Check input validation, SQL injection risks, unauthorized access, and exposure of sensitive information in responses or logs.
3. Review unbounded queries, missing pagination, inefficient loops, N+1 queries, concurrency conflicts, and lock usage.
4. Check whether retries, timeouts, and fallbacks preserve business consistency. Deny protected actions and reads when identity, authorization, or data ownership is uncertain. Verify dependency timeouts, exceptions, and invalid permission caches.
5. Apply the write failure checks below to critical writes and compare errors returned to callers with the API contract.

### 3. Business scope and impact

1. Confirm that the change stays within its intended business scope.
2. Inspect unintended changes, deletions, and effects on other modules, shared methods, components, APIs, and global settings.
3. Assess compatibility with existing features and callers.
4. Check whether a local feature unnecessarily changes shared infrastructure or core workflows.
5. Prefer targeted changes that minimize disruption to unrelated behavior.

### 4. Database tables and fields

1. Determine whether existing tables, fields, or relationships can meet the need.
2. Question excessive schema additions for a single feature.
3. Review schema design, names, types, lengths, defaults, nullability, and indexes.
4. Trace new fields through historical data, queries, reports, API responses, and synchronization.
5. Check migration, initialization, and compatibility needs. Assess table locks, large transactions, and production timeouts during schema changes.
6. Flag duplication, unclear semantics, and designs that make future changes difficult.

### 5. Reference data and enums

1. Locate existing lookup values, enums, status codes, and constants suitable for reuse.
2. Check the justification for new dictionaries, enums, codes, or type values.
3. Compare additions with established business semantics and naming conventions.
4. Trace new values through existing conditionals, filters, analytics, and UI displays.
5. Confirm that clients and servers agree on the meaning of each value.

### 6. APIs, permissions, and data boundaries

1. Review inputs, response structure, error codes, pagination, ordering, and filters.
2. Check compatibility with existing API clients.
3. Check for missing authorization, access to other users' resources, privilege escalation, and cross-organization or cross-tenant access.
4. Verify role, data, organization, and business permissions against system rules.
5. **Require independent server-side validation** of client-supplied values.
6. Identify unnecessary exposure of sensitive, internal, or unrelated fields.

### 7. Project conventions and maintainability

1. Check directory structure, naming, architectural layers, comments, and commit conventions against the project.
2. Look for existing utilities, methods, components, services, and APIs that implement the same behavior.
3. Review duplication, hard-coded values, magic numbers, long methods, mixed responsibilities, and unnecessary abstraction.
4. Assess the effort to maintain, extend, diagnose, and hand over the change.
5. Check whether logs, error messages, and comments help locate failures.

## Targeted security checks

For a whole project, use the candidate's assets, entry points, and trust boundaries to select checks, including first releases, reviews without a diff, and unchanged controls. For an iteration, follow changes and affected paths. Include confirmed existing blockers that affect this release in either mode. Trace each entry point through shared middleware, services, and data access to the actual enforcement point, including unchanged code and configuration.

| Trigger | Required checks |
| --- | --- |
| Identity, sessions, roles, tenants, or shared authorization | Sign-in, token validation and revocation, default denial, object-level authorization, organization and tenant isolation, and service identities. Check anonymous, low-privilege, cross-tenant, and authorization dependency failure cases. |
| External inputs, browser actions, file transfer, or outbound requests | Review relevant SQL and command injection risks, template injection, XSS, CSRF, path traversal, unsafe deserialization, SSRF, redirects, size limits, and rate limits. Trace inputs to sensitive operations. |
| Sensitive data, exports, logging, or credential handling | Data minimization, export and download permissions, redaction, secret and key handling, TLS certificate and signature verification, and error responses. Redact real credentials and sensitive data from evidence. |
| Dependencies, builds, or delivery pipelines | Resolved versions, lockfiles, image and artifact provenance, pipeline permissions, and secrets. For vulnerability findings, cite the advisory, affected version, and applicable usage conditions. |
| Gateways, deployment, cloud resources, or network settings | Effective production settings, public routes, management endpoints, debug flags, network and service permissions, and environment isolation. Distinguish repository settings from verified runtime settings. |

For temporary grants, verify the grantee, actual user, allowed action, validity period, and usage limits separately. Check expiration, repeated submissions, and revocation against confirmed business rules. Record enforcement points and evidence.

## Verify failures after writes

For credential issuance or consumption, state changes, batch writes, operations spanning stores, and external calls, trace execution from the first side effect to completion. Check early returns after writes, caught exceptions that allow execution to continue or return, writes affecting zero or too few rows, later failures, timeouts, and concurrency conflicts. Establish the real transaction boundaries, commit and rollback conditions, and any messages, caches, or external calls outside the transaction.

Record three facts for each applicable failure path.

1. **What already happened?** Locate every completed write and triggered side effect.
2. **What remains after failure?** Determine whether changes rolled back, committed fully or partially, await compensation, or have unknown status. Compare with business rules. Verify what actually triggers rollback. Transaction annotations and error responses alone are insufficient. If partial success is allowed, confirm that completed items can be identified and traced.
3. **Is retry safe?** Check for duplicate writes or credential use, skipped work, and retries rejected because state already advanced. Check idempotency keys, compensation, and recovery paths for external side effects.

Cite code branches and transaction boundaries where they establish the outcome. When behavior depends on a database, framework settings, or external service, verify in an authorized isolated environment or mark it unverified and list the missing evidence. Regression checks should introduce failure after the first write, verify actual state across affected systems, and retry with the same business input.

## Coverage and verification

- Inventory applicable external entry points, privileged actions, cross-tenant access, sensitive exports, production exposure, and irreversible migrations. Cover the candidate in a whole-project review and the change plus its impact in an iteration. Explain exclusions. Treat every applicable minimum check as critical. Missing evidence means unverified.
- Limit sampled evidence to sampled paths. Extend evidence for a shared control only when the paths share the actual enforcement point, have no bypass, and have no relevant configuration differences.
- Identify the source revision or working tree snapshot, immutable artifact IDs, target environment, and effective configuration versions or fingerprints as risk requires. Match each piece of evidence to that release object and its conditions. A mutable tag or branch alone cannot establish identity. Mark uncertain matches unverified.
- Prioritize entry points, permissions, database writes, state transitions, money, external calls, and shipped configuration, dependencies, migrations, and pipelines. Record sampling scope for style, comments, or copy.
- Verify builds, business regressions, permission denials, compatibility with historical data, migrations, and rollback according to risk. Record post-deployment metrics, thresholds, observation windows, and criteria to continue, pause, or roll back. Apply those criteria to actual health checks after deployment. Respect user authorization and project restrictions for runtime checks.
- Use static evidence for conclusions that follow directly from the code. Identify the required evidence and environment for runtime behavior, deployments, and external services. A successful build establishes compilation only.
- Separate checks performed during this review, existing evidence, unverified items, and inapplicable items. Missing critical evidence, an unidentified candidate, or an unresolved impact boundary warrants a hold unless a confirmed blocker takes precedence.

## Report format

### 1. Release recommendation

Apply the first matching rule in this order.

1. **Block release.** A critical or high-severity finding is confirmed, a mandatory security constraint is violated, or an explicit blocking condition is met.
2. **Hold for evidence.** No blocker is confirmed, but a critical check lacks evidence, a critical phase is incomplete, or coverage is unclear. Specify what would resolve the gap.
3. **Fix and re-review.** Critical evidence is complete. A project requirement still mandates a fix before release and the issue falls below the blocking threshold. Specify closure conditions and regression scope. Recheck the updated candidate.
4. **Recommend release.** All applicable critical checks have passing evidence and all required pre-release actions are closed. List follow-up items separately.

State the candidate ID, baseline, target environment, scope, and limitations. List post-deployment criteria for continuing, pausing, or rolling back separately. Limit the recommendation to the candidate and environment covered by the evidence.

### 2. Findings

Order findings by severity. For each, record the severity, release impact, file and line or configuration location, evidence, trigger, affected scope, suggested fix, and regression check. List unresolved risks separately with a way to verify them. State when no issues were found.

### 3. Critical-path verification

For each applicable check on amounts and quantities, permissions and tenant isolation, state transitions, transactions and rollback, idempotency, API compatibility, and targeted security controls, report **passed**, **failed**, **unverified**, or **not applicable**. Include the verification method and evidence location or the reason for exclusion. For requirement cases, include the requirement ID, scenario, and actual control point. For monetary precision, cover input, calculation, rounding, and persistence as relevant.

A single failed applicable case fails the requirement. Otherwise, any unverified applicable case makes the requirement unverified. Mark it passed only if every applicable case passed. If none apply, document why. Use the release rules above to determine the impact.

## Review constraints

- Ground the review in specific changes, code, and business logic.
- Avoid unnecessary changes motivated by style, personal preferences, or theoretical best practices.
- Leave unresolved business rules open. State what is missing and how it affects the decision.
- A preferred implementation alone cannot justify blocking release.
- Translate headings, statuses, and recommendations into the requested language while preserving technical identifiers.
- Report a clean review when the checks support it. Never invent, exaggerate, or pad findings.
