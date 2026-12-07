# Release

After a PR is squash merged into the caller repository's default branch, this
action reads `package.json` at that exact commit, creates a `v<version>` tag, and
publishes a GitHub Release with automatically generated release notes. For example,
version `1.2.3` produces tag `v1.2.3`. The action does not bump versions or publish
to npm; update the package version in the PR before merging.

The action verifies the default branch through GitHub's API. For pull request
events, it also verifies that the PR was merged.
It rejects merge commits with multiple parents and requires a stable semantic
version. For push-triggered releases, require PRs and allow only squash merging
on the default branch. A single-parent commit can also come from a direct push
or a rebase.

Rerunning the workflow reuses a matching tag and published release. If a previous
attempt created the tag but failed to publish the release, the rerun completes
publication. A tag pointing at another commit, or an existing draft or prerelease,
fails the action for manual inspection. Existing tags and releases are never moved
or overwritten.

## Caller workflow

Add `.github/workflows/release.yml` on the caller's default branch. Change `main`
in the branch filter if the caller uses another default branch.

```yaml
name: Release

on:
  push:
    branches: [main]

jobs:
  release:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      actions: write
    concurrency:
      group: release-${{ github.repository }}-${{ github.sha }}
      cancel-in-progress: false
    timeout-minutes: 15
    steps:
      - name: Set up Node.js
        uses: actions/setup-node@v7
        with:
          node-version: '26.x'
      - name: Tag and release
        id: release
        uses: checkdigit/github-actions/release@main
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      - name: Dispatch release publishing
        if: steps.release.outputs.tag != ''
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          GH_REPO: ${{ github.repository }}
          RELEASE_TAG: ${{ steps.release.outputs.tag }}
        run: gh workflow run publish.yml --ref "$RELEASE_TAG"
```

GitHub triggers this workflow when a squash merge adds a commit to the default
branch, including merges from forks. The action reads the manifest through the
API, so it can run without checking out the repository.

Concurrency is scoped to the pushed commit. The built-in `GITHUB_TOKEN` needs
`contents: write` to create the tag and release, and `actions: write` to dispatch
the publishing workflow. Callers using the existing closed PR triggers also need
`pull-requests: read`.

Since tag and release events created by `GITHUB_TOKEN` do not trigger other
workflows, the example explicitly runs `publish.yml` on the new tag when the
release action returns one. Configure `publish.yml` with a `workflow_dispatch`
trigger on the default branch and include that workflow in the tagged commit.

## Outputs

| Output        | Description                      |
| ------------- | -------------------------------- |
| `version`     | Version read from `package.json` |
| `tag`         | Version tag, such as `v1.2.3`    |
| `release-url` | Published GitHub Release URL     |
