# Xynoros documentation

Xynoros is an open-source reference implementation of [Xynos Logos](https://xynolog.com), an open format and protocol for knowledge work. Xynoros provides the launcher and seven services. Your knowledge base lives in a Git repository that you control.

**[Try it with one paper](QUICK-START.md)** or [browse public knowledge bases on Xynoplex](https://github.com/Xynoplex/knowledge-bases).

<a id="analyst"></a><a id="contributor"></a><a id="operator"></a>

## Choose a guide

| What do you want to do? | Start here |
| --- | --- |
| **Try Xynoros on your laptop.** Run a local model, add a paper and review its first annotations. | [Quick Start](QUICK-START.md) |
| **Work as an analyst.** Find a passage, check an agent’s annotation and link a claim to its source. | [Analyst guide](analyst/README.md) |
| **Evaluate the architecture.** Trace a write, inspect the open format and check what the implementation guarantees. | [Architecture guide](architecture/README.md) |
| **Operate a deployment.** Choose a host, set up access, investigate failures and test recovery. | [Operator guide](operator/README.md) |
| **Develop or contribute.** Build an app, adapt a Worker or change a Xynoros service. | [Developer and contributor guide](contributor/README.md) |
| **Deliver a collection to a customer.** Review the files and history, package a release and test it independently. | [Data vendor guide](operator/DELIVERY.md) |

## Evaluating Xynoros

- **CTOs and engineering leads** can [follow one annotation through the system](architecture/README.md#follow-one-annotation), then review [what your platform must provide](operator/administration/DEPLOYMENT.md#what-your-platform-provides) and [which services can scale out](operator/administration/SCALING.md).
- **Investors and industry analysts** can [check the evidence behind the implementation](architecture/README.md#what-you-can-verify). See what a customer keeps, who maintains the software and which claims have tests or formal proofs.

## Already running a knowledge base?

[Sign in](analyst/README.md#sign-in) · [Connect an AI assistant](analyst/AI-APPLICATIONS.md) · [Look up a command](https://github.com/xynoros/cli/blob/main/README.md) · [Diagnose a failure](operator/administration/TROUBLESHOOTING.md) · [Back up and restore](operator/administration/BACKUP.md)

The [Xynoros website](https://xynoros.com) gives an overview. The [Xynos Logos SDK guides](https://github.com/xynolog/docs/blob/main/builder/README.md) cover applications, scripts and agents. You’ll see `xynolog` in package names, commands from older releases and repository URLs.
