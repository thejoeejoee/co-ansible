# ČSOS Proxy Ansible

Ansible project deploying a ČSOS livestreaming relay server on Ubuntu 24.04. Components: [mediamtx](https://github.com/bluenviron/mediamtx) (RTMP/SRT ingest, HLS/WebRTC output), [Caddy](https://caddyserver.com/) (reverse proxy, TLS), Prometheus + Grafana + Node Exporter (telemetry).

## Connecting streams

Each stream has a **slot** — a unique identifier (mediamtx calls it a `path`). All slots use the `x/` prefix. RTMP for ingest (write), SRT for consumption (read).

| Slot | Write (RTMP) | Read (SRT) | HLS |
|------|-------------|------------|-----|
| `x/macos-stream` | `rtmp://HOST:1935/x/macos-stream?user=U&pass=P` | `srt://HOST:8890?streamid=read:x/macos-stream:U:P` | `https://HOST/hls/x/macos-stream/` |
| `x/pocket1` | `rtmp://HOST:1935/x/pocket1?user=U&pass=P` | `srt://HOST:8890?streamid=read:x/pocket1:U:P` | `https://HOST/hls/x/pocket1/` |
| `x/pocket2` | `rtmp://HOST:1935/x/pocket2?user=U&pass=P` | `srt://HOST:8890?streamid=read:x/pocket2:U:P` | `https://HOST/hls/x/pocket2/` |
| `x/drone1` | `rtmp://HOST:1935/x/drone1?user=U&pass=P` | `srt://HOST:8890?streamid=read:x/drone1:U:P` | `https://HOST/hls/x/drone1/` |
| `x/mobile1`–`x/mobile5` | `rtmp://HOST:1935/x/mobileN?user=U&pass=P` | `srt://HOST:8890?streamid=read:x/mobileN:U:P` | `https://HOST/hls/x/mobileN/` |
| `x/insta1` | `rtmp://HOST:1935/x/insta1?user=U&pass=P` | `srt://HOST:8890?streamid=read:x/insta1:U:P` | `https://HOST/hls/x/insta1/` |

`HOST` = `csos.josefkolar.cz` (prod) or `csos.orb.local` (local dev).

## Monitoring

### Grafana

Sign in via Casdoor SSO (Google or a manual account an admin has created and approved):

```
https://csos.josefkolar.cz/grafana/
```

The mediamtx dashboard shows per-slot thumbnail previews (auto-refreshed via FFmpeg snapshots), bandwidth, protocol connections, and error frames.

### Stream debugging

Preview via RTMP:
```shell
ffplay "rtmp://csos.josefkolar.cz:1935/SLOT?user=USER&pass=PASS"
```

HLS preview (requires SSO login, `admin` or `production` Casdoor group):
```
https://csos.josefkolar.cz/hls/SLOT/
```

Thumbnail snapshots (no auth, refreshed every 5s while stream is active):
```
https://csos.josefkolar.cz/snapshots/SLOT.jpg
```

## Administration

### Prerequisites

Control-node toolchain (Ansible) is pinned in `pyproject.toml` / `uv.lock`:

```shell
uv sync                                              # creates .venv
uv run ansible-galaxy install -r requirements.yml    # Galaxy roles + collections
```

Prefix the commands below with `uv run`, or `source .venv/bin/activate` first.

### Deploy

```shell
# Production
ansible-playbook -i inventory/csos.yml playbooks/setup.yml \
  -e @csos.enc --vault-password-file pass.env

# Local dev (OrbStack)
ansible-playbook -i inventory/orb.yaml playbooks/setup.yml

# Single role
ansible-playbook -i inventory/orb.yaml playbooks/setup.yml --tags stream_proxy
```

| Tag | What it deploys |
|-----|-----------------|
| `base` | apt upgrade, ffmpeg, Docker |
| `auth` | Casdoor (OIDC provider) + casdoor-forward-auth (Caddy `forward_auth` gateway) — see `roles/auth/README.md` |
| `stream_proxy` | mediamtx binary + config, restream script + env, systemd unit, UFW rules |
| `web_proxy` | Caddy + Caddyfile, UFW rules (80/443) |
| `gfx` | GFX overlay Docker Compose + config |
| `csc` | [co-stream-control](https://github.com/thejoeejoee/co-stream-control): Postgres, api container, admin + gfx SPA builds, DMR 5G stack |
| `remote_build` | *switch, not a role* — build the admin/gfx SPAs on the server instead of locally |
| `telemetry` | Prometheus, Grafana, Node Exporter, custom dashboards |

The `csc` role also exposes sub-tags so a single component can be redeployed on
its own — `csc_db`, `csc_api`, `csc_admin`, `csc_gfx`, `csc_otd`:

```shell
# rebuild + recreate only the api container, then migrate
ansible-playbook -i inventory/csos.yml playbooks/setup.yml \
  --tags csc_api -e @csos.enc --vault-password-file pass.env
```

See [`roles/csc/README.md`](roles/csc/README.md) for what each sub-tag covers.

The admin + gfx bundles are built **on the machine you run Ansible from** and
rsynced to the server — the laptop is much faster than the VM and the VM then
needs no node toolchain at all. To build on the server instead, add the
`remote_build` tag to the run:

```shell
ansible-playbook -i inventory/csos.yml playbooks/setup.yml \
  --tags csc,remote_build -e @csos.enc --vault-password-file pass.env
```

`remote_build` selects nothing on its own — keep `csc` (or `csc_admin` /
`csc_gfx`) in the list. See [Build location](roles/csc/README.md#build-location).

### Secrets

Production secrets live in `csos.enc` (Ansible Vault). Local dev uses plaintext dummy values in `inventory/orb.yaml`.

Secrets are structured as a `credentials` dict with keys: `stream_write`, `stream_read`, `telemetry`. Auth secrets (`auth__domain`, `auth__cookie_domain`, `auth__admin_pass`, `auth__forward_auth_cookie_secret`, `auth__google_client_id`, `auth__google_client_secret`, `auth__github_client_id`, `auth__github_client_secret`) are separate top-level keys — add them to `csos.enc` via `ansible-vault edit csos.enc --vault-password-file pass.env` before the first `auth`-tagged deploy.

### Access control

HLS, WebRTC, Prometheus and Grafana's own login are gated by Casdoor groups. New accounts (Google or GitHub) start in **no group** and can't reach them until an admin adds them to `admin`, `production` or `demo` via the Casdoor web UI at `https://auth.csos.josefkolar.cz/`. See `roles/auth/README.md` for details.

The csc admin (`csc.csos.josefkolar.cz`) is different: any signed-in account gets through Caddy, and csc itself decides which events it sees — per-category and per-event access, managed on csc's **Access** page. Casdoor `admin` group members are csc superadmins. See `roles/csc/README.md`.

### Configuration

| What | Where |
|------|-------|
| Stream slots | `roles/stream_proxy/templates/mediamtx.yml` |
| Reverse proxy routes | `roles/web_proxy/templates/Caddyfile.j2` |
| Monitoring targets | `roles/telemetry/tasks/main.yml` |
| Grafana dashboards | `roles/telemetry/files/mediamtx-dashboard.json` |
| Playbook entry point | `playbooks/setup.yml` |
