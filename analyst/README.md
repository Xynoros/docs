<a id="working-in-a-knowledge-base"></a>

# Analyst guide

[All guides](../README.md) · [Quick Start](../QUICK-START.md) · [Connect an AI assistant](AI-APPLICATIONS.md)

You have a report and the studies it cites. You want a colleague to be able to follow a claim back to its source. Start with the passage, check the suggested matches and link the one you can support.

**Need a document to try this on?** [Add a paper and ask a Worker to mark concepts](../QUICK-START.md). If someone else runs your knowledge base, ask them for an account and start below.

## Sign in

From the knowledge base directory, run the following commands. Approve the code in your browser and sign in with your account. The identity provider may ask for your name the first time.

```sh
xynoros login
xynoros browse
```

The second command lists resources and their IDs. For a GitHub Codespace, add `--repo owner/name` to each command. The session renews while the identity provider allows it. Use `xynoros logout` to end it.

## Check a reference

1. **Find the source.** [Search the collection](FEATURES.md#find-a-resource) or [add a file](FEATURES.md#add-a-resource). For a scanned document, check the [language before upload](FEATURES.md#scans-and-the-language-they-are-in).
2. **Read the passage.** Run `xynoros browse RESOURCE_ID --annotations`, replacing `RESOURCE_ID` with the ID from the listing. Compare a proposed reference with the original. You can [add a note](FEATURES.md#read-and-annotate) or [ask a Worker to find more references](FEATURES.md#let-a-worker-annotate-then-review).
3. **Check the match.** A reference can mark a phrase before it has a destination. [Ask for candidates and inspect the context](FEATURES.md#references). If two papers have a similar title, check the authors and date before choosing one. Leave it unresolved if neither fits.
4. **Link the evidence.** Use `xynoros bind` with the source, annotation and target IDs. Browse the source’s annotations again to confirm the link. A colleague can now follow the same reference.

## The terminal and AI applications

The terminal and an [MCP client](AI-APPLICATIONS.md) work on the same record. The client uses your existing sign-ins and acts as you. A Worker that takes a delegated job has its own identity. Check the author of an annotation when reviewing the result.

[Follow changes as they happen](FEATURES.md#follow-what-happens) or [read the event log](https://github.com/xynolog/docs/blob/main/FILES-YOU-OWN.md) to see who did what. The record stays with the sources in Git.

## Continue the work

- [Define the concepts you track](FEATURES.md#entity-types-and-tag-schemas) or [generate a summary from a source](FEATURES.md#generate-a-resource-from-another).
- [Prepare a collection for delivery](../operator/DELIVERY.md) or [build an application](../contributor/README.md).
- [See all analyst commands and examples](FEATURES.md) and the [launcher manual](https://github.com/xynoros/cli/blob/main/README.md).

## If something is in the way

If a tool asks you to sign in again, run `xynoros login` for that knowledge base. If the local stack won’t start, check [local network access on macOS](../operator/LOCAL-XYNOLOG.md#local-network-access) or [troubleshoot the stack](../operator/administration/TROUBLESHOOTING.md).
