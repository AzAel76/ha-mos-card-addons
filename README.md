# MOS Card Addons

Three Home Assistant Lovelace cards for
[ha-mos](https://github.com/anym001/ha-mos), the Home Assistant NAS
integration, and its companion
[ha-mos-card](https://github.com/anym001/ha-mos-card) — distributed
together as one Home Assistant Marketplace (formerly HACS) download:

| Card                                                                            | Description                                                                                                                                                                                                                                                    |
| ------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [mos-kind-title-card](packages/mos-card-addons/docs/kind-title-card.md)         | A compact title-bar card summarizing one virtualization kind (Docker, Compose Stacks, LXC, VMs): running/total counts, update/problem badges, and a memory gauge.                                                                                              |
| [mos-server-summary-card](packages/mos-card-addons/docs/server-summary-card.md) | A per-server summary card: identity/version info, live CPU/memory gauges with history, storage pool usage, CPU temperature, and network/service/disk status.                                                                                                   |
| [mos-detail-card](packages/mos-card-addons/docs/detail-card.md)                 | A single-device detail card: point it at one device_id and it auto-detects a Docker/Compose/LXC/VM guest, storage pool, disk, or the server itself, with stats, history, status, and a power toggle. Designed to be opened via popup from the other two cards. |

## Screenshots

![mos-kind-title-card, standard layout](packages/mos-card-addons/docs/screenshots/kind-title-card/Screenshot_standard_layout.png)

![mos-server-summary-card](packages/mos-card-addons/docs/screenshots/server-summary-card/Screenshot_server_summary.png)

_See each card's own doc page (linked above) for more screenshots (layout
variants, GUI editor)._

## Installing

**Requirements:** the [ha-mos](https://github.com/anym001/ha-mos)
integration. Since ha-mos 0.3.4 it ships
[ha-mos-card](https://github.com/anym001/ha-mos-card) itself, so the
companion card no longer needs its own install (remove any separate
copy, as the integration's repair notice says). These add-on cards work
alongside it either way.

**Via the [Marketplace](https://www.home-assistant.io/integrations/marketplace/)
(recommended, Home Assistant 2026.11 or newer):**

1. Settings → Marketplace → **Add from link** (top right). Connect your
   GitHub account if asked; custom repositories need it.
2. Enter `AzAel76/ha-mos-card-addons` and select **Add**.
3. Install **MOS Card Addons** — the Marketplace registers the Lovelace
   resource for you, and new versions appear under Settings → Updates.
4. Add Card → search "MOS", or YAML `type: custom:mos-kind-title-card` /
   `custom:mos-server-summary-card` / `custom:mos-detail-card`. See each
   card's doc page above for its full configuration reference.

On Home Assistant 2026.10 or older, use [HACS](https://hacs.xyz) instead:
HACS → ⋮ → **Custom repositories**, add
`https://github.com/AzAel76/ha-mos-card-addons` with type `Dashboard`, then
install **MOS Card Addons**.

**Manual install (no auto-updates):**

1. Download `mos-card-addons.js` from the
   [latest release](../../releases/latest).
2. Copy it to `<config>/www/community/mos-card-addons/mos-card-addons.js`.
3. Settings → Dashboards → ⋮ → Resources → Add Resource:
   - **URL**: `/local/community/mos-card-addons/mos-card-addons.js`
   - **Type**: `JavaScript Module`

## Requirements

- Node.js 18+ (for building from source only — a Marketplace/manual install needs
  no build tooling).
- The [ha-mos](https://github.com/anym001/ha-mos) integration installed and
  configured in Home Assistant.
- Sensor history recorded by Home Assistant's recorder (on by default) for
  the CPU/memory/pool-usage sparklines in mos-server-summary-card and
  mos-detail-card.
- mos-kind-title-card's running/total/updates counts need an `ha-mos`
  version including [PR #114](https://github.com/anym001/ha-mos/pull/114)
  (merged 2026-09-10); on an older integration version those rows are
  simply omitted.

## Building from source

```bash
npm install
npm run dev --workspace=packages/mos-card-addons    # vite build --watch
npm run build --workspace=packages/mos-card-addons  # one-shot build -> dist/mos-card-addons.js
npm run deploy --workspace=packages/mos-card-addons # build + scp to a HA instance (see .env.example)
```

Home Assistant loads the card as a plain JS module resource, so there's no
hot-reload into the HA frontend itself — after each build, get the file
onto your HA instance and hard-refresh the browser (module scripts are
cached aggressively; a stale console version banner is the most common
"why isn't my change showing up" symptom).

## Contributing

```bash
npm run lint
npm run typecheck
npm run lint:md
npm run format
```

A pre-commit hook runs these (scoped to staged files) automatically.
Commits must follow [Conventional Commits](https://www.conventionalcommits.org/)
(`fix:`, `feat:`, `chore:`, ...), optionally scoped to the card they touch
(`fix(detail-card): ...`) — a commit-msg hook enforces this, and
[release-please](https://github.com/googleapis/release-please) uses it to
automate version bumps and [CHANGELOG.md](packages/mos-card-addons/CHANGELOG.md).
See [CLAUDE.md](CLAUDE.md) for the full architecture and release flow.

## License

[MIT](LICENCE.md)
