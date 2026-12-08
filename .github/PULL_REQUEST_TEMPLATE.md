<!-- Title: <ticket-id>: Short summary (imperative, capitalised, 50 characters, no trailing period). No prefix when the work has no Jira story. See rules/shared/git-workflow.md in the AI toolkit (https://github.com/DEFRA/waste-manage-account-ai-toolkit). -->

## Why

<!-- Why this change is needed and briefly what it does. Not a copy of the story. -->

Jira: <!-- the ticket id, or "none" with the reason when the work has no Jira story -->
Spec: <!-- specs/NNNN-<ticket-id>-slug.md, or "none" -->
Size: <!-- N non-generated changed lines (added plus removed, without `package-lock.json`), against the guide of about 800. See "Keep the PR small" in the AI toolkit's rules/shared/git-workflow.md for the command; or: over the guide, accepted in the spec: <reason> -->

## What changed

- <!-- One bullet per change in what the suite checks or how it runs, not per file -->

## How to test

<!-- Everything QA or another developer needs to verify this change without reading the code.
     Required for any change to a check, the runner, the image or configuration. For a docs-only
     or tooling PR, replace this section with "No behaviour change: <reason>". -->

**Environment:** <!-- The waste-organisations the suite was run against: a local instance and its base URL, the Compose stack (`npm run stack:up`), and/or the CDP environment -->
**Command:** <!-- For example `SERVICE_BASE_URL=<url> npm test`, or `npm run stack:up` then `npm run test:github` -->
**Preconditions:** <!-- Any credential the check needs, named by its environment variable; data or configuration needed -->

### Steps

1. <!-- Run the command. Expected: which tests pass, by title, and exit code 0 -->
2. <!-- Negative case: a condition that must fail the suite (for example the service stopped, a path that returns 401, a redirect) and how to produce it. Expected: which test fails and the message, naming the URL and the status -->

### Automated tests

- <!-- The spec files under test/specs/ and the spec's acceptance criteria covering this change -->

### Not covered

- <!-- What only a run from the CDP Portal after merge can confirm (reachability through the API gateway and the platform proxy, the report in the portal, an environment where the check is expected to fail) -->

## Checklist

- [ ] Size counted and given on the `Size:` line above (about 800 non-generated changed lines is a guide, not a limit)
- [ ] Full gate run locally: `npm run format:check`, `npm run lint`, then `npm run stack:up`, `npm run test:github` and `npm run stack:down`
- [ ] Tests added or updated; each new or changed check was seen to fail, with a message that names the URL
- [ ] No PII or secrets in code, messages, test data or the spec
- [ ] README or spec updated where behaviour or setup changed, including the README table "What the suite checks"
- [ ] New dependencies pinned to exact versions, with the reason for choosing them in the description
- [ ] Suite run against a running `waste-organisations` and every test passed, or this PR changes no check, runner, image or configuration
