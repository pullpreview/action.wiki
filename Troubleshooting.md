Common checks:

- Remove the label, wait for destroy, then re-label to start fresh.
- Increase `instance_type` if builds are memory-heavy.
- Increase workflow `timeout-minutes` if your stack boots slowly.

Useful runtime diagnostics:

- Review Action logs for heartbeat/SSH/compose output.
- SSH into instance and inspect Docker state:

```bash
ssh ec2-user@<ip>
docker ps -a
docker logs <container>
```

If preview deploys but URL is not reachable:

- verify compose service health checks
- verify `ports` / `default_port`
- if using `proxy_tls`, verify target mapping (`proxy_tls: service:port`)

If private images fail to pull:

- set `registries` input
- ensure token has pull rights for that registry

If environment cleanup logs show:

- `403 Resource not accessible by integration` during environment delete

then your token lacks permission for GitHub environment deletion in that context.
Use a stronger `github_token` input (fine-grained PAT or app token with required repo environment/deployment rights), or delete environment manually.
