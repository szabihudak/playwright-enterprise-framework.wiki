# Engineering Decisions

This page summarizes key engineering decisions behind the **Playwright Enterprise Framework**.

The framework is intentionally designed around explicit responsibilities and demonstrated requirements rather than maximizing the number of abstractions, tools, or infrastructure components.

The recurring decision model is:

```text
requirement
    ↓
responsibility
    ↓
simplest appropriate design
    ↓
validate through implementation
    ↓
introduce additional complexity only when justified
```

---

## 1. API Tests Execute Once

### Decision

Browser-independent API tests execute through a dedicated Playwright `api` project rather than being repeated across Chromium, Firefox, and WebKit.

### Why

API tests validate HTTP behavior rather than browser-engine behavior.

Running the same API coverage once per browser would increase execution cost without increasing meaningful coverage.

```text
API tests
→ execute once

UI tests
→ Chromium
→ Firefox
→ WebKit
```

### Trade-Off

The suite has different execution scopes rather than one uniform browser matrix.

This additional configuration is justified because it makes execution ownership explicit and avoids redundant work.

---

## 2. Runtime API Validation

### Decision

Provider API contracts use TypeBox schemas together with AJV runtime validation.

### Why

TypeScript provides compile-time safety but cannot prove that an external HTTP response actually matches the expected contract at runtime.

```text
external response
      ↓
runtime validation
      ↓
trusted contract data
```

TypeBox provides the contract definition while also supporting TypeScript type derivation.

AJV validates the actual runtime payload.

### Trade-Off

Schema validation adds implementation and maintenance cost.

That cost is accepted because external provider data represents a runtime trust boundary.

---

## 3. Domain-Specific API Clients Instead of a Generic Base Client

### Decision

The framework does not currently introduce a generic `BaseApiClient`.

### Why

Domain API clients already provide focused ownership of request construction, authentication, and HTTP interaction.

A shared base abstraction without demonstrated duplication would create a framework contract before the required common behavior is known.

The preferred evolution path is:

```text
real duplication
      ↓
identify stable common responsibility
      ↓
extract abstraction
```

rather than:

```text
possible future duplication
      ↓
create generic abstraction early
```

### Trade-Off

Some small HTTP patterns may initially exist in more than one place.

This is preferred over prematurely coupling unrelated domain clients to an abstraction that may later prove incorrect.

---

## 4. Programmatic Setup Over UI Setup

### Decision

API-driven or programmatic setup is preferred when browser interaction is not the behavior under test.

### Why

UI setup introduces additional execution time and additional failure points.

For example:

```text
API setup
   ↓
required state
   ↓
browser scenario
```

is preferable to repeatedly reproducing unrelated prerequisite flows through the browser.

### Trade-Off

The framework must maintain clear boundaries between API state and browser state.

This is particularly important for authentication because API authentication and browser authentication use different mechanisms.

---

## 5. Assertions Remain in Tests

### Decision

Page Objects, Component Objects, API clients, factories, and general infrastructure do not normally own test assertions.

### Why

Tests should remain the primary location where observable behavior and expected outcomes are expressed.

Infrastructure answers questions such as:

```text
How do I interact with this page?

How do I send this request?

How do I create this data?
```

The spec answers:

```text
What behavior am I verifying?
```

### Trade-Off

Specs may contain more assertion code than frameworks that hide validation inside Page Objects or helper layers.

This is intentional because test intent remains visible.

Infrastructure-boundary validation, such as runtime provider contract validation, remains an exception where the validation belongs to the boundary itself.

---

## 6. Deterministic Test Data

### Decision

Factories generate valid test data by default and allow explicit scenario-specific overrides.

### Why

Tests should control the data relevant to their behavior without depending on manually maintained shared state.

```text
valid defaults
     +
scenario overrides
     ↓
explicit test data
```

Factories remain independent from the operation that consumes the data.

### Trade-Off

Factories require maintenance as domain requirements evolve.

That cost is preferable to duplicated inline test data or hidden shared test-state dependencies.

---

