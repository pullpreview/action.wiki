# PullPreview CLI

Use the released `pullpreview` binary to run preview commands locally, including full `up/down/list` flows for debugging and manual deployments.

## Install

Download the CLI from GitHub Releases and add it to your `PATH`:

```bash
REPO="pullpreview/action"
TAG="v1.0.0" # replace with the release tag you want
PLATFORM="linux-amd64"

curl -L -o pullpreview.tar.gz \
  "https://github.com/${REPO}/releases/download/${TAG}/pullpreview_${TAG}_$(echo "${PLATFORM}" | tr '-' '_').tar.gz"

tar -xzf pullpreview.tar.gz
chmod +x pullpreview
sudo mv pullpreview /usr/local/bin/pullpreview
```

On Windows, download the `.zip` archive and extract `pullpreview.exe`.

You can also build from source:

```bash
go run ./cmd/pullpreview --help
go build -o pullpreview ./cmd/pullpreview
```

## Basic commands

```bash
# Deploy a local project
pullpreview up ./path/to/app --name pullpreview-local

# List deployments created by PullPreview
pullpreview list
pullpreview list org/repo

# Destroy a deployment by instance name
pullpreview down --name pullpreview-local
```

Other command:

```bash
pullpreview github-sync ./path/to/app
```

## Hetzner local env setup

For `provider: hetzner`, configure these environment variables:

- `PULLPREVIEW_PROVIDER=hetzner`
- `HCLOUD_TOKEN` (or `HETZNER_API_TOKEN`)
- optional: `HETZNER_LOCATION`, `HETZNER_IMAGE`, `HETZNER_SERVER_TYPE`, `HETZNER_USERNAME`

Example:

```bash
export PULLPREVIEW_PROVIDER=hetzner
export HCLOUD_TOKEN="..."
export HETZNER_LOCATION=nbg1
export HETZNER_IMAGE=ubuntu-24.04
export HETZNER_SERVER_TYPE=cpx21
export HETZNER_USERNAME=root
```

If you keep values in a `.env` file, source it manually before commands:

```bash
set -a
. ./.env
set +a
```

### Notes

- Hetzner currently does not use dedicated action inputs.
- `pullpreview` uses action/runtime defaults for non-specified fields; if you need deterministic local runs, pass explicit flags.
