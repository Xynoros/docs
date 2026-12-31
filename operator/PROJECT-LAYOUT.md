# What is in a knowledge base

[Operator guide](README.md) · [All guides](../README.md)

A knowledge base is a directory managed by both `git` and Xynoros. Your resource files live directly in its root, beside `.xyno/`, which holds the knowledge base's identity, the documents describing its stack, its event log, the messages of its conversations, and the texts read out of its PDFs. All of it is meant to be committed.

This page is what an operator needs to recognize and commit. How Xynoros reads and writes these files, and where everything derived from them is kept, is in [where a knowledge base lives on disk](../architecture/FILESYSTEM.md).

## Directory Structure

```
my-kb/
├── .xyno/
│   ├── config.yaml                     # Name and permanent identity (commit)
│   ├── resources/                      # Event log: a stream for each resource, beside the texts of PDFs (commit)
│   │   └── {ab}/{cd}/{resourceId}/
│   │       ├── events-000001.jsonl
│   │       └── {contentChecksum}.json  # The text of a PDF, with the place of each word
│   ├── vocabulary/                     # Event log: entity types and tag schemas (commit)
│   │   └── events-000001.jsonl
│   ├── principals/                     # Event log: a stream for each person and agent (commit)
│   │   └── {ab}/{cd}/{hash}/
│   │       └── events-000001.jsonl
│   ├── conversations/                  # Event log: a stream for each conversation, beside its messages (commit)
│   │   ├── {ab}/{cd}/{conversationId}/
│   │   │   ├── events-000001.jsonl
│   │   │   └── {resourceId}            # A message
│   │   └── given/
│   │       └── {contentChecksum}       # Instructions or tool definitions a model was given
│   └── stack/                          # What the knowledge base needs to run (commit)
│       ├── knowledge-base.yaml
│       ├── index.yaml
│       └── inference/
│           ├── anthropic.yaml
│           └── ollama-gemma.yaml
├── README.md                           # Optional, but recommended
└── <your content>                      # Resource files — any structure you choose
```

### The project file

The project file: the knowledge base's name, whether git stages its changes, and its permanent `did:web` domain, which is stamped into every event. Commit it: it is who the knowledge base is. See [Configuration](administration/CONFIGURATION.md#the-project-file).

### The event log

An append-only record of everything that has happened in the knowledge base. It is a set of streams, each the events of one thing, in files named `events-NNNNNN.jsonl`:

| Folder in `.xyno/` | What its streams record |
|---|---|
| `resources/{ab}/{cd}/{resourceId}/` | One for each resource: its creation, annotations, tag changes, moves, and job lifecycle. The texts read out of a PDF are files beside it. The files you add stay where you put them |
| `vocabulary/` | One for the knowledge base: each entity type and tag schema added to its vocabulary |
| `principals/{ab}/{cd}/{hash}/` | One for each person and agent: what they are called. `{hash}` is made from their DID, which the events in it state |
| `conversations/{ab}/{cd}/{conversationId}/` | One for each conversation: its name, its turns, and each run of a model that answers one, with the tools it called. The messages are files beside it, each a resource with a stream of its own |

