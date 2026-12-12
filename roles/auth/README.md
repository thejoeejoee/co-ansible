# auth

Centralized SSO gateway for CSOS: [Casdoor](https://casdoor.org) as the OIDC provider, [casdoor-forward-auth](https://github.com/casdoor/casdoor-forward-auth) as the Caddy `forward_auth` gateway. Replaces the Zitadel-based design from PR #7 — see [issue #15](https://github.com/thejoeejoee/co-ansible/issues/15).

## Why Casdoor

Google auto-registration must default to **zero access**, with an admin manually promoting the user afterward — plus manual (non-Google) accounts. Casdoor is a single Go binary (SQLite-capable, no Postgres) with a web admin console for users/orgs/groups/providers, satisfying that requirement without a bespoke bootstrap action script.

## Sign-in is Google/GitHub only

Password-based account creation and login are disabled on every application — `auth__providers` in `defaults/main.yml` is the only way in. New users still get created automatically on first OAuth sign-in (`enableSignUp: true` + each provider's `canSignUp: true`); there's just no password form to create one manually.

This is enforced server-side, not just hidden in the UI: Casdoor 4.x rejects every password login on these applications, whatever `signinMethod` the client claims (verified with direct `/api/login` calls). See the comment above the "Ensure OIDC applications" task in `tasks/reconcile.yml` for why `signinMethods` is a single placeholder entry. (Casdoor 3.159.0, used before, only checked this when the request said `signinMethod: "Password"`.)

Providers are optional per deployment: a provider whose `client_id` is empty or unset (e.g. no `auth__github_client_id` in inventory) is detached from every application, so its button disappears from the login page and Casdoor rejects sign-ins through it. Setting the client ID later re-attaches it on the next deploy. The role fails if no provider is enabled, since password login is off. To add a new provider type, add an entry to `auth__providers` plus its credentials in inventory.

## How default-deny works

New users — whether they sign up via Google or GitHub — start in the `{{ auth__org }}` organization with **zero group memberships**. Casdoor's default JWT format already emits a `groups` claim (a plain array of `org/group` strings) with no custom-claim configuration needed; casdoor-forward-auth reads it at login and answers each of Caddy's `forward_auth` checks with 200 or 403, depending on whether the user is in one of the groups the route asks for (`uri /_auth/auth?groups=...` in the `require_group` snippet of `roles/web_proxy/templates/Caddyfile.j2`). The user's groups also reach the backend as the `X-Forwarded-Groups` header.

An admin assigns a user to `{{ auth__org }}/telemetry` (HLS / WebRTC playback, Prometheus, Grafana as Viewer) or `{{ auth__org }}/admin` (everything, Grafana Admin, csc superadmin) via the Casdoor web UI (**Groups** page, or editing the user directly) — that's the entire "approve a user" flow for HLS/WebRTC, Prometheus and Grafana. There's no custom action/webhook to maintain. csc (stream control) does not use these groups except `admin` (superadmin): its per-event access is managed inside csc, see `roles/csc/README.md`.

Groups are read at login and kept in the session cookie for `auth__forward_auth_session_ttl` (24h by default). A user who was just approved (or removed) has to open `https://{{ web_proxy__domain }}/_auth/logout` and sign in again for the change to apply, or wait for the session to run out — the 403 page says so.

This was verified against a live Casdoor instance (not just documentation), including the exact JWT/`/api/userinfo` payload shape — see the PR history for the token dump.

## Infrastructure as code

`defaults/main.yml` is the single source of truth for what exists in Casdoor: `auth__org`, `auth__groups`, `auth__providers`, `auth__applications`, `auth__theme`. `tasks/reconcile.yml` runs on **every** deploy (not just the first) and upserts each one via `tasks/_ensure_object.yml` — a generic "GET by id, create if missing, update if it already exists and the call site opts into updates" helper. Add a group, rename a display name, add a provider, tweak the theme color: edit the data, redeploy, Casdoor converges.

Two deliberate exceptions to "update on every run":
- The JWT signing cert (`cert-{{ auth__org }}`) is create-once-only — regenerating it would invalidate every issued token.
- Application updates are scoped to specific `columns` (via Casdoor's `?columns=` query param) rather than a full-object replace, because `Application` also carries server-generated `clientId`/`clientSecret` that our declarative body doesn't know. A full-column update would blank them out and break forward-auth/Grafana's already-configured OIDC clients.

## Why forward-auth talks to Casdoor over the compose network

`CASDOOR_ENDPOINT` is the public `https://{{ auth__domain }}`, which the browser is sent to for login. `CASDOOR_INTERNAL_ENDPOINT` (forward-auth ≥ 2.2.0) is `http://casdoor:8000`, so forward-auth's own calls (token exchange, JWKS) stay on the compose network instead of going out through the public hostname and back in through Caddy. That route also fails in OrbStack, where Caddy's certificate is self-signed.

## AI Assistant widget disabled

Casdoor ships a floating "AI Assistant" button that opens an iframe to an external `casbin.org`-hosted service. `auth__ai_assistant_url` defaults to `""`, which is Casdoor's own documented way to hide it (`docker-compose.yml.j2` passes it through as the `aiAssistantUrl` app.conf key). There's no other AI/agent-specific toggle in Casdoor itself — the "Agent-first" framing in its own docs refers to Casdoor optionally acting as an OIDC provider *for* AI agents/MCP clients, which this deployment doesn't use.

## Branding

`auth__theme` (color_primary, border_radius) is applied to the `{{ auth__org }}` organization's `themeData` with `isEnabled: true`. Casdoor resolves theme as application-level override → organization-level → global default (`web/src/Setting.js:getThemeData`), so setting it once at the organization level covers every application's login page uniformly.

The logo (`files/logo.svg`, an orienteering control flag with a play button) and favicon are copied to `{{ auth__home_dir }}/assets/` and served publicly by Caddy at `https://{{ auth__domain }}/csos-assets/`. `reconcile.yml` points the organization's `logo`/`favicon` and each application's `logo` at them (`auth__logo_url`, `auth__favicon_url`). `files/logo-120.png` is the 120×120 version for the Google OAuth consent screen. Uploading it there triggers Google's brand verification, which needs the privacy policy and terms links (thejoeejoee/co-stream-control#145).

## Does Casdoor send email?

Yes — via a `Provider` of category `Email` (SMTP), used for signup email verification, forgot-password codes, and invitation/notification emails. **None is configured here.** Since password-based signup is disabled, the email-verification and forgot-password flows aren't reachable anyway; Google/GitHub already verify the user's email themselves. If a future feature needs Casdoor-sent email (e.g. admin notifications when a new zero-group user signs up), add an `auth__providers` entry with `category: Email` and real SMTP credentials — `tasks/reconcile.yml`'s provider loop only assumes `category: OAuth` today and would need a small adjustment to branch on provider category. csc (stream control) keys access on the e-mail Casdoor forwards: with an Email provider, users can change their address through Casdoor's verified reset flow, which proves they own the new one — re-check co-stream-control ADR-056 before adding one.

## Prerequisites

1. **DNS**: `auth.{{ web_proxy__domain }}` must resolve to the VM (the browser-facing OAuth login redirect goes through this public hostname).
2. **Google OAuth**: create an OAuth client in Google Cloud Console with redirect URI `https://auth.{{ web_proxy__domain }}/callback`, and set `auth__google_client_id` / `auth__google_client_secret` in inventory.
3. **GitHub OAuth**: create an OAuth App in GitHub Developer Settings with the same callback pattern, and set `auth__github_client_id` / `auth__github_client_secret` in inventory.
4. **Secrets** (vault for prod, inline for `orb.yaml`): `auth__admin_pass`, `auth__forward_auth_cookie_secret` (at least 32 characters), `auth__google_client_id`, `auth__google_client_secret`, `auth__github_client_id`, `auth__github_client_secret`.

## Reconcile flow (`tasks/reconcile.yml`, every deploy)

1. Log in as `built-in/admin` with `auth__admin_pass`. Casdoor 4.x set that password itself when it created its database (`initAdminPassword` in `casdoor.env`); there is no default `123` any more, and nothing is rotated here.
2. Upsert the `{{ auth__org }}` organization (incl. theme), the JWT signing cert (create-only), the groups, and the identity providers.
3. Upsert the `forward-auth` and `grafana` OIDC applications with every configured provider attached (`signupGroup` left empty — see default-deny above) and password signin genuinely disabled.
4. Provision `testadmin`/`testtelemetry` accounts when `auth__provision_test_users` is set (local dev only), pre-assigned to their group. Since password login is disabled on the real applications, these accounts can't interactively sign in anymore — they only verify the bootstrap/group plumbing itself. End-to-end login testing needs real Google/GitHub OAuth app credentials, even in local dev.
5. Persist the generated client credentials as Ansible local facts and re-render `forward-auth.env` with the real values.

All calls authenticate with a Casdoor admin **session cookie** (`/api/login` → `Set-Cookie` → forwarded on subsequent calls), not the built-in application's client credentials — those are publicly readable via the unauthenticated `GET /api/get-application?id=admin/app-built-in` endpoint by Casdoor's own design, so this role never depends on them.

## Scope note

This role only covers the auth backend (Casdoor + casdoor-forward-auth) and the ACL wiring for routes that already exist on `main` (HLS, WebRTC, Prometheus, Grafana, the csc admin SPA + API). It does not port PR #7's `/credentials` and `/demo` informational pages — those were unrelated content features bundled into that PR, not part of the auth swap.

## Deploy

```bash
ansible-playbook -i inventory/orb.yaml playbooks/setup.yml --tags auth,web_proxy,telemetry
```
