# Where a stack runs

[Operator guide](../README.md) · [All guides](../../README.md)

Every Xynoros service runs as a Linux container. What differs from place to place is who starts the containers.

## With the launcher

The [`xynoros` launcher](https://github.com/xynoros/cli/blob/main/README.md) runs a stack on these systems, for `arm64` and `amd64`:

| System | Container runtime | Notes |
|---|---|---|
| macOS | Apple `container`, Docker Desktop or Podman | [Running knowledge bases on your computer](../LOCAL-XYNOLOG.md) |
| Linux | Docker or Podman | [Running knowledge bases on your computer](../LOCAL-XYNOLOG.md) |
| Windows | Docker Desktop, on its WSL2 backend | [Xynoros on Windows](WINDOWS.md): inside WSL2, or as `xynoros.exe` |
| GitHub Codespaces | Docker, inside the codespace | [Run the launcher from any of the systems above](../administration/DEPLOYMENT.md#on-a-hosted-machine) with `xynoros start --runtime codespace` |

`--runtime` names the runtime for one command, and `xynoros settings runtime` sets it for the machine.

## On a platform of your own

Kubernetes, OpenShift, a cloud's container service, or machines on your own premises: the launcher is not involved, and the deployment is yours to write. [Deploying Xynoros](../administration/DEPLOYMENT.md#your-own-platform) states what each image needs and what the platform must provide.
