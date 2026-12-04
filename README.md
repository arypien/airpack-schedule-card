# AirPack — Ventilation Schedule Card

**🇬🇧 English** · [🇵🇱 Polski](README_pl.md)

A Home Assistant **Lovelace card** for the weekly ventilation schedule of a
**Thesslagreen AirPack** heat-recovery unit. For every day of the week it edits up to
four ventilation **episodes** (start time, intensity, supply temperature), the daily
**ventilation start time**, and the global **Winter / Summer** season switch — writing
each change straight back to Home Assistant entities.

![Card preview](https://github.com/user-attachments/assets/3a6ac85e-68aa-4373-97a1-f70a267bf357)

![Home Assistant 2023.8+](https://img.shields.io/badge/Home%20Assistant-2023.8%2B-41BDF5?style=flat-square&logo=homeassistant&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)

---

## Requirements

1. **An AirPack integration** that exposes the schedule entities, e.g.
   [`ha_thesslagreen_airpack_usb`](https://github.com/arypien/ha_thesslagreen_airpack_usb)
   (Modbus RTU over USB/RS-485).
2. **Internet access in the browser** — the card imports `lit-element@2.4.0` from
   unpkg.com, so it will not load on an instance whose clients have no outbound
   internet.

The card writes only through standard services: `time.set_value`, `number.set_value`
and `select.select_option`. Nothing else is called.

### Entities it expects

| Role | Domain | Example (`device_prefix: airpack_home`) |
|------|--------|------------------------------------------|
| Season switch | `select` | `select.airpack_home_harmonogram_lato_zima` |
| Episode start time | `time` | `time.airpack_home_winter_piatek_odcinek_1` |
| Episode intensity | `number` | `number.airpack_home_zima_piatek_odc_1_intensywnosc` |
| Episode supply temperature | `number` | `number.airpack_home_zima_piatek_odc_1_temp_nawiewu` |
| Ventilation start time | `time` | `time.airpack_home_zima_piatek_poczatek_wietrzenia` |

Both seasons exist side by side, so a full AirPack Home schedule is **183 entities**:
112 `number` (7 days × 4 episodes × intensity/temp × 2 seasons), 70 `time`
(episodes + ventilation start, × 2 seasons) and 1 season `select`. Nothing is hardcoded
to those names: in `manual` mode you supply the patterns, in `auto` mode the card scans
the entity registry for the prefix.

---

## Installation

### HACS

The card is **not** in the default HACS catalog — add it as a custom repository:

1. HACS → **Frontend** → ⋮ → **Custom repositories**.
2. Repository: `https://github.com/arypien/airpack-schedule-card`, category
   **Lovelace** → **Add**.
3. Open the new entry → **Download**.
4. HACS registers the resource for you:
   `/hacsfiles/airpack-schedule-card/airpack-schedule-card.js`
   (type **JavaScript module**).
5. Reload the dashboard, then add the card from the card picker.

### Manual

1. Copy `dist/airpack-schedule-card.js` to `<config>/www/airpack-schedule-card.js`.
2. **Edit dashboard → ⋮ → Resources → Add resource**:
   - URL: `/local/airpack-schedule-card.js`
   - Type: **JavaScript module**
3. Reload with `Ctrl+Shift+R`, then add the card from the picker.

> ⚠️ **Replaced the file but the card still behaves like the old version?**
> Two usual suspects, in this order:
> 1. A leftover **`airpack-schedule-card.js.gz`** next to the `.js` — Home Assistant
>    serves the pre-compressed sibling to every browser, so the fresh `.js` is ignored
>    while `curl` without `Accept-Encoding: gzip` happily shows the new one. Delete
>    the stale `.gz` (or regenerate it from the new file).
> 2. Browser cache. Bump the resource URL (`…airpack-schedule-card.js?v=2`) and
>    hard-reload with `Ctrl+Shift+R`.

---

## Configuration

The card works with **no configuration at all** — it scans for the `airpack_home`
prefix. A visual editor (three-dot menu → *Edit*) exposes the same options.

### Minimal

```yaml
type: custom:airpack-schedule-card
```

### Auto mode with a different device prefix

```yaml
type: custom:airpack-schedule-card
entity_mode: auto
device_prefix: airpack_home   # fragment shared by all entity_ids
```

### Manual mode — explicit patterns

```yaml
type: custom:airpack-schedule-card
entity_mode: manual
entities:
  season:      select.airpack_home_harmonogram_lato_zima
  episodeTime: time.airpack_home_{seasonTime}_{day}_odcinek_{n}
  intensity:   number.airpack_home_{season}_{day}_odc_{n}_intensywnosc
  temp:        number.airpack_home_{season}_{day}_odc_{n}_temp_nawiewu
  ventilation: time.airpack_home_{season}_{day}_poczatek_wietrzenia
seasons:
  zima:
    timeKey: winter
    label: Zima
    option: Zima
    match: [zima, winter]
  lato:
    timeKey: summer
    label: Lato
    option: Lato
    match: [lato, summer]
```

**Placeholders** in entity patterns:

| Placeholder | Meaning |
|-------------|---------|
| `{season}` | season key: `zima` / `lato` |
| `{seasonTime}` | key used by `time` entities: `winter` / `summer` |
| `{day}` | day key: `poniedzialek` … `niedziela` |
| `{n}` | episode number: `1` … `4` |

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `entity_mode` | `auto` / `manual` | `auto` | Scan entities by prefix, or use explicit patterns |
| `device_prefix` | string | `airpack_home` | Shared `entity_id` fragment for the auto scan |
| `language` | `auto` / `pl` / `en` | `auto` | UI language (`auto` follows Home Assistant) |
| `title` | string | — | Header title (default: localized) |
| `subtitle` | string | — | Header subtitle (default: the device prefix) |
| `theme` | `auto` / `dark` / `light` | `auto` | Colour scheme (`auto` follows the dashboard) |
| `width` | string | `640px` | Card max-width, any CSS unit |
| `font_size` | number | `14` | Base font size in px — the whole card scales |
| `density` | `compact` / `normal` / `comfy` | `normal` | Row spacing |
| `show_reset` | boolean | `true` | Show the reset-to-defaults button |
| `reset_scope` | `day` / `season` | `day` | Reset the current day or all seven days |
| `vent_default_time` | string | `17:45` | Ventilation start time applied by reset (`HH:MM`) |

---

## Behaviour worth knowing

**Slider ranges come from the entities.** `min`, `max` and `step` are read from the
entity attributes (`10–100 %` and `10–45 °C` for the bundled integration), so a changed
integration range never leaves the card with stale limits. A state outside the reported
range widens the slider instead of being silently clamped.

**`unknown` is not `unavailable`.**
- `unknown` means the episode is **disabled on the device** (register `0xA200`). The
  row is dimmed and dashed, but it stays **writable** — setting a time enables it.
- `unavailable` (e.g. the RS-485 link is down) makes the row read-only with a
  placeholder; writing is refused before any service call is attempted.

**Failed writes are visible.** If Home Assistant rejects a call, a red banner shows the
entity and the error for 8 seconds and the value falls back to the entity state —
nothing fails silently.

**Season detection** reads the `select` entity state and matches it against the `match`
lists, so `Zima`, `winter` and `Winter` all land in the same mode. Switching the toggle
calls `select.select_option`.

**Reset defaults** (button asks for a second click within 4 s):

| Season | Episodes (start / intensity) | Supply temp |
|--------|------------------------------|-------------|
| Winter | 06:00 / 60 %, 08:30 / 25 %, 16:00 / 40 %, 22:00 / 30 % | 22 / 20 / 22 / 20 °C |
| Summer | 07:30 / 30 %, 10:00 / 55 %, 15:00 / 45 %, 21:30 / 25 % | 20 / 18 / 20 / 18 °C |

Ventilation start time is reset to `vent_default_time`. Unavailable entities are skipped
and listed in the browser console.

---

## Troubleshooting

| Symptom | Cause / fix |
|---------|-------------|
| Picker says *Custom element doesn't exist* | Resource missing or wrong type — must be **JavaScript module**; also check that the browser can reach unpkg.com |
| Card shows the old layout/values after replacing the file | Stale `…js.gz` sibling served by Home Assistant, or browser cache → see the warning under *Installation* |
| Episode rows dimmed with dashes | Episode disabled on the device (`unknown`); set a time to enable it |
| Rows greyed out with an “unavailable” placeholder | The integration has no connection to the recuperator — check its logs |
| Whole card empty with a ⚠ banner | Auto scan found nothing — verify `device_prefix`, or switch to `entity_mode: manual` |
| UI in English despite a Polish dashboard | Set `language: pl`; `auto` follows the Home Assistant user language |

---

## Development

`dist/airpack-schedule-card.js` is the source — a single hand-written ES module, no
build step:

```bash
git clone https://github.com/arypien/airpack-schedule-card.git
cd airpack-schedule-card
# edit dist/airpack-schedule-card.js
node --check dist/airpack-schedule-card.js
```

Testing against a live instance:

```bash
cp dist/airpack-schedule-card.js /path/to/homeassistant/config/www/airpack-schedule-card.js
# then Ctrl+Shift+R — and make sure no stale .js.gz lies next to it
```

Bump `CARD_VERSION` at the top of the file and add a `CHANGELOG.md` entry with every
release; the version is printed to the browser console on load.

---

## License

[MIT](./LICENSE) · [Changelog](./CHANGELOG.md)
