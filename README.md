# Homelab

## Requirements

- [Docker Engine](https://docs.docker.com/engine/)
- [Docker Compose](https://docs.docker.com/compose/)

## Setup

Create a Docker network named `proxy` if it does not already exist:

```sh
docker network inspect proxy >/dev/null 2>&1 || docker network create proxy
```

For each service directory that includes an `.env.example` file, copy it to `.env` and update the values as needed:

```sh
for dir in ./*; do
  [ -d "$dir" ] || continue
  [ -f "$dir/.env.example" ] || continue
  [ -f "$dir/.env" ] || cp "$dir/.env.example" "$dir/.env"
done
```

Set `LAN_BIND_IP` in `gateway/.env` to the server's reserved LAN address. Caddy remains reachable over Tailscale and also listens on HTTPS at that LAN address; app ports are not published directly. Configure local DNS so the service hostnames (for example, `jellyfin.<DOMAIN>`) resolve to the LAN address. Do not forward port 443 from your router if these routes should remain private.

## Start a service

Change into the directory of the service you want to run, then start it with Docker Compose:

```sh
cd <service-dir>
docker compose up -d
```
