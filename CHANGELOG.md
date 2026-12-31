# Changelog

<!-- markdownlint-disable MD013 (long line) -->
<!-- markdownlint-disable MD024 (repeated sections) -->

All notable changes to this project will be documented in this file.

The format is based on **[Keep a Changelog](https://keepachangelog.com/en/1.1.0/)**
and this project adheres to **[Semantic Versioning](https://semver.org/spec/v2.0.0.html)**.

---

## [Unreleased]

---

## [0.1.0] - 2026-12-30

### Added

- Composite GitHub Action that generates SBOMs in SPDX JSON and CycloneDX JSON formats
  using `step-security/sbom-action` v0.24.4.
- Submission of detected dependencies to GitHub's Dependency Graph.
- Generator record for each SBOM with the tool version and document digest.
- SBOMs and generator records uploaded as four separate JSON workflow artifacts.
- GitHub Actions pinned to commit SHAs.

---

## Notes on Versioning and Releases

- We use **SemVer**:
  - **MAJOR** - breaking changes
  - **MINOR** - backward-compatible additions
  - **PATCH** - fixes, documentation, tooling
- Versions are driven by git tags.
- Tag `vX.Y.Z` to release.

## Release Procedure

Follow these steps when creating a new release.

### Task A. Configure repository settings

Complete this once for each repository, before the first push.
On GitHub, open repository **Settings** / **Advanced Security**
and:

1. Find **Private vulnerability reporting**, and **Enable**.
2. Find **Dependency graph**, select **On**.
3. Find **Tools / CodeQL analysis**, select **On**.
4. Find **Secret Protection**, and **Enable**.
5. Find Secret **Push Protection**, select **On**.
6. Click **Save Changes**.

### Task 1. Update release metadata

1. Update `CITATION.cff`: change `version` and `date-released`
2. Update `CHANGELOG.md`: move from unreleased, add entry, update links

### Task 2. Set Up & Validate

Required. Update GitHub Actions and
pin all action references to specific vx.y.z SHAs.
Then audit the resulting GitHub configuration
for security findings.
Informational/ignored and some suppressed are fine.

```shell
$env:GITHUB_TOKEN = gh auth token
uvx pup-up@latest --write
uvx gha-tools@latest autoupdate --pin=all -s specific --write action.yml .github/workflows
uvx zizmor@latest action.yml .github/
```

Recommended (may require extra tooling):

```shell
uvx cffconvert --validate
npx markdownlint-cli2 --fix
```

### Task 3. Commit, push, tag

```shell
git add .
git commit -m "Prepare X.Y.Z"
git push -u origin main
```

Verify actions run on GitHub. After success
the following commands are the equivalent of:

```shell
# git tag vX.Y.Z -m "X.Y.Z"
# git push origin vX.Y.Z
```

```shell
uvx cffconvert --validate
if ($LASTEXITCODE -ne 0) { throw "Repository validation failed" }

$version = (Select-String -Path CITATION.cff -Pattern '^version:\s*"?([^"\s]+)').Matches.Groups[1].Value
if ($LASTEXITCODE -ne 0 -or -not $version) { throw "Cannot read project version" }

$tag = "v$version"

git tag -a $tag -m $version
if ($LASTEXITCODE -ne 0) { throw "Tag creation failed" }

git push origin $tag
```

### Task 4. Verify Publication

Verify that the GitHub Release succeeded.

### Task 5. Publish to GitHub Marketplace

For MAJOR and MINOR releases. PATCH tags have no GitHub Release,
so they are not listed.
Before the first release, complete the one-time setup below.

The release workflow creates the GitHub Release but does not list it in the Marketplace.
List it manually:

1. On GitHub, open **Releases**, select the new release, and select **Edit** (pencil icon).
2. Select **Publish this Action to the GitHub Marketplace**.
3. Fix any problems reported. Continue when it says "Everything looks good!"
4. Choose a **Primary Category** and, optionally, **Another Category**.
5. Select **Update release**. Complete two-factor authentication if asked.
6. Open the Marketplace page and verify the name, description, README, and version.

## Marketplace Setup (First Release Only)

Complete these steps once for each action repository.

1. Verify that the repository is public.
2. Turn on private vulnerability reporting. It is set separately for each repository.
   Open **Settings** / **Advanced Security** and, next to **Private vulnerability reporting**,
   select **Enable**. If the button says **Disable**, it is already on.
3. Verify that one `action.yml` is at the repository root,
   with `name`, `description`, and `runs`.
4. Choose a unique `name`. It must not match an existing Marketplace action or category,
   a GitHub feature, or another GitHub user or organization.
   To check, open `https://github.com/marketplace/actions/NAME`,
   with the name in lowercase and hyphens for spaces. A 404 page suggests it is available.
5. Optional. Add `branding` to `action.yml` with an `icon` and a `color`.
6. Verify that `README.md` shows a complete example workflow, including permissions.
7. Turn on two-factor authentication for the publishing account.
8. As an organization owner, accept the GitHub Marketplace Developer Agreement.
   The release page links to it when it has not been accepted.

See [Publishing actions in GitHub Marketplace](https://docs.github.com/en/actions/how-tos/create-and-publish-actions/publish-in-github-marketplace)
and [branding](https://docs.github.com/en/actions/reference/workflows-and-actions/metadata-syntax#branding).

To remove a listing, edit each published release and clear the Marketplace option.

## Delete an Incorrect Tag (Only As Needed)

Use only to correct an erroneous tag, not to retry a failed workflow.
Do not reuse versions already archived by Zenodo.

```shell
git tag -d vX.Y.Z
git push origin :refs/tags/vX.Y.Z
```

## Links

[Unreleased]: https://github.com/pup-pack/sbom-generator/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/pup-pack/sbom-generator/releases/tag/v0.1.0

<!-- markdownlint-enable MD013 (long line) -->
<!-- markdownlint-enable MD024 (repeated sections) --> -->
