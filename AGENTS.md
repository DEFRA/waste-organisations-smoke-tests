# waste-organisations-smoke-tests

Post-deployment smoke tests for the `waste-organisations` API, run from the CDP (Core Delivery Platform) Portal as a test suite against the public API host of the selected environment. The repository is the test suite: it has no production code. Vanilla JavaScript on Node.js, as ES modules, with Mocha, Node's `fetch` and `node:assert/strict`. All work in this repo must follow the [DEFRA software development standards](https://github.com/DEFRA/software-development-standards).

## Repo profile

| Entry                 | Value                                                                                                                                                                                                                                                                                                                              |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Stack rule            | `javascript-nodejs`                                                                                                                                                                                                                                                                                                                |
| Gate commands         | `npm run format:check`<br>`npm run lint`<br>`npm run stack:up`<br>`npm run test:github`<br>`npm run stack:down`                                                                                                                                                                                                                    |
| Gate prerequisites    | Node version in `.nvmrc` active and dependencies installed with `npm ci`; Docker running; host port 8080 free                                                                                                                                                                                                                      |
| Test projects         | `test/specs/`: the smoke checks, run by Mocha against a running `waste-organisations` (the Compose stack in the gate, the selected environment on CDP)                                                                                                                                                                             |
| Specs folder          | `specs/`                                                                                                                                                                                                                                                                                                                           |
| Spec file naming      | `NNNN-<ticket-id>-slug.md`                                                                                                                                                                                                                                                                                                         |
| Frozen artefacts      | none                                                                                                                                                                                                                                                                                                                               |
| Pull request template | `.github/PULL_REQUEST_TEMPLATE.md`                                                                                                                                                                                                                                                                                                 |
| Review lenses         | `smoke-check`: each check defined by request, credentials, expected status and failure, as in "Defining a check" in [doc/constraints.md](doc/constraints.md); the README table "What the suite checks" updated with the check; the CDP Portal contract kept; what only a run from the CDP Portal can confirm said in "How to test" |

The gate runs in the order given. Always finish with `npm run stack:down`, also when a step fails. The Compose stack has no API gateway, so a green gate does not show that a check passes through the gateway ("Verified" in [doc/constraints.md](doc/constraints.md)).

## Constraints

Read [doc/constraints.md](doc/constraints.md) before changing code, tests, a workflow, the Dockerfile or the local stack. It holds the rules that exist only in this repo and its accepted deviations from a shared or stack rule. The ones that matter most:

- The suite runs against every CDP environment, production included. A check only reads: it never creates, changes or deletes data.
- A check goes to the public API host through the API gateway. The host comes from `ENVIRONMENT` or `SERVICE_BASE_URL`; never hard-code an environment's URL.
- A failure message names the URL requested and the status received, and never carries a credential, an `Authorization` header, a response body or personal data. Redirects are not followed: a `3xx` is a failure.
- Never weaken, delete or skip a check or an assertion to make a run pass. A new or changed check is also seen to fail.
- This repository is public. Never commit a credential, token or connection string; a check that needs one reads it from an environment variable supplied as a CDP secret.

## AI toolkit

This repo follows the Manage Account AI toolkit, `DEFRA/waste-manage-account-ai-toolkit`. The skills and the shared rules live there, not in this repo. Its `shared-instructions.md` applies to every task:

- **Claude Code:** the plugin loads it at the start of the session.
- **Codex:** read `~/.wma-ai-toolkit/shared-instructions.md` before any task.

If it is neither in your context nor at that path, or a toolkit skill is not available, stop and ask the developer to install the toolkit:

- **Claude Code:** run `claude plugin marketplace add DEFRA/waste-manage-account-ai-toolkit`, then `claude plugin install wma-ai-toolkit@waste-manage-account-ai-toolkit`, in a terminal, then start a new session.
- **Codex:** run `install.sh` from the [toolkit repo](https://github.com/DEFRA/waste-manage-account-ai-toolkit); run it again to update.
