<p align="center">
  <img src="assets/logo.png" alt="AppSec Audit Logo" width="140" />
</p>

<h1 align="center">AppSec Audit</h1>

<p align="center">
  <strong>Standardized, Human-in-the-Loop Pre-Production Security Audits for AI Coding Agents</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Antigravity-Plugin-00E5FF?style=flat-square&labelColor=1e293b" alt="Antigravity Plugin" />
  <img src="https://img.shields.io/badge/AppSec-7--Vector%20Audit-10B981?style=flat-square&labelColor=1e293b&logo=owasp&logoColor=white" alt="OWASP 7-Vector Audit" />
  <img src="https://img.shields.io/badge/Mode-Read--Only-06B6D4?style=flat-square&labelColor=1e293b" alt="Read-Only Mode" />
  <img src="https://img.shields.io/badge/Workflow-Human--in--the--Loop-6366F1?style=flat-square&labelColor=1e293b" alt="Human-in-the-Loop Workflow" />
  <img src="https://img.shields.io/badge/Spec-SKILL.md%20Compatible-3B82F6?style=flat-square&labelColor=1e293b&logo=markdown&logoColor=white" alt="SKILL.md Compatible" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-F59E0B?style=flat-square&labelColor=1e293b" alt="MIT License" /></a>
</p>

<p align="center">
  <a href="#installation">Installation</a> •
  <a href="#workflow">Workflow</a> •
  <a href="#commands">Commands</a> •
  <a href="#the-7-audit-vectors">7 Audit Vectors</a> •
  <a href="examples/SECURITY_AUDIT_SAMPLE.md">Sample Report</a> •
  <a href="LICENSE">MIT License</a>
</p>

---

## The Problem

Asking an AI agent to *"audit this repo for security issues"* almost always produces noisy, superficial results:
- It guesses missing infrastructure context (database rules, external auth middlewares, private backend repos), flooding reports with false positives.
- It mixes code edits with security reviews, creating risky diffs and accidental secret exposure.
- It dumps unstructured prose instead of an actionable, prioritized remediation plan.

**AppSec Audit** solves this by enforcing a deterministic, **read-only**, **human-in-the-loop** AppSec workflow:
1. **Context first, audit second:** A mandatory stop after discovery surfaces missing files and clarifying questions before a single vulnerability is reported.
2. **Zero accidental leakage:** Source code is never modified, no Git commits are made, and `SECURITY_AUDIT_*.md` is automatically appended to `.gitignore`.
3. **From report to backlog in one command:** Findings are converted into atomic, dependency-ordered tasks in `TASKS.md`, ready to execute cleanly in focused coding sessions.

---

## Workflow

```mermaid
flowchart LR
    A["/security-audit<br/>Phase 1: Discovery & Gaps"] -->|Mandatory Human-in-the-Loop Stop| B{"User supplies context<br/>or confirms to proceed"}
    B --> C["Phase 2: 7-Vector Deep Audit<br/>(Read-Only + Dependency Audit)"]
    C --> D["SECURITY_AUDIT_YYYY-MM-DD.md<br/>+ .gitignore Guard"]
    D --> E["/security-tasks<br/>Prioritized Remediation Planner"]
    E --> F["TASKS.md<br/>Atomic SEC-XX Backlog"]
```

---

## Commands

| Slash Command | Role | Read / Write Scope | Output |
| :--- | :--- | :--- | :--- |
| **`/security-audit`** | Application Security (AppSec) Engineer | Read-only on all source code. Phase 2 writes **only** the audit report and `.gitignore` entry. | `SECURITY_AUDIT_YYYY-MM-DD.md` + Go-Live Verdict (`APROBADO` / `APROBADO CON OBSERVACIONES` / `BLOQUEADO`) |
| **`/security-tasks`** | Tech Lead / Remediation Planner | Read-only on source code and audit report. Writes **only** `TASKS.md` (preserving existing sections). | Atomic `SEC-01`, `SEC-02`, ... tasks under `## [PENDING]` with acceptance criteria |

