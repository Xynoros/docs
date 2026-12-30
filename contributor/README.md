# Contributing to Xynoros

Start with [CONTRIBUTING.md](https://github.com/xynoros/.github/blob/main/CONTRIBUTING.md) for branches, pull requests and review. The [architecture](../architecture/README.md) explains how the services work inside.

What the services and the launcher must do is stated by [Xynolog's protocol](https://github.com/xynolog/protocol/blob/main/README.md), and both are built on [its SDK](https://github.com/xynolog/sdk/blob/main/README.md). A change to either starts there: see [Contributing to Xynolog](https://github.com/xynolog/docs/blob/main/contributor/README.md).

## Where the code lives

Each part is a repository of its own. Images and cli each have a CI ending in `CI Gate`, and a `Makefile` whose `make help` lists its targets; their language toolchains run in containers.

| Repository | What it holds |
|---|---|
| [images](https://github.com/xynoros/images) | The seven service images |
| [cli](https://github.com/xynoros/cli) | The `xynoros` launcher |
| [homebrew-xynoros](https://github.com/xynoros/homebrew-xynoros) | The Homebrew tap |
| [build-tools](https://github.com/xynoros/build-tools) | The scripts the other repositories share |
| [docs](https://github.com/xynoros/docs) | These docs |

## Find the details

| Guide | What it covers |
|---|---|
| [Local development](LOCAL-DEVELOPMENT.md) | Building images and the launcher from your trees, and running a stack on them |
| [Local build commands](https://github.com/xynoros/images/blob/main/LOCAL-BUILD.md) | The images repository's build targets |
| [Worker behavior](WORKER-BEHAVIOR.md) | Making a Worker do a job your way, and what a new kind of job changes here |
| [Testing](TESTING.md) | The suites of the services and the launcher, end-to-end tests and CI gates |
| [Dependencies](DEPENDENCIES.md) | Dependency updates, advisories and licences |
| [Releasing](RELEASE.md) | What each repository publishes, and the gates an image passes |
