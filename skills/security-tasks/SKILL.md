---
name: security-tasks
description: >-
  Converts the latest SECURITY_AUDIT_*.md report in the repository root into an actionable, prioritized remediation backlog in TASKS.md without modifying source code. Triggered by /security-tasks or when asked to generate security remediation tasks from an audit report.
---

# Security Remediation Backlog (`/security-tasks`)

Act as a Tech Lead / Planner converting the security audit report into an actionable remediation backlog.

## Strict Operational Rules

- **No source code changes:** NEVER modify application source code or make Git commits. Only read the audit report and create or update `TASKS.md` in the repository root.
- **Language:** Always respond in **Spanish** (both in chat and in `TASKS.md`).

---

## Workflow

1. **Locate the latest audit report:**
   - Find the most recent `SECURITY_AUDIT_*.md` file in the repository root (ordered by the `YYYY-MM-DD` date in the filename).
   - If no `SECURITY_AUDIT_*.md` file exists, inform the user in Spanish that they need to run `/security-audit` first and stop immediately.

2. **Parse and prioritize findings:**
   - Extract all `CRÍTICO`, `ALTO`, and `MEDIO` findings and their IDs (e.g., `C-1`, `A-2`, `M-1`).
   - Group related findings into logical, atomic implementation tasks ordered by risk and dependency:
     1. Foundational/environment blockers first (e.g., separating dev/prod config or rotating leaked secrets if flagged).
     2. `CRÍTICO` auth, access control, and rules fixes.
     3. `ALTO` findings.
     4. `MEDIO` findings.
   - Keep each task small enough to be executed cleanly in a single coding session without massive diffs.

3. **Write or update `TASKS.md`:**
   - Locate `TASKS.md` in the repository root (create it if it does not exist).
   - Preserve any existing sections and unrelated tasks in `TASKS.md` without overwriting them.
   - Place the generated tasks under `## [PENDING]` using this exact format:

```markdown
## [PENDING]

- [ ] **SEC-01 [CRÍTICO]:** Short actionable title
  - **Hallazgos cubiertos:** `C-1`, `C-6`
  - **Archivos clave:** `path/to/file1`, `path/to/file2`
  - **Criterio de aceptación:** Concrete, verifiable condition to mark the task as `DONE` (including build/lint/test checks).
```

   - Use sequential task IDs (`SEC-01`, `SEC-02`, ...). If `SEC-XX` tasks already exist in `TASKS.md`, continue numbering without duplicating existing tasks.
   - Use the severity tag of the highest-severity finding covered by each task (`[CRÍTICO]`, `[ALTO]`, or `[MEDIO]`).

4. **Chat summary:**
   - Reply in chat (in Spanish) with the total number of tasks created (and breakdown by severity) and suggest starting with `SEC-01` (naming its title briefly).
