# Releases

[Release Please](https://github.com/googleapis/release-please-action) turns
Conventional Commits on `main` into a release pull request. Publication requires
a separate manual run after review and target GPU validation.

## What the workflow does

| Trigger on `main` | Prepare or update a release PR | Create a tag and GitHub release |
| --- | --- | --- |
| Push | Yes | No |
| Manual run, `publish_release=false` (default) | Yes | No |
| Manual run, `publish_release=true` | No | Yes, for merged release PRs |

Runs on other branches skip the job. Runs share one queue and do not cancel a
run in progress. The job uses a GitHub-hosted Ubuntu runner and a ten-minute
limit. It does not run models, build images, deploy services, or trigger the
separate [RTX benchmark workflow](benchmark-action.md).

The root package uses the `simple` release strategy. Its starting version is
`1.1.0`, matching the existing `v1.1.0` release. The first release PR collects
commits after `63f31837d3f25714aa72ec43917a9e74db694785`, the `v1.1.0` commit.
Release PRs update `version.txt`, `CHANGELOG.md`, and
`.release-please-manifest.json`. Tags keep the existing `v1.2.0` form without a
package prefix. Runtime, model, and image pins require their own reviewed
changes; the release version does not update those pins. See the upstream
[manifest configuration](https://github.com/googleapis/release-please/blob/main/docs/manifest-releaser.md).

## Maintainer setup

The workflow prefers the repository secret `RELEASE_PLEASE_TOKEN` and otherwise
uses `GITHUB_TOKEN`. Both need Contents, Issues, and Pull requests write access.

As checked on 2026-12-02, the repository had no Actions secrets, and **Allow
GitHub Actions to create and approve pull requests** was disabled. The default
token cannot create the release PR with that setting. A maintainer must choose
one of these setup paths:

- **Recommended: add `RELEASE_PLEASE_TOKEN`.** Use a fine-grained personal
  access token limited to this repository, with Contents, Issues, and Pull
  requests set to Read and write. Store it as a repository Actions secret.
  This also lets the release PR run the normal PR tests without an approval
  prompt. Follow the repository or organisation's token approval rules.
- **Use `GITHUB_TOKEN`.** Enable **Allow GitHub Actions to create and approve
  pull requests** under Settings → Actions → General → Workflow permissions.
  PR creation and updates with `GITHUB_TOKEN` create approval-required runs
  for the `opened`, `synchronize`, and `reopened` events. Before merging, a
  maintainer with write access must select **Approve workflows to run** in
  the PR merge box and check the test results.

The workflow does not change repository settings or provision credentials.
See upstream [credentials and workflow permissions](https://github.com/googleapis/release-please-action#github-credentials)
and GitHub's [rules for workflows triggered by a token](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow#triggering-a-workflow-from-a-workflow).

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for
changes that need release notes. Release Please reads the commits on `main`,
so use the same format in the final squash commit title and body.

- `fix: handle an empty model list` requests a patch release.
- `feat: add a model preset` requests a minor release.
- `feat!: change the API contract` or a `BREAKING CHANGE:` footer requests a
  major release from the current `1.x` baseline.
- `docs:`, `test:`, `chore:`, and `ci:` alone do not request a release.

Review the proposed version and changelog in the release PR. Keep the existing
[proposed v1.2.0 notes](releases/v1.2.0.md) as the detailed migration and
validation record; generated notes do not replace that review.

## Prepare, review, merge, publish

1. Merge reviewed changes into `main`. Release Please opens or updates the
   release PR. To retry preparation, run **Release Please** from Actions on
   `main` with `publish_release` left false.
2. Review the release PR's version and changelog, the normal CI results, the
   [runtime validation record](runtime-validation.md), and the
   [proposed release notes](releases/v1.2.0.md). Resolve the release's open
   validation gates. Runtime changes need validation of the release image
   on the target GPU before publication; results for an older installed image
   do not certify a newly built image.
3. Merge the reviewed release PR into `main`. This push only prepares release
   PRs; it does not publish the merged release.
4. After the review and target validation are complete, open Actions →
   **Release Please** → **Run workflow**, select `main`, and set
   `publish_release` to true. This run creates the tag and GitHub release for
   merged release PRs. Check its result and the resulting release page.

The manual input records the maintainer's publication decision. The workflow
does not inspect GPU reports or enforce the validation gate. Do not select
publication while a required gate is unresolved. The existing validation
record includes known model limits and requires a separate target test for a
new release image.

Release publication and deployment are separate actions. Follow the platform's
update and rollback guide when deploying: [Linux/macOS](updating.md) or
[TrueNAS](truenas.md#backup-update-and-rollback).
