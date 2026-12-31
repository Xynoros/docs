# Releasing

[Developer and contributor guide](README.md) · [All guides](../README.md)

Each repository releases on its own, by its own workflow:

| Repository | What it publishes | Published by |
|---|---|---|
| [images](https://github.com/xynoros/images) | The seven service images, to `ghcr.io/xynoros` | [`publish-service-images.yml`](https://github.com/xynoros/images/blob/main/.github/workflows/publish-service-images.yml), dispatched at the release's `v*` tag |
| [cli](https://github.com/xynoros/cli/blob/main/README.md#releasing) | The `xynoros` launcher's archives for macOS, Linux and Windows, its `.deb` and `.rpm` packages, checksums and SBOMs, on a GitHub Release | [`publish.yml`](https://github.com/xynoros/cli/blob/main/.github/workflows/publish.yml), dispatched at the release's `v*` tag |
| [homebrew-xynoros](https://github.com/xynoros/homebrew-xynoros) | The `xynoros` formula, which builds the launcher from the cli commit it names | a pull request that moves the formula |

Images and cli release in two steps. A person pushes the signed tag `v<version>`, and `release.yml` checks it and publishes nothing: that the tag is the release signer's, on a commit `main` holds, and that `upstream.lock.json` names released upstreams only. Once it passes, a person dispatches the publishing workflow at the tag.

Both are built with a release of the SDK, which [sdk releases on its own](https://github.com/xynolog/sdk/blob/main/CONTRIBUTING.md#releasing).

## The launcher

```bash
gh workflow run publish.yml --repo Xynoros/cli --ref v<version>
```

It checks the tag again, waits for a person to approve it in the repository's `release` environment, and releases the archives, packages, checksums and SBOMs, each attested to that workflow at the tag.

## Container images

Each service image passes these gates before it is pushed, in order. They fail one at a time, so fixing one can reveal the next:

1. **The image is what it should be.** The Rust images are checked to carry no source and to start as documented ([`check-gateway-image.sh`](https://github.com/xynoros/images/blob/main/scripts/check-gateway-image.sh), [`check-document-image.sh`](https://github.com/xynoros/images/blob/main/scripts/check-document-image.sh) for the dispatcher's, the Archivist's, the weaver's, the smelter's, the librarian's and the worker's); the worker's is checked to carry `xynolog-pdfium`, the program that opens a PDF, and the `tesseract` program with its English data too.
2. **Vulnerabilities and secrets.** Trivy scans for `HIGH` and `CRITICAL` findings and fails on any vulnerability that has a fix, and on any secret. No file is skipped and no vulnerability is passed by name.
3. **Licences.** See [Dependencies](DEPENDENCIES.md#licences).

Then the image is pushed with its version, `sha-<commit>` and `latest`, and its build provenance and bill of materials are attested.

The workflow runs at the release's signed tag and refuses any other ref. The version is the one images' `version.json` has there. A dry run builds each image and puts it through the gates, and pushes nothing:

```bash
gh workflow run publish-service-images.yml --repo Xynoros/images --ref v<version> --field dry_run=true
gh workflow run publish-service-images.yml --repo Xynoros/images --ref v<version> --field dry_run=false
```

Each waits for a person to approve it in the repository's `release` environment.

What an operator sees of all this is in [Container Images](../operator/administration/IMAGES.md).

## Related

- [`LOCAL-BUILD.md`](https://github.com/xynoros/images/blob/main/LOCAL-BUILD.md): building the images on your machine
- [Dependencies](DEPENDENCIES.md): advisories, licences, and how a dependency is moved
- [Container Images](../operator/administration/IMAGES.md): tags, and verifying an image
