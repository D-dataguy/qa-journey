# QA Journey: Manual and API Testing

A compact QA case study showing how I moved from exploratory/manual testing into repeatable API checks. The examples use public practice services, not production applications.

## Case study: SauceDemo login and checkout

The manual artifacts cover login, product/cart behavior, and checkout using the `problem_user` practice account. The case log links checks to bug IDs so a reviewer can trace a failed scenario to the reported behavior.

The recorded results are historical notes. The original log does not include a run date, exact browser build, or attached screenshots/video. Treat the observations as unverified until the public demo is rerun; do not present them as current product defects without reproducing them.

| Artifact | Purpose |
|---|---|
| [Test cases](manual-testing/03-saucedemo-login-test-cases.md) | Login scenarios and expected behavior |
| [Execution log](manual-testing/04-saucedemo-test-log.md) | Recorded outcomes linked to bug IDs |
| [Bug reports](manual-testing/05-saucedemo-bug-reports.md) | Reproduction steps, expected/actual results, impact, and evidence status |
| [Boundary-value tables](manual-testing/02-boundary-value-tables.md) | Equivalence classes and boundary-focused inputs |

## API checks: JSONPlaceholder

`test_api.py` validates response status, content type, key data types, and submitted values for read, not-found, and create-like requests. JSONPlaceholder is a fake REST API: its create endpoint returns a simulated resource and does not persist it.

## Run

```bash
python -m venv .venv
# Activate the virtual environment, then:
python -m pip install -r requirements.txt
python -m pytest -v
```

The API checks require internet access to JSONPlaceholder. A network or service failure is not automatically a test failure in the product under test; inspect the request error and run context.

## Coverage and limits

- The SauceDemo artifacts are manual and exploratory; the Python suite covers the JSONPlaceholder API only.
- The examples demonstrate test design and response validation, not a production-scale automation framework or current Jira workflow.
- The test log's exact execution date/environment and supporting evidence were not recorded. Re-run the public demo and attach sanitized evidence before using those results as current claims.

## Tools

Python, pytest, Requests, Postman, Jira, Git, and GitHub.
