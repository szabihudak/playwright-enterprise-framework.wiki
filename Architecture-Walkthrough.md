# Architecture Walkthrough

This page explains the architectural reasoning behind the **Playwright Enterprise Framework** and provides a guided walkthrough of how responsibilities are separated across the automation system.

The goal of the architecture is not to maximize abstraction. It is to keep test behavior, reusable automation logic, execution infrastructure, and runtime concerns explicit as the framework grows.

## Architectural Principles

The framework is built around several core principles:

- tests describe observable behavior rather than infrastructure;
- each framework layer has a clear responsibility;
- reusable setup and lifecycle belong in fixtures;
- API interaction belongs in domain-specific clients;
- provider contracts are validated at runtime;
- Page Objects and Component Objects encapsulate UI interaction;
- assertions normally remain in specs;
- API and browser execution have different execution responsibilities;
- execution environments remain reproducible and configurable;
- abstractions are introduced only when demonstrated reuse or architectural value exists.

A recurring design rule is:

> **Extend an existing responsibility before creating a new abstraction.**

This helps prevent framework complexity from growing faster than the testing problem itself.

---

## High-Level Architecture

```mermaid
flowchart TD
    SPEC[Test Specs]

    SPEC --> API[API Testing Flow]
    SPEC --> UI[UI Testing Flow]

    API --> FIXTURE1[Fixtures]
    FIXTURE1 --> FACTORY[Factories]
    FACTORY --> CLIENT[Domain API Clients]
    CLIENT --> SCHEMA[TypeBox Schemas]
    SCHEMA --> AJV[AJV Runtime Validation]

    UI --> FIXTURE2[Fixtures]
    FIXTURE2 --> PO[Page / Component Objects]
    PO --> PAGE[Playwright Page]
    PAGE --> APP[Application UI]
```

The API and UI paths share framework concepts where appropriate, but they do not force unrelated responsibilities into a common abstraction.

---

## API Testing Flow

A typical API scenario follows this responsibility chain:

```text
Spec
  ↓
Fixture
  ↓
Factory
  ↓
Domain API Client
  ↓
TypeBox Schema
  ↓
HTTP assertion
  ↓
Runtime schema validation
  ↓
Business assertions
```

Each layer answers a different question.

### Specs

Specs describe the scenario and expected behavior.

They own:

- HTTP expectations;
- business assertions;
- scenario-specific intent.

They should not contain repeated request construction or reusable infrastructure.

### Fixtures

Fixtures compose reusable dependencies and manage setup, state, and lifecycle.

Examples include:

- creating API clients;
- generating users;
- registering users;
- authenticating users;
- preparing reusable prerequisites.

Fixtures represent meaningful dependency composition rather than simply hiding individual lines of code.

### Factories

Factories answer:

> **What test data does this scenario require?**

They generate valid data by default while allowing scenario-specific overrides.

Factories remain independent from HTTP and UI execution.

### Domain API Clients

API clients own domain-specific HTTP interaction.

They are responsible for:

- constructing requests;
- applying authentication;
- sending HTTP requests;
- exposing focused setup helpers where repeated behavior demonstrates value.

The framework intentionally avoids introducing a generic `BaseApiClient` without demonstrated cross-domain duplication.

### Runtime Contracts

Provider API contracts use **TypeBox** as the schema source of truth.

```text
TypeBox Schema
       │
       ├── Static<typeof schema>
       │       ↓
       │   compile-time TypeScript type
       │
       └── AJV
               ↓
          runtime validation
```

This distinction matters because TypeScript types disappear at runtime.

External API data is therefore validated before it is trusted as typed provider data.

---

## UI Testing Flow

A typical UI scenario follows:

```text
Spec
  ↓
Fixture
  ↓
Page Object / Component Object
  ↓
Playwright Page
  ↓
Application UI
```

### Page Objects

Page Objects encapsulate page-level UI structure and interaction.

They own:

- page-level locators;
- meaningful user actions;
- locator queries needed by tests.

Assertions normally remain in the spec so that the test continues to express observable behavior.

### Component Objects

Component Objects represent reusable UI regions that are smaller than a complete page.

Locator scope follows the real DOM structure.

For example, a component may own child locators within its root while portal-rendered UI elements may legitimately remain page-scoped.

The framework favors accurate DOM ownership over artificial structural uniformity.

---

## API-Driven UI Setup

API and UI automation are not treated as completely isolated systems.

They can be composed when API setup provides a faster or more reliable prerequisite for the browser scenario.

```text
API setup
   ↓
required application state
   ↓
authenticated browser context
   ↓
UI behavior under test
```

This prevents UI tests from repeatedly navigating through setup flows that are not themselves the behavior being validated.

Authentication follows the same principle.

The framework distinguishes between API authentication and browser authentication rather than treating them as interchangeable mechanisms.

---

## Execution Responsibility

One of the central architecture decisions is that Playwright projects represent **execution responsibility**, not simply browser configurations.

```text
api
→ tests/api/**
→ browser-independent
→ executed once

chromium
→ UI / smoke coverage
→ Chromium

firefox
→ UI / smoke coverage
→ Firefox

webkit
→ UI / smoke coverage
→ WebKit
```