The two 2-character folders come from a hash of the resource's id, the DID or the conversation's id, so that no single folder grows too large ([Identifiers and shards](https://github.com/xynolog/protocol/blob/main/contract/ARCHIVIST.md#identifiers-and-shards)).

Commit all of it to git alongside your resource files, so the full history travels with the repository. A knowledge base last run by images 26.12.1 or older has a folder `events/` in place of `resources/`, and newer images don't start on it: [what to do first](administration/MAINTENANCE.md#from-images-26121-or-older).

Each line is one JSON event, and each annotation in it a W3C Web Annotation, so the log reads with any JSON tool and no Xynoros running: [Your knowledge base is files you own](https://github.com/xynolog/docs/blob/main/FILES-YOU-OWN.md#reading-it-with-no-xynos-logos-running) has recipes.

### The texts of PDFs

A worker reads the text out of each PDF once, and adds it to the PDF's resource as one more file: JSON, with each word and its place on its page, or the reason why there is no text. The file is beside the resource's events, and is named by the checksum of the PDF it was read from. Annotations quote it, and the search index is made from it. Nothing makes the same one again, so commit it. See [Anchoring](https://github.com/xynolog/docs/blob/main/architecture/ANCHORING.md#the-pipeline).

### The stack's documents

The stack's documents, each a YAML document held to its schema in [`protocol/definitions/schemas/stack/`](https://github.com/xynolog/protocol/blob/main/definitions/schemas/stack/README.md): the knowledge base's own services and the issuer it trusts (`knowledge-base.yaml`), its indexes (`index.yaml`), and under `inference/` one document per way of serving its models, usually one per provider. The workers that do its jobs are shared, and so is their document (`xynoros settings worker`). So is the Keycloak the launcher runs for every knowledge base that names `shared` as its issuer, each in a realm of its own (`xynoros settings issuer`). `xynoros init` writes them; `xynoros start --config <name>` picks the Inference document a start runs. A document states no machine address and no secret, so it is safe to commit and works on any machine. See [Configuration](administration/CONFIGURATION.md#the-stacks-documents).

### Resource files

Resource files (documents, images, PDFs, etc.) live anywhere in the project root except a hidden place: a path with a file or folder name that begins with `.`, such as `.github/page.md` or `notes/.draft.md`, is refused. Their location is recorded as a `file://`-prefixed URI in the event log. When you create a resource via the UI or CLI you choose where in the project to save it.

You can organise files to suit the domain. Here are two possible layouts.

- Public-domain literature, organised by author and work
  ```
  authors/Aeschylus/Four_Plays_by_Aeschylus/sections/Prologos.txt
  authors/Aeschylus/Four_Plays_by_Aeschylus/places/Scythian_steppe.md
  ```
- A fictional family dataset, split by content type
  ```
  bios/
  generated/
  photos/
  ```

Xynos Logos leaves the directory layout to you. The path you choose at creation time is recorded
as the `storageUri` of the resource's [display](../architecture/FILESYSTEM.md#content), the file
that is its content. Any further file the resource holds has a `storageUri` of its own.
The event log is append-only, so the creating event's path never changes — but the location
the projection serves is **maintained across moves**: a later `yield:moved` relocates it,
and reads through `getStorageUri(resource)` follow.

## What lives outside it

Everything derived from the record, and every secret, is kept outside the knowledge base and never committed: in XDG directories on Linux, and in each other system's own equivalent. See [the launcher's manual — Where the launcher keeps its files](https://github.com/xynoros/cli/blob/main/README.md#where-the-launcher-keeps-its-files) for the full table.

## Example

A knowledge base after two resources have been added:

```
% ls -A
.xyno  authors  data  README.md

% find .xyno -type f | sort
.xyno/config.yaml
.xyno/principals/52/15/54f82a7d21f577abcfcae0b700ed9f749b02abfc1cfd0c8e3a2762267602e43b/events-000001.jsonl
.xyno/resources/50/fa/47488f8a27471bf16f33aba56af90d12/events-000001.jsonl
.xyno/resources/66/71/1ed8b4936cfad473c2a7b14c22a945c0/events-000001.jsonl
.xyno/stack/index.yaml
.xyno/stack/inference/anthropic.yaml
.xyno/stack/inference/ollama-gemma.yaml
.xyno/stack/knowledge-base.yaml
.xyno/vocabulary/events-000001.jsonl

% git log --oneline
9f12ab3 Add Aeschylus resources + initial annotations
8c001a7 xynoros init
```

Each of the two resources has a stream, and so does the one person who has written here. The vocabulary's is there from the first start, which adds the default entity types. All of them are committed, the same as everything else.

## Creating one

Give the knowledge base its own Git repository, separate from the launcher and service source code. The launcher pulls the [published container images](administration/IMAGES.md) and supplies their configuration at startup. You don’t need to build any images.

### From scratch

```bash
mkdir my-kb && cd my-kb
xynoros init
```

`xynoros init` runs `git init` if needed, validates the stack documents before writing them and stages the new files. The knowledge base’s permanent `did:web` identity comes from `--domain`, a GitHub origin or an interactive prompt. For example, a GitHub origin of `owner/my-kb` supplies `owner.github.io:my-kb`.

For a noninteractive start in an empty directory, replace the example domain with your own. This example uses Anthropic for inference and Ollama for embeddings. See the [Quick Start](../QUICK-START.md#2-configure-settings) for credentials and a local model option.

```bash
xynoros init --yes --domain example.com:my-kb --inference anthropic --embedding ollama:nomic-embed-text
```

Use `--model` to select a specific inference model. With `--yes`, you can omit `--domain` only when the launcher can derive the identity from the GitHub origin.

### From a template

Choose **Use this template** on [Xynoros/kb-template](https://github.com/Xynoros/kb-template) to create a new repository on GitHub. To inspect the empty template locally, clone it with `git clone https://github.com/Xynoros/kb-template.git`.

To start a new knowledge base locally with the template’s stack configuration, run `xynoros init --from-template --devcontainer` in a fresh directory. The launcher gives the knowledge base its own identity. The optional `--devcontainer` flag also copies the files needed to [run in a GitHub Codespace](administration/DEPLOYMENT.md#on-a-hosted-machine).

## Related

- [Running knowledge bases on your computer](LOCAL-XYNOLOG.md): starting a stack for a knowledge base
- [Configuration](administration/CONFIGURATION.md): what the project file and the stack's documents hold
- [Where a knowledge base lives on disk](../architecture/FILESYSTEM.md): the event log, the views, and what rebuilds what
- [Xynoplex](https://github.com/Xynoplex/knowledge-bases) lists public knowledge bases you can clone and run.
