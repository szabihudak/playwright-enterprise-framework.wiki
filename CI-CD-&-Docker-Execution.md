# CI/CD & Docker Execution

This page explains how the **Playwright Enterprise Framework** uses Docker and GitHub Actions to provide reproducible test execution while keeping execution responsibilities explicit.

The central design principle is:

> **Build the execution environment once, configure it at runtime, and let Playwright own test scope.**

Docker provides the runtime environment. Playwright projects determine what executes. GitHub Actions orchestrates the workflow and preserves diagnostic evidence.

---

## Execution Model

The framework separates three responsibilities:

```text
Docker
→ provides the reproducible execution environment

Playwright
→ determines test execution scope

GitHub Actions
→ orchestrates quality gates, image distribution, test execution, and artifacts
```

These responsibilities are intentionally not collapsed into one layer.

For example, separate Playwright projects do not require separate Docker images.

---

## Reproducible Docker Image

The test image is based on the official Playwright runtime matching the framework's installed Playwright version:

```text
mcr.microsoft.com/playwright:v1.62.1-noble
```

The image provides the browser binaries and operating-system dependencies required for Playwright execution.

Project dependencies are installed through:

```bash
npm ci
```

using the committed package manifest and lockfile.

The Dockerfile copies dependency metadata before the remaining repository source:

```text
package.json + package-lock.json
        ↓
      npm ci
        ↓
remaining repository source
```

This creates a dependency layer that can remain reusable when source code changes without dependency metadata changing.

---

## One Image, Multiple Execution Scopes

The framework intentionally uses a single reusable test image.

```mermaid
flowchart TD
    A[Playwright Test Image]

    A --> B[API Project]
    A --> C[Chromium]
    A --> D[Firefox]
    A --> E[WebKit]
```

Docker does not need to know the internal responsibility of each test project.

Project selection remains a Playwright concern:

```text
--project=api
--project=chromium
--project=firefox
--project=webkit
```

Creating separate Docker images for these projects would duplicate execution infrastructure without providing a demonstrated architectural benefit.

---

## Build Once, Configure at Runtime

The Docker image is independent from the selected test target.

The framework follows:

```text
build once
    ↓
reusable image
    ↓
configure at runtime
```

The target environment is supplied through:

```text
TEST_ENV
```

rather than baked into the Docker image.

Conceptually:

```text
Docker image
→ HOW the framework executes

TEST_ENV
→ WHERE the tests execute against
```

This distinction allows the same image to remain reusable across supported target environments.

---

## Ephemeral Test Containers

A Docker image is a reusable execution definition.

A container is a runtime instance of that image.

```text
Dockerfile
    ↓
docker build
    ↓
image
    ↓
docker run
    ↓
container
    ↓
Playwright process
    ↓
exit code
```

Test containers are intentionally ephemeral.

The framework executes them with:

```text
--rm
```

so that the container can be removed after Playwright finishes.

The Playwright process exit code is returned to the calling environment, allowing local execution or CI to determine whether the test run succeeded.

---

## Artifact Persistence Boundary

Because the container filesystem is ephemeral, diagnostic evidence that must survive execution cannot rely on container storage.

For local Docker execution:

```text
container
/app/playwright-report
/app/test-results
        ↓
bind mounts
        ↓
host filesystem
playwright-report/
test-results/
```

This creates an explicit boundary between disposable execution and durable test evidence.

GitHub Actions uses a different persistence mechanism:

```text
Docker container
      ↓
runner bind mount
      ↓
GitHub Actions artifact upload
```

The persistence mechanism differs, but the architectural rule remains the same:

> **Diagnostic outputs that must survive execution cross an explicit persistence boundary.**

---

## CI Pipeline

The current GitHub Actions workflow follows this dependency model:

```mermaid
flowchart TD
    A[Code Change]

    A --> B[Quality]

    B --> C[Prettier Check]
    B --> D[TypeScript Typecheck]

    B --> E[Build Image]

    E --> F[docker save]
    F --> G[Temporary Workflow Artifact]

    G --> H[API Job]
    G --> I[UI Matrix]

    H --> J[API Project]

    I --> K[Chromium]
    I --> L[Firefox]
    I --> M[WebKit]

    J --> N[Reports / Diagnostics]
    K --> N
    L --> N
    M --> N
```

The dependency chain is:

```text
quality
    ↓
build-image
    ↓
    ├── api
    └── ui matrix
```

The API and UI jobs depend on the reusable image but do not depend on one another.

This allows them to execute independently after the image becomes available.

---

## Quality Gate

The workflow begins with a dedicated quality job.

It performs:

```text
npm ci
   ↓
Prettier check
   ↓
TypeScript typecheck
```

The Docker image is built only after this job succeeds.

This prevents CI from spending image-build and browser-execution resources on code that already fails basic repository quality checks.

The quality job uses the npm package cache for downloaded package data while retaining `npm ci` as the deterministic dependency installation boundary.

Caching therefore improves efficiency without replacing reproducible installation.

---

## Build Image Once

After the quality gate succeeds, CI builds the Playwright test image once.

```text
docker build
    ↓
image tagged with commit SHA
    ↓
docker save
    ↓
temporary GitHub Actions artifact
```

The image tag is derived from:

```text
github.sha
```

which ties the execution image to the commit being tested.

The saved image is then transferred to downstream GitHub-hosted runners.

---

