When you add the `pullpreview` label to a PR:

- A GitHub Actions workflow runs on the PR commit.
- If needed, PullPreview provisions a Lightsail instance.
- App files are synced to the instance.
- Compose is executed from the GitHub runner against the remote Docker engine via Docker context.
- Commit status + deployment status are updated.
- A PR status comment is created/updated (if `comment_pr: true`).
- A GitHub job summary is written with links and connection details.

After first deployment:

- New pushes to the PR branch trigger redeploys (when mergeable).
- Removing the trigger label destroys the preview.
- Closing/merging the PR destroys the preview and removes the trigger label.
- `ttl` can auto-expire old previews and remove labels.

On successful deploy:

- URL appears in deployment/status surfaces.
- Action output `url` is set.
- SSH instructions are logged and summarized.

On destroy:

- PR comment is updated to show destroy progress/result.
- GitHub environment/deployments cleanup is attempted.
