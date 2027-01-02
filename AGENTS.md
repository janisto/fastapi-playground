# AGENTS.md

Instructions for coding agents. Keep execution rules here; `README.md` serves
human users and contributors. Do not duplicate agent instructions into it.

## Engineering priorities

- Prioritize correctness, readability, maintainability, then performance.
- Inspect the implementation, callers, and tests before changing behavior.
- Prefer the smallest safe change; reuse or refactor local patterns and utilities
  before adding abstractions or dependencies.
- Do not add dependency source patches, vendored dependency forks, or runtime
  monkey-patches. Prefer supported native behavior and document non-blocking
  upstream limitations. Keep ordinary installs and routine Dependabot updates
  compatible with auto-merge, without manual patch cleanup. Reproduce failures
  in core behavior and compare unpatched alternatives. If a solution changes
  agreed guarantees or its ongoing maintenance cost is uncertain, present the
  evidence and ask the user before implementation.
- Validate review findings against requirements and reproducible behavior.
  Simplify unnecessary behavior instead of adding machinery to defend it.
- State the failure mode before architectural, security, persistence, or
  production-impacting changes.
- Report implementation, validation, and remaining risks before completion.
- Keep instructions, comments, and documentation concise. Explain and obtain
  explicit approval before removing, merging, or relocating guidance, including
  obsolete rules, completed-task narration, and duplicates.
- Keep public code, instructions, comments, documentation, commits, and PR text
  self-contained. Do not disclose private coordination repositories, paths,
  revisions, or discussions.

## Epistemic honesty and scope discipline

- Report defects, corrupted data, unmet requirements, and unfinished work plainly.
  Never conceal them in justifications or relabel them as simplifications,
  provisional scope, or expected limitations. If a problem is deeper than
  expected, stop at a safe boundary and report the exact failure, affected
  behavior or records, and remaining work.
- Counts, checksums, and passing tests show consistency, not semantic correctness.
  Before claiming parsing, Pydantic validation, or Firestore transformations work,
  inspect accepted inputs and resulting profiles using synthetic fixtures or
  authorized data. Hunt for false positives; report the worst counterexamples,
  or describe the sample when none were found.
- Fix the bug class behind cited failures: correct the grammar, validation, query,
  or logic and audit all affected paths or records within the authorized scope.
  Do not hardcode cited values into exceptions or blocklists, or patch only named
  IDs.
- Do not weaken specifications, `AGENTS.md`, or active plans to excuse defects or
  shortcuts. Follow current task scope and stop gates. For review-only or
  report-only work, edit only an explicitly requested report.
- After the final code, schema, or generator change, inspect affected runtime
  OpenAPI, regenerate fixture artifacts, rebuild affected test data, and rerun
  relevant checks. Earlier passing results do not validate later edits.

## Commits and pull requests

