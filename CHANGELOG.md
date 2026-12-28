# changelog

## 3.0.0 (TO BE RELEASED)

- reject unsupported script types and skipped classic `nomodule` scripts before insertion
- remove event listeners if setting `src` or appending the script throws
- narrow single-script TypeScript results for URL strings and known `removeScript` values
- **BREAKING CHANGE** reject non-string `url` values
- document pnpm-generated skill links in `.agents/skills`
- remove unused `__update`, `__update-interactive` and `__update-latest` scripts
- set `savePrefix: ''` so `pnpm add` and `pnpm update --latest` keep exact versions
- update deps
- switch to pnpm
- move tests from vitest to node:test and node:assert/strict
- remove vitest dev dependency
- fix script load errors to reject with an `Error` instance instead of the raw DOM event
- use node 26
- rename test files
- fix changelog typos
- **BREAKING CHANGE** load error message now includes the url (`Loading script error: <url>`), and the DOM event is available as `err.cause`
- **BREAKING CHANGE** empty string url is rejected (same as `{ url: '' }`)
- add `signal` option (`AbortSignal`) to cancel waiting or set a timeout with `AbortSignal.timeout(ms)`
- fix promise never settling when the script tag was removed by someone else before load/error (with `removeScript: true`)
- fix `simpleLoadScript(null)` rejecting with a `TypeError` instead of the config error
- remove event listeners after the script loads, fails or is aborted
- **BREAKING CHANGE** drop CommonJS build (`require`); ESM, UMD and IIFE builds remain. Jest in CommonJS mode needs `transformIgnorePatterns` to transform `simple-load-script`
- add `sideEffects: false`
- move Node requirement from `engines` to `devEngines.runtime` (browser library; Node version only matters for development)
- remove author url
- add `check-package` script and CI job (publint + attw)
- tests: use `assert.rejects` (some error tests passed even when nothing was thrown), add a shared `mockScriptLoad` helper, add tests for missing cases
- type check `src` without Node types (`tsconfig.src.json`)
- remove React-related rules from oxlint config
- README: fix `removeScript` and `url` docs, add install, return value, errors, array order, cancel/timeout and UMD sections
- README: fix CI badge alt text
- add husky and lint-staged (pre-commit: lint-staged, type check, tests)
- bump jsdom (31.0.1), oxfmt (0.78.0) and oxlint (1.93.0)
- bump lint-staged (17.6.1), oxfmt (0.79.0) and oxlint (1.94.0)
- format markdown files in `docs` with oxfmt; remove `[*.md]` override from `.editorconfig`
- bump pnpm (12.21.0)
- bump @types/node (26.6.11), lint-staged (17.6.3), oxfmt (0.81.0), oxlint (1.96.0) and pnpm (12.25.1)
- move `allowBuilds` to `permissions` in `pnpm-workspace.yaml`
- approve tsdown agent skills (linked into `.claude/skills`)
- bump @types/node (26.6.12), jsdom (31.1.0), lint-staged (17.7.0), oxfmt (0.82.0), oxlint (1.97.0), tsdown (0.23.10) and pnpm (12.29.0)
- bump actions/upload-artifact (v7.0.2), tomek-f/action-pnpm (v2.1.0) and zizmorcore/zizmor-action (v0.9.2)
- bump @arethetypeswrong/cli (0.18.6), jsdom (31.3.0), oxfmt (0.83.0), oxlint (1.98.0), typescript (7.1.2) and pnpm (12.30.1)
- pin exact versions for all devDependencies in `package.json`
- bump tomek-f/action-pnpm (v2.2.0)
- bump lint-staged (17.7.1), oxfmt (0.84.0), oxlint (1.99.0), tsdown (0.23.12) and pnpm (12.31.0)
- bump oxfmt (0.85.0), oxlint (1.100.0) and tsdown (0.23.13)

## 2.2.0

- update oxlint and add a config file
- add oxfmt
- remove prettier
- remove eslint configs
- format code
- fix oxlint issues

## 2.1.1

- update changelog

## 2.1.0

- add action status badge
- use oxlint instead of ESLint (leave config file)
- update deps

## 2.0.0

- **BREAKING CHANGE** exported files paths
- **BREAKING CHANGE** `jsonp` removed from Config
- **BREAKING CHANGE** `callBackName` removed from Config
- **BREAKING CHANGE** `removeScript` changes - script is not removed by default on an error
- **BREAKING CHANGE** `callBack` removed from Config - just run code after simpleLoadScript run (eg. `console.log` in examples)
- TS
- rollup
- deps
- tests
- readme

## 1.0.3

- update 2do
- update readme
- update dev deps

## 1.0.2

- added `insertInto` config option

## 1.0.1

- rename index.js
- readme
- changes in `all` method

## 1.0.0

- `dontRemoveCallBack` and `removeScript`
- readme
- removed ES6 version

## 0.0.0

- init version
