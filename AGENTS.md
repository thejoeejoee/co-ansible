# PROJECT KNOWLEDGE BASE

**Generated:** 2026-08-18
**Commit:** feat/orb-inventory + csc DMR 5G stack

## OVERVIEW

Ansible project deploying a CSOS livestreaming relay server: mediamtx (RTMP/SRT/WebRTC ingest + HLS output), Caddy (reverse proxy + TLS), Prometheus + Grafana + Node Exporter (telemetry), Tally Arbiter (tally lights, currently disabled), and the **co-stream-control** stack (FastAPI + admin/gfx Nuxt SPAs + native PostgreSQL 16 + optional ADR-044 DMR 5G tile mirror).

## STRUCTURE

```
co-ansible/
├── playbooks/setup.yml       # Single entry point — imports all roles
├── inventory/
│   ├── csos.yml              # Production (csos.josefkolar.cz, root)
│   └── orb.yaml              # Local dev (OrbStack VM, non-root)
├── roles/
│   ├── base/                 # apt, ffmpeg, Docker (via geerlingguy.docker)
│   ├── auth/                 # Casdoor (OIDC) + casdoor-forward-auth (Caddy forward_auth gateway)
│   ├── stream_proxy/         # mediamtx binary + systemd + UFW + config
│   ├── web_proxy/            # Caddy (via caddy_ansible) + Caddyfile + UFW
│   │                         # Templates ALSO carry the csc.HOST + gfx.csc.HOST sites
│   ├── telemetry/            # Prometheus + Grafana + Node Exporter (Galaxy collections)
│   ├── csc/                  # co-stream-control stack (FastAPI + admin/gfx SPAs
│   │                         # + PostgreSQL 16 + optional DMR 5G tile stack)
│   ├── gfx/                  # LEGACY: orienteering-tv-graphics gfx.
│   │                         # DISABLED in playbook; superseded by csc's gfx SPA.
│   └── ta/                   # Tally Arbiter via Docker Compose (DISABLED in playbook)
├── requirements.yml          # Galaxy roles + collections
├── pyproject.toml / uv.lock  # Control-node toolchain (ansible) via uv
└── csos.enc                  # Ansible Vault encrypted secrets
```

## WHERE TO LOOK

| Task | Location | Notes |
|------|----------|-------|
| Add/change stream slots | `roles/stream_proxy/templates/mediamtx.yml` | Each path = one ingest slot |
| Change reverse proxy routes | `roles/web_proxy/templates/Caddyfile.j2` | Caddy config, Jinja2 templated |
| Add monitoring targets | `roles/telemetry/tasks/main.yml` | `prometheus_scrape_configs` inline |
| Grafana dashboards | `roles/telemetry/tasks/main.yml` | `grafana_dashboards` list with dashboard IDs |
| Secrets/passwords | `inventory/*.yml` or `csos.enc` | Per-inventory vars, vault for prod |
| Public home / privacy / terms pages | `roles/web_proxy/templates/site/*.html.j2` | Static, served by Caddy on the main domain; Google requires them to publish the OAuth app. Operator name + contact from `web_proxy__operator_name` / `web_proxy__contact_email` |
| SSO / group ACLs | `roles/auth/` + `require_group` snippet in `roles/web_proxy/templates/Caddyfile.j2` | Casdoor groups (`{{ auth__org }}/admin` etc.); new users get none by default |
| csc container / env / compose | `roles/csc/templates/{api.env,docker-compose.yml}.j2` | Prod compose stack for co-stream-control |
| csc frontend build knobs | `roles/csc/tasks/build_{admin,gfx}_{local,remote}.yml` | Local = pnpm in the checkout; remote = node throwaway containers |
| Where admin/gfx get built | `roles/csc/defaults/main.yml` → `csc__build_remote` | Control node by default; `--tags csc,remote_build` flips it |
| DMR 5G tile stack on/off | `roles/csc/defaults/main.yml` → `csc__dmr5g_enabled` | Adds `otd` + `dmr5g-mirror` services |
| Enable legacy gfx role | `playbooks/setup.yml` — uncomment the `gfx` import | Superseded by csc's own gfx SPA |
| Enable Tally Arbiter | `playbooks/setup.yml` — uncomment the `ta` role import | Currently off |

## CONVENTIONS

