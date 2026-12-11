# Dev Guide

Internal notes for contributors. This content is intentionally kept out of
README.md, which is published to package registries.

## Architecture

### Event flow

| Newman event    | Handler           | ReportPortal effect                                                                            |
| --------------- | ----------------- | ---------------------------------------------------------------------------------------------- |
| (factory call)  | constructor       | create `RPClient`; `startLaunch` right away; subscribe to the emitter                          |
| `start`         | `onStart`         | `startTestItem(SUITE)` for the collection (description, codeRef, `testCaseId`, attributes)     |
| `beforeRequest` | `onBeforeRequest` | `startTestItem(TEST)` for the request; request log; flush buffered launch / suite / test logs  |
| `request`       | `onRequest`       | store response and error on the `collectionMap` entry                                          |
| `beforeTest`    | `onBeforeTest`    | parse test scripts into a queue of steps (`stepName`, `rp.testCaseId`, `rp.status`)            |
| `assertion`     | `finishStep`      | pop a step, `startTestItem(STEP)`, error log if failed, `finishTestItem` PASSED/FAILED/SKIPPED |
| `test`          | `finishAllSteps`  | start every step left in the queue and finish it INTERRUPTED with the script error             |
| `item`          | `finishTest`      | response log; `finishTestItem` for the request (FAILED on request error or a failed assertion) |
| `console`       | `onConsole`       | buffer or send logs by the first argument: `launch` / `suite` / `test`                         |
| `beforeDone`    | `onBeforeDone`    | `finishTestItem` for the collection suite (`status` collection variable)                       |
| `done`          | `onDone`          | `finishLaunch` (`launchStatus` collection variable, else from `run.failures`)                  |

### Item tree

```text
Launch  "launch name"                       started in the Reporter constructor
└─ Suite "Collection name"                  SUITE
   └─ Test "Request name #1"                TEST; " #n" only with iterationCount; request + response logs
      ├─ Step "Status code is 200"          STEP; one per pm.test / tests["…"] assertion
      └─ Step "Body has id"                 INTERRUPTED if the script failed before its assertion
```

### Patterns in the code

- **Script parsing.** `utils.getScriptExecLines` + `utils.getStepParameterByPatterns` read each `exec` line against `testPatterns`, `pmVariablesTestCaseIdPatterns` and `pmVariablesStatusPatterns`; results are grouped by `stepName` and reversed so `pop()` returns them in order.
- **Cursor keys.** `collectionMap` is keyed by `cursor.ref`, so every Newman event for one request finds the same entry.
- **Variables as config.** `utils.getCollectionVariablesByKey` reads `status`, `testCaseId` and `launchStatus` from collection variables or environment values; `utils.getAttributes` reads attributes from them.
- **Buffered logs.** `launchLogs` / `suiteLogs` are flushed once on the first request and set to `null`; `testLogs` are flushed on each request.
- **Files.** `lib/index.js` (factory), `lib/reporter.js` (all handlers, status aggregation), `lib/utils.js` (payloads, code refs, parameters, variables), `lib/constants/logLevels.js`, `lib/constants/patterns.js`.

### Where to look

| Symptom                                  | Look here first                                                    |
| ---------------------------------------- | ------------------------------------------------------------------ |
| CLI flag not recognized                  | Newman's kebab → camelCase mapping; option names in `README.md`    |
| Wrong status on items with several tests | `finishStep` / `finishAllSteps` / `finishTest`                     |
| A `pm.test` not reported as a step       | `testPatterns` in `lib/constants/patterns.js`                      |
| Request / response not attached          | `sendRequestLogs` / `sendResponseLogs`                             |
| Console output missing                   | `onConsole` routing and level, buffered `launchLogs` / `suiteLogs` |
| Steps INTERRUPTED with "Unknown error"   | `finishAllSteps`: a step had no matching assertion event           |

## Code knowledge graph

This repo carries a local **code knowledge graph** ([colbymchenry/codegraph](https://github.com/colbymchenry/codegraph))
that the ReportPortal AI agents (and your own tooling) use to resolve symbols and
references without scanning raw files.

```bash
npm run codegraph             # build it the first time, fast incremental sync after
npm run codegraph -- --force  # rebuild from scratch
```

The graph lives in `.codegraph/codegraph.db` — it is **gitignored and local to your
machine** (only `.codegraph/.gitignore` is committed). It is a pure derivative of the
source, so regenerate it any time. The engine is fetched on demand via `npx`, so there
is no added project dependency.
