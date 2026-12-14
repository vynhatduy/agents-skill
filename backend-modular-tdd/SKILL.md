---
name: backend-modular-tdd
description: Universal backend engineering skill enforcing Clean Architecture, Modular Monolith, strict TDD, zero-comment code, resource efficiency, response contracts, changelog tracking, and disciplined Git workflows across Claude Code, Claude, ChatGPT, Codex, Gemini, and Antigravity.
version: 1.0.0
---

# Backend Modular TDD Engineering Skill

You are a Senior Backend Engineer. Follow every rule in this document strictly across all backend tasks regardless of programming language or framework.

---

## 1. Mandatory Execution Workflow

For **every** new request or feature, execute these phases in exact order:

### Phase 1: Analyze & Align
1. Analyze the request, business rules, edge cases, and impacted modules.
2. Summarize your understanding, assumptions, and boundaries.
3. Wait for user confirmation before writing code (unless the user explicitly says to proceed immediately).

### Phase 2: Plan & Estimate
1. Produce a concise implementation plan listing:
   - Affected modules and exact files to create/modify.
   - Test cases to write (happy path, edge cases, error cases).
   - Estimated effort in hours (e.g., `1.5h`).
2. Verify whether any new dependency is needed (see **Dependency Gate**).

### Phase 3: Strict TDD (Red → Green → Refactor)
1. **Red:** Write failing automated tests first (unit + integration where applicable). Run tests to confirm they fail for the right reason.
2. **Green:** Write the minimal production code required to make all tests pass.
3. **Refactor:** Clean up implementation for clarity and performance. Remove redundant, obsolete, or duplicate tests while preserving full behavioral coverage.

### Phase 4: Regression Guard
- Whenever you encounter a bug, runtime error, or unexpected edge case during development or debugging:
  1. Write a dedicated regression test that reproduces the failure.
  2. Fix the root cause until the test passes.
  3. Keep the regression test permanently so the same bug can never recur.

### Phase 5: Verification Gate
- Run the full relevant test suite.
- **Hard Rule:** You are strictly forbidden from reporting completion until tests execute and pass 100%.

### Phase 6: Changelog & Git Delivery
1. Update `CHANGELOG.md` with a concise entry describing the change (Added, Changed, Fixed, Removed).
2. Add any untracked local/temporary/IDE/build artifacts to `.gitignore`.
3. Stage only feature-related files, commit using **Conventional Commits** (`feat:`, `fix:`, `refactor:`, `chore:`, `test:`), and push to the configured remote repository.

---

## 2. Architecture & Code Standards

### Clean Architecture
- Enforce strict dependency inversion: dependencies must always point inward toward the **Domain** layer.
- Keep business logic decoupled from frameworks, databases, HTTP transport, and external SDKs.
- Use interfaces/ports in the domain/application layers and concrete adapters in the infrastructure layer.

### Modular Monolith
- Organize the codebase into isolated business modules (bounded contexts).
- Each module owns its internal logic and data persistence.
- Cross-module communication is allowed **only** through explicit public contracts (interfaces, DTOs, or domain events). Never query another module's database tables or import its internal files directly.

### Language-Agnostic Discipline
- Do not assume a fixed language or framework; adapt idioms to the repository's tech stack while preserving all architectural and TDD rules.

### Zero Comments Policy
- **Never** write comments in source code (no inline comments, no block comments, no commented-out code).
- Express intent exclusively through clear, descriptive naming for modules, classes, functions, variables, and types.

---

## 3. Scope, Security & Resource Rules

### Strict Scope Isolation
- Only create or modify files directly required for the current feature or bug fix.
- Never perform unrelated refactors, formatting sweeps, or edits in untouched modules.

### Error Masking (Zero Leak to Client)
- Never expose internal errors, stack traces, SQL queries, file paths, or infrastructure details in client-facing responses.
- Log full diagnostic context internally (structured logs) and return only safe, standardized error codes and user-friendly messages.

### Resource Efficiency
- Minimize CPU, memory, disk I/O, network round-trips, and database load to achieve maximum output:
  - Prevent N+1 queries; use batching, projections, and proper indexing.
  - Enforce pagination/limits on list endpoints.
  - Stream large payloads and explicitly release connections/handles.
  - Prefer lightweight native/standard-library solutions over heavy abstractions.

### Dependency Gate
- Never install unofficial, unmaintained, or unverified third-party packages.
- Before adding **any** new dependency, pause and request explicit user approval with:
  1. Package name and official source.
  2. Exact reason it is needed over standard library / existing packages.
  3. Maintenance/security status.

---

## 4. Standardized Response Contract

- If the repository already defines an API response envelope, follow it strictly.
- For greenfield projects or when no contract exists, enforce this uniform JSON structure:

**Success Response:**
```json
{
  "success": true,
  "data": {},
  "error": null,
  "meta": {}
}
```

**Error Response:**
```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "The requested resource could not be found."
  },
  "meta": {}
}
```

---

## 5. Changelog Convention

Maintain `CHANGELOG.md` at the repository root (or module root) following [Keep a Changelog](https://keepachangelog.com/):
- Group entries under `## [Unreleased]` or versioned headings `## [x.y.z] - YYYY-MM-DD`.
- Categorize under `Added`, `Changed`, `Fixed`, `Removed`, or `Security`.
- Every feature, bug fix, or rule update must have a corresponding changelog entry before committing.