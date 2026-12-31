# Testing

[Developer and contributor guide](README.md) · [All guides](../README.md)

The commands below run inside the appropriate tooling container or a provisioned CI runner;
they are not instructions to install language SDKs on the host. Each repository's `Makefile`
runs its suites that way: `make help` lists its targets.

How the suites of the services and the launcher are organized and run, and what CI gates on. The SDK's own suites, and the conformance suites that hold any implementation to the protocol, are in the [Xynos Logos testing guide](https://github.com/xynolog/docs/blob/main/contributor/TESTING.md).

## The suites

| Suite | Where | What it exercises | Needs |
|---|---|---|---|
| Rust | the Cargo workspace of images (`make test-rust`) | The crates of the Rust services. Among them are how a follower of the record takes each log against its case table; the Weaver's fold against the case table of what each event does to the graph, the Weaver over a transport that can fail and a graph in the process (its order, a store that fails, a start, reconcile, rebuild), and its binary as it starts, refuses to start and stops; the Librarian's answers, over doubles of the graph, the vector index, the record and a model, and its binary as it starts, refuses to start and stops; the Worker's jobs, over the SDK's doubles and a model the test scripts, its PDFs, compiled by the `typst` program, its reader of PDFs with PDFium and its engine with the `tesseract` program, each against the real engine on the PDFs of the case table of what reading a PDF comes to, and its binary as it starts, refuses to start and stops; the Smelter, over doubles of the record, the index and an embedding provider; and the Steward, against the case tables of what its rules ask for | A container runtime, in which it runs with the toolchain [`rust-toolchain.toml`](https://github.com/xynoros/images/blob/main/packages/rust/rust-toolchain.toml) names, and with the PDFium that `packages/rust/pdfium/pdfium.json` pins, `tesseract` and `typst` |
| Python | images' Python projects, the end-to-end suite's among them (`make test-python`) | Their type checks, lints, format and tests | A container runtime |
| Live stores and providers | images' drivers (`make test-neo4j-live`, `make test-bolt-live`, `make test-janusgraph-live`, `make test-qdrant-live`, `make test-ollama-live`) | Each driver against a real server: the graph's stores and readers against a neo4j, over Bolt and over its Query API, and a JanusGraph; the vector index's against a Qdrant with an API key and its access control on; and the Ollama driver against an Ollama | Docker, in which each starts its servers |
| The images themselves | images (`make test-locked-down`, `make test-no-hard-links`) | What PDFium and Tesseract get at when a file has taken them over, in the Worker's image; and that the Archivist stores files where there are no hard links | Docker; the second, Linux |
| Protocol's suites | images (`make test-service-suites`) | Each service's image, as a running process, held to the contract Protocol states for it | Docker. The run makes the rest |
| Go | cli (`make test`) | The launcher driving a fake runtime through real start and stop lifecycles | A container runtime, in which it runs with the Go toolchain its `go.mod` names |
| Live Keycloak | cli (`bash scripts/test-keycloak-live.sh`) | The launcher against the Keycloak it runs | A container runtime, in which it starts one, and Go on the machine |
| End-to-end | [`images/e2e`](https://github.com/xynoros/images/blob/main/e2e/README.md) | A running stack, driven through its gateway with the Python SDK | A running stack and a user at its issuer |

There is no test orchestrator and no test environment to select. Anything a test needs it builds for itself: a temporary directory, a test double, a child process. No variable selects a profile.

**The conformance suites are Protocol's.** `make test-service-suites` runs the gateway's, the dispatcher's, the Steward's, the Archivist's, the Weaver's, the Smelter's, the Librarian's and the Worker service's, each in a test image built from its service's, beside the broker and the stores it needs. `scripts/test-service-suites.sh <suite>` runs one. What each checks is in [its README](https://github.com/xynolog/protocol/blob/main/conformance/README.md).

**The launcher's goldens are its spec.** Golden files pin the runtime commands of each scenario, and its tests never touch a real runtime. [cli's README](https://github.com/xynoros/cli/blob/main/README.md#development) says how to change one on purpose.

## Running tests

Each repository runs its own suites, in containers, from its `Makefile`; `make help` lists them, and its README says what each needs:

| Repository | Its suites |
|---|---|
| [images](https://github.com/xynoros/images) | The Rust workspace's and its Python projects', the live drivers', and Protocol's suites against the images |
| [cli](https://github.com/xynoros/cli/blob/main/README.md#development) | The launcher's, which takes minutes |

The gateway's own guide is [TESTING.md](https://github.com/xynoros/images/blob/main/gateway/docs/TESTING.md).

## End-to-end tests

The suite at [`images/e2e/`](https://github.com/xynoros/images/tree/main/e2e) drives a real stack through its gateway with the Python SDK, as an app does; pytest runs it. It exists for what no in-process test can see: timing on the event stream, round-trips through every service, and a job that reports success and stored nothing.

It is deliberately small. A spec earns its place by guarding a path that has broken before and that a unit or integration test cannot catch.

- **Not in CI.** No workflow runs it. Run it against a stack you brought up, usually one built from your tree ([Local Development](LOCAL-DEVELOPMENT.md)).
- **The SDK the images are built with.** It is built from the SDK commit images pins, and doesn't come from PyPI.
- **Own documents.** A test uploads its own copy of what it works on, so nothing an earlier run left changes what it finds.
- **Real sign-in.** Each test signs in at the stack's Keycloak. The suite fills in the login page itself, with no web browser.
- **One at a time, no retries.** A flake is diagnosed, not retried away.
- **Slow specs opt in.** A spec marked `slow` runs only when you ask for it, with `-m slow`.
- **Some specs need a capable model.** They are marked `model`. `make e2e` leaves them out unless you ask for them.
- **A few specs need two workers.** They are marked `workers`. `make e2e-workers` runs each one after the step it needs, such as killing the second worker.
- **Asserts on what was stored.** A job can complete and have stored nothing, so a spec reads back what it made, over a second session.

It reads three variables, which have no defaults: `E2E_GATEWAY_URL`, `E2E_EMAIL` and `E2E_PASSWORD`. The specs write to the knowledge base at that address, and what they write stays in it.

In a checkout of images, with one of sdk beside it at the commit images pins:

```bash
export SDK_REPO=../sdk
export E2E_GATEWAY_URL=http://localhost:4000 E2E_EMAIL=admin@example.com E2E_PASSWORD=password
e2e/run.sh                                  # every spec but the slow ones and those for two workers
e2e/run.sh specs/test_02_open_resource.py   # one spec
```

`run.sh` runs the specs in a container that has all they need. `make e2e` runs them against a new knowledge base of its own, beside a stack started with `make stack-up`. In CI, `make test-python` checks the suite's types and layout, and runs the tests of what the specs share.

Everything else is in the suite's own docs:

| Doc | What it covers |
|---|---|
| [README](https://github.com/xynoros/images/blob/main/e2e/README.md) | Running from a container, reaching the stack from inside one, and the full flow against a freshly built stack |
| [running.md](https://github.com/xynoros/images/blob/main/e2e/docs/running.md) | Invocation: one spec, `--count`, an environment on the host |
| [writing.md](https://github.com/xynoros/images/blob/main/e2e/docs/writing.md) | The spec template, the fixtures, and waiting without sleeping |
| [bus-logging.md](https://github.com/xynoros/images/blob/main/e2e/docs/bus-logging.md) | The bus log: turning it on, and reading it |
| [debugging.md](https://github.com/xynoros/images/blob/main/e2e/docs/debugging.md) | A failed test's report, diagnostic specs |
| [containers.md](https://github.com/xynoros/images/blob/main/e2e/docs/containers.md) | Rebuilding the stack after a code change |
| [jaeger.md](https://github.com/xynoros/images/blob/main/e2e/docs/jaeger.md) | The traces that are kept of a failed test |
| [live-monitoring.md](https://github.com/xynoros/images/blob/main/e2e/docs/live-monitoring.md) | Hunting a bug on a running stack, with no spec |
| [gotchas.md](https://github.com/xynoros/images/blob/main/e2e/docs/gotchas.md) | The sharp edges |

## Coverage

cli measures the launcher's coverage in its full run, each night that `main` has moved, and reports it to Codecov. That leaves out what the scenarios reach, which only the launcher they run can measure: [cli's README](https://github.com/xynoros/cli/blob/main/README.md#development) says how.

## Continuous integration

Each repository's `.github/workflows/ci.yml` runs on every pull request and on pushes to `main`, and in the merge queue. Its last job, `CI Gate`, waits for every other job, and a census holds that list to the workflow's jobs; it fails when any of them failed or was cancelled, and a job skipped by its own condition passes. `CI Gate` is the check each repository's ruleset requires.

A pull request is merged through the merge queue, not by bringing it up to date with `main`. The queue makes a commit of `main` and every pull request queued ahead, runs `ci.yml` on it, and merges when `CI Gate` passes there; a pull request whose run fails leaves the queue, and `main` is unchanged.

Locally, run the suite for the code you changed. CI runs the whole matrix.

## Related

- [Local Development](LOCAL-DEVELOPMENT.md): building a stack from your tree to test against
- [Worker behavior](WORKER-BEHAVIOR.md#try-it): trying a change to what the Worker does
- [Gateway testing](https://github.com/xynoros/images/blob/main/gateway/docs/TESTING.md): the gateway's own guide
- [The conformance suites](https://github.com/xynolog/protocol/blob/main/conformance/README.md): what they are and how the harness works
- [Xynos Logos testing](https://github.com/xynolog/docs/blob/main/contributor/TESTING.md): the SDK's suites and its test doubles
