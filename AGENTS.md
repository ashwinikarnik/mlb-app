# AGENTS

Repository guidance for coding agents.

## Safety Scope

- Treat both filesystem and git operations as potentially destructive.
- Do not run destructive actions unless explicitly requested by the user.

## Default Security Guardrails

- Never commit secrets, tokens, API keys, credentials, or private certificates.
- Do not hardcode sensitive values; use environment variables and documented config.
- Redact sensitive values from logs, examples, screenshots, and error output.
- Avoid introducing new external network calls unless required and explicitly approved.
- Prefer pinned or well-defined dependency versions; avoid unnecessary new dependencies.
- Validate and sanitize external input (query params, form input, headers, file content).
- Use least-privilege access for integrations and service accounts.
- Do not weaken authentication, authorization, CORS, CSRF, or session protections.
- Keep security defaults enabled (HTTPS assumptions, secure cookies, safe headers).
- Report discovered vulnerabilities or exposed secrets immediately with remediation steps.
- Run relevant checks before handoff (build/tests and available security/lint checks).

## Git Repo Guardrails

- Never use destructive git commands (`git reset --hard`, `git clean -fd`, force-push) unless explicitly requested.
- Do not revert or overwrite changes you did not make unless the user asks.
- Keep commits focused and scoped to the task; avoid unrelated file churn.
- Review `git status` before and after changes to confirm intended modifications.
- Use clear commit messages that state what changed and why.
- Do not amend existing commits unless explicitly requested.
- Prefer working on task-specific branches; keep shared branches clean.
- Confirm current branch and remote before push operations.
- Do not push when the user asked only for local changes.

## Branching Policy

- Default branch prefix for agent-created branches: `codex/<branch-name>`.
- If repository maintainers require a different naming convention, follow the repo convention and note the override in PR/summary text.
- Branch from `develop` for feature work unless instructed otherwise.
- Branch from `staging` for urgent fix work only when explicitly requested.
- Create a new branch before starting any new work.

## PR Readiness Checklist

- Relevant build passes (minimum: project build command).
- Tests added or updated when behavior changed, or a clear note explaining why not.
- Diff reviewed for unintended changes.
- No secrets or sensitive data introduced.
- Summary includes assumptions, risks, and follow-up items.
