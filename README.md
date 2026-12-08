# ECO-SYS Agentic Dev Orchestrator

> A local starter for Agentic Dev Orchestrator in AI-assisted developer workflows.

## What this repository is for

This repository is the ECO-SYS starting point for **Agentic Dev Orchestrator**. Its focus is planning a developer request as a small, reviewable set of steps before implementation. Use it to explore the problem area, add domain rules, and validate changes locally.

## What it can do today

The browser demo returns a fixed example plan. The exported `buildPlan(prompt)` validates a prompt and returns four deterministic steps; it does not call an AI model or generate source code.

## What you will find

- `src/core.js` — tested domain helpers for the developer workflow demo.
- `server.mjs` — a small Node.js HTTP server with a browser UI and JSON endpoints.
- `public/` — the local interface and its styles.
- `test/core.test.js` — unit and HTTP tests.
- `docs/` — architecture and development notes.
- `.github/workflows/ci.yml` — install, lint, build, and test checks.

## What solution you get

A repeatable starting point for planning AI-assisted engineering work, with tests around prompt validation and the HTTP demo.

The local app exposes `GET /api/health` for readiness and `GET /api/demo` for the deterministic example. The browser button runs that same example.

## Run it

Requirements: Node.js 22+ and npm 10+.

```sh
npm ci
npm run dev
```

Open [http://127.0.0.1:4173](http://127.0.0.1:4173).

Run the checks before changing or sharing the starter:

```sh
npm run lint
npm run build
npm test
```

## Next steps

Add a model/provider adapter only when needed, keep generated changes reviewable, and add tests for any new planning behavior.

## Scope

This is a functional starter, not a production-ready platform. It uses no external services, credentials, database, or hardware. Add integrations only with explicit configuration, tests, and operational documentation.
