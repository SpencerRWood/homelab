# Platform stacks

This directory contains the canonical home-only definitions for Caddy and Vaultwarden,
plus staged definitions for code-server, Grafana, Loki, and Alloy. Render and operate
each project with
`/srv/homelab/secrets/homelab.env`; values are never committed.

Caddy's canonical payload retains the live `proxy` project name, external `proxy`
network, fixed LAN ingress bindings, Caddy named volumes, and legacy Caddyfile/site
bind mounts. Its attended canonical cutover passed on 2026-09-21; the legacy
`/srv/docker/proxy` tree remains a rollback source.

`ansible/playbooks/homelab-caddy-ingress.yml` reconciles the shared edge
Caddyfile and the Homelab site fragments for books, OpenProject, and private
services. Run it from the approved release checkout. It validates the staged
configuration with the running Caddy build and restores the previous files if
activation fails. Site fragments installed by infrastructure remain in the
shared import directory and participate in candidate validation.

The shared IP gate allows LAN, WireGuard, and the home public IPv4 `/32` stored
in the existing Caddy Infisical runtime setting `DEV_INFISICAL_HOME_WAN_CIDR`.
The public routes are Plex and the infrastructure-owned Telegram callback.
After applying, verify private apps from WireGuard and a separate internet
source. Check that Plex still answers and that only the intended Telegram
method and path are routed.

Vaultwarden's canonical cutover passed on 2026-09-21. Its `/data` bind, image, and
`private_default` and `proxy` remain unchanged; Vaultwarden now uses the dedicated
internal `homelab-postgres` network.
The legacy `/srv/docker/private` project and pre-cutover image tag remain rollback
artifacts; Keycloak and Infisical remain outside this repository.

The legacy observability containers were intentionally stopped on 2026-09-21 while
their recreation is planned. Their Compose files, configuration, images, and persistent
data remain intact; restart them from `/srv/docker/logging` with `docker compose start`.

The legacy code-server and init containers were also intentionally stopped on
2026-09-21 while recreation is planned. Its Compose file, `code_code_server_home`
volume, workspace, image, and configuration remain intact; restart it from
`/srv/docker/code` with `docker compose start`.

Dashy and ntfy were decommissioned and are excluded. Shared Keycloak, Infisical,
Dagster, Open WebUI, and centralized infrastructure Postgres belong to the separate
infrastructure repository.