> **Note:** Reports and remediation tasks are generated in Spanish by default (easily customizable in `SKILL.md`).

> **Preview the output:** Check out [examples/SECURITY_AUDIT_SAMPLE.md](examples/SECURITY_AUDIT_SAMPLE.md) for a complete sample report generated against a fictional SaaS application (`acme-saas-app`).

---

## The 7 Audit Vectors

Every `/security-audit` run evaluates real, exploitable risks across seven standardized vectors:

| # | Vector | What Gets Checked |
| :-: | :--- | :--- |
| **1** | **Secrets & Git History** | Hardcoded private API keys/tokens (especially in client bundles) and `.env` or credentials tracked in Git history. |
| **2** | **Auth & Access Control (IDOR / Rules / RLS)** | Session validation and resource ownership checks on every endpoint, Cloud Function, server action, and DB query. |
| **3** | **Mass Assignment** | Unfiltered request payloads allowing injection of privileged fields (`role`, `plan`, `isAdmin`, `credits`, `userId`, `status`). |
| **4** | **Input Validation** | Unvalidated `req.body`, `req.query`, or route parameters exposing SSRF, XSS, SQL/NoSQL injection, or HTML injection. |
| **5** | **Cost & Abuse Protection** | Missing rate limiting, payload size caps, App Check, or server-side quotas on public or expensive endpoints (AI APIs, emails, heavy jobs). |
| **6** | **Production Exposure** | Permissive CORS (`*`), unprotected debug/admin routes, logs leaking tokens/PII, and `catch` blocks exposing stack traces. |
| **7** | **Production Dependencies** | Stack-native read-only dependency audit (e.g., `npm audit --omit=dev`), reporting **High** and **Critical** vulnerabilities only. |

Clean vectors are summarized as `[OK]` in a final status table, followed by a **Manual Cloud Infrastructure Checklist** (backups, billing/AI spend alerts, WAF/App Check, API key restrictions, and security headers).

---

## Installation

### Option 1: Antigravity (Global — All Repositories)

Clone this repository directly into your global Antigravity plugins directory:

```bash
git clone https://github.com/faacu/appsec-audit-plugin.git ~/.gemini/config/plugins/appsec-audit
```

On Windows (PowerShell):

```powershell
git clone https://github.com/faacu/appsec-audit-plugin.git "$env:USERPROFILE\.gemini\config\plugins\appsec-audit"
```

The plugin loads automatically—no restart required. Open any repository and run `/security-audit`.

### Option 2: Antigravity (Workspace — Team Shared)

Copy or submodule the plugin folder into your repository's `.agents/plugins/` directory so every teammate gets the same audit standard out of the box:

```text
your-repo/
└── .agents/
    └── plugins/
        └── appsec-audit/
```

### Compatibility with Other `SKILL.md`-Based Agents

The core workflows live in standard, self-contained `SKILL.md` files with YAML frontmatter:
- `skills/security-audit/SKILL.md`
- `skills/security-tasks/SKILL.md`

They can be imported directly into any agent ecosystem that supports the `SKILL.md` convention (such as **Claude Code**, **Cursor**, **Gemini CLI**, or **Codex**) by copying the `skills/` folders into your agent's skill directory.

---

## Repository Structure

```text
appsec-audit/
├── plugin.json                        # Antigravity plugin manifest
├── assets/
│   └── logo.png                       # Plugin icon
├── skills/
│   ├── security-audit/
│   │   └── SKILL.md                   # /security-audit workflow definition
│   └── security-tasks/
│       └── SKILL.md                   # /security-tasks workflow definition
├── examples/
│   └── SECURITY_AUDIT_SAMPLE.md       # Sample audit report (fictional app)
├── .gitignore
├── LICENSE
└── README.md
```

---

## License

Released under the [MIT License](LICENSE).
