# Playwright API Tests: Spring PetClinic REST

[![API Tests](https://github.com/yuriiyekovenko/playwright-api-tests/actions/workflows/playwright.yml/badge.svg?branch=main)](https://github.com/yuriiyekovenko/playwright-api-tests/actions/workflows/playwright.yml)
[![Test report](https://img.shields.io/badge/report-GitHub%20Pages-blue)](https://yuriiyekovenko.github.io/playwright-api-tests/)

An API test automation project in Playwright and TypeScript. It tests the
[Spring PetClinic REST](https://github.com/spring-petclinic/spring-petclinic-rest) service, which runs in Docker,
so no external system is needed.

**Latest HTML test report:** https://yuriiyekovenko.github.io/playwright-api-tests/ (published by CI on every push to `main`)

## Coverage

| Resource | Spec                                                 | Tests | Approach                                                        |
| -------- | ---------------------------------------------------- | ----- | --------------------------------------------------------------- |
| PetType  | [pet-types-api.spec.ts](tests/pet-types-api.spec.ts) | 13    | Hand-written; the first suite, used to build the framework      |
| Owners   | [owners-api.spec.ts](tests/owners-api.spec.ts)       | 36    | Design first ([owners.md](test-designs/owners.md)), AI-assisted |
| Pets     | [pets-api.spec.ts](tests/pets-api.spec.ts)           | 25    | Design first ([pets.md](test-designs/pets.md)), AI-assisted     |

The 74 tests (parametrised cases counted one by one) cover CRUD happy paths,
validation and negative cases, schema and contract checks, and authentication (401 for missing or wrong credentials).

## Test design first

Starting with Owners, every resource gets a written test design before any test code. The design is based on the OpenAPI spec and then checked
against the running service:

- every expectation has a source: **[DOC]** (OpenAPI), **[OBS]** (observed behaviour) or **[PREC]** (an earlier decision)
- if the service contradicts the spec, the scenario follows the spec and the gap is logged as a suspected defect.
  Assertions are not loosened to match the service.
- open questions are recorded and settled by a person before implementation
- scenario IDs (`OWN-C-01`, `PET-A-01`, …) appear in the test titles, so every test can be traced back to the design

**Known API defects** stay visible and do not hide regressions. For example, the service returns 500 instead of 400
for an invalid id, and a 404 response has an empty body instead of a `ProblemDetail`. These tests assert the documented
behaviour and are marked `test.fail()` only while the exact known defect is observed, with a reference to the defect.
If the API behaves differently in any other way, the test fails normally. Once the defect is fixed, the expected failure
no longer applies and the test passes.

## AI-assisted workflow

The work is done with [Claude Code](https://claude.com/claude-code), with a person reviewing at each stage. Three
subagents with separate roles are defined in [.claude/agents/](.claude/agents/):

1. **api-test-designer**: reads the OpenAPI spec, probes the service and writes a test design. It does not write code.
2. **api-test-developer**: implements the reviewed scenarios and follows the framework's conventions.
3. **api-test-reviewer**: reviews the implementation independently against the design, the spec and the conventions.
   It has read-only tools.

The project rules for agents are in [CLAUDE.md](CLAUDE.md). Designs are reviewed before implementation. Assertions are
never weakened to make a test pass. API defects are kept separate from test defects. Tests only create and delete their
own data and never touch seeded data.

## Framework

- **Typed API client layer** ([clients/](clients/)): one facade with a sub-client per resource. Each operation has two
  levels: `*Raw` returns the untouched `APIResponse` for negative tests, and the plain method asserts the expected status
  and returns typed data.
- **Custom fixtures** ([fixtures/fixtures.ts](fixtures/fixtures.ts)): tests get a ready-to-use `client`.
- **Automatic cleanup** ([utils/cleanup-registry.ts](utils/cleanup-registry.ts)): every successful create registers an
  undo action. At teardown the actions run newest first, so children are removed before parents. A failed cleanup fails
  the test. Tests contain no manual cleanup.
- **Test data factories** ([factories/](factories/)): built on faker, with unique names, because tests run fully in
  parallel against one shared service.
- **Environments**: chosen with `TEST_ENV`, and missing config makes the run fail at startup.
- **CI** ([.github/workflows/playwright.yml](.github/workflows/playwright.yml)): GitHub Actions runs PetClinic as a
  service container, publishes JUnit results as a check and deploys the HTML report to GitHub Pages.

## Setup

Create a `.env` file (see below) and install dependencies:

```bash
npm ci
```

Required variables:

```
API_BASE_URL=http://localhost:9966
API_ADMIN_USERNAME=admin
API_ADMIN_PASSWORD=admin
```

Set `TEST_ENV=<name>` to load `.env.<name>` instead of `.env`.

## Run locally

Docker must be available. Playwright starts the PetClinic container, or reuses one that is already running on port 9966.

```bash
npm test
```

## Other commands

```bash
npm run typecheck
npm run format:check
npm run test:ui
npm run test:report
```
