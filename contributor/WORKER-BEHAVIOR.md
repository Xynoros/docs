# Worker behavior

[Developer and contributor guide](README.md) · [All guides](../README.md)

A Worker does the jobs a knowledge base's people ask for, and it can be made to do each of them in any way a developer wants: with another prompt, another model, a program of its own, or no model at all. This page is how the Worker takes a job, where what it does with one is written, what the dispatcher has to know of it, and how to try a change.

The Xynos Logos protocol defines the eight verbs, the supported jobs and the parameters each accepts. See [Kinds of job](https://github.com/xynolog/docs/blob/main/contributor/KINDS-OF-JOB.md).

## What needs a change in Protocol, and what doesn't

**None of these does.** They change how a job is done, and nobody else has to know:

| What you want | Where it is made |
|---|---|
| Other instructions, another density, tone or language | The job, when it is asked for: `xynoros mark --delegate --help` and `xynoros yield --delegate --help` list what each takes |
| Other things looked for: your entity types, your tag schemas | The knowledge base: a linking job takes any entity type it has, and a tagging job any tag schema |
| Another model or provider for a job, or some jobs left to one worker and the rest to another | [An engine](#give-it-an-engine), in a document |
| Another prompt, more or fewer calls to the model, other pieces of the text, another reading of the reply, a program run in place of a model | [The Worker's code](#where-its-behavior-is) |
| A provider that Protocol names and the Worker makes no client of yet, `vllm` or `llamacpp` | The Worker's code: a driver in `inference-drivers` |
| A worker of your own, in another language or on another machine | [A worker of your own](#a-worker-of-your-own) |

**Each of these does**, because everyone with a part in a job reads the same description of it:

- a new kind of job: a new motivation of `mark`, something new for `yield` to make, or a job of a verb that has none;
- a new parameter of a job there is;
- a new progress code, or a new count in a job's result;
- a type of file read for its text that Protocol doesn't list among those whose text is derived ([`derived_text_media_type.ml`](https://github.com/xynolog/protocol/blob/main/definitions/schemas/components/schemas/derived_text_media_type.ml));
- a provider that [`inference_provider.ml`](https://github.com/xynolog/protocol/blob/main/definitions/schemas/components/schemas/inference_provider.ml) doesn't name.

They are made in Protocol first, and [what is left to do here](#a-kind-of-job-that-is-new) comes after.

**The Worker that Xynoros releases is held to more.** Protocol states rule by rule what a Worker service asks its model and what it makes of the reply ([WORKER-SERVICE.md](https://github.com/xynolog/protocol/blob/main/contract/WORKER-SERVICE.md)), down to the exact text of each prompt ([`prompt_cases.ml`](https://github.com/xynolog/protocol/blob/main/definitions/tables/worker/prompt_cases.ml)), and tests in images hold ours to it. So a change to a prompt or to how a reply is read, made in images' `main`, goes with a change to that document and its tables. A Worker you build and run for yourself is held only to what every worker promises, [WORKER-CONTRACT.md](https://github.com/xynolog/protocol/blob/main/contract/WORKER-CONTRACT.md).

## How the Worker takes a job

The Worker is one process that serves every knowledge base its document names. At each it signs in as an agent, and runs one **engine** for each entry of that knowledge base's `engines`: a provider and a model, with the jobs it does (`jobs`), or, with no model, the types of file it reads for their text (`reads`).

- **It says what it takes.** An engine's `jobs` are filters over a job's description, and it takes the jobs they match and no other.
- **It pulls.** An idle engine asks the dispatcher for the next job among those, holds one at a time, and waits when there is none. An announcement wakes it and reserves nothing: the dispatcher alone says who holds a job, so any number of workers share a queue.
- **It has the job done, and says how it ended.** `hold`, in [`held_job.rs`](https://github.com/xynoros/images/blob/main/packages/rust/worker-agent/src/held_job.rs), hands a `mark` job to `mark`, a `yield` job for a resource to `generate`, and one for a text to `give_text`, and settles it as completed, failed or let go of. A job it has nothing for fails, and no second attempt is made.

[`images/worker`](https://github.com/xynoros/images/blob/main/worker/README.md) says the rest: what it talks to, what one knowledge base's trouble stops, and its document.

## Where its behavior is

The Worker is Rust. The program that starts it is in [`images/worker`](https://github.com/xynoros/images/tree/main/worker). What it does around a job is the crate `xynolog-worker-agent`, in [`images/packages/rust/worker-agent`](https://github.com/xynoros/images/tree/main/packages/rust/worker-agent/src), and what it does with one is the crate `xynolog-worker-jobs`, in [`images/packages/rust/worker-jobs`](https://github.com/xynoros/images/tree/main/packages/rust/worker-jobs/src). Nearly every change of behavior is in the second:

| To change | Look in, under `images/packages/rust` |
|---|---|
| What a `mark` job says to its model | `worker-jobs/src/prompts.rs` |
| What it asks to be answered in, and what it reads of the reply | `worker-jobs/src/answer_formats.rs`; `worker-jobs/src/parsers.rs`, and `worker-jobs/src/mentions.rs` for a linking job |
| How a job is divided, and what each kind makes of what it finds | `worker-jobs/src/mark/`: the job handed to its kind (`mod.rs`), one walk over the text asking for one thing (`unit.rs`), and each kind's units (`passages.rs`, `linking.rs`, `tagging.rs`) |
| The pieces of a text a model is asked about, and what is done with a reply that is cut off | `worker-jobs/src/chunk_plan.rs`, `worker-jobs/src/chunk_size.rs` |
| What a generated document is written from and as | `worker-jobs/src/generation/`: its prompt (`prompt.rs`), what it cites (`cited.rs`), a PDF (`pdf.rs`) |
| How a PDF is read for its text | `worker-jobs/src/text.rs`, and the crates that open it: `pdf-text`, `pdfium-reader`, `tesseract` |
| How a provider is asked | `inference-drivers`, a module for each |

Each module says at its head what it is, and [the crate's README](https://github.com/xynoros/images/blob/main/packages/rust/worker-jobs/README.md) lists the rest.

### What every kind of mark job keeps to

A kind's units read nothing and send nothing themselves. The text is read before them (`source.rs`), and what they commit, checkpoint and report goes through the held job (`work.rs`). Change what a unit asks and what it makes, and keep these, or a job that is retried, cancelled or watched goes wrong:

- **It commits a piece at a time, and never answers annotations for someone else to write.** Each piece's annotations are committed with the cursor that piece leaves its unit at, in one step (`commit`, in `mark/mod.rs`). The commit is awaited, and the checkpoint is said only once it returns, so a cursor never states more than the record holds and a later attempt takes the unit up where it stood.
- **It builds an annotation only with `Source::annotation`.** The source knows the resource and how a span is anchored for its media type, and refuses a span that is not the text's. The body is the kind's to give, one body or a list of them, as the spec states one ([`AnnotationBodies`](https://github.com/xynolog/protocol/blob/main/definitions/schemas/components/schemas/annotation_bodies.ml)). An annotation's `id` is worked out from what it is, so the same span found twice is one annotation.
- **It names its units.** A unit is the grain a job checkpoints at: the job's motivation for a job of one unit, an entity type for linking, a category for tagging. Its counts begin at the cursor the job was claimed with, so a resumed job's result is the whole text's.
- **It stops for a cancellation after the piece it is on,** answers the units it had finished, and reports nothing more.
- **It reports with `Reports::say`** (`reports.rs`), which is not awaited: a percentage and a code. What describes the whole job is said again in every report, because whoever follows a job holds only the last one.
- **It never states who asked.** Who asked for the job is the record's to say, from the job a commit cites.
- **What stops it is a `WorkError`.** Whatever error its work ends in fails the job, and a `DeterministicJobError` fails it as a failure no second attempt can mend.

## What the dispatcher has to know

Of a job done another way, nothing. The dispatcher queues every kind of job alike and gives each to a worker whose filters match it. It knows no prompt, and no model but as what a worker says it uses, so any of the changes above that needs none in Protocol needs none in the dispatcher.

What it does know is what may be asked. `admit`, in [`admission.rs`](https://github.com/xynoros/images/blob/main/packages/rust/dispatcher-handlers/src/admission.rs), checks each kind of job before it is queued. It refuses a linking job for an entity type the knowledge base doesn't have, and a tagging job whose `schemaId` names none of its tag schemas. It adds that schema to the tagging job it hands over, so that a worker needs no registry. It adds nothing to a highlighting, commenting or assessing job. [JOBS.md § `job:create`](https://github.com/xynolog/protocol/blob/main/contract/JOBS.md#jobcreate) states each check and its refusal, and Protocol's dispatcher suite holds ours to them.

How often a job is tried again is Protocol's, in [`budgets.ml`](https://github.com/xynolog/protocol/blob/main/definitions/tables/jobs/budgets.ml): one retry for a `mark` job, and one for each thing a `yield` job yields. A `mark` job that is tried again reads the same text and takes up where its checkpoint left it. A `yield` job asks its model again, but one whose resource is made is not tried again: a second run would be another document.

## Give it an engine

An Inference document of the knowledge base says which engine, a provider and a model, software does a job with, keyed as a job is described ([Configuration § Inference](../operator/administration/CONFIGURATION.md#inference)): a `mark` job of a motivation is done with `jobs.mark.<motivation>`, and a `yield` job that makes a resource with `jobs.yield.resource`. A job with no engine there is done by no software worker, but for the `yield` job that reads a PDF for its text, which takes no model.

The Worker reads no document of a knowledge base. The launcher writes the engines, as the Inference document states them, into two documents: the Archivist's, which answers the knowledge base's engines, and the Worker's ([`WorkerConfig`](https://github.com/xynolog/protocol/blob/main/definitions/schemas/worker/worker_config.ml)), in which each engine's `jobs` are the filters of the jobs the Worker does with it. The filters are derived from the generated types ([`archivistdoc.go`](https://github.com/xynoros/cli/blob/main/internal/launcher/archivistdoc.go), [`workerdoc.go`](https://github.com/xynoros/cli/blob/main/internal/launcher/workerdoc.go)), and `TestEveryEngineJobHasAFilter` holds that every job the engines have is given a filter that names it.

A second worker, with models of its own for the jobs you choose, is [`xynoros worker add`](../operator/administration/CONFIGURATION.md#adding-a-worker). Which of them does a job isn't configured: whoever takes it, unless it was asked of somebody by name.

## Try it

1. **Test it with nothing running.** The test plays the gateway, the dispatcher and the record over the SDK's doubles (`worker-jobs/src/testing.rs`), hands a job over by a real claim, and gives it a model that the test scripts. The tests in `worker-jobs/tests/jobs/mark` hold what a job asks, commits, checkpoints and reports, and how it ends: `kinds.rs` what is said of every kind, `pieces.rs` the walk over a text, `cancelling.rs` where a job stops, and a file of a kind's own, such as `tagging.rs`, what only that kind does. In images, `make test-rust` runs them. `prompt_cases.rs` and `parser_cases.rs` run Protocol's tables, and fail on a prompt or a reading that isn't what Protocol states.
2. **Build its image**: `make worker` in images, which tags `ghcr.io/xynoros/xynolog-worker:local`.
3. **Run it.** Name that image in the workers' document, whose path `xynoros settings worker --path` prints, and start the worker again. No release built a `:local` image, so it runs unverified, and the start says so ([Local development](LOCAL-DEVELOPMENT.md)).

   ```bash
   xynoros start --worker local
   xynoros mark --delegate <resourceId> --motivation highlighting --instructions "Mark every date."
   xynoros logs --worker local
   ```

4. **Hold it to Protocol**, if it is to be released: `scripts/test-service-suites.sh worker` in images builds what the Worker service's suite needs and runs it against the image, and `make test-service-suites` does so for every service's ([Testing](TESTING.md#running-tests)).

Every worker of a machine runs the image that document names, and the launcher runs no image but a release's or a `:local` one ([Images](../operator/administration/CONFIGURATION.md#images)). To keep a Worker of your own beside the released one, or to run it on another machine, start it yourself.

## A worker of your own

A worker needn't be this one. Whoever can sign in to a knowledge base may take its jobs, in any language, with whatever the author wants behind it.

- **On an SDK.** The [`xynolog-worker` skill](https://github.com/xynolog/sdk/blob/main/skills/xynolog-worker/SKILL.md) builds one in TypeScript, in Rust and in Python.
- **From this one.** An image you build of `images/worker` runs on any host that reaches the gateway, the issuer and its provider, with a document of its own ([Configuration](https://github.com/xynoros/images/blob/main/worker/README.md#configuration)).

Either is let in by its key: [Admitting a worker someone else runs](../operator/administration/AUTHENTICATION.md#admitting-a-worker-someone-else-runs). To have it do a job that the knowledge base's own worker does now, take that job's engine out of the Inference document, or [switch that worker off](../operator/administration/CONFIGURATION.md#adding-a-worker); while both take a job, whichever claims it first does it.

## A kind of job that is new

A new kind begins in Protocol, and then in the SDK ([Adding a kind](https://github.com/xynolog/docs/blob/main/contributor/KINDS-OF-JOB.md#adding-a-kind)). Once a release of the SDK has it, this is what is left here. Images and cli each take the SDK's generated types at the release their `upstream.lock.json` names, and generate none of their own. For a `mark` job of a new motivation:

| Step | Where | What fails when it is left out |
|---|---|---|
| **Admit it.** `admit` matches every member of `MarkJobParams`: say what it checks for the new one and what it adds. A job with nothing to check joins the members that add nothing | `images/packages/rust/dispatcher-handlers/src/admission.rs` | The dispatcher's build |
| **Do it.** A prompt, the element a reply is an array of and its reader, a module of units in `mark/`, and a `DetectionLabel` in `telemetry.rs`. The cutting of pieces, the budget, the halving of a piece whose answer cannot be used and the bound on a call are shared, and a new job writes none of them | `images/packages/rust/worker-jobs/src` | The Worker's build: `Marking::done`, in `mark/mod.rs`, names every member |
| **Word it.** The noun an annotation of the motivation is called by (`markNouns`), the words of a new progress code (`progressText`), and a flag of `xynoros mark --delegate` for a parameter that has none | `cli/internal/launcher/verbs`: [`mark.go`](https://github.com/xynoros/cli/blob/main/internal/launcher/verbs/mark.go), [`job.go`](https://github.com/xynoros/cli/blob/main/internal/launcher/verbs/job.go) | `TestEveryMotivationHasItsNoun`, for the noun |
| **Give it an engine.** Nothing in the launcher is written for a new motivation: the filters follow the generated engines | The knowledge base's Inference document | No software worker does the job |

There is no type for a kind of job, and nothing to register. A job of another verb takes the same steps, with its branch in `hold`, and its resource said in `admission.rs`.

## Related

- [Kinds of job](https://github.com/xynolog/docs/blob/main/contributor/KINDS-OF-JOB.md): what can be handed to a worker, and what is required of one
- [`images/worker`](https://github.com/xynoros/images/blob/main/worker/README.md): the Worker's image, and how it is run
- [The workers](../operator/administration/CONFIGURATION.md#the-workers): the ones a machine runs, and what each does
- [Local development](LOCAL-DEVELOPMENT.md): running a stack on images you built
- [Testing](TESTING.md): the suites, and what CI gates