- **Variable namespacing**: `rolename__variable` (double underscore) — e.g. `csos_stream_proxy__write_pass`, `web_proxy__domain`, `telemetry__grafana_admin_pass`, `csc__dmr5g_enabled`
- **No ansible.cfg**: uses Ansible defaults
- **Toolchain via uv**: `pyproject.toml` + `uv.lock` pin ansible and control-node Python deps; run everything with `uv run`
- **No linting config**: no ansible-lint, yamllint, or pre-commit
- **Galaxy roles wrapped in `block: become: true`**: required because `include_role` doesn't propagate `become` to Galaxy role tasks
- **Caddy config managed outside Galaxy role**: `caddy_config_update: false` disables Galaxy's config write; own `Deploy Caddyfile` task with `validate` + `notify: Restart caddy`
- **Restart over reload for Caddy**: TLS/listener changes require restart, not reload (SO_REUSEPORT limitation)
- **Sub-tag deploys on csc**: `csc_db`, `csc_api`, `csc_admin`, `csc_gfx`, `csc_otd` compose freely; each compose call is service-scoped so one component redeploys without touching the others. `csc_db` is NOT implied by `csc_api` (fresh VMs need `--tags csc`) — see `roles/csc/README.md`
- **`remote_build` is a switch tag, not a selector**: it selects no tasks of its own; it only makes `csc__build_remote` true via `ansible_run_tags`. Always pair it with a real tag (`--tags csc,remote_build`). Same pattern applies to any future tag-as-flag
- **Two-branch task files use `include_tasks` + `when`, never `import_tasks` + `when`**: both branches register the same variable (`csc_admin_build_job`), and a *skipped import* still overwrites that register with a skip result. A skipped include never runs its children at all

## ANTI-PATTERNS (THIS PROJECT)

- **Never use Caddy reload for TLS changes** — must restart; reload only applies route/handler changes
- **Never deploy Caddyfile without validation** — `caddy validate --config %s --adapter caddyfile` in copy task prevents broken configs from killing Caddy on restart
- **Do not add `become: true` to individual Galaxy tasks** — wrap the entire `include_role` in a `block` with `become: true`
- **Don't add `become: true` to the control-node build tasks** — they're `delegate_to: localhost` and would sudo on the operator's own laptop
- **Never raise `csc__api_workers` above 1** — the API is single-process by design (ADR-023 in co-stream-control). Its SSE fan-out, admin invalidation bus, and background OResults pollers/replay ticker are in-memory per-process singletons. `workers > 1` silently drops gfx frames and double-runs pollers.

## INVENTORY DIFFERENCES

| Aspect | `csos.yml` (prod) | `orb.yaml` (local dev) |
|--------|-------------------|------------------------|
| Host | `csos.josefkolar.cz` | `csos@orb` (OrbStack SSH) |
| User | `root` | `csos` (non-root, needs become) |
| TLS | Real certs (default) | `tls internal` (self-signed) |
| Domain | `csos.josefkolar.cz` | `csos.orb.local` |
| Secrets | `csos.enc` (vault) | Inline dummy values |

## ROLE EXECUTION ORDER

`base` → `auth` → `stream_proxy` / `telemetry` / `csc` (parallel via `strategy: free`) → `web_proxy`

- `base` installs Docker (needed by `ta`, `csc`, `auth`)
- `auth` deploys Casdoor + casdoor-forward-auth and bootstraps/reconciles the org/groups/applications; `telemetry` (Grafana OIDC) and `web_proxy` (Caddyfile ACLs) both consume its output, so it must run before them
- `web_proxy` reverse-proxies to mediamtx (8888/8889), Prometheus (9090), Grafana (3000), Casdoor (8000), casdoor-forward-auth (9999), and `csc` (127.0.0.1:8100 for api, static bundles for admin + gfx)
- `telemetry` scrapes mediamtx (9998) and Caddy (2019) metrics; Grafana itself logs in via Casdoor OIDC
- `csc` installs PostgreSQL 16 natively, deploys the FastAPI container, builds admin + gfx as static SPAs (on the control node by default), and (optionally) runs the ADR-044 DMR 5G tile stack (`otd` + `dmr5g-mirror`)

## COMMANDS

```bash
# Production deploy (full)
ansible-playbook -i inventory/csos.yml playbooks/setup.yml \
  -e @csos.enc --vault-password-file .pass.env

# Local dev deploy (full)
ansible-playbook -i inventory/orb.yaml playbooks/setup.yml

# Single role (tag-based)
ansible-playbook -i inventory/orb.yaml playbooks/setup.yml --tags web_proxy

# csc sub-tag deploys — see roles/csc/README.md for the tag-composition table
ansible-playbook -i inventory/csos.yml playbooks/setup.yml \
  --tags csc,web_proxy -e @csos.enc --vault-password-file .pass.env
ansible-playbook -i inventory/csos.yml playbooks/setup.yml \
  --tags csc_admin -e @csos.enc --vault-password-file .pass.env
# api container only (rebuild + recreate + alembic), leaves otd/mirror running
ansible-playbook -i inventory/csos.yml playbooks/setup.yml \
  --tags csc_api -e @csos.enc --vault-password-file .pass.env
# build admin/gfx ON THE VM instead of locally (switch tag, needs a real tag too)
ansible-playbook -i inventory/csos.yml playbooks/setup.yml \
  --tags csc,remote_build -e @csos.enc --vault-password-file .pass.env

# Install control-node toolchain (.venv from uv.lock) + Galaxy dependencies
uv sync
uv run ansible-galaxy install -r requirements.yml
# (all commands above: prefix with `uv run` or activate .venv)
```

