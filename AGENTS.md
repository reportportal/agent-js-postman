# AGENTS.md

`@reportportal/newman-reporter-agent-js-postman`: a **Newman (Postman CLI) reporter** that subscribes to Newman's run emitter and reports to ReportPortal via `@reportportal/client-javascript`. Plain CommonJS JS (no build); Node >= 16; Jest for its own tests.

See `DEV_GUIDE.md` for event flow, item tree, and code patterns.

## Commands

| Task       | Command                                                                                |
| ---------- | -------------------------------------------------------------------------------------- |
| Install    | `npm install`                                                                          |
| Lint       | `npm run lint` (ESLint + Prettier over the repo); fix with `npm run format`            |
| Test       | `npm test`; one file `npx jest __tests__/reporter.spec.js`; one test `-t "<name>"`     |
| Coverage   | `npm run test:coverage` (global 80% threshold: branches, functions, lines, statements) |
| Code graph | `npm run codegraph` (sync), `-- --force` (rebuild)                                     |

CI (`.github/workflows/CI-pipeline.yml`, Node 24): `npm install` → lint → test:coverage.

## Rules & gotchas

**Event handlers**

- Subscribe in the `Reporter` constructor (`emitter.on('<event>', this.<handler>.bind(this))`).
- Never `await` a client call in a handler; chain `.promise.catch(errorHandler)` and let the client order requests by `tempId`.
- Handlers rethrow Newman's own `err` argument (existing pattern). Don't add new throws for client or reporter failures; log them.
- Pair every `startTestItem` with a `finishTestItem` under the right parent `tempId`.

**State & lifecycle**

- The launch starts **in the constructor** (`this.launchObj`); `onDone` finishes it.
- One collection run = one suite on `suitesInfoStack`; requests are tracked in `collectionMap` keyed by `cursor.ref`.
- Steps are not known from events up front: `onBeforeTest` parses the item's test script with the regexes in `lib/constants/patterns.js` (`pm.test("…")`, ``pm.test(`…`)``, `pm.test.skip`, `tests["…"]`) and queues them; each `assertion` event pops one and reports it.
- Steps left without an assertion (script error) are started and finished as INTERRUPTED in `finishAllSteps`.
- Console output is routed by its first argument: `console.log('launch' | 'suite' | 'test', message, level?)`. Launch and suite logs are buffered and flushed on the first request.

**Known traps**

- Status overrides come from variables, not an API: `rp.status` / `rp.testCaseId` via `pm.variables.set(...)` in scripts (step level), `status` / `testCaseId` in environment values (request level) or collection variables (suite level), `launchStatus` in collection variables.
- The regexes in `patterns.js` are strict about quoting and spacing; new syntax needs a new pattern and a test.
- With `iterationCount`, test names get a ` #<n>` suffix (`getTestName`).
- HTTP, retries, auth, proxy and config validation belong to `@reportportal/client-javascript`, not here.

## Public contract

Users depend on these. Ask before changing any, and update `README.md` in the same change.

- `lib/index.js` exports the Newman reporter factory `(emitter, options, collectionRunOptions) => new Reporter(...)`; users run `newman run … -r @reportportal/agent-js-postman`.
- Options come from CLI flags `--reporter-@reportportal/agent-js-postman-<kebab-case>`, which Newman maps to camelCase (no `RP_*` env vars here).
- The console routing (`'launch'` / `'suite'` / `'test'`) and the `rp.*` / `status` / `testCaseId` / `launchStatus` variable names.
- `package.json`: `name` (`newman-reporter-` prefix is how Newman finds it), `main: ./lib/index.js`, `files: ["/lib"]`, `engines.node >=16.x`, scripts.

## Tests

- Jest; specs match `__tests__/*.spec.js`. Every `lib/` change comes with a test.
- Reuse `__tests__/mocks/reportportal-client.mock.js` (`RPClient`, `getOptions`); `Reporter` takes the client class as its 4th constructor argument.
- Never hit a real ReportPortal.

## Code graph

When `codegraph` MCP tools are available (`.codegraph/`, gitignored), prefer `codegraph_explore` before reading or editing symbols and check dependents. If results don't match disk, resync with `npm run codegraph` (`-- --force` to rebuild).

## Boundaries

**Always**

- Run `npm run lint` and `npm test` before calling a change done.
- Update `README.md` when a user-facing option, variable, or default changes.

**Ask first**

- Any [public contract](#public-contract) change.
- Adding, removing, or upgrading a dependency (runtime deps must pass `npm audit`).
- Editing `CHANGELOG.md` ([keepachangelog](https://keepachangelog.com/en/1.1.0/); version and date headings are added at release time) or `VERSION` / `version_fragment`.

**Never**

- Read, print, or commit `.env*` files (ReportPortal credentials).
- Commit `coverage/`, `*.tgz`, or `.codegraph/` data.
- Put contributor notes in `README.md` (published to npm; use `DEV_GUIDE.md`), or run `npm publish`.
- Branch from or target `master`: `develop` is the working branch, `master` the release branch.
