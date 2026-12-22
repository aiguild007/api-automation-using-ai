# API Automation Using AI

Automated API regression suite for the ECommerce practice API (`rahulshettyacademy.com`), built in Postman and run via [Newman](https://github.com/postmanlabs/newman) in CI.

## Contents

- `postman/ECommerce_Collection.postman_collection.json` — the Postman collection with the full regression chain:
  **Register User API → Login API → Create Product API → Create Order API → View Order Details**
  Each request generates its own unique test data at runtime (unique email, password, product name) using a self-contained, dependency-free pre-request script generator, and asserts both response content and schema/type correctness.
- `postman/QA.postman_environment.json` — the `QA` environment (`baseUrl` variable). A `Production` environment also exists in the Postman workspace; export and add it here the same way if you want it run in CI too.
- `.github/workflows/regression.yml` — GitHub Actions workflow that installs Newman and runs the collection against the QA environment on every push/PR to `main`, on a daily schedule, and on manual trigger.

## Running locally

```bash
npm install -g newman
newman run postman/ECommerce_Collection.postman_collection.json -e postman/QA.postman_environment.json
```

## Running in CI

Runs automatically via GitHub Actions (see `.github/workflows/regression.yml`). Test results are published as a JUnit report artifact on each run.
