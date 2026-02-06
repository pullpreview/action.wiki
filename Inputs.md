The PullPreview action supports the following `with:` inputs.

```yaml
app_path:
  description: "Path to your application containing Docker Compose files"
  default: "/github/workspace"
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
  description: "GitHub token for statuses/deployments/comments/cleanup"
  default: "${{ github.token }}"
admins:
  description: "GitHub logins with SSH access, comma-separated"
  default: "@collaborators/push"
ports:
  description: "Ports opened on Lightsail instance (22 is always opened)"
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
  description: "Lightsail instance type"
  default: "small"
deployment_variant:
  description: "Variant suffix for multi-env PR deployments (max 4 chars)"
  default: ""
provider:
  description: "Cloud provider"
  default: "lightsail"
registries:
  description: "Private registry credentials, e.g. docker://user:pass@ghcr.io"
  default: ""
proxy_tls:
  description: "Automatic HTTPS forwarding with Let's Encrypt (format: service:port)"
  default: ""
pre_script:
  description: "Path to shell script run before docker compose"
  default: ""
ttl:
  description: "Max preview lifetime (e.g. 10h, 5d, infinite)"
  default: "infinite"
comment_pr:
  description: "Whether to post/update PR comments for build/ready/error/destroy"
  default: "true"
```

## Notes

- `proxy_tls` forces preview URL generation to HTTPS (`:443`) and opens `443` while suppressing `80` firewall exposure.
- With `admins: "@collaborators/push"`, PullPreview loads push collaborators from GitHub API (`affiliation=all`, `permission=push`) and currently uses the first page (up to 100 users). A warning is logged if more exist.
- SSH public keys are fetched via GitHub API and cached between workflow runs through the action cache.
