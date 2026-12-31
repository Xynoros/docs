# Knowledge Bases

Xynolog runs from a **knowledge-base repo** — a separate, small repository
holding your documents, configuration, and startup scripts — not from the
platform's source: [sdk](https://github.com/xynolog/sdk), which builds the SDK
packages, and [images](https://github.com/xynoros/images), which publishes the
container images.

Every KB repo has [a folder of the same shape](operator/PROJECT-LAYOUT.md): its
project file, the documents describing its stack (one Inference document per way
of serving its models), and the event log. The stack is run
by the host-installed [`xynoros` launcher](https://github.com/xynoros/cli)
(a single static binary), which *pulls* the published, attested
`ghcr.io/xynoros/xynolog-*` images the documents name and mounts into
each one the configuration it writes from them — KB repos build no images of
their own (see [Container Images](operator/administration/IMAGES.md)).

[Xynoplex](https://github.com/xynoplex) will host public knowledge bases.

You can clone a [community knowledge base](#community) or
[start from scratch](#starting-from-scratch). Run your KB
[on your computer](operator/LOCAL-XYNOLOG.md) or
[in a GitHub Codespace](#in-a-github-codespace).

## Community

| Knowledge Base | Domain | Clone |
|---|---|---|
| **[synthetic-family](https://github.com/pingel-org/synthetic-family)** | Synthetic family history and genealogy | `git clone https://github.com/pingel-org/synthetic-family.git` |

Built a knowledge base others could learn from? Open an
[issue](https://github.com/xynoros/docs/issues) to get
it listed here.

## Starting from scratch

**`xynoros init`** births a new KB in place — no clone required. It writes
the permanent did:web identity into the project file at birth (from
`--domain` or your git origin), writes the stack's documents
from `--inference` / `--model` / `--embedding` choices (or
copies the template's with `--from-template`), and refuses rather than
writing documents that cannot start:

```bash
xynoros init --yes --inference anthropic --embedding ollama:nomic-embed-text
```

Or clone the empty template:

| Template | Description | Clone |
|---|---|---|
| **[kb-template](https://github.com/xynoros/kb-template)** | Empty template — start here for a new project | `git clone https://github.com/xynoros/kb-template.git` |

The template holds the folder `xynoros init` writes, and a
`.devcontainer/` that runs its stack in a codespace.

## In a GitHub Codespace

Run a knowledge base on GitHub's machine instead of yours. The same launcher places
a KB stack in a **GitHub Codespace**. One command does several things:
- creates the codespace, or resumes it;
- waits for the stack, which the codespace's own launcher runs;
- forwards the KB and its sign-in service (Keycloak) to local ports.

```bash
xynoros start --runtime codespace --repo Xynoros/kb-template
```

Each codespace KB gets its own pair of local ports: the KB on 4000 (or the
lowest free port above it), and Keycloak on 8080 (or the lowest free port
above it, which the launcher moves the codespace's Keycloak to match). So you
can be signed in to several cloud KBs, and work in them, at once. The summary
names the codespace and both ports; `xynoros status` and `gh codespace list`
show it too.

**A new codespace KB has no users.** Create the first account the way the
start summary says; it prompts for the password, and the account is made by
the launcher inside the codespace:

```bash
xynoros useradd --repo Xynoros/kb-template --email you@example.com
```

Then sign in. The first sign-in asks for your name:

```bash
xynoros login --repo Xynoros/kb-template
```

`xynoros stop --repo <owner/name>` stops the codespace and both forwards.
Compute stops billing; storage bills until GitHub deletes the codespace 30
days after it stopped. `--delete` destroys it now. Every `--repo` command
finds the repo's codespace even when this machine has no record of it — a
codespace whose setup failed during `start` included — so
`xynoros stop --repo <owner/name> --delete` is always the way to remove one.
Prerequisites (the `gh` CLI and an `ANTHROPIC_API_KEY` Codespaces user secret)
are in each KB's README; the raw `gh` recipe is kept there too as the
no-launcher path.
