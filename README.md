# docker-workflows

Reusable GitHub Actions workflows and composite actions for the longkey1 Docker repositories.

| Workflow | Purpose |
|---|---|
| `make-branches.yml` | Build version branches and return a matrix of tags and commit SHAs |
| `prune-old-series.yml` | Delete retired version branches after the current images have been published |
| `merge-debian-update.yml` | Merge a verified Dependabot Debian slim update after the PR build passes |

| Action | Purpose |
|---|---|
| `actions/setup-buildx` | Set up Buildx, with optional QEMU emulation |
| `actions/check-build` | Build and load an image for smoke tests with an architecture-specific cache |

## Usage

Call reusable workflows at the job level. For example, to merge tested Debian base updates:

```yaml
on:
  workflow_run:
    workflows: [Check Docker build]
    types: [completed]
jobs:
  merge:
    permissions:
      contents: write
      pull-requests: write
    uses: longkey1/docker-workflows/.github/workflows/merge-debian-update.yml@master
```

Call composite actions after checkout within the existing build job:

```yaml
- uses: longkey1/docker-workflows/actions/setup-buildx@master
- uses: longkey1/docker-workflows/actions/check-build@master
  with:
    platform: linux/${{ matrix.arch }}
    cache-scope: pr-build-${{ matrix.arch }}
- run: docker run --rm image-under-test --version
```

## Requirements

- Publish this repository's `master` branch before updating callers.
- This repository's Actions access setting must allow the calling repositories.
- Debian update merging requires auto-merge to be enabled in the calling repository.
