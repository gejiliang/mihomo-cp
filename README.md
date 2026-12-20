# Mihomo Control Plane (mihomo-cp)

Web-based management panel for [mihomo](https://github.com/MetaCubeX/mihomo) proxy. Edit configuration through a structured UI or raw YAML editor, validate with the mihomo binary, and publish changes with one click.

[中文说明](./README.zh.md)

## Features

- **Proxy Management** — Create, edit, delete, copy, and reorder proxy nodes (ss, vmess, vless, trojan, hysteria2, tuic, etc.) with auto country detection and per-proxy latency testing. The same page lists every node of the native `proxy-providers` subscriptions (read-only) with source labels/filtering, a protocol filter that includes AnyTLS, safe runtime metadata only (no URL, server address or credentials), and per-node/batch latency tests. Subscription nodes are never editable, copyable, deletable or reorderable, and are never copied into the static table; a provider that fails to load is shown as unknown (never 0) while the static list stays usable
- **Proxy Groups** — Selector, URLTest, Fallback, LoadBalance, Relay groups with drag-sort members
- **Rules & Rule Providers** — Full rule CRUD with type/payload/target, rule-set provider management
- **System Config** — General, TUN, DNS, External Controller settings via structured UI
- **Config Editor** — Direct YAML editing for advanced users, integrated with the publish workflow
- **Publish Center** — Preview diff, validate (structural + mihomo binary check), publish, discard changes, rollback, version history with date-prefixed versions (e.g., `20260324-1`)
- **Overview Dashboard** — Active connections with close/add-rule actions (auto-refresh), proxy list with concurrent batch latency testing
- **Runtime Monitor** — Live connections with search/close, proxy groups with delay testing and switching, running rules/providers, quick "add rule" from connection host
- **Traffic Accounting & Quota Alerts** — Per-vendor monthly quota tracking: local per-node accounting (polls `/connections`, attributes deltas to the outbound node), optional vendor-reported usage via the `subscription-userinfo` header, billing-cycle aware (custom reset day + hour/minute + IANA timezone), daily usage chart, and threshold alerts (once per cycle) via Bark / ntfy / webhook
- **Subscription Management** — CRUD + refresh for native `proxy-providers` subscriptions with vendor-reported usage, expiry and quota supplements, precise reset schedules (day/hour/minute, IANA timezone — e.g. the 10th 12:00 Asia/Shanghai), clamped remaining traffic, unknown-never-zero display, draft-only edits flowing through the existing Publish Center, and URL masking (subscription URLs never leave the server). A second source type, **traffic source**, adopts an EXISTING traffic provider (static/legacy node sets) without creating a native provider or touching the config draft: all mutations are metadata-only (`draft_changed` always false), the subscription URL stays owned by the traffic provider (never duplicated), node count = static proxies matched by the provider's node patterns, and aggregate vendor counters (e.g. Just My Socks JSON `monthly_bw_limit_b`/`bw_counter_b`) are decoded without inventing per-direction traffic, expiry or vendor timezone
- **Node Exit-IP Scoring** — Real full-node egress tests through throwaway isolated mihomo instances (loopback-only, no TUN/DNS hijack, operator-configured physical underlay interface + explicit DNS upstreams), scored via the public [Net.Coffee](https://ip.net.coffee) APIs: Claude trust score (0–100, higher = more trusted; a third-party score, not an Anthropic official one) plus comprehensive IP intelligence (ASN, country, residential/datacenter, VPN/proxy/Tor/abuse flags). Per-source response-IP validation (exact vs same-/24 CIDR vs mismatch), per-egress-IP score dedup, 7-day automatic refresh with persisted queue (restart-safe), backoff + Retry-After handling, and manual single/batch refresh
- **i18n** — Chinese and English, switchable from header dropdown
- **Auth** — JWT-based login, admin/readonly roles, user management, password change
- **Single Binary** — Frontend embedded via `embed.FS`, no separate web server needed

## Tech Stack

| Layer    | Technology                                         |
|----------|----------------------------------------------------|
| Backend  | Go 1.22+, `net/http` stdlib router, SQLite (modernc.org/sqlite) |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS, shadcn/ui |
| State    | Zustand (auth, drafts, i18n)                       |
| HTTP     | ky (frontend), stdlib (backend)                    |
| Auth     | JWT (access + refresh tokens), bcrypt passwords    |

## Quick Start

### Prerequisites

- Go 1.22+
- Node.js 20+ and npm (or pnpm)
- mihomo binary (for config validation)

### Build

```bash
# Build frontend + backend
make build

# Or separately:
cd web && npm install && npm run build
cd .. && go build -o mihomo-cp ./cmd/mihomo-cp
```

### Cross-compile for Linux

```bash
cd web && npm run build && cd ..
GOOS=linux GOARCH=amd64 go build -o mihomo-cp ./cmd/mihomo-cp
```

### Run

```bash
./mihomo-cp -host 0.0.0.0 -port 8080 -db ./data/mihomo-cp.db
```

On first launch, create an admin user via the UI (default signup creates admin role).

### Configuration

After login, go to **Settings** and configure:

| Setting              | Description                          | Example                    |
|----------------------|--------------------------------------|----------------------------|
| Config Path          | Path to mihomo's config.yaml         | `/etc/mihomo/config.yaml`  |
| Working Directory    | mihomo working directory             | `/etc/mihomo`              |
| Binary Path          | Path to mihomo executable            | `/usr/local/bin/mihomo`    |
| Controller URL       | mihomo external controller endpoint  | `http://127.0.0.1:9090`   |
| Controller Secret    | API secret for mihomo controller     | `your-secret`              |

### Config file permissions

Publish, automatic recovery, rollback and discard replace the configured YAML
atomically with mode `0600`; existing Unix owner/group are retained. Validation
also writes its temporary config with `0600`. Existing broader permissions are
removed on the next successful write. A failed write leaves the previous file
untouched. Config paths must be regular files (symlinks are rejected), and the
control plane needs write/execute access to the containing directory. A failed
first publish removes the newly created file; recovery failures are recorded in
publish history.

Run mihomo as the config owner (or with appropriate privileged access); a separate
unprivileged account cannot read an owner-only file. Before rollout, check both
service identities, directory access and existing config ownership. After a test
publish/discard/rollback, verify `stat -c '%a %U %G' /path/to/config.yaml` reports
`600` and the intended owner/group, and verify reload under the actual mihomo
service identity. Tests use local fake controllers and do not establish access
for a deployed service.

### Docker

```bash
docker build -t mihomo-cp .
docker run -d -p 8080:8080 -v ./data:/app/data mihomo-cp
```

## Architecture

```
cmd/mihomo-cp/          # Entry point
internal/
  handler/              # HTTP handlers (auth, proxies, groups, rules, publish, runtime, settings)
  middleware/           # JWT auth, admin-only, request logging
  model/               # Data models (User, Proxy, ProxyGroup, Rule, RuleProvider, etc.)
  server/              # HTTP server setup and route registration
  service/             # Business logic (auth, config rendering, validation, publish, mihomo client, GeoIP detection)
  store/               # SQLite data access layer with auto-migrations
web/
  src/
    api/               # API client (ky-based, typed endpoints)
    components/        # React components (layout, proxies, rules, publish, runtime, shared)
    i18n/              # Internationalization (en.ts, zh.ts)
    pages/             # Route pages (overview, proxies, rules, settings, publish, runtime)
    stores/            # Zustand stores (auth, draft)
```

## Workflow

1. **Edit** — Modify proxies, groups, rules, system config, or raw YAML via the UI
2. **Preview** — Go to Publish Center to see the diff between draft and running config
3. **Validate** — Structural validation (dangling refs, circular deps) + mihomo binary test
4. **Publish** — Write config to disk and reload mihomo; auto-rollback on failure
5. **Monitor** — Check runtime connections, proxy delays, and active rules

## API

All endpoints are prefixed with `/api/`. Authentication required unless noted.

| Method | Path                              | Description                |
|--------|-----------------------------------|----------------------------|
| POST   | `/auth/login`                     | Login (public)             |
| POST   | `/auth/refresh`                   | Refresh token (public)     |
| GET    | `/auth/me`                        | Current user info          |
| PUT    | `/auth/change-password`           | Change password            |
| GET    | `/proxies`                        | List proxies               |
| POST   | `/proxies`                        | Create proxy               |
| GET    | `/proxy-groups`                   | List proxy groups          |
| POST   | `/proxy-groups`                   | Create proxy group         |
| GET    | `/rules`                          | List rules                 |
| POST   | `/rules`                          | Create rule                |
| GET    | `/rule-providers`                 | List rule providers        |
| GET    | `/system-config`                  | Get system config          |
| PUT    | `/system-config`                  | Update system config       |
| GET    | `/publish/status`                 | Draft change status        |
| GET    | `/publish/preview`                | Preview draft YAML + diff  |
| POST   | `/publish/validate`               | Validate draft             |
| POST   | `/publish`                        | Publish draft              |
| POST   | `/publish/discard`                | Discard draft changes      |
| POST   | `/publish/rollback`               | Rollback to last success   |
| GET    | `/publish/history`                | Publish history            |
| POST   | `/runtime/native-precheck`         | Bounded non-secret runtime fragments; currently NOT_BOUND |
| GET    | `/runtime/connections`            | Live connections           |
| GET    | `/runtime/proxies`                | Running proxy status       |
| GET    | `/runtime/rules`                  | Running rules              |
| GET    | `/runtime/providers`              | Running providers          |
| GET    | `/runtime/proxy-providers`        | Native proxy-provider (subscription) nodes — safe read-only inventory |
| GET    | `/runtime/proxy-providers/{provider}/{node}/healthcheck` | Provider-scoped subscription node delay test (only the delay is returned) |
| GET    | `/settings`                       | App settings               |
| PUT    | `/settings`                       | Update app settings        |
| GET    | `/settings/config-yaml`           | Get config YAML (draft or file) |
| PUT    | `/settings/config-yaml`           | Save config YAML draft     |
| DELETE | `/settings/config-yaml`           | Clear config YAML draft    |
| GET    | `/settings/users`                 | List users (admin only)    |
| POST   | `/settings/users`                 | Create user (admin only)   |
| GET    | `/subscriptions`                  | List subscriptions with status |
| POST   | `/subscriptions`                  | Create subscription (draft; admin only) |
| GET    | `/subscriptions/providers`        | Native providers available for linking |
| GET    | `/subscriptions/{id}`             | One subscription with status |
| PUT    | `/subscriptions/{id}`             | Update subscription (draft; admin only) |
| DELETE | `/subscriptions/{id}`             | Delete subscription + draft provider (admin only; 409 with references when groups still `use` it) |
| POST   | `/subscriptions/{id}/refresh`     | Refresh userinfo + provider (admin only) |
| GET    | `/node-scores`                    | Node exit-IP scores & queue state |
| GET    | `/node-scores/{id}`               | One node score (id percent-encoded) |
| POST   | `/node-scores/{id}/refresh`       | Queue one node re-score (admin only) |
| POST   | `/node-scores/refresh`            | Queue batch re-score `{ids}` or `{all}` (admin only) |

See [docs/subscription-score-api.md](docs/subscription-score-api.md) for the full subscription & scoring contract, including the operator-configurable egress isolation settings (`isolation_interface`, `isolation_dns`).

### Native precheck projection

`POST /api/runtime/native-precheck` uses the existing access JWT and the
server's existing MihomoClient. It is read-only and accepts exactly:

```json
{"operation":"native-precheck","child_context":"child-1","peers":["192.0.2.1"],"budget_ms":1000}
```

`child_context` is a 1–64 character ASCII identifier (letters, digits, `_`, `-`).
`peers` is the caller's claimed complete set of 1–256 unique canonical IPv4
addresses; it is unverified input. `budget_ms` is an integer from 1 to 20000.
Unknown, repeated, case-variant, null or malformed fields, trailing JSON and
query parameters are rejected. No target, controller, URL, path, credentials
or trusted evidence can be supplied by the caller.

The getter reads only fixed `GET /rules` and then `GET /connections`, without
redirects, retries or fallback. Each response is capped at 64 KiB, input and
output at 16 KiB. One local deadline covers request reading, parsing, both
controller reads and output: the earlier of incoming cancellation/deadline,
the remaining supplied budget and 20 seconds. This is not proof of a cross-host
20-second deadline. Errors contain only fixed codes/messages (`invalid_request`,
`deadline_exceeded`, `source_unavailable`), never upstream bodies or errors.

A successful read returns `data.status: "NOT_BOUND"`, `data.fragments` with
fixed method/projection version and numeric `rule_count`/`connection_count`,
and `data.facts` with each value explicitly `"UNKNOWN"`: `target_binding`,
`child_context_binding`, `complete_peer_binding`, `dns_no_fake_ip`,
`effective_policy`, `proxy_exclusion`, `source_version`,
`observed_at`, `valid_until`, and `loaded_association`. Only counts are projected;
rule payloads, chains and nested metadata are never returned. Empty connections
and a raw DIRECT rule do not prove exclusion or native routing.

**Actual DNS/noFakeIP, effective policy, proxy exclusion, loaded provenance and
the trusted business target/context/complete-peer binding are not connected.**
The normal service therefore always remains NOT_BOUND; it has no qualification
or caller-supplied trusted-source mechanism. Fake controller tests verify only
this bounded projection and failure behavior, not actual routing. Existing raw
runtime endpoints retain their existing behavior.

## License

[MITNC-1.0](LICENSE) (`LicenseRef-MITNC-1.0`) — MIT + NO CLAUDE License.
