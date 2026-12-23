# Agent instructions

## Repository overview

`e2e-tests` contains Playwright end-to-end tests used both for local verification and scheduled synthetic Supabase auth activity against `nighutlabs.dev`.

- `tests/supabase-activity.spec.ts`: Deterministic `/login` authentication activity check.
- `tests/collaboration-journeys.spec.ts`: Live app user journeys (project list, title edit + revert, save existing/new designs + cleanup).
- `tests/helpers/auth.ts`: Shared login helper reading `BASE_URL`, `E2E_AUTH_EMAIL`, and `E2E_AUTH_PASSWORD` from `.env` / environment.

## Commands and verification

- Use the repo skill `run-e2e-verification` (`.agents/skills/run-e2e-verification/SKILL.md`) for full local or Kubernetes CronJob execution procedures.
- Local headless: `npm run test:supabase-activity`, `npm run test:collab-journeys`, or `npm test`.
- Local headed (slow motion): `npm run test:watch-login`, `npm run test:watch-collab-journeys`.
- Kubernetes CronJob (`fleet-infra` `production` namespace): `npm run k8s:trigger-supabase-activity`, `npm run k8s:logs-latest-job`.

## Guardrails

- **Never read, print, or inspect `.env` or login form password values.** Confirm credentials exist without displaying values.
- Keep synthetic journeys idempotent: always revert title edits and delete test-created designs so live user state stays clean.
- Verify the active Kubernetes context / `--kubeconfig` before running `k8s:*` scripts.

<!-- portable-secret-safety:start -->
## Credential and diagnostic safety

- Never print credentials, environment dumps, Kubernetes Secret values, private
  keys, authentication headers, or credential-bearing URLs. Do not read them to
  visible tool output, logs, artifacts, screenshots, chat, or exception renderers.
- Keep secrets only in process memory or an approved secret store. Never put real
  secrets literally in arguments, commands, source, tests, shell history, URLs,
  temporary reports, or tracked files. Use private stdin or approved process-local
  retrieval; use synthetic, non-working canaries in tests.
- Never run `printenv`, `set -x`, or `kubectl get secret -o yaml/json` to visible
  output. Do not dump SDK responses, headers, request bodies, or raw exceptions.
  Catch expected errors at the retrieval/SDK/transport boundary and replace them
  with fixed sanitized diagnostics **before** a tool or exception can render them.
- Obtain approval before credential retrieval, even if it appears safely captured.
  Validate access, presence, identity, and expiration without displaying values.
  Avoid reading credential files through tools whose results are visible.
- Browser snapshots, accessibility trees, and DOM dumps can expose password-field
  values. Never inspect a populated login form. Wait for the owner's private login
  and confirm authentication with narrow, noncredential selectors, not a full-page
  snapshot, DOM dump, or populated form inspection.
- Verify exact plaintext **and base64** credential bytes are absent from tracked
  content and every outgoing commit. Use private process-to-process stdin, never
  literal credentials in command arguments. The approved `verify-exact` tool
  accepts the exact bytes on stdin and emits only a fixed pass/fail message.
- Do not bypass scanners/hooks/CI, use verification-disable switches, or add
  allowlists, inline suppressions, baselines, or exclusions to make findings pass.
  Fix findings; do not silently suppress legacy findings. Preserve existing
  security checks and hook chains.
- If accidental exposure occurs, stop the affected operation, disclose the event
  without repeating the value, and coordinate revocation/rotation and cleanup.
  Deleting a visible line does not revoke a credential or remove Git history.

These instructions and the local preToolUse heuristic are defense in depth, not
a guarantee. Hook discovery requires a trusted repository and a supported client.
Unsupported clients, arbitrary code, encoded commands, external integrations, and
tool results can still expose credentials. No output-redaction API is assumed.

### Activate blocking Git hooks on each machine

Git does not activate cloned client hooks automatically. After owner approval, install Python 3.9+, POSIX Git and Gitleaks 8.30.1, then run:

```sh
python3 .github/secret-guardrails/guardrails.py install --chain-existing --repo /absolute/path/to/this/repository
python3 .github/secret-guardrails/guardrails.py doctor --repo /absolute/path/to/this/repository
```

This changes the executing user's global Git hooks configuration and preserves existing supported hook chains. Windows Git-hook installation is unsupported; do not claim coverage there. Copilot repository hooks require folder trust and a supported client. CI independently scans outgoing commits with immutable trusted policy; never bypass it.
<!-- portable-secret-safety:end -->
