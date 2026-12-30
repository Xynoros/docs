# Xynoros architecture

How the services behind a knowledge base work inside: what each does, what it keeps, how they wait for each other, and what they are built from.

Start with Xynolog's [architecture](https://github.com/xynolog/docs/blob/main/architecture/README.md): the actors and the event bus between them, how an annotation is anchored, and media types. What each service must do is Protocol's to say, one document for each, in [the contract](https://github.com/xynolog/protocol/blob/main/contract/README.md).

| Doc | What it covers |
|---|---|
| **[KNOWLEDGE-SYSTEM.md](KNOWLEDGE-SYSTEM.md)** | The seven reactive KB actors — five access actors (Stower, Browser, Gatherer, Matcher, CloneTokenManager) and two projection pipelines (Weaver, Smelter) — that mediate every read and write to the knowledge base, plus the stores (event log, materialized views, content, graph, vectors, anchored text). *Diagram: knowledge system.* |
| **[FILESYSTEM.md](FILESYSTEM.md)** | Where a knowledge base lives on disk: the working tree, the event log in it, what is derived from them and kept outside the tree, and which service rebuilds each derived store. |
| **[RETRY-AND-DEADLINES.md](RETRY-AND-DEADLINES.md)** | How peers wait for each other: the retry policies (who waits, for what, how long), which failures qualify, and the four-layer rule for where a retry belongs. Why a deadline and a retry are one contract, and why the budgets chain. |
| **[PACKAGE-ARCHITECTURE.md](PACKAGE-ARCHITECTURE.md)** | The services' Rust crates and the launcher's Go module; what each service image runs; and the principles that govern dependency direction. *Diagram: a service's crates.* |

How the services are deployed is the operator's **[CONTAINER-TOPOLOGY.md](../operator/CONTAINER-TOPOLOGY.md)**: the seven service containers (gateway, dispatcher, archivist, librarian, worker, smelter, weaver) and the infrastructure beside them (PostgreSQL, Neo4j, Qdrant, NATS, Keycloak, Ollama, and the telemetry containers).

To change one, start with **[../contributor/](../contributor/README.md)**.
