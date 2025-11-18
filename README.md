# API Testing Portfolio – Postman, Newman & Performance

**Author:** Noah (Prasoeur) Suon
**Role:** QA Analyst / QA Engineer (9+ years, web & mobile)

This repository showcases my end-to-end approach to **API quality**, including:

- Functional & negative API testing
- Auth & basic security checks
- Contract & schema validation
- Smoke vs regression suites
- Performance-oriented checks (perf-lite in Postman + dedicated perf tests)
- CI integration with GitHub Actions

## Tech Stack

- **Postman** – collections, environments, data files, mock servers
- **Newman** – CLI runner for API tests
- **Node.js + npm** – to manage Newman and scripts
- **GitHub Actions** – CI for smoke & regression runs
- **Performance tooling (k6)** – for load/stress/spike tests (under `perf/`)

---

## Project Structure

```text
postman/
  collections/       # Postman collections (restful-api, petstore, auth-api)
  environments/      # local / staging / prod environments
  data/              # Data files for data-driven runs

schemas/             # JSON Schemas for contract validation (e.g., Petstore)

perf/                # Performance test scripts (k6 load/stress/spike)

docs/
  TEST_STRATEGY.md           # Overall API testing strategy
  TEST_COVERAGE_MATRIX.md    # Coverage checklist
  PERF_STRATEGY.md           # Performance testing approach & results

reports/              # Newman HTML / JUnit reports (usually gitignored)

.github/workflows/
  api-tests.yml       # Smoke + regression workflow definition
