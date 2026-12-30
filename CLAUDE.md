## Infrastructure Overview

Self-hosted Docker Compose stack on Hetzner CX33 VPS (4 vCPU shared, 8 GB RAM, 80 GB SSD).

### Services

| Service | URL | Image |
|---------|-----|-------|
| Traefik | `traefik.novabrands.org` | `traefik:v3.6.9` |
| OpenProject | `openproject.novabrands.org` | `openproject/openproject:17.2.1` |
| Nextcloud | `cloud.novabrands.org` | `nextcloud:32.0.6-apache` |
| Collabora | `office.novabrands.org` | `collabora/code:25.04.9.3.1` |

### Deployment

```bash
# Server: root@178.104.149.226 (SSH key: ~/.ssh/novabrands-hetzner)
# Repo path on server: /opt/containers/novabrands-mgmt/

# Deploy changes
scp docker-compose.yml stack.env root@178.104.149.226:/opt/containers/novabrands-mgmt/
ssh -i ~/.ssh/novabrands-hetzner root@178.104.149.226 \
  "cd /opt/containers/novabrands-mgmt && \
   set -a && source .secrets.env && source stack.env && set +a && \
   docker compose up -d"

# Config: stack.env (committed, plaintext config)
# Secrets: Infisical (project: novabrands-mgmt, path: /novabrands-mgmt, env: prod)
# On server: .secrets.env (mode 600, exported from Infisical)
```

### Networks

| Network | Type | Purpose |
|---------|------|---------|
| `proxy` | external | Traefik to public services |
| `socket-proxy` | internal | Traefik to Docker socket proxy |
| `openproject-backend` | external | OpenProject to PostgreSQL/Memcached |
| `nextcloud-backend` | external | Nextcloud to PostgreSQL/Redis |