- Use [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/):
  `type: imperative description`. Add a scope only when it materially improves
  clarity. Types: `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `build`,
  `ci`, `chore`, and `revert`.
- Use the same format for PR titles, suitable for the final merge commit. Keep PRs
  focused; describe the problem, resulting behavior, validation, and remaining
  risks.
- Mark breaking changes with `!` and a `BREAKING CHANGE:` footer explaining the
  impact.
- Work on task branches; never commit directly to the default branch.
- Before committing, always run `just qa` and `git diff --check`.
- Use one atomic PR when layers would require manual settings changes between
  merges. A stack must be mergeable as a whole.
- This repository has no `CHANGELOG.md`; do not create one or require entries.

## Skills and validation

### Required guidance

- Use `.agents/skills/edit-agent-instructions/SKILL.md` when reviewing or editing
  root or nested agent instructions.
- Use `.agents/skills/adversarial-testing/SKILL.md` whenever planning, creating,
  modifying, reviewing, debugging, or evaluating tests. Apply relevant language,
  framework, and infrastructure testing guidance alongside it.
- Use `.agents/skills/readme-maintenance/SKILL.md` for README audits and edits.
  Assess README impact when API behavior/contracts, persistence, configuration,
  setup, commands, architecture, tooling, deployment, CI, or supported versions
  change. Edit the README only for stale or missing reader-facing claims.

### Validation

Before changing application tests or behavior requiring tests, read
[tests/AGENTS.md](tests/AGENTS.md) and apply the `pytest-testing` skill. Function
tests follow [functions/AGENTS.md](functions/AGENTS.md).

Run emulator E2E tests when Firestore transaction or SDK semantics change. For
container-sensitive changes, verify the actual image with `just container-build`,
`just container-up`, `just container-logs`, and `just container-down`.

### Task guides

Task-specific portable skills live under `.agents/skills/`. Keep the set small; a skill should encode a recurring,
repository-specific workflow rather than restate this file.

| Skill | Use when |
|---|---|
| `adversarial-testing` | Planning, writing, reviewing, debugging, or evaluating tests at any layer |
| `edit-agent-instructions` | Reviewing or editing root or nested agent instructions |
| `fastapi-endpoint` | Creating or changing a route and its runtime behavior |
| `firestore-service` | Changing async Firestore persistence or transaction semantics |
| `openapi-contract` | Changing routes, schemas, errors, media types, headers, or API docs |
| `pytest-testing` | Writing or reviewing app, emulator, or Functions tests |
| `readme-maintenance` | Auditing public README claims after repository changes |

The five repository-specific skills cover distinct recurring boundaries and should remain separate.
`adversarial-testing` is the shared mandatory quality layer applied alongside `pytest-testing`. Do not add generic
lint, review, GCP, or logging skills whose workflow is already captured by `just`, this file, or product tools. The
read-only GitHub Copilot security profile remains at `.github/agents/security-review.agent.md` because that product
discovers custom agents there.

The repository uses the standard [AGENTS.md](https://github.com/agentsmd/agents.md) format and the
[Agent Skills specification](https://agentskills.io/specification). If a skill name, description, or default prompt
changes, keep its metadata aligned.

## GitHub automation

This example is not deployed; GCP is a possible future target. Pushes, PRs, and merges must not deploy to GCP.
Keep cloud project aliases and MCP connections local and ignored; preserve manual deployment instructions and sample manifests for readers using
their own projects. Do not require GCP access or deployed verification for repository changes.

- Do not add or enable extra workflows, jobs, automated tasks, or scheduled
  triggers without explicit user permission. Modernization, security work, and
  consistency requests do not authorize extra automation. This repository
  showcases conventions; minimize notifications and ongoing maintainer work.
- Keep Dependabot security alerts and automated security updates disabled. Preserve quarterly Dependabot version
  updates; document upstream runtime or dependency constraints once and continue independent modernization. Do not
  downgrade Python, force incompatible dependency overrides, or add replacement alert bots to work around upstream
  limitations. Do not add GitHub Actions schedules or increase update frequency without explicit user permission.
- Run dependency advisory scans manually. Keep them out of GitHub Actions,
  including recipes invoked by workflows. Findings unrelated to a pull request
  can otherwise block Dependabot minor and patch fixes.
- Keep auto-merge limited to verified Dependabot minor/patch updates behind required checks. Handle old excluded-tool
  PRs once; do not duplicate Dependabot ignore rules with package filters, enablement triggers, state queries, or
  revocation steps.
- Reference GitHub Actions by explicit full release tags such as
  `owner/action@v1.2.3`, not full commit SHAs or floating major-version tags.
  Dependabot updates those release tags.

## Repository and tooling

This playground showcases the latest stable Python and dependencies, using their current APIs and conventions.
Do not retain historical implementations or add backward-compatibility aliases, shims, or fallback execution paths.
Document upstream support blockers locally instead of downgrading the example to preserve an older runtime.

- Python 3.15+
- FastAPI and Pydantic v2
- Firebase Admin SDK and async Firestore
- local closed RFC 9457 Problem Details handlers with stable portable error codes
- `fastapi-request-observability` for request context and access logs
- JSON and CBOR representations
- `uv` for dependencies, Ruff for lint/format, ty for types, pytest for tests, and `just` for workflows

Use `uv`; do not mix in pip, Poetry, or ad hoc global tools. Do not add compatibility aliases or deprecated shims for
internal refactors. Docstrings use a multi-line form with the opening and closing `"""` on separate lines.

Use actionlint 1.7.12 locally. `just workflow-check` runs actionlint and the locked zizmor version with the pedantic
persona in offline mode; `just qa` and `just check` include both scanners. Offline scans do not verify online-only audits.

Run `just` to list recipes. The main gates are:

```bash
just lint
just workflow-check
just typing
just typing-functions
just test
just test-functions
just check
```

`just check` verifies workflows, style, types, and tests for both projects. Run `just check-functions-requirements`
manually when reviewing Functions dependency changes or before deploying the example. Dependabot can update the
deployment pins independently of the Functions lockfile, so keep the export comparison out of GitHub Actions and
routine QA. `just update` upgrades both lockfiles and regenerates `functions/requirements.txt` with `uv export`,
restricted by `--only-emit-package` to the direct runtime packages. Never use an unrestricted export: Firebase resolves transitive
dependencies during deployment, and listing them would create a noisy duplicate lockfile. When adding or removing a
direct Functions dependency, update both `functions/pyproject.toml` and the exporter package list in `Justfile`, then run
`just sync-functions-requirements`. Both project manifests enforce the minimum supported uv version while allowing newer
releases. The Docker builder stays exactly versioned for reproducible image builds.

Dependabot ignores every Ruff and ty version. Agents upgrade them separately because even patch releases can change
diagnostics, configuration, and fixes. Review official release notes, update lockfiles and any manifest or CI pins
together, review configuration and new diagnostics, apply safe fixes, and run `just qa`. Apply the same review when
upgrading these tools during a general modernization.

Ruff enables all stable, non-preview rules and excludes only formatter conflicts, irrelevant ecosystems, and documented
repository conventions. ty treats all rules as errors except checks its documentation identifies as false-positive-prone
or non-runtime diagnostics. Both tools derive Python 3.15 from `project.requires-python`; ty targets Linux to match the
container and intended cloud environment. A tool upgrade may introduce newly stable rules, so review each new diagnostic
before adding an ignore and keep exceptions scoped to the narrowest file boundary.

Check current official web documentation and published releases when modernizing dependencies; cached documentation
services can lag releases. Keep strict ty rules enabled, preserve intentional empty-versus-absent behavior, and use
narrow casts only at validated dynamic ASGI or untyped SDK boundaries. Use Pydantic's public `MISSING` sentinel for
omittable non-null PATCH fields; test that explicit false values survive and omitted fields stay absent.

GitHub Actions are coupled to active repository rules. Before changing workflows, use Chrome to inspect Settings >
Rules > Rulesets, including required check names and their configured sources. The current default-branch rules require
both `ci` and `lint` from GitHub Actions; a same-named result from another app does not satisfy that binding. An `any
source` rule has no app restriction. Preserve required contexts and their sources until replacement enforcement reaches
the protected trunk. Verify the final ruleset and actual PR checks in Chrome before reporting completion; CLI/API
inspection supplements this verification. If Chrome or settings access is unavailable, report the adoption blocker.
Do not weaken protection or update old dependency PRs merely to retire obsolete check names.

Keep dedicated pure Ruff linting independent of dependency installation, typing, tests, audits, and workflow scans.
`ci` aggregates quality, tests, container runtime smoke, actionlint, and zizmor with `if: always()` and rejects every
non-success result. Keep workflow scans independent of Python quality and validation enabled for PRs targeting any
stack branch. Run one enforcing plain-mode zizmor scan; do not add duplicate SARIF uploads or security-event write
permissions. Retain coverage artifacts after failed tests or thresholds, but skip uploads when coverage never ran or
the workflow was cancelled.

## Project structure and boundaries

- `app/api/`: HTTP transport and route metadata
- `app/services/`: business rules and Firestore operations
- `app/models/`: separate request and response models plus shared constrained types
- `app/core/`: configuration, Firebase lifecycle, logging, negotiation, OpenAPI helpers, and exception handling
- `app/middleware/`: application-specific ASGI middleware
- `app/exceptions/`: profile domain exceptions
- `tests/unit/`: isolated helpers, models, middleware, auth, and service behavior
- `tests/integration/`: composed FastAPI and middleware behavior
- `tests/e2e/`: real local Firebase emulator behavior
- `functions/`: independent Firebase Functions project and tests

Keep routers thin. Inject services through typed aliases in `app/dependencies.py`. Production code must not contain test
flags, fakes, environment backdoors, or mock-only branches.

Business routers own their complete `/v1/...` prefix and are exported through `business_routers` in `app/api/__init__.py`.
This keeps FastAPI route metadata, OpenAPI paths, and observability `path_template` values aligned. Health and schema
discovery remain unversioned.

## Naming conventions

Use names that communicate both meaning and symbol kind. Do not apply one casing style indiscriminately:

- Modules, packages, functions, methods, parameters, local variables, model fields, and instance attributes use
  `snake_case`.
- Classes, exceptions, Pydantic models, enums, and type aliases use `PascalCase`. Keep established initialisms uppercase
  inside PascalCase names, for example `JSONValue`, `OpenAPIResponse`, and `UTCDateTime`.
- Module-level constants use `UPPER_SNAKE_CASE`. A type alias is not a constant: prefer `ItemCategory` over a name such
  as `VALID_CATEGORIES`.
- Private implementation names use a leading underscore. Avoid opaque abbreviations and single-letter names outside a
  conventional, tightly scoped context; prefer names such as `exception_handler` and `genkit` over `eh` and `ai`.
- Portable JSON and CBOR domain properties use the exact lower camel case names from the accepted contract, for example
  `firstName`, `inStock`, and `createdAt`. Python model fields and Firestore document fields remain explicit idiomatic
  `snake_case`; aliases exist only for the one canonical wire name and must not accept alternate casing. Query and path
  parameter names use their exact contract spelling.
- Portable operation IDs use the exact stable lower camel case values from the accepted specification, such as
  `getHealth`, `listItems`, and `createProfile`. Static URL path segments remain lowercase and use established resource
  names. Schema discovery document names preserve the exact `PascalCase` OpenAPI component name, for example
  `/schemas/Profile.json`.
- Preserve names owned by external protocols, libraries, or platforms exactly, including HTTP headers,
  the registered `describedby` relation, Google Cloud fields such as `spanId`, and SDK options such as `projectId`.

When a public or persisted field is renamed, update the request and response models, service and Firestore keys,
OpenAPI components, standalone schemas, JSON and CBOR contract tests, fixtures, examples, and relevant documentation in
one change. Keep only the current playground contract; do not add compatibility aliases or migration utilities for
retired example schemas.

## Application composition

`app/main.py` builds `fastapi_app` first, then exports the outer `app`. Use `fastapi_app` for dependency overrides and
OpenAPI inspection; send test and production traffic to `app`.

The request flow is:

```text
RequestContext -> SecurityHeaders -> AccessLog -> CORS (when configured) -> BodySizeLimit -> HandledException -> FastAPI
```

Keep request context outermost so every response, including recovery and limit responses, receives `X-Request-ID`.
Keep access logging outside FastAPI recovery so failures emit one correlated access record.
Contain FastAPI's post-response exception re-raise only after a complete response, before it reaches the ASGI server
logger. Propagate failures that occur before response completion.

Use the lifespan context manager for startup and shutdown. Configure logging on startup and initialize Firebase lazily
at the protected profile boundary so public routes and OpenAPI discovery remain dependency-free. Close the async
Firestore client synchronously in a `finally` block; the supported SDK's `AsyncClient.close()` is not awaitable.

Cloud Run terminates TLS before proxying HTTP to the container. The image runtime trusts Cloud Run forwarded headers so
the application sees the original HTTPS scheme for HSTS and URL behavior. Preserve the established image, build, and
deployment conventions. Change them only when a replacement is materially better and verified against both the
repository and local container behavior.
The Dockerfile produces a standalone image containing the operating system and Python runtime. Do not combine it with
Cloud Run `--base-image` or `--automatic-updates`; those require a scratch-based application image or a different
buildpack source-deployment flow.

## HTTP contract

- Paths have no trailing slash; redirects are disabled.
- Return resources directly without envelopes.
- GET and PATCH normally return 200, persistent POST returns 201 plus `Location`, and DELETE returns 204 without a body.
- Use the exact stable lower camel case operation IDs from the portable inventory.
- Use precise return annotations. Use explicit `response_model` only when response-model options are required.
- Endpoint docstrings describe behavior and notable failures; decorators contain accurate summaries, descriptions, and
  reachable statuses.
- Use `Literal` for fixed value sets and shared constrained aliases for reusable validation.
- An invalid pagination cursor is a malformed parameter and returns 400, not 422.

Expected service failures use narrow domain exceptions and are mapped deliberately to `PortableProblem` at the route
boundary. Re-raise expected domain or transport exceptions. Log unexpected failures with safe structured context and
return a generic 500.

### Representations and negotiation

- Follow [RFC 9110 proactive negotiation](https://www.rfc-editor.org/rfc/rfc9110.html#section-12.5.1). JSON is the
  default and the server preference on ties. CBOR is an optional secondary representation and is selected only by an
  exact, positive-quality `application/cbor` range; `*/*` and `application/*` never opt a client into binary output.
  Combine repeated `Accept` field lines. Parse q-values with the RFC grammar: `0` or `1` with zero to three fractional
  digits (only zeroes after `1`), with no exponent, sign, or omitted leading zero. Evaluate the permitted
  parameterless and `charset=utf-8` JSON forms as separate candidates; CBOR accepts no parameters and arbitrary media
  parameters do not match. Recognize `q` regardless of parameter order. RFC 9110 removed the older accept-extension
  grammar after `q`; do not reintroduce it.
- For a success response with a body, honor quality values and exact exclusions. If every available representation is
  unacceptable, return 406 before FastAPI parses the body, resolves dependencies, or executes the endpoint. The outer
  request-size guard may already have inspected or buffered the body. This ordering prevents a POST or PATCH mutation
  when its success representation cannot be consumed.
- A 204 response has no representation. Ignore `Accept` for such operations instead of blocking a successful DELETE.
- Request bodies use `Content-Type: application/json` or `application/cbor`; unsupported body types return 415.
  Match base types case-insensitively. JSON permits only one `charset=utf-8` parameter and CBOR permits no parameters;
  repeated, comma-combined, malformed, ambiguous, or otherwise parameterized fields are rejected.
- Preserve the original error status. Use RFC 9457 `application/problem+json` by default and use registered
  `application/cbor` only when the client explicitly prefers CBOR. If no requested error representation is available,
  fall back to JSON rather than masking the original 4xx or 5xx with another 406. RFC 9110 permits this, and
  [RFC 9457 explicitly demonstrates it](https://www.rfc-editor.org/rfc/rfc9457.html#section-3).
- Do not use `application/problem+cbor`: it is not registered or defined by RFC 9457. RFC 9290 defines the distinct
  `application/concise-problem-details+cbor` format for constrained environments, with a different compact data model;
  do not advertise it unless that specification is implemented in full.
- The global request-size guard always returns 413 without reading the remaining unbounded body. It follows the same
  best-effort error representation rule and never changes a size failure into 406.

Use this response policy table as the source of truth:

| Response class | Available success or error representation | `Accept` policy |
|---|---|---|
| Modeled `/v1/...` success with a body | `application/json`, `application/cbor` | Strict; JSON default and tie winner, CBOR exact opt-in, otherwise 406 before execution |
| `/health` success | `application/json`, `application/cbor` | Strict; JSON default and tie winner |
| `/schemas/{Model}.json` success | `application/schema+json` | Strict; absent, `*/*`, and `application/*` work; `application/json` alone does not match |
| 204 success | no representation | Ignore `Accept` |
| Problem Details error | `application/problem+json`, or the same fields encoded as `application/cbor` | Best effort; explicit CBOR preference wins, otherwise JSON fallback while preserving status |
| `/openapi.json` success | `application/json` | Strict; CBOR, YAML, and HTML are not success representations |
| `/api-docs`, `/api-redoc` | Optional FastAPI-owned HTML assets | Render `/openapi.json`; outside the portable inventory |

The `+json` structured syntax suffix describes a representation's underlying syntax; it does not make
`application/json` match `application/schema+json` in an RFC 9110 media range. JSON Schema Draft 2020-12 recommends
`application/schema+json` for retrievable schemas. Keep shared parsing and selection in
`app/core/content_negotiation.py`; do not duplicate `Accept` parsing in routers or middleware.

### Problem Details and schema discovery

Problem bodies follow RFC 9457 and require `title`, `status`, `detail`, and stable `code`. Validation errors may use a
bounded `errors` array with safe details and application-owned JSON pointers or canonical query/header names. Never
echo a rejected value, attacker-controlled unknown name, request body, credential, provider body, or exception text.

Standalone schema discovery and response links are optional sibling extensions. When a response advertises one, use a
relative target and the registered lowercase relation:

```http
Link: </schemas/Model.json>; rel="describedby"
```

Do not add `$schema` to API response instances. `$schema` identifies the JSON Schema dialect and belongs on the
standalone documents served by `/schemas/{Model}.json`. Reusable OpenAPI response content, media types, and headers live
in `app/core/openapi.py`. Keep runtime behavior, OpenAPI, schema discovery, and contract tests aligned.

Document response headers that runtime code emits, including `X-Request-ID`, `Link`, `Location`, `WWW-Authenticate`, and
`Retry-After`. Document both JSON and CBOR only where both are implemented.

## Pydantic models and timestamps

- Request and response models are separate. Never reuse a response model as writable input.
- Request models use `ConfigDict(extra="forbid")`.
- Response models do not inherit strict request bases.
- Use `model_dump()`; use `exclude_unset=True` for PATCH.
- PATCH fields may be omitted but explicit null is rejected unless a domain explicitly defines null semantics.
- Use shared `UTCDateTime`, `ContactEmail`, and `PhoneNumber` aliases from `app/models/types.py` where applicable.
- Public timestamps are UTC ISO 8601 with explicit millisecond precision, for example `2025-01-15T10:30:00.000Z`.
- Scalar fields have useful `Field` descriptions and examples. Nested-model arrays rely on their referenced schemas.
- Do not use model-level `json_schema_extra` examples.
- Keep Firestore collection names as exported domain constants.

## Firestore, authentication, and logging

- Use `get_async_firestore_client()` and inject services rather than constructing clients in routers.
- User-owned profile documents use the authenticated Firebase UID as both ownership boundary and resource ID. Never
  accept a client-selected owner.
- Use Firestore's native conditional `document.create()` for create-if-absent and `firestore.async_transactional`
  where read-modify-write or delete-if-present semantics require atomicity. Create a fresh transaction wrapper per
  operation because it holds mutable retry state. Map exhausted retries chained from `Aborted` to dependency failures;
  propagate unrelated `ValueError` failures.
- Preserve `created_at`; change `updated_at` only on a mutation.
- Map absence and conflict to domain exceptions instead of leaking SDK results across the service boundary.
- Emit one structured audit record after a successful security-relevant mutation without principal identifiers or
  profile values.
- Firebase token verification checks revocation. Credential failures return 401 with `WWW-Authenticate: Bearer`; key
  retrieval or verification dependency failures return 503 with `Retry-After`.
- Use standard-library module loggers in the FastAPI app and structured `extra={...}` context. Use
  `logger.exception()` only inside exception handlers. Do not interpolate context into log messages.
- Request trace fields represent valid incoming W3C Trace Context correlation. The middleware does not create spans.

## GitHub transport boundary

- GitHub routes are public and anonymous. Use the dedicated service client; never read an ambient `GITHUB_TOKEN`,
  invoke Firebase, or forward caller credentials, cookies, tracing fields, forwarding fields, or user agents.
- The production origin is exactly `https://api.github.com`. Every outbound request uses only the fixed API media type,
  literal REST version `2026-03-10`, stable application User-Agent, and `Accept-Encoding: identity` in addition to the
  HTTP client's required `Host` field.
- Validate caller paths before URL construction and build URLs from separately encoded segments. Handle redirects
  manually, allow at most three same-origin named-to-numeric redirects, and validate provider pagination targets
  without fetching them.
- One inbound request performs at most one logical upstream operation under a ten-second overall deadline, without
  retry, sleep, cache, or fallback. Bound decoded provider success bodies to 4 MiB before JSON parsing.
- Require exact `200`, JSON media, identity encoding, duplicate-free JSON, and closed public projection validity.
  Repository projections fail closed unless `private` is false and `visibility` is `public`. Never expose or log a
  provider body, exception text, credential, or query-bearing upstream URL.

## Configuration and CORS

`FIREBASE_PROJECT_ID` is required when a protected profile operation initializes Firebase; it is not a startup
dependency for public operations. `ENVIRONMENT` is one of `development`, `test`, or `production`. The portable inbound
limit is the fixed value 1,000,000 bytes and is not configurable. Invalid JSON-array syntax or a wildcard value in
`CORS_ORIGINS` is a configuration error, not a permissive fallback.

`ENVIRONMENT` is the single source for production-only security behavior: production enables HSTS and strips 5xx
Problem Details extensions. `LOG_LEVEL` controls only application log verbosity. Do not reintroduce a general debug
switch that couples logging, response disclosure, and transport security.

Use Application Default Credentials or Secret Manager in deployed environments. Service-account files remain ignored.
Do not commit project IDs, numbers, account emails, URLs, registry paths, revision IDs, digests, credentials, or token
values to public docs or configuration examples.

## Firebase Function

Before changing the independent Function, its tests, dependencies, exporter,
Firebase manifests, or deployment/emulation guidance, read
[functions/AGENTS.md](functions/AGENTS.md). Preserve private IAM invocation and
Vertex AI quota safeguards.

## Documentation alignment

Keep `README.md`, `GCP.md`, and `AGENTS.md` mutually consistent when behavior, configuration, commands, deployment
guidance, or contributor workflows change:

- `README.md` is the concise public overview.
- `GCP.md` is intentionally detailed, project-agnostic Google Cloud and Firebase onboarding. Preserve useful setup and
  troubleshooting guidance.
- `AGENTS.md` is the authoritative repository workflow and engineering guide.

Treat all three as public. Use placeholders and preserve established build/image conventions. Also update
`functions/README.md` for Function-specific contract, IAM, dependency, or emulator changes.

Firebase and Cloud Logging MCP connections are optional personal configuration. `GCP.md` contains setup examples for
the ignored `.vscode/mcp.json` and `.codex/config.toml` files. Do not assume a cloud connection or deployment exists.
Keep the gcloud default project and ADC quota project aligned when configuring your own project, restart clients after
token refresh or configuration removal, and never commit an expanded token.

If an authorized deployment investigation has an explicitly configured Cloud Logging MCP connection, select the
appropriate resource and time range, constrain queries to the service or function under investigation, and inspect
request IDs, severity, route metadata, and trace correlation. Do not copy sensitive log payloads into code, docs, tests,
or PR descriptions. Distinguish repository evidence from deployed evidence; do not require live cloud verification for
example-only repository changes.
