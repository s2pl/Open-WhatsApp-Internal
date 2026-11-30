Review and improve the TypeScript backend in this repository:

https://github.com/s2pl/**OpenWA-Internal**

OpenWA-Internal is our copy of OpenWA, an open-source self-hosted WhatsApp API gateway (NestJS, TypeScript, Node 22) with a React dashboard, SDKs, a Helm chart and Docker deploys (`deploy/aws/`). The Followup and whatsApp-analytica services talk to it through its REST API and per-session webhooks.

## Goals

Improve structure, maintainability, reliability and response time while preserving existing behavior. **No change to the REST API, the webhook payloads or the session storage that our services depend on, and keep the code easy to sync with upstream OpenWA.**

## 1. Inspect before changing

- Read the README, `CONTRIBUTING.md`, `SECURITY.md`, `package.json`, `nest-cli.json`, `openapi.json`, `src/`, `dashboard/`, `deploy/aws/README.md`, `docker-compose*.yml` and `.github/workflows/`.
- Identify which parts we changed from upstream, and keep those changes small and documented.
- Establish a baseline before editing: run `npm run lint`, `npm test` and the build, and note memory use per WhatsApp session.
- Summarize findings, proposed changes and assumptions before broad changes. Never print secrets or environment values.

## 2. Restructure carefully

- Prefer keeping our changes in separate, clearly named modules so upstream updates still merge.
- Add clear typing and consistent error handling.
- Remove dead code and duplicates only when the behavior is understood.

## 3. Improve performance

- Look at memory per session, repeated browser work, unbounded queues and webhook retries.
- Measure before and after. Do not call anything optimized without evidence.

## 4. Reliability

- A webhook target being down must not block other sessions; retries must be bounded.

## 5. Tests and coverage

Create or improve:

- Unit tests for our changes.
- Integration tests for the REST API with a fake WhatsApp client.
- The existing smoke scripts for Docker and backups.

**Tests must never log in to a real WhatsApp account or send a real message.** Tests must be deterministic and safe for CI. Produce a coverage report and summarize what it covers and the gaps. Check that the tests catch real bugs by deliberately breaking the code and confirming a test fails. Never weaken or delete tests to make the suite pass.

## 6. Formatting, linting and logging

- Prettier and ESLint with the repo's own config.
- Keep the CI jobs green; fix actionable findings.
- Logs must not contain session keys, tokens, message contents or phone numbers.

## 7. Git hygiene

- Branch from `uat` and open the PR into `uat`. Upstream syncs come in as their own PRs. Never push to `uat` or `main` directly.
- Make the formatting-only change its own commit, before the functional commits. Add its SHA to `.git-blame-ignore-revs`. Merge with a **merge commit, not squash**, or the SHA no longer exists.
- Keep `.env.example` free of real keys. If you find secrets committed, report them for rotation instead of copying them anywhere.
- Check that CI is green before asking for a merge.

## 8. Documentation and delivery

- Update the README where behavior or commands changed.
- Keep changes focused and reviewable; avoid unrelated churn.
- Run the test suite, lint, format checks and coverage, and report the commands and results accurately.
- Finish with a concise summary: what changed, performance findings, coverage, risks, and follow-up work.

Do not deploy, push, or create a pull request unless I explicitly ask.
