PullPreview emits two reviewer-facing surfaces:

## 1. PR status comment

PullPreview always maintains marker-based PR status comments per environment/job.

States:

- deploying
- deployed
- error
- destroying
- destroyed

The comment includes:

- latest commit
- deployment state
- preview URL (or pending/destroyed marker)
- link to job logs (when job id is available)

## 2. GitHub job summary

At the end of `github-sync`, PullPreview appends a markdown summary to `GITHUB_STEP_SUMMARY`.

For successful deploys it includes:

- repository / branch / commit
- status
- preview URL link
- job logs link
- SSH username / IP / command

It ends with:

- `Powered by [⚡](https://pullpreview.com) PullPreview`

This summary is visible from the workflow run UI and helps reviewers/operators navigate quickly.
