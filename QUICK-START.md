# Quick Start

[All guides](README.md) · [Analyst guide](analyst/README.md) · [Operator guide](operator/README.md)

Run a knowledge base on your computer, add *Attention Is All You Need* and ask a Worker to mark the concepts it mentions. By the end, you can review each annotation against the paper. This walkthrough uses Ollama locally and needs no model API key.

## 0. Prerequisites

Install Git and start a container runtime. Xynoros detects [Apple Container](https://github.com/apple/container), [Docker](https://www.docker.com/) or [Podman](https://podman.io/).

## 1. Install

On macOS or Linux with Homebrew, install the launcher.

```bash
brew install xynoros/xynoros/xynoros
```

On Windows, follow the [Windows setup guide](operator/platforms/WINDOWS.md) and download the [release archive](https://github.com/xynoros/cli/releases) for your system.

## 2. Configure Settings

**For a local trial**, you can continue to [step 3](#3-create-a-knowledge-base). By default, the launcher stores generated secrets in plain files for development. To keep them in 1Password, set the vault before creating the knowledge base. Replace `YourVaultName` with your vault’s name.

```bash
xynoros settings secret-store --default op://YourVaultName
```

**For Anthropic instead of Ollama**, register a reference to your key in that vault and choose `--inference anthropic` in step 3. The launcher resolves the reference at startup. See [model credentials](operator/services/SECRETS.md#values-you-own) for other setups.

```bash
xynoros settings secret set ANTHROPIC_API_KEY op://YourVaultName/Anthropic/credential
```

Run `xynoros settings` to see which settings apply and where they came from.

## 3. Create a knowledge base

You can also clone a [public knowledge base from Xynoplex](https://github.com/Xynoplex/knowledge-bases). Open its directory, skip `xynoros init` and continue with [step 4](#4-start-it). Check the project’s README for the model configuration it needs.

**Replace `example.com:my-kb` before running these commands.** The domain becomes the knowledge base’s permanent identity in its event log. [Project layout](operator/PROJECT-LAYOUT.md#creating-one) explains GitHub origins and starter templates.

```bash
mkdir my-kb && cd my-kb
xynoros init --yes --domain example.com:my-kb --inference ollama
```

The launcher validates and writes the project and stack configuration. Run the remaining steps from the knowledge base directory.

## 4. Start it

One command starts the whole stack:

```bash
xynoros start
```

`xynoros status` reports each service's state and health, `xynoros logs` follows it, `xynoros stop` tears it down, and `xynoros start --help` lists the options.

## 5. Create a user

A fresh stack has no users. Create an account at its identity provider with your own email address.

```bash
xynoros useradd --email admin@example.com   # prompts for the password
```

## 6. Sign in

```bash
xynoros login          # approve in a browser; only tokens come back
```

The command prints an address and a code. Open the address in a web browser, approve the code, and sign in with the email and password you just created. The identity provider handles your password. The first time, it asks for your name.

The session renews itself, and `xynoros logout` ends it. See the **[analyst docs](analyst/README.md)** for how an AI application uses the launcher's sign-in.

## 7. Ingest content

Download the paper into the knowledge base directory and register it. Save the resource ID the upload prints.

```bash
mkdir -p papers
curl -L -o papers/attention-is-all-you-need.pdf https://arxiv.org/pdf/1706.03762
xynoros yield --upload papers/attention-is-all-you-need.pdf
```

## 8. Annotate

Replace `RESOURCE_ID` in both commands with the ID from step 7. Ask the Worker to mark references to concepts in the paper.

```bash
xynoros mark --delegate RESOURCE_ID --motivation linking --entity-type Concept
```

List the annotations and compare a marked passage with the PDF.

```bash
xynoros browse RESOURCE_ID --annotations
```

Check who made the annotation and whether the passage really mentions that concept. You can keep or remove the annotation, add your own note or [link a reference to another source](analyst/README.md#check-a-reference).

## 9. Work in it from an AI application

To work in the knowledge base from Claude or any other MCP client, register the launcher's MCP server with it. The server acts through the sign-in from step 6:

```bash
claude mcp add xynoros -- xynoros mcp
```

**[Connecting an AI application](analyst/AI-APPLICATIONS.md)** has the rest: other clients, a codespace's knowledge base, and what the tools do.

## Next

- [Review another passage](analyst/FEATURES.md) or [follow an annotation through the services](architecture/README.md#follow-one-annotation).
- [Change how the Worker reads a paper](contributor/README.md#try-a-change-on-one-paper) or [build an application with the Xynos Logos SDK](https://github.com/xynolog/docs/blob/main/builder/README.md).
- [Run the collection for a team](operator/README.md) or [test a copy for a customer](operator/DELIVERY.md).

When you finish, run `xynoros stop`. Your sources and annotations stay in the project. Run `xynoros start` there to continue later.