## 7. Fixtures for Meaningful Composition

### Decision

Fixtures are introduced for reusable setup, state, lifecycle, and dependency composition.

They are not introduced simply to hide individual lines of code.

### Why

A fixture should represent meaningful framework responsibility.

Useful examples include:

- constructing API clients;
- generating and registering users;
- authentication;
- creating browser contexts;
- preparing reusable domain prerequisites;
- managing owned lifecycle.

### Trade-Off

Some simple setup remains directly visible when abstraction would not improve reuse or ownership.

This keeps the fixture graph understandable as the framework grows.

---

## 8. Page Objects and Component Objects

### Decision

Page-level interaction belongs to Page Objects while reusable UI regions may be represented by Component Objects.

### Why

Not every reusable UI abstraction represents a complete page.

Separating these concepts creates clearer ownership without forcing all UI behavior into large Page Objects.

Locator scope follows the actual application DOM.

### Trade-Off

Some portal-rendered UI elements cannot be scoped beneath a component root.

Those locators may legitimately remain page-scoped rather than forcing an artificial component hierarchy.

---

## 9. One Reusable Docker Image

### Decision

The framework uses one reusable Playwright test image rather than separate images for API, Chromium, Firefox, and WebKit execution.

### Why

Docker owns the execution environment.

Playwright owns execution scope.

```text
Docker
→ how tests execute

Playwright project
→ what tests execute
```

Creating an image per Playwright project would duplicate infrastructure responsibility.

### Trade-Off

The shared image contains everything required by the supported Playwright execution scopes.

This may make it larger than a narrowly specialized image, but currently provides a simpler and more consistent execution model.

---

## 10. Build Once, Configure at Runtime

### Decision

The Docker image does not bake the selected test environment into the build.

`TEST_ENV` is supplied at runtime.

### Why

The same execution image should remain reusable across supported test targets.

```text
build
→ reusable execution environment

runtime
→ select test target
```

This also prevents configuration changes from unnecessarily requiring a new image build.

### Trade-Off

Runtime configuration must be managed explicitly by the calling environment.

That explicitness is preferable to hiding environment selection inside an image.

---

## 11. Build the CI Image Once

### Decision

GitHub Actions builds the Docker image once per workflow execution and reuses it for API and browser execution.

### Why

Rebuilding the same execution environment independently in every test job would duplicate work and weaken the guarantee that all jobs use the same built environment.

```text
quality
   ↓
build image once
   ↓
   ├── API
   └── UI matrix
```

### Trade-Off

GitHub-hosted runners are isolated, so the image must be transferred between jobs.

The current implementation uses:

```text
docker save
→ workflow artifact
→ docker load
```

This adds transfer cost.

For the current framework scale, the simplicity of the model is preferred.

---

## 12. No Container Registry Yet

### Decision

The CI pipeline does not currently publish the test image to a persistent container registry.

### Why

The image currently exists to support one workflow execution.

There is no demonstrated requirement for:

- downstream deployment;
- multiple workflows consuming the image;
- cross-run reuse;
- external image consumers;
- multi-platform distribution.

Adding registry infrastructure would introduce publishing, permissions, retention, and lifecycle concerns without currently solving a required problem.

### Revisit When

A registry becomes appropriate when image reuse extends beyond the current workflow or image transfer becomes a meaningful CI bottleneck.

---

## 13. No Docker Compose Yet

### Decision

Docker Compose is intentionally omitted.

### Why

The current execution model does not require coordinated ownership of multiple containers.

The framework currently needs:

```text
Playwright test container
```

not:

```text
Playwright
+
database
+
application service
+
mock service
```

Compose would therefore add orchestration configuration without solving a real multi-container requirement.

### Revisit When

Compose becomes useful if the framework needs to own and coordinate multiple runtime services with shared networking and lifecycle.

---

## 14. Ephemeral Containers, Durable Evidence

### Decision

Test containers are disposable, while reports and failure diagnostics cross an explicit persistence boundary.

### Why

Execution state and diagnostic evidence have different lifecycles.

