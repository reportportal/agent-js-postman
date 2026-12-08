
## [5.3.2] - 2026-12-08
### Security
- Updated versions of vulnerable packages (axios - [CVE-2026-101898](https://www.cve.org/CVERecord?id=CVE-2026-101898), [CVE-2026-101899](https://www.cve.org/CVERecord?id=CVE-2026-101899), [CVE-2026-101900](https://www.cve.org/CVERecord?id=CVE-2026-101900), [CVE-2026-101901](https://www.cve.org/CVERecord?id=CVE-2026-101901), [CVE-2026-101902](https://www.cve.org/CVERecord?id=CVE-2026-101902), [CVE-2026-101903](https://www.cve.org/CVERecord?id=CVE-2026-101903), [CVE-2026-101904](https://www.cve.org/CVERecord?id=CVE-2026-101904), [CVE-2026-101905](https://www.cve.org/CVERecord?id=CVE-2026-101905), [CVE-2026-101906](https://www.cve.org/CVERecord?id=CVE-2026-101906), [CVE-2026-101907](https://www.cve.org/CVERecord?id=CVE-2026-101907), [CVE-2026-101908](https://www.cve.org/CVERecord?id=CVE-2026-101908), [CVE-2026-101909](https://www.cve.org/CVERecord?id=CVE-2026-101909), follow-redirects - [CVE-2026-111755](https://www.cve.org/CVERecord?id=CVE-2026-111755), [CVE-2026-111756](https://www.cve.org/CVERecord?id=CVE-2026-111756), [CVE-2026-116689](https://www.cve.org/CVERecord?id=CVE-2026-116689)).
### Changed
- `@reportportal/client-javascript` bumped to version `5.6.1`.

## [5.3.1] - 2026-10-16
### Fixed
- Subsequent test reporting for a single line exec script.
### Changed
- `lodash` bumped to version `4.18.1`, addresses [#142](https://github.com/reportportal/agent-js-postman/issues/142).
- Google Analytics payload. `newman` version tracked.

## [5.3.0] - 2026-09-15
### Changed
- **Breaking change** Drop support of Node.js 14. The version [5.2.1](https://github.com/reportportal/agent-js-postman/releases/tag/v5.2.1) is the latest that supports it. The minimum supported Node.js version is now 16.0.0.
- `@reportportal/client-javascript` bumped to version `5.6.0`.

## [5.2.1] - 2026-02-05
### Added
- Custom log level support via third parameter in `console.log()` - supports predefined or custom string levels. See [Logging](https://github.com/reportportal/agent-js-postman#logging).
### Fixed
- [#66](https://github.com/reportportal/agent-js-postman/issues/66) Postman `pm.test.skip` is 'passed' not 'skipped' in ReportPortal.
- [#114](https://github.com/reportportal/agent-js-postman/issues/114) RP shows tests as Passed even when several assertions failed.
### Changed
- `@reportportal/client-javascript` bumped to version `5.5.10`.

## [5.2.0] - 2025-10-21
### Added
- OAuth 2.0 Password Grant authentication, check [Authentication Options](https://github.com/reportportal/agent-js-cypress?tab=readme-ov-file#authentication-options) for more details.
- Allow configuring the HTTP retry strategy via `restClientConfig.retry` and tune the [default policy](https://github.com/reportportal/client-javascript?tab=readme-ov-file#retry-configuration).
- New `launchUuidPrintOutput` types introduced: 'FILE', 'ENVIRONMENT'.
### Changed
- **Breaking change** Drop support of Node.js 12. The version [5.1.1](https://github.com/reportportal/agent-js-postman/releases/tag/v5.1.1) is the latest that supports it.
- `@reportportal/client-javascript` bumped to version `5.4.3`.
### Security
- Updated versions of vulnerable packages (axios, brace-expansion, form-data).

## [5.1.1] - 2024-07-16
### Added
- Logging link to the launch on its finish now available by default.
### Changed
- `@reportportal/client-javascript` bumped to version `5.1.4`. `launchUuidPrint` and `launchUuidPrintOutput` configuration options introduced.
### Security
- Updated versions of vulnerable packages (braces).
### Deprecated
- Node.js 12 usage. This minor version is the latest that supports Node.js 12.

## [5.1.0] - 2024-01-24
### Changed
- **Breaking change** Drop support of Node.js 10. The version [5.0.7](https://github.com/reportportal/agent-js-postman/releases/tag/v5.0.7) is the latest that supports it.
- `@reportportal/client-javascript` bumped to version `5.1.1`.

## [5.0.7] - 2024-01-19
### Deprecated
- Node.js 10 usage. This minor version is the latest that supports Node.js 10.
### Security
- Updated versions of vulnerable packages (@babel/traverse, follow-redirects).

## [5.0.6] - 2023-10-05
## Changed
- `@reportportal/client-javascript` bumped to version `5.0.14`.

## [5.0.5] - 2023-08-28
### Fixed
- [#60](https://github.com/reportportal/agent-js-postman/issues/60) Template strings eg. backticks are not supported
### Changed
- `token` configuration option was renamed to `apiKey` to maintain common convention.
- `@reportportal/client-javascript` bumped to version `5.0.13`.

## [5.0.4] - 2023-06-05
### Fixed
- [#95](https://github.com/reportportal/agent-js-postman/issues/95) Issue with package installation.
### Changed
- `@reportportal/client-javascript` bumped to version `5.0.11`.

## [5.0.3] - 2023-05-30
### Fixed
- [#82](https://github.com/reportportal/agent-js-postman/issues/82) Fix checks of a failure array.
- Security vulnerabilities
### Changed
- Package size reduced
- Actualized dependencies
### Added
- The ability to mark skipped tests as not to be investigated using the `skippedIssue` flag

## [5.0.2] - 2021-06-23
### Updated
- `@reportportal/client-javascript` version to the latest

### Added
- `restClientConfig` configuration property support (more details in [client-javascript](https://github.com/reportportal/client-javascript))

## [5.0.1] - 2021-05-18
### Fixed
- [#53](https://github.com/reportportal/agent-js-postman/issues/43) Fix working with CLI.
- [#31](https://github.com/reportportal/agent-js-postman/issues/31) Fix reporting attributes for launch with CLI.
- [#8](https://github.com/reportportal/agent-js-postman/issues/8) Fix error "Cannot read property 'requestError' of undefined".

## [5.0.0] - 2021-03-08
### Changed
- The architecture of the agent-js-postman's reporting

### Added
- Full compatibility with ReportPortal version 5.* (see [reportportal releases](https://github.com/reportportal/reportportal/releases))

### Deprecated
- Previous packages [newman-reporter-reportportal](https://www.npmjs.com/package/newman-reporter-reportportal) and [@reportportal/newman-reporter-reportportal](https://www.npmjs.com/package/@reportportal/newman-reporter-reportportal) will no longer supported by reportportal.io
