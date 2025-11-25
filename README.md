# sBTCForge-Quest


This repository contains the Clarinet contract sources, devnet settings, and test suite to develop and validate the contract.

## What’s in this repo

- `contracts/` — Clarinet contract sources. The main contract: `sBTCForge-Quest.clar`.
- `tests/` — TypeScript tests (Vitest + Clarinet integration). See `sBTCForge-Quest.test.ts`.
- `settings/` — Devnet settings (e.g. `Devnet.toml`).
- `Clarinet.toml` — Clarinet project configuration.
- `package.json`, `tsconfig.json`, `vitest.config.js` — JS/TS tooling and test configuration.

## Contract

Contract: `sBTCForge-Quest.clar` (located in `contracts/`).

Brief: (Add or update this section with a one-paragraph summary of what the contract does — e.g., mint/burn logic, quest mechanics or sBTC forging functionality.)


## Quick setup

Requirements
- Node.js (recommended v16+)
- npm (bundled with Node)
- Clarinet (for local Stacks contract testing). Follow Clarinet installation instructions if you don't have it.

Install dependencies:

```bash
npm install
```

If you plan to run Clarinet locally, ensure `clarinet` is available on your PATH. Many projects install Clarinet globally or use a system package. See Clarinet docs for platform-specific steps.

## Run checks and tests

Run Clarinet contract checks (checks the contracts compile & run checks defined by Clarinet):

```bash
clarinet check
```

Run the TypeScript test suite (uses Vitest + Clarinet):

```bash
npm test
```

There are also VS Code tasks configured in the workspace. The following tasks exist (see `.vscode/tasks.json` if present or the workspace tasks view):

- `check contracts` — runs `clarinet check` (task label: "check contracts").
- `npm test` — runs the `test` npm script.

## Running tests locally

- Start with `npm install`.
- Ensure Clarinet is installed on your machine.
- Run the tests with `npm test` which will invoke the test runner configured in `package.json`.

If a test spawns a devnet instance or relies on a settings file, the `settings/Devnet.toml` is used by Clarinet. Adjust that file if you need custom peers/accounts/configs.

## File layout

- `contracts/` — contains `sBTCForge-Quest.clar`.
- `tests/` — contains `sBTCForge-Quest.test.ts` (TS tests against the contract). Update tests here.
- `settings/Devnet.toml` — Clarinet devnet configuration.
- `Clarinet.toml` — Clarinet project config.
- `package.json` — scripts and dev dependencies.

## Contributing

- Fork or branch.
- Add tests for any contract logic you change.
- Keep Clarinet and tests passing locally before opening a PR.

## Troubleshooting

- If Clarinet commands fail, check Clarinet installation and that `clarinet` is on the PATH.
- If TypeScript tests fail to compile, run `npm run build` (if available) or check `tsconfig.json`.
- If tests rely on accounts or private keys, ensure `settings/Devnet.toml` contains the expected accounts.

## Notes for maintainers

- Where appropriate, document public contract functions and their intended behaviors in `contracts/sBTCForge-Quest.clar` as comments.
- Add extra tests in `tests/` for edge cases and failure modes.

## Try it

Copy-paste these commands to quickly run checks & tests:

```bash
npm install
clarinet check
npm test
```

## License

Add a license header or LICENSE file as appropriate for this project.

---
