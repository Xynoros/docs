# Package Architecture

[Architecture guide](README.md) · [All guides](../README.md)

What Xynoros is built from: the Rust crates of the services, in [images](https://github.com/xynoros/images), and the launcher's Go module, in [cli](https://github.com/xynoros/cli). Neither depends on the other. Both are built on the Xynos Logos SDK, whose packages are in the [Xynos Logos package guide](https://github.com/xynolog/docs/blob/main/architecture/PACKAGE-ARCHITECTURE.md), and take the protocol's types from it.

## The services' Rust crates

Images is one Cargo workspace. A service is a binary, the crates that say what it does, and what it shares with the others:

```mermaid
graph BT
    binary["a service's binary<br/><i>xynolog-gateway, xynolog-worker, ...</i>"]
    own["what the service does<br/><i>its own crates</i>"]
    drivers["each vendor's drivers<br/><i>graph-drivers, vectors-drivers,<br/>inference-drivers</i>"]
    asks["what a service asks of a store or a model<br/><i>graph, vectors, inference</i>"]
    shared["what the services share<br/><i>core, service, service-account,<br/>http-service, observability, logging</i>"]
    rsdk["the Rust SDK<br/><i>xynolog, xynolog-http-transport,<br/>xynolog-telemetry</i>"]

    binary --> own
    binary --> drivers
    binary --> shared
    binary --> rsdk

    own --> asks
    own --> shared
    own --> rsdk

    drivers --> asks
    drivers --> rsdk

    asks --> rsdk
    shared --> rsdk

    classDef app fill:#e8f5e9,stroke:#1b5e20,stroke-width:3px
    classDef internal fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef published fill:#e1f5fe,stroke:#01579b,stroke-width:3px

    class binary app
    class own,drivers,asks,shared internal
    class rsdk published
```

The SDK's crates come from crates.io, at one exact version. None of the workspace's is published: each is built into the services. [`packages/rust`](https://github.com/xynoros/images/blob/main/packages/rust/README.md) lists every one and what it is, and `check-dependency-boundaries.sh` holds what each may link.

| Service | Its own crates | The drivers its binary links |
|---|---|---|
| gateway | `xynolog-gateway-routes`, what it answers; `xynolog-gateway-signal`, its signal plane with no broker in it; `xynolog-gateway-nats`, that plane on NATS | |
| dispatcher | `xynolog-dispatcher-handlers`, what it answers; `xynolog-dispatcher-jetstream`, its queue on NATS JetStream; `xynolog-steward`, which asks for the jobs that rules call for | |
| archivist | `xynolog-archivist-answers`, what it answers; `xynolog-archivist-record`, its record; `xynolog-archivist-staging`, its staging drivers | |
| weaver | `xynolog-weaver-follow`, what it does as it follows the record | the graph's |
| smelter | `xynolog-smelter-follow`, what it does as it follows the record | the vector index's and the embedding providers' |
| librarian | `xynolog-librarian-answers`, what it answers | the graph's, the vector index's and the models' |
| worker | `xynolog-worker-agent`, what it does around a job; `xynolog-worker-jobs`, what it does with one; and those that read and make PDFs, `xynolog-pdf-text`, `xynolog-pdfium-reader`, `xynolog-tesseract`, `xynolog-typst` and `xynolog-bounded-program` | the models' |

Two more are programs that no crate links. `xynolog-pdfium`, in the Worker's image, opens a PDF, and alone is linked against PDFium. `xynolog-supervisor`, in every image, runs the service under it when the launcher asks it to.

## What each service image runs

There are seven images, `xynolog-gateway`, `xynolog-dispatcher`, `xynolog-archivist`, `xynolog-weaver`, `xynolog-smelter`, `xynolog-librarian` and `xynolog-worker`, each built from the directory of its service's name in images. Each runs its service's Rust binary with one configuration document:

```
/usr/local/bin/xynolog-<service> --config /etc/xynolog/<service>.json
```

`tini` starts [`xynolog-supervisor`](https://github.com/xynoros/images/blob/main/packages/rust/supervisor/README.md) with that command. When `XYNOLOG_SUPERVISE` is set, as the launcher sets it for the containers it runs, the supervisor runs the service under it. Otherwise it becomes the service. The same program makes the image's health check.

## The launcher's Go module

The launcher is the module `github.com/xynoros/cli`: the `xynoros` binary that starts and stops a stack, signs a person in, and speaks the eight verbs at a terminal. `cmd/xynoros` is the program's `main` and the tests that build it and drive it. [`internal/launcher`](https://github.com/xynoros/cli/blob/main/internal/launcher/README.md) is the engine (`init`, `start`, `stop`, `status`, codespaces, identity and custody), and beneath it:

| Package | What it holds |
|---|---|
| `stack` | Reads a knowledge base's project file and its stack's documents |
| `provenance` | Decides whether an image is one a release built |
| `images` | Reads what a service image declares about itself |
| `verbs` | The eight verbs on the command line and over MCP, on the Go SDK |
| `harness`, `fakert` | What its tests are built on |

It requires the Go SDK at a published version, and [`go.mod`](https://github.com/xynoros/cli/blob/main/go.mod) names the rest. It is built for each platform and released as archives, as Linux packages and through Homebrew.

## Architectural principles

1. **One composition root per process.** Each service's entry point builds what that process needs and nothing else.

2. **Layered dependencies.** A crate depends only on crates in lower layers. No circular dependencies.

3. **A vendor is behind an interface.** What a service does names no store and no model provider. The binary alone links their drivers, and hands it the ones its configuration names.

4. **The spec is the boundary between the parts.** The launcher and the services share no code. What they agree on is in [`protocol/definitions/`](https://github.com/xynolog/protocol/tree/main/definitions), and each takes its types from the SDK of its language.

## See also

- **[KNOWLEDGE-SYSTEM.md](KNOWLEDGE-SYSTEM.md)** — the seven KB actors, and the service each runs in.
- **[CONTAINER-TOPOLOGY.md](../operator/CONTAINER-TOPOLOGY.md)** — how the service images fit together in a running stack.
- **[Worker behavior](../contributor/WORKER-BEHAVIOR.md)** — where what the Worker does with a job is written.
