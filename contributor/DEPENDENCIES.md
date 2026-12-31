# Dependencies

[Developer and contributor guide](README.md) · [All guides](../README.md)

How the dependencies of the services and the launcher are kept current, and what is checked of them. The SDK's are in the [Xynos Logos dependency guide](https://github.com/xynolog/docs/blob/main/contributor/DEPENDENCIES.md), with [how the SDK's packages depend on each other](https://github.com/xynolog/docs/blob/main/contributor/DEPENDENCIES.md#how-the-sdks-packages-depend-on-each-other).

## Dependabot

Each repository's `.github/dependabot.yml` names the ecosystems Dependabot updates there ([images'](https://github.com/xynoros/images/blob/main/.github/dependabot.yml), [cli's](https://github.com/xynoros/cli/blob/main/.github/dependabot.yml)), and every Dependabot pull request is labelled `dependencies`. An ecosystem's updates are one group, proposed on the 1st and the 15th of a month, with one pull request open at a time. A release is a week old before it is proposed, and a major one a month where the ecosystem says which are. A security update is proposed when its advisory is published.

**The SDK moves by its pin.** `upstream.lock.json` in images and in cli names the SDK's release, by version, commit and checksum, and images' Dependabot leaves alone the workflow that moves with it.

**A new model catalogue is made again.** The Worker's and the Librarian's images carry a catalogue made from an npm package that images pins, and an update of the package doesn't pass CI until [the catalogue is made from it](https://github.com/xynoros/images/blob/main/packages/rust/inference/README.md#the-model-catalogue).

## Advisories

images and cli check every lockfile they track against the OSV database with [`advisories.py`](https://github.com/xynoros/build-tools/blob/main/advisories.py) from build-tools. A finding fails the run unless the repository's `advisories.toml` ignores it with the reason it cannot reach what the repository ships, and an ignore that matches no finding fails it too, so none outlives what it was about.

When you move a dependency for an advisory, target the newest fixed release, not the first one that cleared it: patched versions routinely draw advisories of their own.

## Lockfiles

**Regenerate a lockfile with its package manager, never by hand.** Run it in the container the repository's `Makefile` uses, as its toolchains run there.

## Licences

The service images pass a licence policy before they are published. [`scripts/check-image-crates.mjs`](https://github.com/xynoros/images/blob/main/scripts/check-image-crates.mjs) reads the crates each binary links, and the publish workflow reads each image's bill of materials for packages installed from npm or PyPI, of which they have none. [`.github/licenses/exceptions.txt`](https://github.com/xynoros/images/blob/main/.github/licenses/exceptions.txt) records what a person read where the scanner could not say: the licence of a package that states none, and a licence a package states under a name SPDX does not have. It answers for nothing the scanner did name, and what it supplies is held to the same allowlist.

## Related

- [Release](RELEASE.md): what is published, and the gates an image passes first
- [Testing](TESTING.md#continuous-integration): what CI checks
- [Container Images](../operator/administration/IMAGES.md): verifying a published image