## Image Reuse Across Jobs

GitHub-hosted jobs execute on independent runners, so the locally built Docker image does not automatically exist in downstream jobs.

The workflow therefore uses:

```text
build-image job
    ↓
docker save
    ↓
GitHub Actions artifact
    ↓
downstream runner
    ↓
docker load
    ↓
docker run
```

Both API and UI execution consume this same image.

The framework therefore avoids:

```text
API job
→ rebuild image

Chromium job
→ rebuild image

Firefox job
→ rebuild image

WebKit job
→ rebuild image
```

and instead uses:

```text
build once
    ↓
reuse across execution responsibilities
```

---

## API Execution

API tests are browser-independent.

CI executes them once using:

```text
--project=api
```

This avoids multiplying HTTP-level coverage across Chromium, Firefox, and WebKit when browser-engine behavior is not part of the test responsibility.

---

## UI Browser Matrix

Browser-dependent UI tests execute through a GitHub Actions matrix:

```text
Chromium
Firefox
WebKit
```

Each matrix entry executes the corresponding Playwright project from the same Docker image.

The matrix uses:

```text
fail-fast: false
```

This is intentional.

If Chromium fails:

```text
Chromium → failed
Firefox  → continues
WebKit   → continues
```

The goal is to preserve the complete cross-browser diagnostic signal rather than cancelling remaining browser jobs after the first browser-specific failure.

---

## Runtime Environment

CI explicitly supplies:

```text
TEST_ENV=hosted
```

This keeps two concepts separate:

```text
CI execution context
→ GitHub Actions

Test target environment
→ TEST_ENV=hosted
```

The workflow does not rely on an implicit framework default to select its test target.

A future change to the framework's default environment therefore should not silently redirect CI execution.

---

## Failure Diagnostics

Playwright outputs are persisted outside the test container and uploaded as GitHub Actions artifacts.

Current report naming follows execution responsibility:

```text
playwright-report-api

playwright-report-chromium
playwright-report-firefox
playwright-report-webkit
```

Failure diagnostics similarly use responsibility-specific names:

```text
test-results-api

test-results-chromium
test-results-firefox
test-results-webkit
```

HTML reports are uploaded regardless of test outcome.

Failure diagnostics are uploaded when execution fails.

This provides useful evidence while avoiding unnecessary diagnostic storage for successful runs.

---

## CI Hardening

The pipeline includes several explicit operational controls.

### Concurrency

Newer executions cancel obsolete in-progress executions for the same logical change.

This prevents unnecessary CI consumption while keeping unrelated pull requests independent.

### Timeouts

Jobs use explicit timeout ceilings:

```text
quality
→ 5 minutes

build-image
→ 15 minutes

api
→ 10 minutes

ui matrix job
→ 10 minutes per browser
```

These are safety boundaries against stuck execution rather than expected test durations.

### Permissions

The workflow uses:

```yaml
permissions:
  contents: read
```

The test pipeline therefore does not request repository write access that it does not require.

---

## Why Not Docker Compose?

Docker Compose is intentionally not part of the current framework.

The test architecture currently requires one containerized Playwright execution environment and does not own additional services that need coordinated lifecycle management.

Introducing Compose without a real multi-container requirement would add configuration without solving an existing problem.

If the framework later owns dependencies such as:

```text
test runner
+
database
+
mock service
+
application service
```

then Compose could provide meaningful orchestration value.

Until such a requirement exists, plain Docker remains the smaller and clearer solution.

---

## Why Not a Container Registry Yet?

The current CI transfers the built image through a temporary GitHub Actions artifact.

For the current project size and workflow ownership, this keeps the architecture relatively simple.

A registry such as GHCR would become more valuable if:

- multiple workflows consumed the same image;
- cross-workflow or cross-run image reuse became important;
- image transfer became a significant CI cost;
- the image became a deployment or downstream artifact;
- multi-platform image distribution became necessary.

The framework therefore avoids introducing registry lifecycle, permissions, retention, and publishing concerns before they provide demonstrated value.

---

## Engineering Trade-Off

The current image-transfer model is:

```text
docker build
→ docker save
→ artifact upload
→ artifact download
→ docker load
```

This is simple and explicit, but it has a cost.

As the Docker image grows, transferring the complete image between runners may become increasingly expensive.

The current decision therefore optimizes for:

```text
simplicity
+
clear ownership
+
single-build consistency
```

rather than maximum image-distribution efficiency.

That decision should be revisited if image transfer becomes a measurable CI bottleneck.

---

## Implementation References

The execution model can be reviewed directly in:

- [`Dockerfile`](../blob/main/Dockerfile)
- [`.dockerignore`](../blob/main/.dockerignore)
- [`playwright.config.ts`](../blob/main/playwright.config.ts)
- [`.github/workflows/playwright.yml`](../blob/main/.github/workflows/playwright.yml)
- [`docs/ARCHITECTURE.md`](../blob/main/docs/ARCHITECTURE.md)

---

## Execution Architecture Summary

The current model can be summarized as:

```text
quality first
     ↓
build image once
     ↓
reuse image
     ↓
configure at runtime
     ↓
separate API and browser responsibility
     ↓
ephemeral execution
     ↓
persist useful diagnostics
```

The objective is not Dockerization for its own sake.

The objective is a test execution model that is **reproducible, explicit, diagnosable, and no more complex than the current engineering requirements justify**.