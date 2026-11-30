# Test Suite

Jest tests for ClientSynth. This page was written from the test files, `package.json`, `jest.config.js`, `jest.setup.js` and the CI workflow; the commands were not run while writing it.

## Layout

```
__tests__/
├── *.test.ts          4 files: generation rules, the CommonContext generation contract, diversity metrics
├── integration/       22 files, listed below
├── fixtures/          test data
└── test-helpers.ts    request and mock-data helpers
```

Most files in `integration/` replace external services with mocks:

| Area | Files (`.test.ts`) |
|---|---|
| API route handlers | `auth-endpoints`, `bulk-upload`, `dashboard-endpoints`, `db-endpoints`, `export-endpoints`, `image-endpoints`, `job-endpoints`, `models-endpoints`, `participant-types-endpoints`, `pdf-endpoints`, `schema-endpoints`, `tenant-endpoints`, `user-endpoints` |
| Population export, watermarking and generation | `population-export`, `generation-consistency`, `schema-edit-roundtrip` |
| Cosolvent streaming exporter | `cosolvent-endpoints` |
| PDF and images | `pdf-generation`, `python-detection`, `image-service`, `google-flash-provider`, `batch-image-generator` |

There are no end-to-end tests.

Some tests cover code that the app does not currently call: the Google image provider, the batch image generator, the generation-contract loader and the diversity metrics. A passing test does not mean that the feature is in use.

## Running Tests

Install dependencies first with `npm ci`.

```bash
npm test                    # all test files
npm run test:integration    # integration/ only
npm run test:watch          # watch mode
npm test -- --coverage      # with coverage
```

CI runs only the four top-level files, on every push and pull request:

```bash
npx jest --testPathIgnorePatterns "__tests__/integration/"
```

`package.json` also defines `test:e2e`, but there are no end-to-end tests for it to run.

## What the Tests Need

No database, S3 bucket or API key should be needed. The tests mock external services, and `jest.setup.js` supplies placeholder AWS values and mocks the S3 uploader.

The exception is `integration/pdf-generation.test.ts`, which runs the real Python PDF script. It needs Python 3 with the packages installed:

```bash
python -m pip install -r requirements.txt
```

Because the database is mocked, passing tests say nothing about whether the database scripts in `scripts/` match the code.

## Timeouts and Coverage

Each test has a 30-second timeout (`testTimeout` in `jest.config.js`). Coverage is collected from `lib/` and `app/`; no coverage threshold is enforced.
