Example using the Caddy reverse-proxy with automatic Let's Encrypt certificate generation:

```yaml
version: '3.7'
volumes:
  caddy_data:

networks:
  frontend:
    attachable: true
  backend:
    attachable: true

services:
  proxy:
    image: caddy:2
    restart: unless-stopped
    command: "caddy reverse-proxy --from '${PULLPREVIEW_URL}' --to web:3000"
    networks:
      - frontend
      - backend
    depends_on:
      - web
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - "caddy_data:/data"

  web:
    build: .
    command: "start/my/app --port 3000 --bind 0.0.0.0"
    ports:
      - "3000"
    networks:
      - backend
```

The `PULLPREVIEW_URL` is one of the environment variables automatically available to your Docker Compose files, and contains the full URL to your ephemeral server.

An up to date configuration can be found in the [Rails demo project](https://github.com/pullpreview/demo-ruby-on-rails/blob/master/docker-compose.pullpreview.yml). It also includes an example of how to restrict access to your preview environments with a simple Basic Auth configuration.