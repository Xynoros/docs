<a id="operating-xynolog"></a>

# Operator guide

[All guides](../README.md) · [Architecture](../architecture/README.md) · [Troubleshooting](administration/TROUBLESHOOTING.md)

Run a knowledge base for yourself or for a team. The Xynoros launcher handles local machines and GitHub Codespaces. On your own platform, you deploy the same service images and manage their dependencies.

<a id="what-is-running"></a>

## What a stack is

A stack serves one knowledge base. It combines seven services, the storage and identity systems they use, and the Git working tree that holds the record. Some components, such as Workers, can serve several knowledge bases on the same machine.

## Three ways to run one

| Where | First step | Check before you proceed |
| --- | --- | --- |
| Your machine | [Try one paper](../QUICK-START.md) or [start an existing collection](LOCAL-XYNOLOG.md#start-a-stack). | Check the [supported runtimes](platforms/README.md), [Windows setup](platforms/WINDOWS.md) and [local ports](LOCAL-XYNOLOG.md#ports). |
| GitHub Codespace | [Create or resume a Codespace](administration/DEPLOYMENT.md#on-a-hosted-machine). | Check the repository’s configuration, the required secrets and the retention period. |
| On premises or in the cloud | [Plan a deployment](administration/DEPLOYMENT.md#your-own-platform). | Supply storage, networking, identity and supervision. Use the [container topology](CONTAINER-TOPOLOGY.md) and [service catalog](services/OVERVIEW.md) to write your manifests. |

## Running a stack

For a local project, run these commands from its root directory.

```sh
xynoros start
xynoros status
```

Check [service health](services/OVERVIEW.md#health), then [sign in and browse](../analyst/README.md#sign-in). A healthy Gateway alone doesn’t tell you whether the identity provider and Archivist can serve a reader. A new stack needs a [first account](../QUICK-START.md#5-create-a-user).

## Configuring and securing

1. **Decide who can work together.** People who can sign in can read and write the collection. Review the [access model](administration/SECURITY.md) and [issuer requirements](administration/AUTHENTICATION.md#at-the-issuer) before inviting a team.
2. **Decide where content goes.** Choose [inference](administration/CONFIGURATION.md#inference) and [embedding](administration/CONFIGURATION.md#embedding) providers separately. Check the [secrets guide](services/SECRETS.md) and [configuration documents](administration/CONFIGURATION.md) for each service.
3. **Check what you run.** [Verify the container images](administration/IMAGES.md) and [connect existing infrastructure](administration/DEPLOYMENT.md#adapting-a-stack) where appropriate.

## Keeping it running

| Situation | What to do |
| --- | --- |
| A service fails or a request stalls | [Start with status and logs](administration/TROUBLESHOOTING.md#first-three-commands). Use [metrics and traces](administration/OBSERVABILITY.md) to follow a request. |
| You need a recovery plan | [Identify the files to keep](PROJECT-LAYOUT.md), [test a restore](administration/BACKUP.md) and plan separately for [identity data](administration/DATABASE.md). |
| A customer needs a copy | [Prepare and test a collection for delivery](DELIVERY.md). |
| You need to upgrade or increase capacity | Check [maintenance procedures](administration/MAINTENANCE.md) and [which services can replicate](administration/SCALING.md). |

<a id="the-launchers-own-manual"></a>

For individual commands see the [launcher manual](https://github.com/xynoros/cli/blob/main/README.md). To have an agent run a local stack, see the [local operator skill](../skills/xynoros-local/SKILL.md).
