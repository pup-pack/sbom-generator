# PUP SBOM Generator

[![Marketplace](https://img.shields.io/badge/Marketplace-PUP%20SBOM%20Generator-2088FF?logo=githubactions)](https://github.com/marketplace/actions/pup-sbom-generator)
[![GitHub Action](https://img.shields.io/badge/GitHub-Action-2088FF?logo=githubactions)](./action.yml)
[![Release](https://img.shields.io/github/v/release/pup-pack/sbom-generator?logo=github)](https://github.com/pup-pack/sbom-generator/releases)
[![Repo](https://img.shields.io/badge/repo-GitHub-black?logo=github)](https://github.com/pup-pack/sbom-generator)
[![MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](./LICENSE)

> Opinionated SBOM generation powered by Syft

Part of the PUP Pack (Professional Upkeep of Projects).

## Purpose

Most projects depend on software written by others.
Knowing which components a project uses helps maintainers and users
respond to security advisories, review licenses,
and understand what they are running.

Over time, dependencies are added, updated, and removed.
A list written by hand soon stops matching the project.

A **Software Bill of Materials (SBOM)** is a machine-readable
inventory of software components and dependencies.
Generating SBOMs automatically through GitHub Actions
keeps an inventory for each run.

An SBOM lists components.
It does not report whether they have vulnerabilities
or whether those vulnerabilities can be exploited;
those are separate analyses.

The **PUP SBOM Generator** combines the
**StepSecurity SBOM Action**, which runs **Syft**, with an
opinionated, maintained configuration
developed through practical repository upkeep.

The PUP SBOM Generator:

- Generates SBOMs in two common formats: **SPDX** JSON and **CycloneDX** JSON.
- Records the generator version and SHA-256 digest for each SBOM.
- Uploads separate JSON files, not zip files, as workflow artifacts.
- Submits detected dependencies to GitHub's Dependency Graph (see Note).

NOTE: On GitHub, open your repository **Settings** / **Advanced Security**,
Find **Dependency graph**, and select **On** to ensure the graph is enabled.

## Generate SBOMs for a Repository

Create `.github/workflows/sbom.yml`:

```yaml
name: SBOM

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: write

jobs:
  sbom:
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      - name: Generate SBOMs
        uses: pup-pack/sbom-generator@v0.1.0
```

The `contents: write` permission is required to submit dependencies
to GitHub's Dependency Graph.
The Dependency Graph must also be turned on
in the repository's **Settings** / **Advanced Security**.

The action checks out the repository,
so no separate checkout step is needed.
Because it does a fresh checkout,
files created by earlier steps in the same job
may be removed.
Run it in its own job.

For stronger supply-chain security,
pin the action to a full commit SHA.

## Read the Results

Each run adds a **summary** table to the
workflow run page in the **Actions** tab.
It lists each SBOM with its format and the tool that generated it.

The **Artifacts** section of the same page has four JSON files:

| File                       | Contents                                |
| -------------------------- | --------------------------------------- |
| `sbom.spdx.json`           | SBOM in SPDX format                     |
| `sbom.cdx.json`            | SBOM in CycloneDX format                |
| `sbom.spdx.generator.json` | Generator record for the SPDX SBOM      |
| `sbom.cdx.generator.json`  | Generator record for the CycloneDX SBOM |

SBOMs are not committed to the repository.
GitHub deletes workflow artifacts after the repository's retention period;
download any SBOM you need to keep.

## Limitations

An SBOM includes only the components Syft can detect
in the repository's files.
Dependencies that are not recorded in those files may be missing.

If dependencies cannot be submitted to the Dependency Graph,
the run shows a warning but does not fail.
The SBOMs are still generated and uploaded.

The StepSecurity SBOM Action is free for public repositories.
Private repositories require a StepSecurity subscription.

Artifact names are fixed, so run the action once per workflow run,
not in a matrix.

## See Also

- [Syft](https://github.com/anchore/syft)
- [StepSecurity SBOM Action](https://github.com/step-security/sbom-action)
- [SPDX](https://spdx.dev/)
- [CycloneDX](https://cyclonedx.org/)

## Action

[GitHub Action](https://github.com/marketplace/actions/pup-sbom-generator)

## Annotations

[annotations.md](./.annotations/annotations.md)

## Changelog

[CHANGELOG.md](./CHANGELOG.md)

## Citation

[CITATION.cff](./CITATION.cff)

## License

[MIT](./LICENSE)

## PUP Pack

This GitHub Action is part of the
[Professional Upkeep of Projects (PUP) tools](https://github.com/pup-pack).
