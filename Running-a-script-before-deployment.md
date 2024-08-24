Using the `pre_script` action input, you can reference a path to a bash script that will get executed before the Docker Compose stack is pinned up / restarted.

The script can then execute different commands based on whether this is the first PullPreview run, or an update, by checking the [[Environment variables]] `PULLPREVIEW_FIRST_RUN`.