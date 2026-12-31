# Xynoros documentation

Xynoros runs knowledge bases: the `xynoros` launcher and the services it starts, on your laptop, on a hosted machine, or on any host that runs containers. [Xynolog](https://github.com/xynolog/docs/blob/main/README.md) is the protocol they run, and the SDK that applications are built on.

The docs are organized by who is reading. A reader may be a person or an AI agent: nothing here is written for one and not the other.

| You are | You want to | Start here |
|---|---|---|
| An **analyst** | Work in a knowledge base: read, annotate, link, and review what agents propose | [analyst/](analyst/README.md) |
| An **operator** | Run a knowledge base: install, configure, deploy, secure, observe, back up | [operator/](operator/README.md) |
| A **contributor** | Change the launcher or the services, or make a Worker do what you want | [contributor/](contributor/README.md) |

New to all of it? The [Quick Start](QUICK-START.md) goes from nothing to a knowledge base on your machine, with a document in it. To start with a collection that already has content, [browse public knowledge bases on Xynoplex](https://github.com/Xynoplex/knowledge-bases).

## Analyst

Use the launcher in a terminal, or connect an AI application to your knowledge base.

- [Working in a knowledge base](analyst/README.md): how the terminal and AI applications share a sign-in
- [What an analyst does](analyst/FEATURES.md): finding and adding resources, annotating, references, generation
- [Connecting an AI application](analyst/AI-APPLICATIONS.md)

## Operator

You run a knowledge base, on your own machine or for others.

- [Running knowledge bases on your computer](operator/LOCAL-XYNOLOG.md), and [the launcher's manual](https://github.com/xynoros/cli/blob/main/README.md) for every command and setting
- [Deploying Xynolog](operator/administration/DEPLOYMENT.md): on your machine, on a hosted machine, or on a platform of your own
- [The service catalog](operator/services/OVERVIEW.md) and [container topology](operator/CONTAINER-TOPOLOGY.md): what a stack is made of
- [Administration](operator/README.md#configuring-and-securing): configuration, authentication, security, observability, backup, scaling, troubleshooting
- [What is in a knowledge base](operator/PROJECT-LAYOUT.md), and [reading its record with nothing running](https://github.com/xynolog/docs/blob/main/FILES-YOU-OWN.md#reading-it-with-no-xynos-logos-running)
- [xynoros-local](skills/xynoros-local/SKILL.md): a skill with which an agent runs a stack for you

## Contributor

You change the launcher or the services.

- [CONTRIBUTING.md](https://github.com/xynoros/.github/blob/main/CONTRIBUTING.md): the branch and pull-request workflow
- [Orientation](contributor/README.md): where the code lives. Then [local development](contributor/LOCAL-DEVELOPMENT.md), [Worker behavior](contributor/WORKER-BEHAVIOR.md), [testing](contributor/TESTING.md), [dependencies](contributor/DEPENDENCIES.md) and [releasing](contributor/RELEASE.md)
- [How the services work inside](architecture/README.md)

To build an application, a script or an agent, or to write a service of your own, read [Xynolog's docs](https://github.com/xynolog/docs/blob/main/README.md).