```text
container
→ temporary

test evidence
→ may need to survive execution
```

Local Docker execution uses bind mounts.

GitHub Actions subsequently uploads the required outputs as workflow artifacts.

### Trade-Off

Persistence must be configured explicitly.

That is preferable to relying on container filesystem state that disappears when the test container is removed.

---

## 15. Complete Browser Diagnostics Over Fast Cancellation

### Decision

The GitHub Actions UI matrix uses:

```yaml
fail-fast: false
```

### Why

A Chromium-specific failure should not prevent Firefox and WebKit from producing their results.

```text
Chromium fails
      ↓
Firefox continues
WebKit continues
      ↓
complete browser signal
```

### Trade-Off

CI may continue consuming resources after one browser has already failed.

The framework intentionally accepts that cost in exchange for more complete cross-browser diagnostics.

---

## 16. Least-Privilege CI

### Decision

The test workflow uses read-only repository content permission:

```yaml
permissions:
  contents: read
```

### Why

The current test pipeline does not require repository write access.

Permissions should be introduced only when a concrete workflow capability requires them.

### Trade-Off

Future capabilities that genuinely require additional GitHub permissions will need explicit workflow changes.

That friction is desirable because permission expansion should be intentional.

---

## 17. No Fake Secrets or Infrastructure

### Decision

Secrets, services, tools, and infrastructure are not added merely to demonstrate that the framework could support them.

### Why

A portfolio framework should demonstrate engineering decisions through real requirements rather than simulated complexity.

For example, secret management becomes relevant when the framework actually requires a sensitive runtime credential.

Until then, adding fake secret infrastructure would demonstrate configuration rather than engineering need.

---

## Decision Heuristic

When evaluating a new capability, the framework uses the following questions:

```text
Does a real testing or engineering requirement exist?
                    ↓
                  yes
                    ↓
Which layer should own the responsibility?
                    ↓
Can an existing pattern support it?
                    ↓
                  yes
                    ↓
            extend that pattern
```

If an existing pattern cannot support the requirement:

```text
demonstrated requirement
        ↓
new responsibility identified
        ↓
smallest useful abstraction
        ↓
implementation
        ↓
validation
        ↓
documentation
```

This prevents the architecture from becoming a collection of technologies added for portfolio visibility.

---

## What Would Trigger Architectural Change?

The current architecture is not treated as permanent.

Changes should be driven by evidence.

Examples include:

| Signal | Possible Architectural Response |
| --- | --- |
| Repeated behavior across domain API clients | Evaluate a shared API abstraction |
| CI image transfer becomes expensive | Evaluate registry-based image distribution |
| Multiple workflows consume the same image | Evaluate GHCR or another registry |
| Multiple runtime services require orchestration | Evaluate Docker Compose |
| Suite execution becomes a significant bottleneck | Evaluate sharding or other parallelization |
| New test capability introduces a real responsibility | Extend an existing layer or introduce a justified boundary |

The important point is that the technology is selected **after the requirement is understood**.

---

## Related Documentation

For deeper implementation details:

- [Architecture Walkthrough](Architecture-Walkthrough)
- [CI/CD & Docker Execution](CI-CD-%26-Docker-Execution)
- [`docs/ARCHITECTURE.md`](../blob/main/docs/ARCHITECTURE.md)
- [`docs/TESTING_STANDARDS.md`](../blob/main/docs/TESTING_STANDARDS.md)
- [`docs/FRAMEWORK_REQUIREMENTS.md`](../blob/main/docs/FRAMEWORK_REQUIREMENTS.md)
- [Architecture Decision Records](../tree/main/docs/adr)

---

## Summary

The framework does not aim to demonstrate seniority through the number of technologies it contains.

It aims to demonstrate it through the quality of its engineering decisions:

```text
explicit responsibility
+
justified abstraction
+
reproducible execution
+
diagnostic value
+
controlled complexity
+
documented trade-offs
```

The architecture is expected to evolve, but additional complexity must earn its place by solving a demonstrated engineering problem.