## NOTES

- **OrbStack `.orb.local` proxy**: forces HTTPS to port 443 — cannot serve plain HTTP. Solved with `tls internal` (self-signed certs) controlled by `web_proxy__disable_tls` inventory var.
- **mediamtx config is 93 lines** — the largest template. Stream slots (paths) are hardcoded there, not dynamically generated.
- **Grafana `root_url`** in telemetry role derives from `web_proxy__domain` — cross-role dependency on `web_proxy` inventory var.
- **csc api uses a single, workspace-aware `api/Dockerfile`** (ADR-045 in co-stream-control): dev and prod share the same image — the compose files differ only in the CMD override (`--reload` in dev, `--root-path /api --workers 1` in prod). The compose ``context`` is the whole repo root because the API image needs the workspace root pyproject + lockfile + `packages/py-shared` sources at build time.
- **admin/gfx build on the control node by default** (`csc__build_remote: "{{ 'remote_build' in ansible_run_tags }}"`). `pnpm --filter ./<app> build` runs in `csc__source_dir` — the *actual* checkout, so `.output/` there gets overwritten and gfx is baked against the deploy target's domain. Only `.output/public/` is rsynced over (`--delete`). Docker images are deliberately outside this switch: they're linux/amd64 and cross-building them on an arm64 laptop is slower than the VM building natively.
- **DMR 5G stack default-on**: `csc__dmr5g_enabled: true`. Adds ~1–2 GB of tiles per Czech event over time on the shared `otd_tiles` volume. Set to `false` in inventory for deployments that don't handle Czech events — the api cascades to Copernicus GLO-30 with no config change on the api side.
- **README is stale in one spot** — references `playbooks/templates/` which no longer exists (moved to `roles/stream_proxy/templates/`).
- **Casdoor's `app-built-in` client secret is publicly readable** via unauthenticated `GET /api/get-application?id=admin/app-built-in` (Casdoor's own design — the app exists so anyone can look up its OIDC metadata). `roles/auth/tasks/reconcile.yml` deliberately authenticates with a `built-in/admin` session cookie instead, never with that client secret.
- **Casdoor 4.x has no default `built-in/admin` password.** Without `initAdminPassword` it stays empty and whoever opens the welcome page first sets it. The role passes `auth__admin_pass` as `initAdminPassword` via `/opt/auth/casdoor.env` (0600), read only when the database is created — changing `auth__admin_pass` later needs the same change in the Casdoor UI, or reconcile can't log in.
- **Casdoor `groups` claim is namespaced `{{ auth__org }}/<name>`**, not bare group names — Caddyfile ACLs and Grafana's `role_attribute_path` must match on the prefixed form.
- **Never `import require_group` without a group argument** — casdoor-forward-auth treats an empty `groups=` as "any signed-in user", and Google/GitHub sign-up is open to everyone.
- **casdoor-forward-auth uses two Casdoor URLs**: `CASDOOR_ENDPOINT` (public `auth__domain`, for the browser) and `CASDOOR_INTERNAL_ENDPOINT` (`http://casdoor:8000`, for token exchange/JWKS). See `roles/auth/README.md`.
- **csc is behind SSO except what the gfx overlay needs**: `gfx.csc.HOST`, `/api/gfx/stream/*`, `/api/gfx-assets/*` and `/api/gps-seuranta/*/map.jpg` stay public (the overlay is loaded by OBS/vMix with no session). Any new endpoint the overlay fetches needs its own public carve-out in `Caddyfile.j2`.
- **csc authorizes itself (co-stream-control ADR-056)**: Caddy's `require_login` on the csc vhost lets any signed-in org member through on purpose — no `groups=` — and csc decides per event from its own grants. The vhost strips client-supplied `X-Forwarded-User/Email/Groups` first, because the API trusts them. Don't reuse `require_login` for anything that doesn't authorize on its own; use `require_group`.
- **`roles/auth/tasks/reconcile.yml` runs on every deploy, not just the first** — `defaults/main.yml`'s `auth__groups`/`auth__providers`/`auth__applications` are the declarative source of truth; editing them and redeploying is enough to change Casdoor's state (see `roles/auth/README.md`).
- **Password login is off on every application, enforced server-side** (Casdoor ≥ 4.x checks it on every password login, whatever `signinMethod` the client sends — 3.159.0 didn't). `reconcile.yml` sets `signinMethods` to a single placeholder entry: not empty (an empty list auto-enables Face ID), and not `Password` with a "Hide password" rule (that only hides the form).
