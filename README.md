# Example Consumer

A React app that consumes the product API of [example-provider](https://github.com/pact-contract-test-demo/example-provider). Its Pact tests describe what the consumer expects from that API and write the expectations as a contract (pact) to `pacts/`.

**Start with the [pact-broker](https://github.com/pact-contract-test-demo/pact-broker) repository:** it explains the overall concept, the CI flows and has step-by-step commands for a local and a remote Pact Broker.

Originally based on [pactflow/example-consumer](https://github.com/pactflow/example-consumer), adapted to a self-hosted Pact Broker.

## What to look at

* [src/api.pact.spec.js](src/api.pact.spec.js): the consumer Pact test. It runs the API client against a Pact mock server and records the interactions as a pact.
* [.github/workflows/build.yml](.github/workflows/build.yml) and the [Makefile](Makefile): a simple pipeline
  * Test: run the Pact tests, which generate the pact
  * Publish the pact to the Pact Broker, with the git commit as consumer version and the git branch
  * `can-i-deploy`: ask the Pact Broker whether this version is compatible with the provider version in the target environment
  * Deploy (only from `main`; just pretend) and `record-deployment`, so the Pact Broker knows which version runs where

## Running the tests

```bash
npm install
npm run test:pact   # or: make test
```

Publishing and `can-i-deploy` need a Pact Broker and these environment variables:

* `PACT_BROKER_BASE_URL`: the URL of the Pact Broker, e.g. `http://localhost:9292`
* `PACT_BROKER_USERNAME` / `PACT_BROKER_PASSWORD`: basic auth credentials

See [pact-broker/README-local.md](https://github.com/pact-contract-test-demo/pact-broker/blob/main/README-local.md) for a local broker.

## Running the application

Start the [provider](https://github.com/pact-contract-test-demo/example-provider) with `npm run start`. Then, in a separate terminal, create a `.env` file in the root of this project that points to the running provider:

```bash
REACT_APP_API_BASE_URL=http://localhost:8080
```

and start the consumer:

```bash
npm run start
```
