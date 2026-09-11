# Playwright Enterprise Framework

Welcome to the engineering walkthrough for the **Playwright Enterprise Framework**.

This project is a production-oriented **Playwright + TypeScript test automation framework** built to demonstrate how maintainable automation can be designed as an engineering system rather than as a collection of test scripts.

The repository focuses on architecture, execution ownership, reproducibility, deterministic test setup, runtime contract validation, CI efficiency, and actionable failure diagnostics.

## Start Here

If you are reviewing this project as an engineer, hiring manager, or interviewer, the following areas provide the fastest overview of the framework.

| Area | What to Review |
| --- | --- |
| Framework Architecture | Separation between tests, fixtures, domain clients, page objects, schemas, and infrastructure |
| API Automation | Browser-independent API tests and domain-specific API clients |
| Contract Validation | TypeBox schemas with AJV runtime validation |
| UI Automation | Page Objects, Component Objects, fixtures, and network mocking |
| Authentication | Programmatic API and browser authentication |
| Test Data | Deterministic factories with scenario-specific overrides |
| Containerization | Reproducible Playwright execution through Docker |
| CI/CD | Quality gates, Docker image reuse, API execution, and cross-browser UI matrix |
| Diagnostics | Reports, traces, screenshots, video, and CI artifacts |
| Engineering Decisions | Architecture documentation, standards, and Architecture Decision Records |

## Architecture Overview

The framework separates test behavior from reusable automation infrastructure.

```mermaid
flowchart TD
    A[Playwright Test Suite]

    A --> B[API Testing]
    A --> C[UI Testing]

    B --> D[Domain API Clients]
    D --> E[TypeBox Schemas]
    E --> F[AJV Runtime Validation]

    C --> G[Page Objects / Component Objects]
    G --> H[Playwright Fixtures]
    H --> I[Programmatic Authentication]

    F --> J[Test Infrastructure]
    I --> J

    J --> K[Docker]
    J --> L[GitHub Actions]

    K --> M[Reproducible Runtime]

    L --> N[Quality Gates]
    L --> O[Single Image Build]

    O --> P[API Project]
    O --> Q[UI Browser Matrix]

    Q --> R[Chromium]
    Q --> S[Firefox]
    Q --> T[WebKit]
```

The architecture is intentionally designed around explicit responsibility boundaries rather than large shared abstractions.

## Engineering Principles

The framework favors:

- explicit ownership of test and infrastructure responsibilities;
- API-driven setup when browser interaction is not the behavior under test;
- runtime validation of external API contracts;
- deterministic and isolated test data;
- reusable but focused automation abstractions;
- reproducible local and CI execution;
- build-once, configure-at-runtime container execution;
- browser-independent API execution;
- cross-browser UI validation;
- actionable diagnostics when tests fail;
- documented architectural decisions and trade-offs.

Capabilities are introduced when they demonstrate a real testing or architectural requirement rather than simply to increase the technology list.

## Suggested Review Path

For a short technical review, I recommend exploring the project in this order:

**1. Repository README**

Start with the project overview, capability snapshot, and architecture diagram.

**2. Architecture Documentation**

Review [`docs/ARCHITECTURE.md`](../blob/main/docs/ARCHITECTURE.md) for the framework's responsibility boundaries and architectural rules.

**3. Testing Standards**

Review [`docs/TESTING_STANDARDS.md`](../blob/main/docs/TESTING_STANDARDS.md) for the conventions governing test implementation and maintainability.

**4. Framework Requirements**

Review [`docs/FRAMEWORK_REQUIREMENTS.md`](../blob/main/docs/FRAMEWORK_REQUIREMENTS.md) for the engineering requirements that drive the framework.

**5. Architecture Decision Records**

Explore [`docs/adr/`](../tree/main/docs/adr) for examples of documented technical decisions and trade-offs.

**6. CI Pipeline**

Review [`.github/workflows/playwright.yml`](../blob/main/.github/workflows/playwright.yml) to see how quality gates, Docker image construction, API execution, and cross-browser UI execution are owned by CI.

**7. Implementation**

Explore [`src/`](../tree/main/src) and [`tests/`](../tree/main/tests) to see how the architectural decisions are reflected in the implementation.

## Current Engineering Scope

The current framework foundation includes:

- Playwright + TypeScript automation;
- API and UI testing;
- runtime API contract validation;
- programmatic authentication;
- deterministic test data;
- Page Object and Component Object abstractions;
- network mocking;
- Chromium, Firefox, and WebKit execution;
- Dockerized test execution;
- GitHub Actions CI/CD;
- persistent reports and failure diagnostics;
- architecture and testing standards;
- Architecture Decision Records.

The framework is under active development. Additional Quality Engineering capabilities are introduced incrementally and are documented only after they become part of the working implementation.

## Project Repository

The complete source code and engineering documentation are available in the main repository:

[**Playwright Enterprise Framework →**](https://github.com/szabihudak/playwright-enterprise-framework)