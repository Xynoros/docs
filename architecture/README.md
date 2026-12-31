<a id="xynoros-architecture"></a>

# Architecture guide

[All guides](../README.md) · [Operator guide](../operator/README.md) · [Developer and contributor guide](../contributor/README.md)

[Xynos Logos](https://github.com/xynolog/docs/blob/main/README.md) defines how applications exchange work and how a knowledge base records it. Xynoros implements that protocol in a launcher and seven services. [Xynoplex](https://github.com/Xynoplex/knowledge-bases) lists public collections you can run.

The [Xynos Logos organization](https://github.com/xynolog) maintains the protocol, conformance suites and SDKs. [Xynoros](https://github.com/xynoros) publishes the launcher and service images. A team evaluating a deployment can inspect both projects independently.

## Follow one annotation

Suppose you ask a Worker to mark dataset names in a paper. Where does the result go, and when can another reader find it?

1. **Request.** The Gateway checks the caller’s identity. The Dispatcher queues the job and a Worker claims it. The Worker reads the source and submits annotations. [See the containers and their connections](../operator/CONTAINER-TOPOLOGY.md).
2. **Record.** The Archivist appends an event for each added annotation and updates the document’s current view. Only the Archivist mounts the knowledge base’s working tree. [Inspect the files and an example event](FILESYSTEM.md#the-event-log).
3. **Search.** The Weaver updates the graph and the Smelter updates the vector index. Both can lag behind the document view. The Librarian uses those indexes to find related material and rank possible matches. [Follow the read and write paths](KNOWLEDGE-SYSTEM.md).
4. **Review.** An analyst checks a reference and links it to a dataset. The link becomes part of the record, too. [Try the review workflow](../analyst/README.md#check-a-reference).

## What you can verify

| Question | Evidence |
| --- | --- |
| Can I read the collection if I stop running Xynoros? | [Inspect the original files and JSON event log](https://github.com/xynolog/docs/blob/main/FILES-YOU-OWN.md). The [filesystem guide](FILESYSTEM.md#rebuilding-what-is-derived) identifies which stores you can rebuild. |
| What software would my team run? | Review the [launcher](https://github.com/xynoros/cli) and [service source](https://github.com/xynoros/images). [Trace a released image](../operator/administration/IMAGES.md#supply-chain-verification) to its build and inspect its bill of materials. |
| How do I check compatibility? | The [protocol contract](https://github.com/xynolog/protocol/blob/main/contract/README.md) states the required behavior. [Conformance suites](https://github.com/xynolog/protocol/blob/main/conformance/README.md) exercise implementations through their public interfaces. [Xynoros testing](../contributor/TESTING.md) explains how to run them. |
| What has been formally proved? | Xynos Logos uses [Lean](https://github.com/xynolog/protocol/blob/main/lean/README.md) to check selected rules. One [conversation replay theorem](https://github.com/xynolog/protocol/blob/main/lean/Xynolog/Proofs/Made.lean) shows that the model can replay histories produced by commands it accepts. The proof applies to the model. The service tests check the running implementation. |

## Decisions before a deployment

- **Who should share a knowledge base?** Review the [access model](../operator/administration/SECURITY.md) and [where models run](../operator/administration/CONFIGURATION.md#inference) before loading a private collection.
- **What happens under load or during an outage?** The Archivist is a single writer. Worker capacity can grow separately. See [scaling](../operator/administration/SCALING.md) and [retry policies and deadlines](RETRY-AND-DEADLINES.md).
- **What would we have to build?** Compare [platform responsibilities](../operator/administration/DEPLOYMENT.md#what-your-platform-provides) with the [Go launcher and Rust services](PACKAGE-ARCHITECTURE.md). For application design, see the [Xynos Logos architecture](https://github.com/xynolog/docs/blob/main/architecture/README.md).
