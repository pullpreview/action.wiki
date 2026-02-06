PullPreview writes the following [action outputs](https://docs.github.com/actions/using-jobs/defining-outputs-for-jobs):

- `url`: preview environment URL
- `host`: public hostname/IP of preview server
- `username`: SSH username for preview server

Example:

```yaml
- id: pullpreview
  uses: pullpreview/action@v6

- name: Print preview URL
  run: echo "Preview URL: ${{ steps.pullpreview.outputs.url }}"
```

When `proxy_tls` is enabled, `url` is an HTTPS URL on port `443`.
