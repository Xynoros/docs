<a id="contributing-to-xynoros"></a>

# Developer and contributor guide

[All guides](../README.md) · [Architecture](../architecture/README.md) · [Operator guide](../operator/README.md)

Start with the behavior you want to change. An app that displays a paper, a Worker that marks dataset names and a Librarian that ranks matches use different parts of the system.

## Choose where to make the change

| Goal | Start here |
| --- | --- |
| Build an application, script or agent against a running knowledge base | Use the [Xynos Logos SDK](https://github.com/xynolog/docs/blob/main/builder/README.md). For an existing AI assistant, [connect the MCP server](../analyst/AI-APPLICATIONS.md). |
| Track a new category such as Dataset | [Add an entity type](../analyst/FEATURES.md#entity-types-and-tag-schemas) and try a linking job with that type. |
| Change how a Worker finds or annotates passages | [Configure an engine](WORKER-BEHAVIOR.md#give-it-an-engine), [change how a job runs](WORKER-BEHAVIOR.md#where-its-behavior-is) or [write your own Worker](WORKER-BEHAVIOR.md#a-worker-of-your-own). |
| Change how the Librarian ranks a reference or gathers context | Inspect the [search, scoring and gathering code](https://github.com/xynoros/images/blob/main/packages/rust/librarian-answers/README.md) and the [Librarian contract](https://github.com/xynolog/protocol/blob/main/contract/LIBRARIAN.md). |
| Add a job kind or change the messages services exchange | Start with [the protocol change](WORKER-BEHAVIOR.md#a-kind-of-job-that-is-new) and [contributing to Xynos Logos](https://github.com/xynolog/docs/blob/main/contributor/README.md). |

## Try a change on one paper

Suppose a paper mentions two releases of the same dataset. You want the correct release linked.

1. Use a [test knowledge base](../QUICK-START.md). Pick a passage and write down the exact dataset identifier you expect.
2. [Review the annotation and candidate matches](../analyst/README.md#check-a-reference). A missing mention points to the Worker. A correct mention with the wrong candidate ranked first points to the Librarian.
3. Change one behavior and repeat the same example. Check a second passage with a similar title and a different identifier. Compare both results before changing the other service.
4. [Test your build](LOCAL-DEVELOPMENT.md#the-loop) against the relevant [service and conformance suites](TESTING.md#the-suites). The reference implementation has requirements beyond those of a custom Worker. Check [which changes need a protocol update](WORKER-BEHAVIOR.md) before proposing one upstream.

## Where the code lives

- [cli](https://github.com/xynoros/cli) contains the Go launcher. [images](https://github.com/xynoros/images) contains the Rust services and their container builds. See [package architecture](../architecture/PACKAGE-ARCHITECTURE.md) for dependency boundaries.
- [build-tools](https://github.com/xynoros/build-tools) holds shared scripts. [homebrew-xynoros](https://github.com/xynoros/homebrew-xynoros) distributes the launcher through Homebrew. [docs](https://github.com/xynoros/docs) holds these guides.

## Find the details

Run `make help` in the launcher or images checkout. Follow [local development](LOCAL-DEVELOPMENT.md) for prerequisites and [image builds](https://github.com/xynoros/images/blob/main/LOCAL-BUILD.md) to rebuild a single service. Check [dependencies](DEPENDENCIES.md), [tests and CI](TESTING.md) and [release procedures](RELEASE.md) as needed.

Before submitting a change, read the [branch, signature and sign-off requirements](https://github.com/xynoros/.github/blob/main/CONTRIBUTING.md).
