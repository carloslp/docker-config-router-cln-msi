---
name: docker-config-router-cln-msi
description: >-
  Configure a Docker Compose project to be exposed through the local Cloudflare
  Tunnel (`cloudflared-router`) by attaching the target service(s) to the shared
  external Docker network `cloudflare-net`. Use when the user asks to expose a
  Docker Compose service or container via a Cloudflare tunnel, connect a compose
  stack to `cloudflare-net`, or route traffic from `cloudflared-router` to a
  container.
---

# Docker Config Router (`cloudflare-net`)

Connects services in a `docker-compose.yml` (or `compose.yaml`) to the shared external Docker network `cloudflare-net`, used by the `cloudflared-router` container (`/sysx/antigravity/projects/cloudflare-cln-msi`).

## Prerequisites Check

1. Verify the shared network exists:
   ```bash
   docker network ls | grep cloudflare-net
   ```
   If it does not exist, create it with `docker network create cloudflare-net` (or verify the router stack in `/sysx/antigravity/projects/cloudflare-cln-msi`).

## Steps to Expose a Service

1. **Locate and read** the target `docker-compose.yml` (or `compose.yaml`).
2. **Identify the service(s)** to expose through the Cloudflare tunnel. If the compose file has multiple services and it is unclear which one should be exposed, ask the user before editing.
3. **Attach `cloudflare-net` to the target service(s)**:
   - Under each target service's `networks:` block, add `cloudflare-net`.
   - **Important:** If the service did *not* previously define `networks:` and communicates with other services in the same compose file that use the implicit `default` network, explicitly include `default` alongside `cloudflare-net` so internal service-to-service communication is not broken:
     ```yaml
     services:
       my-app:
         # ...
         networks:
           - default
           - cloudflare-net
     ```
   - If the service already defines custom networks, keep them and append `cloudflare-net`.
4. **Declare the external network** at the top-level `networks:` section of the compose file (preserving any existing networks):
   ```yaml
   networks:
     cloudflare-net:
       external: true
   ```
5. **Validate the Compose file**:
   ```bash
   docker compose config --quiet
   ```
   Confirm exit code `0` with no errors.
6. **Apply and verify** (when applying changes to a running/target stack):
   - Recreate/start the service: `docker compose up -d`
   - Confirm both `cloudflared-router` and the target container are attached to `cloudflare-net`:
     ```bash
     docker network inspect cloudflare-net --format '{{range $k, $v := .Containers}}{{$v.Name}} ({{$v.IPv4Address}}){{"\n"}}{{end}}'
     ```
7. **Report the internal tunnel target** to the user:
   - In Cloudflare Zero Trust (**Networks / Tunnels** -> **Public Hostname**), point the service URL to `http://<service-or-container-name>:<internal-port>` (using the container's internal listening port, not a host-mapped port).