API tests validate HTTP behavior and therefore do not need to be repeated for each browser engine.

UI tests validate browser-visible behavior, so cross-browser execution provides meaningful additional coverage.

This gives the framework:

```text
API
→ execute once

UI
→ execute across supported browsers
```

rather than:

```text
entire suite
×
every browser
```

The result is clearer execution ownership and less redundant CI work.

---

## Docker Execution Boundary

Docker provides the reproducible execution environment.

It does **not** decide which Playwright project should run.

```text
Docker
→ execution environment

Playwright project
→ execution scope
```

The framework uses one reusable test image.

```text
one Docker image
        ↓
runtime command
        ├── api
        ├── chromium
        ├── firefox
        └── webkit
```

Separate images are not created simply because separate Playwright projects exist.

### Build Once, Configure at Runtime

The image is independent from the selected test target.

```text
docker build
     ↓
reusable image
     ↓
docker run
     ↓
TEST_ENV
     ↓
selected test environment
```

This means changing the supported test target does not require rebuilding the test image.

### Ephemeral Execution

Test containers are disposable runtime instances.

```text
image
  ↓
docker run --rm
  ↓
Playwright process
  ↓
exit code
  ↓
container removed
```

Generated evidence that must survive execution crosses an explicit persistence boundary.

For local Docker execution this is handled through bind mounts.

---

## CI Execution Architecture

The GitHub Actions pipeline builds on the same execution model.

```mermaid
flowchart TD
    A[Code Change]

    A --> B[Quality]

    B --> C[Prettier]
    B --> D[TypeScript Typecheck]

    B --> E[Build Docker Image]

    E --> F[Save Image]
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

The important architectural property is:

> **The Playwright image is built once per workflow execution and reused by the API and browser jobs.**

The CI pipeline therefore does not independently rebuild the execution environment for every test responsibility.

After the image has been built:

```text
build-image
     ↓
     ├── API execution
     │
     └── UI browser matrix
          ├── Chromium
          ├── Firefox
          └── WebKit
```

API and UI execution can proceed independently after the shared image is available.

---

## Failure Diagnostics

Execution architecture also owns the boundary between ephemeral execution and durable test evidence.

The framework preserves:

- Playwright HTML reports;
- test results and failure diagnostics;
- browser-specific CI artifacts.

Reports are uploaded even when execution succeeds or fails, while failure diagnostics are retained when test execution fails.

Artifact names identify the execution responsibility, for example:

```text
playwright-report-api
playwright-report-chromium
playwright-report-firefox
playwright-report-webkit
```

This makes failures easier to investigate without mixing evidence from independent CI jobs.

---

## Complexity Control

An important framework rule is that architecture should solve demonstrated problems rather than predict every possible future requirement.

Examples of this approach include:

- no generic `BaseApiClient` without demonstrated need;
- no separate Docker image per Playwright project;
- no abstraction merely to hide a single line of setup;
- no duplicate provider interfaces when schemas already define the contract;
- no new capability simply for technology-list coverage.

The framework therefore aims for:

```text
real requirement
      ↓
responsibility
      ↓
appropriate layer
      ↓
smallest useful abstraction
```

rather than:

```text
possible future requirement
      ↓
preemptive abstraction
      ↓
framework complexity
```

---

## Where to Inspect the Implementation

The architectural decisions described here can be reviewed directly in the repository:

- [`src/api/`](../tree/main/src/api) — domain API clients, contracts, and related API infrastructure
- [`src/fixtures/`](../tree/main/src/fixtures) — dependency composition and reusable setup
- [`src/data/`](../tree/main/src/data) — test data generation
- [`src/pages/`](../tree/main/src/pages) — Page Objects
- [`src/components/`](../tree/main/src/components) — Component Objects
- [`src/mocks/`](../tree/main/src/mocks) — controlled network behavior
- [`tests/api/`](../tree/main/tests/api) — API behavior
- [`tests/ui/`](../tree/main/tests/ui) — browser behavior
- [`playwright.config.ts`](../blob/main/playwright.config.ts) — Playwright execution projects
- [`Dockerfile`](../blob/main/Dockerfile) — reusable execution image
- [`.github/workflows/playwright.yml`](../blob/main/.github/workflows/playwright.yml) — CI execution ownership
- [`docs/ARCHITECTURE.md`](../blob/main/docs/ARCHITECTURE.md) — complete architecture specification

---

## Architecture Review Summary

The framework architecture is built around four boundaries:

**Test responsibility**

Tests express observable behavior.

**Framework responsibility**

Fixtures, factories, API clients, schemas, Page Objects, Component Objects, and mocks own reusable automation concerns.

**Execution responsibility**

Playwright projects determine which tests execute and where browser coverage is meaningful.

**Infrastructure responsibility**

Docker and GitHub Actions provide reproducible execution, orchestration, persistence, and diagnostic boundaries.

Keeping these responsibilities explicit allows the framework to grow without turning every new testing requirement into another global abstraction.