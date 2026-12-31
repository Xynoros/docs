# Deliver a knowledge base to a customer

[All guides](../README.md) · [Operator guide](README.md) · [Backup and restore](administration/BACKUP.md)

A data vendor can ship a collection that a customer can read offline or run with Xynoros. The customer receives the sources, annotations, links and event history. Choose a Git repository for ongoing updates or an archive for a single release.

## Decide what the customer should receive

For example, a collection of research papers might include annotations for dataset names and links to particular releases. Pick one paper and record a passage, its annotation and the dataset it should point to. Give the customer this example so they can check the delivery.

- **Source files and history.** Review the [project layout](PROJECT-LAYOUT.md) together with the [event log](../architecture/FILESYSTEM.md#the-event-log). Check extracted PDF text, conversations and attribution as well as the visible sources. [Archiving a resource](../analyst/FEATURES.md#archive-a-resource) leaves it in the record.
- **Access.** A customer with the files can read the collection directly. For hosted access, check the [access model](administration/SECURITY.md) first. Everyone who can sign in to a knowledge base can read and write its content.
- **Release notes.** Include the collection version, source provenance, terms of use, model requirements and the result of your example check. If parts of the working history are private, prepare a separate collection with the intended material.

## Choose a delivery method

**Git repository.** Review the files and commit history available to the recipient. Share a specific commit or tag so you both know which version to test. For a public collection, you can [suggest it for the Xynoplex directory](https://github.com/Xynoplex/knowledge-bases/issues/new).

**Archive.** From a local knowledge base, finish any pending work and stop writes before exporting. Write the archive outside the project and inspect the file list.

```sh
xynoros export --output ../collection-v1.tar.gz
tar -tzf ../collection-v1.tar.gz
```

**Check ignored and untracked files.** The launcher walks the working directory, including files Git ignores. It skips the Git metadata by default. Inspect the contents as well as the filenames before sharing. If you deliberately include Git history with `--with-git`, review that history and the repository configuration too.

## Test a copy as the recipient

On a separate test machine or in an isolated environment, use an empty destination. From the directory containing the archive, run the following commands.

```sh
xynoros import collection-v1.tar.gz --root collection-v1
cd collection-v1
```

1. **Without running services**, open the sample file and [inspect the JSON record](https://github.com/xynolog/docs/blob/main/FILES-YOU-OWN.md). Check that the source and its event history arrived together.
2. **With Xynoros**, review the [model configuration](LOCAL-XYNOLOG.md#choose-a-config) and supply the recipient’s own credentials. [Start the stack and create an account](../QUICK-START.md#4-start-it). The archive excludes the issuer’s accounts, pending jobs and external indexes.
3. **Repeat the example.** [Find the paper and check its reference](../analyst/README.md#check-a-reference). Confirm that the link still points to the expected dataset release. Repeat this check when you publish an update.
