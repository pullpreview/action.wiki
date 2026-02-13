The PullPreview action supports the following `with:` inputs.

```yaml
app_path:
  description: "Path to your application containing Docker Compose files"
  default: "."
always_on:
  description: "Always-on branches, comma-separated"
  default: ""
dns:
  description: "DNS suffix to use"
  default: "my.preview.run"
max_domain_length:
  description: "Maximum fully-qualified domain length (<= 62)"
  default: "62"
label:
  description: "Label that triggers preview deployments"
  default: "pullpreview"
github_token:
  description: "GitHub token for labels/comments/collaborators/keys API calls"
  default: "${{ github.token }}"
admins:
  description: "GitHub logins with SSH access, comma-separated"
  default: "@collaborators/push"
ports:
  description: "Ports opened on preview instance (22 is always opened)"
  default: "80/tcp,443/tcp"
cidrs:
  description: "CIDRs allowed to connect to preview server"
  default: "0.0.0.0/0"
default_port:
  description: "Port used to build preview URL"
  default: "80"
compose_files:
  description: "Compose files to use, comma-separated"
  default: "docker-compose.yml"
compose_options:
  description: "Extra args appended to docker compose up"
  default: "--build"
license:
  description: "PullPreview license"
  default: ""
instance_type:
  description: "Instance type to use (provider-specific)"
  default: "small"
region:
  description: "Provider region override (`AWS_REGION` or Hetzner location)"
  default: ""
image:
  description: "Instance image for providers that support it (`ubuntu-24.04` default for Hetzner)"
  default: "ubuntu-24.04"
deployment_variant:
  description: "Variant suffix for multi-env PR deployments (max 4 chars)"
  default: ""
provider:
  description: "Cloud provider (`lightsail` or `hetzner`)"
  default: "lightsail"
registries:
  description: "Private registry credentials, e.g. docker://user:pass@ghcr.io"
  default: ""
proxy_tls:
  description: "Automatic HTTPS forwarding with Let's Encrypt (format: service:port)"
  default: ""
pre_script:
  description: "Path to local shell script (relative to app_path) executed inline over SSH before docker compose (self-contained)"
  default: ""
ttl:
  description: "Max preview lifetime (e.g. 10h, 5d, infinite)"
  default: "infinite"
```

## Notes

- `proxy_tls` forces preview URL generation to HTTPS (`:443`) and opens `443` while suppressing `80` firewall exposure.
- With `admins: "@collaborators/push"`, PullPreview loads push collaborators from GitHub API (`affiliation=all`, `permission=push`) and currently uses the first page (up to 100 users). A warning is logged if more exist.
- SSH public keys are fetched via GitHub API and cached between workflow runs through the action cache.
- `provider: hetzner` requires `HCLOUD_TOKEN` and `HETZNER_CA_KEY` and uses shared action inputs:
  - optional `region` (defaults to `nbg1`)
  - optional `image` (defaults to `ubuntu-24.04`)
  - optional `instance_type` (`cpx21` default when unset or when using `small`/`micro`)
