<!--
Sync Impact Report
- Version change: unversioned template → 1.0.0
- Modified principles:
  - [PRINCIPLE_1_NAME] → 1) Secure-by-Default, Untrusted Inputs
  - [PRINCIPLE_2_NAME] → 2) MVP-First, Keep It Simple
  - [PRINCIPLE_3_NAME] → 3) Quality Gates Are Non-Negotiable
  - [PRINCIPLE_4_NAME] → 4) Clear Contracts Between Frontend and Backend
  - [PRINCIPLE_5_NAME] → 5) Observable, Explainable Failures
- Added sections:
  - Technology Defaults (ASP.NET Core + Blazor WASM)
  - Workflow & Review Expectations
- Removed sections: none
- Templates requiring updates:
  - ✅ .specify/templates/plan-template.md (already has “Constitution Check” gate placeholder)
  - ✅ .specify/templates/spec-template.md (no constitution-specific coupling)
  - ✅ .specify/templates/tasks-template.md (no constitution-specific coupling)
- Follow-up TODOs: none
-->

# RSS Feed Reader Constitution

## Core Principles

### 1) Secure-by-Default, Untrusted Inputs
All external inputs are untrusted (user-entered URLs, HTTP responses, feed XML, and any rendered content).

Non-negotiables:
- Backend endpoints MUST validate and normalize inputs at the API boundary (even if the UI is “trusted”).
- When feed fetching is introduced (Extended-MVP+), the backend MUST implement SSRF defenses:
  - Only allow `http`/`https` URLs.
  - Block localhost / private / link-local IP ranges and hostnames that resolve to them.
  - Enforce strict timeouts and cancellation; do not allow unbounded downloads.
  - Limit redirects (count + target validation) and enforce maximum response sizes.
- XML parsing MUST be configured safely (no DTD processing; bounded parsing) to avoid XXE/billion laughs.
- UI MUST treat feed/content fields as untrusted:
  - Default display is plain text (title + link).
  - MUST NOT render raw HTML unless it is explicitly sanitized by a proven sanitizer library.
- Secrets MUST NOT be committed. Local config stays local (use appsettings.*.json patterns safely, ignore secrets).

Rationale: The project’s future scope (fetching arbitrary internet feeds) creates classic SSRF/XSS/XML risks.

### 2) MVP-First, Keep It Simple
We deliver value in the smallest safe increments aligned to stakeholder MVP scope.

Rules:
- MVP MUST remain “subscription list management only” unless a spec explicitly promotes to Extended-MVP.
- Don’t introduce persistence, background polling, complex domain modeling, or advanced UI patterns in MVP.
- Prefer the simplest implementation that is still clean:
  - In-memory storage for MVP is acceptable by design.
  - No speculative abstractions “for later.”

Rationale: This is a proof-of-concept; complexity is only added when the next phase demands it.

### 3) Quality Gates Are Non-Negotiable
Code quality is a feature. Maintainability is enforced continuously, not “after MVP”.

Rules:
- Code MUST build cleanly with no warnings in CI for the chosen .NET version (treat warnings as errors where feasible).
- Formatting MUST be consistent (use .editorconfig + `dotnet format` or equivalent).
- Nullability MUST be enabled (nullable reference types) and respected.
- New backend business logic MUST include automated tests (unit tests at minimum).
- Any security-relevant change (HTTP fetching, parsing, content rendering) MUST include tests for:
  - invalid/malicious inputs
  - timeouts/cancellation
  - size limits / bounds
  - sanitization behavior (if applicable)

Rationale: The project is small, so there is no excuse for unclear code, flaky behavior, or regressions.

### 4) Clear Contracts Between Frontend and Backend
Frontend (Blazor WASM) and backend (ASP.NET Core Web API) communicate via explicit, versioned contracts.

Rules:
- API endpoints MUST use DTOs (not domain objects leaked by accident) and MUST validate request models.
- Changes to request/response shapes MUST be documented in the feature spec and reviewed for breakage.
- CORS MUST be explicit and minimal:
  - Only allow the known frontend origins from launch settings during dev.
  - Do not use “allow any origin” except in a temporary debugging scenario with explicit justification.

Rationale: Contract clarity prevents fragile UI coupling and makes future persistence/features easier.

### 5) Observable, Explainable Failures
When something fails, we can explain it quickly without leaking secrets.

Rules:
- Backend MUST use structured logging and MUST NOT log secrets or full sensitive payloads.
- Error handling MUST be user-appropriate:
  - MVP: simple, clear messages (no stack traces in UI).
  - Extended-MVP+: errors distinguish network failure vs parse failure vs invalid URL (still concise).
- Long operations (fetching) MUST be cancellable and MUST time out deterministically.

Rationale: Observability and deterministic failure modes are key for security and maintainability.

## Technology Defaults (ASP.NET Core Web API + Blazor WASM)

Defaults:
- Target a current .NET LTS version (recommend .NET 8 LTS unless repo constraints require otherwise).
- Use `System.Text.Json` by default.
- Backend HTTP:
  - Use `HttpClientFactory` and named/typed clients when fetching feeds is introduced.
  - Always set `Timeout` and pass `CancellationToken`.
- Frontend HTTP:
  - Read API base URL from configuration (do not hardcode); keep ports consistent with launchSettings.
- Configuration:
  - Environment-specific settings via appsettings + launch profiles.
  - No secrets in config files committed to repo.

## Workflow & Review Expectations

- Every change MUST map to a spec/plan/task (even small changes can be a short spec note).
- PRs MUST be reviewable:
  - Small, focused diffs
  - Clear description of what changed and how to verify
- Before merge, reviewers MUST verify:
  - Constitution principles are not violated (explicitly call out any exception + rationale)
  - Build passes
  - Tests pass (when tests exist / are applicable)

## Governance

- This constitution is the source of truth for engineering decisions and quality gates.
- Amendments:
  - MUST include a rationale in the commit/PR description.
  - MUST update the Sync Impact Report at the top of this document.
- Versioning policy (SemVer):
  - MAJOR: removing/redefining a principle or materially weakening a gate
  - MINOR: adding a new principle/section or materially expanding requirements
  - PATCH: clarifications, examples, wording fixes without changing intent
- Compliance:
  - Plans MUST include a “Constitution Check” gate (as prompted by the plan template).
  - Any violation MUST be documented (what, why, and why no simpler alternative).

**Version**: 1.0.0 | **Ratified**: 2026-05-25 | **Last Amended**: 2026-05-25
