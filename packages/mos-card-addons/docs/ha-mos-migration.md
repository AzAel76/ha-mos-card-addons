# Moving the detail card into ha-mos: integration notes

For whoever (or whichever coding agent) ports code from this repository into
[ha-mos](https://github.com/anym001/ha-mos). It describes how these cards work
together with `mos-card` and third-party cards on one real dashboard, and where
the code differs from ha-mos's own card conventions.

Checked against ha-mos 0.4.3 (commit `b4b46fd`) and mos-card-addons 0.3.1, by
reading the source of both. Nothing here has been tested as a port. Device IDs
are replaced with placeholders.

## Summary

1. `mos-card` needs **no change**: its `[[device_id]]` placeholder is all the
   detail card needs to open as a popup for a row.
2. `mos-overview-card` needs **configurable actions** on its pools and on the
   server. Today a pool tap always opens more-info and the server has no action.
3. The detail card must keep accepting a plain `device_id` for guests, pools and
   the **server device**, which has no `model_id`.
4. Match pool disks on the device's `serial_number` (new in ha-mos 0.4.3), not on
   `identifiers` as the code here does.
5. Ignore unknown option keys and fall back on unknown layout values. The
   dashboard below contains one of each.

## The dashboard

One sections view with one column per MOS server (two servers). Each column has
the same structure:

```text
mos-server-summary-card            server header, gauges, pools, CPU temp, services
│  tap a pool                 ──▶  popup: mos-detail-card (pool)
│  hold CPU temperature       ──▶  popup: mos-detail-card (server)
│
└─ expander-card  × 4              Compose, Docker, LXC, VM
   ├─ title-card: mos-kind-title-card     always visible, tap to expand
   └─ cards: mos-card                     one kind, one server
      └─ tap a row            ──▶  popup: details for that guest
```

| Card                                   | Count | Role                                           |
| -------------------------------------- | ----- | ---------------------------------------------- |
| `mos-server-summary-card`              | 2     | Column header, one per server                  |
| `mos-kind-title-card`                  | 8     | Expander header, one per server and kind       |
| `mos-card` (ha-mos)                    | 8     | Rows inside each expander                      |
| `mos-detail-card`                      | 4     | Popup content: pool, server, Compose, Docker   |
| Hand-built popup (three stacked cards) | 6     | Popup content not yet moved to the detail card |

Third-party pieces involved: `expander-card`,
[popup-card](https://github.com/olivierplante/popup-card) (handles the
`fire-dom-event` action), and, in the older popups only, `bubble-card` and
`statistics-graph-chart-card`. `card-mod` only makes the summary card's
background transparent.

## Interactions

### 1. `mos-card` row → detail card

```yaml
type: custom:mos-card
server: <server_device_id>
kinds: [docker_container]
group_by_kind: false
compact: true
tap_action:
  action: fire-dom-event
  popup_card:
    title: Details
    content:
      type: custom:mos-detail-card
      device_id: "[[device_id]]"
      show_identity: true
      show_stats: true
      show_history: true
      history_hours: 3
      sparkline_show_value_scale: true
      sparkline_show_time_scale: true
      show_status: true
      show_power_toggle: true
```

`mos-card` fills `[[device_id]]` at any depth of the action (`fillPlaceholders`
in `rows.ts`). The detail card only ever receives a resolved ID, so it contains
no placeholder code. Keep it that way.

### 2. Pool → detail card

```yaml
type: custom:mos-server-summary-card
pool_tap_action:
  action: fire-dom-event
  popup_card:
    title: Details
    content:
      type: custom:mos-detail-card
      device_id: "[[pool_device_id]]"
      show_power_toggle: false
```

**Gap in ha-mos:** `renderPool()` in `overview-card.ts` calls `moreInfo()`
directly, with no config option to change it.

### 3. Server → detail card

```yaml
type: custom:mos-server-summary-card
cpu_temp_hold_action:
  action: fire-dom-event
  popup_card:
    content:
      type: custom:mos-detail-card
      device_id: "[[server_device_id]]"
      show_hardware_sensors: true
```

This opens all temperatures, grouped CPU → System → Disk. The server device has
no `model_id`, so the card recognizes it as the `via_device_id` parent of a MOS
device (`isServerDevice()`), the same rule as `findServerDevices()` in ha-mos.

**Gap in ha-mos:** the overview card has no action on the server heading or on
its CPU, memory and temperature tiles.

### 4. Title card → expander

```yaml
type: custom:expander-card
title-card-clickable: true
title-card:
  type: custom:mos-kind-title-card
  server: <server_device_id>
  kind: docker # docker | compose | lxc | vm
  layout: compact
  show_cpu: true
  show_link: true
cards:
  - type: custom:mos-card
    # ...
```

A tap anywhere on the title card expands the section, except on its web UI link,
which stops the event from reaching the expander.

The title card is not planned to move. What this dashboard would lose is a
header for **one kind on one server**, with running/total, updates, problems,
CPU and memory. The overview card's guest tiles cover most of that, but always
show every kind together, and `collapse_groups` in `mos-card` folds Docker
container groups, not whole kinds. A `kinds` option on the overview card, or
foldable kind headings in `mos-card`, would close the gap.

## What the detail card replaces

Six popups on this dashboard still use the older, hand-built version: a vertical
stack of `bubble-card` (power and update state), `markdown` (image description)
and `statistics-graph-chart-card` (CPU and memory). They derive entity IDs from
text:

```yaml
entity: "{{ '[[entity]]' | regex_replace('_state$', '_cpu_usage') }}"
```

This breaks as soon as an entity is renamed. The detail card finds entities
through the registries instead, so a single `device_id` replaces the whole
stack. One difference: the older popup also charts memory, while the detail card
shows memory as a current value only.

## Suggested additions to the overview card

Names are suggestions; the behavior is what matters.

| Option                                      | Placeholders                              | Default             |
| ------------------------------------------- | ----------------------------------------- | ------------------- |
| `pool_tap_action` (also hold, double tap)   | `[[device_id]]`, `[[entity]]`, `[[name]]` | More-info, as today |
| `server_tap_action` (also hold, double tap) | `[[device_id]]`, `[[name]]`               | None                |

Reusing the row placeholders from `mos-card` means one popup snippet works
everywhere. The summary card's `[[pool_device_id]]` and `[[server_device_id]]`
don't need to survive, because that card isn't moving. `fillPlaceholders()` and
`moreInfoEntity()` already exist in `rows.ts`.

Built-in navigation from a row, pool or server to the detail card, without
popup-card, would be a further improvement, but this dashboard doesn't need it.

## Compatibility for existing dashboards

- **Keep** the element name `mos-detail-card` and `device_id`. The options this
  dashboard sets are `show_identity`, `show_stats`, `show_history`,
  `history_hours`, `sparkline_show_value_scale`, `sparkline_show_time_scale`,
  `show_status`, `show_power_toggle`, `cpu_temp_detail_style` and
  `show_hardware_sensors`.
- **Rely on defaults** for everything else. `show_update_button`,
  `show_pool_disks` and `show_containers` are on by default and are in use here
  without being set.
- **Don't throw on old values.** This dashboard has `cpu_temp_detail_style: bar`
  (the valid value is `bars`) and `pool_disk_detail: basic` (no longer an
  option). The card currently falls back to bars and ignores the unknown key.
  Strict validation would turn both popups into error cards.

The full option list is in [detail-card.md](detail-card.md).

## Porting notes

### Where the code is

Everything is under `packages/mos-card-addons/src/`.

| Source                           | Contents                               | In ha-mos `frontend/src/`                |
| -------------------------------- | -------------------------------------- | ---------------------------------------- |
| `detail-card/mos-detail-card.ts` | The card                               | New file                                 |
| `detail-card/editor.ts`          | Visual editor                          | New file                                 |
| `detail-card/detail-kinds.ts`    | Which entities each kind has           | Merge with `KIND_INFO` in `devices.ts`   |
| `detail-card/gesture.ts`         | Tap, hold, double tap                  | Use `action-handler-directive.ts`        |
| `shared/devices.ts`              | Registry subscriptions, entity lookup  | Mostly exists in `devices.ts`            |
| `shared/gauge.ts`                | Ring element                           | Use `renderGauge()` in `render.ts`       |
| `shared/sparkline.ts`            | Sparkline with optional scales         | Extend `sparklinePath()` in `history.ts` |
| `shared/history.ts`              | Recorder query for any number of hours | Extend `HistoryLoader`                   |
| `shared/unit.ts`                 | Byte conversion and formatting         | Port what is needed                      |

### Where the two codebases differ

1. **Disk matching.** `diskSerial()` parses the serial out of the device's
   `identifiers`, which the ha-mos card rules forbid. ha-mos 0.4.3 sets
   `serial_number` on disk devices. Compare that with the
   `member_disk_serials` and `parity_disk_serials` attributes of the pool's
   usage sensor. `serial_number` has to be added to `DeviceRegistryEntry`.
2. **History length.** `HISTORY_WINDOW_MS` is fixed at one hour. The detail card
   needs `history_hours` (3 by default, 1–24).
3. **Ring and bar colors.** This repository changes color at 25, 50 and 75 %,
   ha-mos at 50, 75 and 90 %. Use the ha-mos scale for percentages. The
   temperature bars feed °C into the same scale, so check how they look.
4. **Text.** All text here is hardcoded English. ha-mos needs keys in both
   `en.json` and `de.json`.
5. **Helper elements.** `mos-detail-gauge` and `mos-detail-sparkline` are
   separate custom elements. ha-mos draws both as plain SVG, which also avoids
   registering two more names.
6. **UPS.** The detail card has no `ups` kind. ha-mos rows include UPS devices,
   so a `mos-card` with a detail popup on every row needs either a UPS view or a
   clear message.

### Behavior worth keeping

- The power toggle calls `switch.turn_on` or `switch.turn_off` from the current
  state, never `toggle`.
- Updating asks for confirmation first. Closing the popup cancels a pending
  confirmation, so reopening it is never one tap away from installing.
- The container health sensor has device class `problem`: `on` means unhealthy,
  and unknown means no verdict, not healthy.
- Guest memory is shown as a share of the server's installed memory, read from
  the parent device.
- Memory history is never drawn. History is requested without attributes, so the
  unit of older values isn't known.
- Hardware sensors can repeat CPU and disk temperatures, and MOS offers no
  reliable way to detect that. `show_hardware_sensors: false` is the way out.

## While both are installed

ha-mos defines its elements through `defineWhenHostReady()`, which skips a name
that is already taken. mos-card-addons 0.3.1 has no such check. So if both ship
`mos-detail-card`:

| Loads first     | Result                                                                                                          |
| --------------- | --------------------------------------------------------------------------------------------------------------- |
| mos-card-addons | No error, but the **old** detail card is used                                                                   |
| ha-mos          | The ha-mos card is used. The add-ons bundle throws at its detail card, after its other two cards are registered |

ha-mos only needs to use its existing helper for the new card and its editor.
The fix for the add-ons side belongs here, in a final release that no longer
registers `mos-detail-card` once ha-mos provides it.

## Checklist for the port

- [ ] A `mos-card` row opens the detail card for Docker, Compose, LXC and VM.
- [ ] A pool in the overview card opens the pool view, with its data and parity
      disks.
- [ ] The server in the overview card opens the grouped temperatures.
- [ ] The popup works when closed and reopened, and for a different row.
- [ ] Power toggle, and update with confirmation, work inside the popup.
- [ ] The configs above load unchanged, including the two outdated values.
- [ ] Nothing breaks with mos-card-addons still installed.

## License

MIT, copyright (c) 2026 AzAel76. Keep the notice from
[LICENCE.md](../../../LICENCE.md) with any code that is reused.
