---
name: run-e2e-verification
description: >-
  Execute Playwright synthetic Supabase auth activity and collaboration user
  journey tests locally or trigger the production Kubernetes CronJob safely in
  e2e-tests. Use this skill when running end-to-end checks against nighutlabs.dev.
---

# Run E2E Verification (`e2e-tests`)

## When to use

Use this skill to verify `nighutlabs.dev` authentication or collaboration user
journeys via Playwright in `e2e-tests/`, or to trigger and inspect a manual run
of the `supabase-activity-playwright` Kubernetes CronJob.

## Pre-flight safety checks

1. **Check environment presence without reading secrets:**
   Confirm `.env` exists (e.g., `test -f .env`) without printing or reading its
   contents. Required variables (documented in `.env.example`) are `BASE_URL`,
   `E2E_AUTH_EMAIL`, and `E2E_AUTH_PASSWORD`.
2. **Ensure Playwright browsers are installed** if running on a fresh machine:
   `npx playwright install --with-deps chromium`
3. **Never inspect populated login form inputs** or dump auth credentials to
   logs, traces, screenshots, or chat.

## Local execution

Run from the `e2e-tests` repository root:

- **Synthetic Supabase auth check (headless):**
  `npm run test:supabase-activity`
- **Collaboration user journeys (headless, 1 worker):**
  `npm run test:collab-journeys`
- **All Playwright tests:**
  `npm test`
- **Visual/headed debugging (only when requested):**
  - `npm run test:watch-login`
  - `npm run test:watch-collab-journeys`
  - Adjust pacing with `PW_SLOWMO=<ms>`.

## Kubernetes CronJob execution (`production` namespace)

1. Confirm the active `kubectl` context points to the cluster hosting the
   `supabase-activity-playwright` CronJob in namespace `production` (managed in
   `fleet-infra/clusters/production/supabase-activity/`):

   ```sh
   kubectl config current-context
   kubectl -n production get cronjob supabase-activity-playwright
   ```

2. After owner confirmation, trigger a one-off job and stream sanitized logs:

   ```sh
   npm run k8s:trigger-supabase-activity
   npm run k8s:logs-latest-job
   ```

## Validation

- Confirm every test passes and that `collaboration-journeys.spec.ts` completed
  its cleanup steps (reverted any temporary project title edit and deleted any
  newly created test design).
- Report pass/fail counts, target `BASE_URL`, and any failing step names without
  exposing email/password values or trace secrets.
