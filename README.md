# Sync-in over Tailscale

Upstream's [Sync-in](https://sync-in.com) Docker bundle with a **tailnet-only**
front end. Nothing is published to the host, the LAN, or the internet — the only
way in is your private Tailscale network, and Tailscale provides the certificate.

```text
tailnet device ──https──> tailscale ──https──> proxy ──┬──> sync_in     (/)
                                                       ├──> eurooffice  (/onlyoffice/)
                                                       └──> mariadb  (via sync_in)
```

Everything Tailscale-specific lives in **`config/tailscale/`**, a drop-in module
in upstream's own `config/<service>/` style. The rest of the tree is upstream's,
with four small edits listed under [Upstream deltas](#upstream-deltas).

## Prerequisites

- Docker with the Compose plugin
- A Tailscale account with **MagicDNS** and **HTTPS certificates** enabled
  (admin console → DNS → enable both)
- A Tailscale auth key: [admin/settings/keys](https://login.tailscale.com/admin/settings/keys),
  **reusable** and **non-ephemeral**

## Setup

### 1. Tailscale settings

```sh
cp .env.example .env
chmod 600 .env
```

Fill in three values:

| Variable | Set it to |
| --- | --- |
| `TS_AUTHKEY` | `tskey-auth-…`, reusable and non-ephemeral |
| `TS_HOSTNAME` | short machine name, no dots — e.g. `sync-in` |
| `TS_TAILNET` | your tailnet, e.g. `tail1a2b3c.ts.net` |

`.env` is read **only** by the Tailscale module. Sync-in's own configuration
stays where upstream puts it, so upstream's documentation applies unchanged.

### 2. Sync-in secrets

Generate four values:

```sh
for v in DB_PASSWORD ENCRYPTION_KEY ACCESS_SECRET REFRESH_SECRET EUROOFFICE_SECRET; do
  echo "$v=$(openssl rand -hex 32)"
done
```

Put them in **`environment.yaml`**, replacing upstream's `change…` placeholders:

| Key | Placeholder to replace |
| --- | --- |
| `mysql.url` | `MySQLRootPassword` — must match `MYSQL_ROOT_PASSWORD` in `docker-compose.yaml` |
| `auth.encryptionKey` | `changeEncryptionKeyWithStrongKey` — ⚠️ **never rotate**, existing encrypted data becomes unreadable |
| `auth.token.access.secret` | `changeAccessWithStrongSecret` |
| `auth.token.refresh.secret` | `changeRefreshWithStrongSecret` |
| `applications.files.editors.eurooffice.secret` | `euroOfficeSecret` |

The Euro-Office secret appears **twice** — set the same value in
`config/eurooffice/docker-compose.eurooffice.yaml` as `JWT_SECRET`. That is
upstream's design; the two containers have no other way to share it.

### 3. First admin account

Upstream's `sync_in` service passes `INIT_ADMIN*` through to the entrypoint, so
they come from `.env` — set `INIT_ADMIN_PASSWORD` there before the first boot.

**`INIT_ADMIN` triggers on being defined, not on its value** — `INIT_ADMIN=false`
does *not* turn it off. Comment out all three lines after your first login and
run `docker compose up -d` again.

### 4. Start

```sh
docker compose up -d
```

First boot takes a few minutes: MariaDB initializes, `certgen` writes a
certificate, and Euro-Office needs another minute or two before documents will
open. Then visit:

```text
https://<TS_HOSTNAME>.<TS_TAILNET>
```

### Verify

```sh
docker compose ps                               # certgen Exited (0), rest Up
docker compose logs certgen                     # "generating…" then "done"
docker compose exec tailscale tailscale status  # node visible on the tailnet
docker compose logs sync-in                     # no DB connection errors
```

## Upstream deltas

Four structural edits to upstream's files — on top of the secret placeholders
you replace in step 2. Everything else is a new file under `config/tailscale/`.

| File | Change | Why |
| --- | --- | --- |
| `docker-compose.yaml` | uncommented `include:`, enabled the `eurooffice` and `tailscale` modules | how the modules load |
| `docker-compose.yaml` | commented out `ports: 8080:8080` | tailnet-only; nothing on the host |
| `environment.yaml` | added `server.trustProxy: 2` | two proxies in front, so the real client IP is 2nd from the end of `X-Forwarded-For` |
| `environment.yaml` | Euro-Office `enabled: true`, `verifySSL: true` | see [the certificate](#why-there-is-a-certificate-at-all) |

Upstream's `config/nginx/` module stays **disabled**. `config/tailscale/`
replaces it — same nginx image, same routing, plus TLS and no host ports. Its
`proxy.conf` is upstream's `nginx.conf` with the deltas listed in its header,
and it mounts upstream's own `eurooffice.conf` rather than copying it.

## Updating

Routine updates never touch configuration:

```sh
docker compose pull
docker compose up -d
```

On a Sync-in **major** release, take the new `sync-in-docker.zip` from the
[releases page](https://github.com/Sync-in/server/releases), then re-apply:

```sh
# 1. copy config/tailscale/, .env.example, .env and README into the new tree
# 2. redo the four edits in the table above
# 3. check whether upstream's proxy tuning changed:
diff config/nginx/nginx.conf config/tailscale/proxy.conf
```

That last diff is the one thing this layout cannot do for you — `proxy.conf`
carries a copy of upstream's tuning (buffering, timeouts, websocket upgrade) and
will not pick up their changes on its own.

Image pins: `syncin/server:2`, `mariadb:11` (upstream's), plus
`tailscale/tailscale:stable`, `nginx:1-alpine` and `alpine/openssl:3.5.7` from
this module.

## Why there is a certificate at all

The least obvious part of this stack, and the part a tailnet-only deployment
gets wrong by default.

Opening a document is not just a browser loading an editor. Sync-in hands the
document server a pair of URLs, and the document server calls them **itself**:

```text
browser    ──> sync_in         "let me edit report.docx"
sync_in    ──> browser          config { document.url, callbackUrl }
browser    ──> eurooffice       here is that config
eurooffice ──> document.url     ← fetches the file over the network
eurooffice ──> callbackUrl      ← posts back when you stop editing
sync_in    ──> /onlyoffice/…    ← downloads the edited file to save it
```

Those URLs are built from the browser's `Origin` header
([`context.interceptor.ts`](https://github.com/Sync-in/server/blob/main/backend/src/infrastructure/context/interceptors/context.interceptor.ts)),
so they point at `https://<TS_HOSTNAME>.<TS_TAILNET>/…`.

That name is useless inside the compose network. The sidecar runs in userspace
mode — a proxy for inbound tailnet traffic, not a router the other containers
can use and not a resolver they can query. So Euro-Office cannot resolve the
name, the fetch fails, and documents never open, while everything else looks
perfectly healthy because your browser reaches Sync-in by a different path.

Two lines of plumbing fix it:

1. A **network alias** on `proxy` equal to `${TS_HOSTNAME}.${TS_TAILNET}`, so
   the name resolves to the proxy for every container.
2. A **`listen 443 ssl`** in `proxy.conf`, because those URLs are `https://` and
   something has to terminate that TLS internally.

Hence the certificate — self-signed, generated once by `certgen`, valid ten
years, never renewed and never seen by a browser. Yours is terminated by the
sidecar with Tailscale's real certificate. The two internal clients are told to
accept the self-signed one: Euro-Office by `USE_UNAUTHORIZED_STORAGE`, Sync-in
by `verifySSL: true` (which means "don't verify" — the flag is inverted
upstream; the comment in `environment.yaml` has the details).

Pointing the sidecar at `https+insecure://proxy:443` rather than plain HTTP is
what makes both paths identical: every request that reaches `proxy` arrives over
TLS, so `$scheme` is genuinely `https` and upstream's `X-Forwarded-Proto $scheme`
is correct as written.

If you previously ran Sync-in with Tailscale on the **host** instead of as a
sidecar, this problem did not exist: containers reached the tailnet address
through the host's `tailscale0` interface. That is why those setups needed a
real `tailscale cert` on nginx — the same leg, solved differently.

## Troubleshooting

- **`variable is not set` on startup** — `.env` is missing or incomplete;
  Compose names the offending variable.
- **Hostname doesn't resolve** — MagicDNS or HTTPS certificates not enabled in
  the admin console. Also check the name Tailscale actually assigned: if a
  device called `sync-in` already existed, yours became `sync-in-1`. Confirm
  with `docker compose exec tailscale tailscale status --json | grep -i dnsname`,
  and if it differs, fix `TS_HOSTNAME` and regenerate the certificate (below).
- **`proxy` won't start, "cannot load certificate"** — `certgen` didn't run or
  failed. `docker compose logs certgen`.
- **Editor opens but the document never loads** — the internal leg. Test it from
  the container that actually does the fetch:

  ```sh
  docker compose exec eurooffice curl -sS --max-time 5 -I \
    https://$TS_HOSTNAME.$TS_TAILNET/
  ```

  `Could not resolve host` means the alias is missing or `TS_TAILNET` is wrong;
  a timeout means the name resolved to the real tailnet address instead of the
  proxy; a TLS error means the certificate doesn't match the name.
- **Documents open but edits never save** — same leg, other direction.
  `docker compose logs sync-in` will show `unable to download document`; if it
  mentions a self-signed certificate, `verifySSL` in `environment.yaml` is wrong.
- **JWT / "document security" errors** — the Euro-Office secret differs between
  `environment.yaml` and `config/eurooffice/docker-compose.eurooffice.yaml`.
- **Tailscale container restarting** — expired or single-use auth key. Mint a
  new reusable one and `docker compose up -d`.
- **Regenerating the certificate** (changed hostname or tailnet):

  ```sh
  docker compose down
  docker volume rm sync-in_internal_certs
  docker compose up -d
  ```

## Resetting

```sh
docker compose down          # keep data
docker compose down -v       # DESTROYS all data, database and tailscale state
```
