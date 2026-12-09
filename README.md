# Intro Skipper Action

[![CI](https://github.com/intro-skipper/intro-skipper-action-ts/actions/workflows/ci.yml/badge.svg)](https://github.com/intro-skipper/intro-skipper-action-ts/actions/workflows/ci.yml)

GitHub Action used by the release and maintenance workflows of the
[Intro Skipper](https://github.com/intro-skipper/intro-skipper) Jellyfin plugin.
It bundles three tasks, selected with the `task-type` input:

| Task                                | What it does                                                         |
| ----------------------------------- | -------------------------------------------------------------------- |
| [`updateVersion`](#updateversion)   | Bumps the plugin version in the csproj                               |
| [`updateManifest`](#updatemanifest) | Publishes a release to the plugin manifest and updates version notes |
| [`addSpdxHeaders`](#addspdxheaders) | Rewrites SPDX copyright headers of C# files from the git history     |

## Usage

```yaml
steps:
  - uses: actions/checkout@v7

  - uses: intro-skipper/intro-skipper-action-ts@main
    with:
      task-type: updateVersion
```

The action runs on Node 24 and operates on the checked-out repository in the
current working directory. There are no release tags, so reference the `main`
branch.

### Inputs

| Input       | Required | Description                                                 |
| ----------- | -------- | ----------------------------------------------------------- |
| `task-type` | Yes      | One of `updateVersion`, `updateManifest`, `addSpdxHeaders`. |

Any other value fails the step.

## Tasks

### `updateVersion`

Increments the last segment of `<AssemblyVersion>` and `<FileVersion>` in
`./IntroSkipper/IntroSkipper.csproj`, for example `1.10.11.4` becomes
`1.10.11.5`, and writes the file back.

The new values are exported as the environment variables `NEW_ASSEMBLY_VERSION`
and `NEW_FILE_VERSION` for later steps in the job.

The step fails if the csproj is missing or does not contain both tags.

### `updateManifest`

Announces a new plugin release to the manifest repository and keeps the
documented minimum Jellyfin version up to date.

```yaml
- uses: intro-skipper/intro-skipper-action-ts@main
  with:
    task-type: updateManifest
  env:
    MAIN_VERSION: ${{ env.MAIN_VERSION }}
    GITHUB_PAT: ${{ secrets.PAT }}
```

It reads these environment variables:

| Variable            | Description                                                                                                  |
| ------------------- | ------------------------------------------------------------------------------------------------------------ |
| `GITHUB_PAT`        | Token allowed to send a `repository_dispatch` event to the manifest repository. It is masked in the logs.    |
| `MAIN_VERSION`      | First segment of the release tag, which has the form `<MAIN_VERSION>/v<NEW_FILE_VERSION>`.                   |
| `NEW_FILE_VERSION`  | Version being released, for example as exported by `updateVersion`.                                          |
| `GITHUB_REPOSITORY` | Set by GitHub Actions. If the name contains `test`, the event goes to `intro-skipper/manifest_test` instead. |

It expects these files in the working directory:

- `IntroSkipper/IntroSkipper.csproj`
- `intro-skipper-v<NEW_FILE_VERSION>.zip`, the release archive
- `README.md`
- `.github/ISSUE_TEMPLATE/bug_report_form.yml`

The task then does the following:

1. Reads the `Jellyfin.Model` package version from the csproj to determine the
   Jellyfin version the plugin targets. A pre-release suffix is dropped
   (`12.3.0-rc1` becomes `12.3.0`). A floating version is resolved against NuGet
   the way a restore would: `10.11.*` to the latest stable match and `10.11.*-*`
   to the latest match including pre-releases. If NuGet has no match, it falls
   back to the `.0` release.
1. Sends a `repository_dispatch` event of type `update-manifest-node` to
   `intro-skipper/manifest`. The payload contains the plugin name, version,
   changelog link, `targetAbi` (the Jellyfin version with `.0` appended),
   download URL, MD5 checksum of the archive and a timestamp.
1. Replaces the first `Jellyfin … (or newer)` mention in `README.md` and in the
   bug report form with the resolved Jellyfin version.

The task only edits the files. Committing and pushing them is left to the
calling workflow.

### `addSpdxHeaders`

Regenerates the SPDX header of every `.cs` file below the working directory from
that file's git history.

```yaml
steps:
  - uses: actions/checkout@v7
    with:
      fetch-depth: 0

  - uses: intro-skipper/intro-skipper-action-ts@main
    with:
      task-type: addSpdxHeaders
```

The full history is required, so check out with `fetch-depth: 0`.

For each file, the task collects the commit authors and `Co-authored-by`
trailers from `git log --follow` and writes one line per author with the years
of their first and last contribution, ordered by first contribution:

```csharp
// SPDX-FileCopyrightText: 2021-2024 Alice
// SPDX-FileCopyrightText: 2023 Bob
// SPDX-License-Identifier: GPL-3.0-only
```

An existing header is replaced, not duplicated, and CRLF line endings are
preserved.

The following are skipped:

- `obj` directories
- Files marked `// <auto-generated />` in their first two lines
- Files without any human author, such as untracked files
- Bot authors: names ending in `[bot]`, AI coding agents and a fixed list in
  [`src/add-spdx-headers.ts`](src/add-spdx-headers.ts)

Known author aliases are merged into a single name. The mapping lives in the
same file.

## Development

Requires Node 24 or newer; the exact version used in CI is in
[`.node-version`](.node-version).

```bash
npm ci
npm run all
```

| Script                 | Description                                 |
| ---------------------- | ------------------------------------------- |
| `npm test`             | Runs the Vitest suite in `__tests__/`       |
| `npm run lint`         | Runs ESLint                                 |
| `npm run format:check` | Checks formatting with Prettier             |
| `npm run format:write` | Formats all files with Prettier             |
| `npm run package`      | Bundles `src/index.ts` into `dist/index.js` |
| `npm run bundle`       | Formats, then bundles                       |
| `npm run all`          | Formats, lints, tests and bundles           |

The bundled `dist/` directory is committed, because GitHub runs the action
straight from the repository. The
[Bundle and commit](.github/workflows/bundle-and-commit.yml) workflow rebuilds
and commits it on every push to `main`, so pull requests do not need to include
`dist/` changes.

## License

[MIT](LICENSE)
