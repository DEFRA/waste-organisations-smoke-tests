# Constraints of waste-organisations-smoke-tests

Rules that exist only in this repo, and its accepted deviations from the shared and stack rules of the [Manage Account AI toolkit](https://github.com/DEFRA/waste-manage-account-ai-toolkit). [AGENTS.md](../AGENTS.md) sends an AI coding tool here before it changes code, tests, a workflow, the Dockerfile or the local stack. Where a line here disagrees with a toolkit rule, this file wins.

## What does not apply

- This repository is the test suite for a deployed service. It has no user interface and no production code, so the DEFRA criteria about screens, the GOV.UK Design System, browsers, WCAG, server frameworks and session state do not apply here.
- There are no unit tests and no coverage figure to hold: the code is the checks, and a check is proven by running it ("Verified" below). Do not add tests of the tests to produce a coverage figure.
- The suite serves no requests, stores no data and has no application logger, so the toolkit's rules about input validation, authentication handlers, structured application logs and log levels apply to `waste-organisations`, not here. "What the suite writes" below replaces them.

## What a smoke check is

- A smoke check confirms that a deployed `waste-organisations` is up and serving something to the caller it is meant to serve. It does not test functionality, payloads, validation or the content of a document; that is the job of the tests in the `waste-organisations` repository.
- A check goes to the public API host of the environment, through the API gateway, as a consumer does. The internal service host bypasses the gateway and would hide a gateway fault.
- The same image runs in every environment. The host is derived from `ENVIRONMENT`, or taken in full from `SERVICE_BASE_URL` when that is set (README, "Target host"). Never hard-code an environment's URL in a spec file.
- The suite runs against every CDP environment, production included. A check only reads: it never creates, changes or deletes data in a deployed environment.

### Defining a check

Every check is defined in its spec, and listed in the README table "What the suite checks", by the four parts below. Change the README table in the same pull request as the check.

| Part            | Rule                                                                                                                                 |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Request         | The method and the path, including the query string.                                                                                 |
| Credentials     | What is sent. "None" means no `Authorization` header, no API key and no cookie. Any credential is named by its environment variable. |
| Expected        | The one status that passes.                                                                                                          |
| Failure         | Everything else: a `3xx` (redirects are not followed), any other status, a network error, and a timeout of 30 seconds.               |
| Failure message | Names the URL requested and the status received, or the network error, so the report alone says what broke and where.                |

- One test case per URL, so the report shows which one failed. Do not fold several URLs into one test or stop at the first failure.
- The test title states the request and the expected result, for example `GET /openapi/v1.json returns 200 without credentials`.
- With neither `ENVIRONMENT` nor `SERVICE_BASE_URL` set, the suite fails before it sends any request, with an error that names both variables.
- Each test is independent and passes in any order. A check never depends on data another check or another run created.

### Acceptance criteria

- An acceptance criterion is a check against a deployed environment: a request, the credentials, and the result that passes, plus the criteria for running it (which environments, from the CDP Portal, exit code `0`).
- Negative cases are the conditions that must fail the suite. "The v2 document returns `200` to an anonymous caller" implies "a `401` from the gateway fails the test", "a redirect to a login page fails the test" and "an unreachable host fails the test and names the URL". See each one fail before calling the check done.
- An environment where a check is expected to fail is recorded in the spec with the reason, never handled by skipping the test or by a condition in the code.
- Stories that change what the suite checks are tried against a real CDP environment after merge, not only against a local service. A check that cannot run in an environment, or a fault class the suite cannot see, is written in the spec's Notes.

## Verified

A change is verified by what the repository really runs, in this order:

1. **The format check and the lint** pass. The pre-commit hook and the `Run Pull Request Checks` job run exactly these two. They prove style and nothing about behaviour.
2. **The suite run**: for a change to a check, `.mocharc.json`, `package.json` or `entrypoint.sh`, the suite is run against a running `waste-organisations` and every test passes: a service named by `SERVICE_BASE_URL`, or the Compose stack (the Repo profile's gate, "Local commands" below). The `Run Journey Tests` job runs the suite against that stack for every pull request. The stack has no API gateway, so a pass against it is not a pass through the gateway.
3. **The failing run**: a new or changed check is run where its condition does not hold, and the suite fails with a message that names the URL.
4. **The CDP Portal run**: the image is built on merge to `main`, so the run from the CDP Portal against a real environment happens after merge. It is the only run that goes through the API gateway. The pull request's "How to test" says what that run still has to confirm, and the story is not done until it has.

Do not describe a change as verified by a step that was not run. If no running `waste-organisations` was available, say that the suite was not run. Never weaken, delete or skip a check or an assertion to make a run pass; a failing check is reporting something about the environment, so understand it first.

## Code

- The runner is Mocha (`describe` and `it`, the BDD interface, as globals that are not imported), configured in `.mocharc.json` and reporting to Allure through `allure-mocha`. `.mocharc.json` is the one runner configuration and `npm test` the one command that uses it, locally, in the pull request check and on CDP.
- Spec files live under `test/specs/`, one file per area of the service being checked. `.mocharc.json` picks them up with one glob, `test/specs/**/*.js`; do not narrow it.
- A check is a plain HTTP request with Node's built-in `fetch` (`redirect: 'manual'` and an `AbortSignal.timeout`) and `node:assert/strict`, with the message passed explicitly. Catch a rejected `fetch` and rethrow with the URL in the message and the original error as `cause`. Build the URL from the base URL and the path in one place and use that value for both the request and the message. Do not add an HTTP client or an assertion library.
- A list of similar checks is generated from one list of values, so adding a case is a one-line change and every case gets its own `it`. A check that needs one request is one request: do not build a framework around it.
- Module-level code in a spec file only reads configuration and fails fast when it is missing. Requests happen inside `it`. No fixed sleeps (`setTimeout`); a request carries its own timeout. A request's own timeout is shorter than the Mocha timeout, so a slow service fails with a message that names the URL.
- The suite has no browser tooling. Spec 0001 removed the WebdriverIO runner that came with the template; a check that could only be made in a browser needs a spec that brings the tooling back.
- `console` calls are lint errors (`no-console`). What a check has to say goes in its test title and its assertion message; do not add a logging library.
- **Accepted deviation:** the stack rule lints with neostandard. This repo keeps the ESLint flat configuration of the CDP journey test suite template, without its WebdriverIO plugin (`eslint.config.js`: the ESLint recommended rules, the Node and Mocha globals, and Prettier), for consistency with the other CDP test suites.

## Dependencies

- A package the suite needs to run on CDP is a `dependency`; lint and format tooling is a `devDependency`.
- The Node version is the one in `.nvmrc`, and the `FROM` line of the `Dockerfile` carries the same version: change them together.
- `.npmrc` sets `ignore-scripts=true`, so `npm ci` does not set up the Git hooks: run `npm run setup:husky` once per clone.

## Security, configuration and logging

- This repository is public. A check that needs credentials reads them from environment variables supplied to the suite as CDP secrets; its spec names the variables, never the values.
- A check sends exactly the credentials its spec states, and requests go only to the host built from `ENVIRONMENT` or given in `SERVICE_BASE_URL`. Never take a target URL from a response.
- The values in `docker/config/` are development-only placeholders for the local Compose stack. Never put a real credential there or in `compose.yml`, and never reuse those values anywhere else.

### What the suite writes

The suite's output is the console of the CDP run and the Allure report, which `bin/publish-tests.sh` publishes to S3. Treat both as readable by anyone with access to the CDP Portal.

- A failure message names the URL requested and the status received, or the network error. It never includes a request header, a credential, a token or a response body.
- A URL that would carry a credential or personal data in its path or query string is not written to a message as it is; a check must not need one.
- Test titles, test data and report attachments carry no personal data and no secrets. Test data is synthetic.

## Continuous integration

- `.github/workflows/check-pull-request.yml` is the pull request check. Its `Run Pull Request Checks` job runs the format check and the lint. Its `Run Journey Tests` job calls `.github/workflows/journey-tests.yml`, which starts the latest published `waste-organisations` image with `compose.yml` and runs the suite against it. GitHub runners cannot reach the CDP environments.
- `.github/workflows/publish.yml` builds and publishes the test suite image on every merge to `main` through Defra's `cdp-build-action`. The CDP Portal runs that image.
- `journey-tests.yml`, `run-journey-tests/action.yml`, `compose.yml` and `bin/start-stack.sh` began as the CDP journey test suite template's files and now start `waste-organisations` with MongoDB and Postgres, the schema applied by Liquibase from the service's changelog.
- The pre-commit hook and the `Run Pull Request Checks` job run the same two commands; a command added to one is added to the other in the same change. The suite steps of the gate run in the `Run Journey Tests` job, not in the hook.
- `main` is protected by a repository ruleset: one approving review, dismissed when new commits are pushed; the `Run Pull Request Checks` status check on a branch that is up to date with `main`; resolved review threads; signed commits; no force pushes or deletion.
- **Accepted deviation:** the DEFRA standard asks for a version number in the source code; here CDP owns the version of the image it builds, and `package.json` carries no release version.

### The CDP Portal contract

The CDP Portal decides whether a run passed from what the container does, as the README describes under "Requirements of CDP Environment Tests". These must keep working through any change:

- `entrypoint.sh` exits `0` when the suite passes and non-zero when it fails or when the report cannot be published.
- The `test` script in `package.json` writes the `FAILED` file when Mocha exits with a failure; `entrypoint.sh` reads it.
- The `allure-mocha` reporter, set in `.mocharc.json`, writes `allure-results/`. The Allure report is generated from it and published to S3 by `bin/publish-tests.sh`.
- Outbound requests on CDP go through the platform proxy. Node's `fetch` honours it only when `NODE_USE_ENV_PROXY=1` is set on the command that runs the tests, not on a command that precedes it.

A change that touches any of these is verified by a run from the CDP Portal after merge, and its pull request says so.

## Containers and the local stack

- The image is not a service. The CDP Portal starts a container, `entrypoint.sh` runs the suite, publishes the report and exits with the result. It listens on no port and has no health check.
- Everything that differs between runs comes from environment variables CDP sets (the environment, the proxy, the report location). The image carries what a run needs: the npm dependencies, a Java runtime for the Allure report and the AWS CLI for publishing it.

### Accepted deviations (recorded 12 November 2026)

This repo keeps the `Dockerfile` of the [CDP journey test suite template](https://github.com/DEFRA/cdp-node-journey-test-suite-template) unchanged (the two files were identical on 12 November 2026), because CDP builds and runs every test suite from that layout:

- **The base image is the official `node` slim image** from Docker Hub, pinned by exact version tag, not `defradigital/node`.
- **The container runs as root.** The `Dockerfile` sets `USER root` to install the Java runtime and the AWS CLI and does not switch back. The container is short-lived and serves no traffic. Running it as a non-root user is a change to raise with CDP, because report publishing and the platform's run status would need verifying.
- **It is a single-stage build that copies the whole repository and runs `npm install`**, where the DEFRA guidance asks for multi-stage builds and `npm ci`. The suite is the source, so there is no build output to separate from it.

Record any further deviation here with the date and the reason, and revisit these when the CDP template changes.

### The local stack (`compose.yml`)

- `compose.yml`, `docker/config/` and `bin/start-stack.sh` start the published `defradigital/waste-organisations` image (`latest`, or the tag in `WASTE_ORGANISATIONS`), MongoDB, and Postgres with the service's schema applied by Liquibase. `npm run stack:up` first fetches the service's changelog into `.waste-organisations/`; the README ("Running on GitHub") gives the variables that choose the image tag and the changelog.
- The stack publishes the service on host port 8080 and nothing else. Stop whatever else holds that port rather than changing it.
- The service image is always pulled (`pull_policy: always`), so a stale local copy of a tag is never tested.
- Always stop the stack with `npm run stack:down` after a run, also when the suite fails.

## Git and pull requests

- This repo is public, `DEFRA/waste-organisations-smoke-tests`. Older branches use `feature/<ticket-id>-...`; new branches use the toolkit's form.
- A new or changed smoke check is a `test` commit with a scope that names the area, for example `test(smoke): ...`.
- "How to test" names the `waste-organisations` the suite was run against and its base URL, the command, the expected result for each check, the conditions that must fail the suite and how each was seen to fail, and what only a run from the CDP Portal can confirm.
- The pull request checklist also asks for the suite run, each new or changed check seen to fail, and the README table updated.

## Specs

- Specs record the check definitions above. The `Status` row of a spec's metadata table says whether its story is still in progress.
- A runner or tooling change and new checks are different behaviours: they go in different slices of the spec's Work breakdown.

## Local commands

Run these from the repository root, with the Node version in `.nvmrc` (`nvm use`) and dependencies installed as the pull request check does (`npm ci`). Fix what the format check and the lint report with `npm run format` and `npm run lint:fix`, never by hand.

Run the suite against a running `waste-organisations`, where `<url>` is its base URL, for example `http://localhost:8080`:

```bash
SERVICE_BASE_URL=<url> npm test
```

The command exits `0` when every test passes and `1` when one fails. It is the same command `entrypoint.sh` runs on CDP. It writes `allure-results/`; `npm run report` builds the Allure report from them and needs a Java runtime.
