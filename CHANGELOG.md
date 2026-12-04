# Changelog

## 1.0.1 — 2026-12-04

First public update since 1.0.0. Keeps the same card layout and options; fixes the
writing layer and documents the things that used to bite.

### Fixed

- **Slider ranges come from the entities**, not from constants baked into the card.
  Intensity was `0–100` while the integration accepts `10–100`, supply temperature
  `14–28 °C` while the integration accepts `10–45 °C` — the card happily sent values
  Home Assistant then rejected. `min` / `max` / `step` are now read from
  `attributes` on every render.
- **A state outside the entity range is no longer clamped silently.** If the entity
  reports 31 °C while `max` is 28, the slider widens to `max(31, …)`, so the real
  state stays visible and is not overwritten on the first drag.
- **A disabled episode (`unknown`) can be enabled from the card.** `state === 'unknown'`
  (episode disabled on the device, register `0xA200`) is now writable — only
  `unavailable` is refused before a service call. An empty time field shows a dashed
  border and the hint “— set a time —”.
- **Other days no longer show the value of the day you just edited.** The `@input`
  handler wrote `textContent` straight into the DOM, which Lit knew nothing about, so
  after editing Friday the remaining days displayed the same number until a page
  reload. Drag preview is now kept per entity in a `_live` map and rendered normally;
  the map is cleared on day/season switch and when the entity state catches up.
- **The slider no longer shows a “ghost” value.** Lit skips setting a property when
  the value did not change since the last render, while the DOM may have been changed
  by hand. `_syncRanges()` in `updated()` pulls `range` / `time` field values back to
  the rendered value (`data-v`).
- **Failed writes are visible.** A rejected `callService` now shows
  `⚠ Home Assistant rejected the write: …` for 8 s, logs the error to the console, and
  drops the slider preview back to the entity state instead of failing silently.
- `number` values are clamped to the entity range before sending (`console.warn`
  instead of a server-side error).
- **Card language is taken from `hass` on the first render** — no more EN → PL flash
  (`_lang` used to be set only in `updated()`).
- The ventilation row follows the same rules as episodes (writable while `unknown`).

### Added

- **Auto entity scan** is the documented default: point the card at a device prefix and
  it resolves all 183 schedule entities by itself (`entity_mode: manual` still accepts
  explicit patterns with `{season}`, `{seasonTime}`, `{day}`, `{n}` placeholders).
- **Visible version stamp** in the browser console on load
  (`AIRPACK-SCHEDULE-CARD  v1.0.1`), so “is the browser running the new file?” is a
  one-look question. The card header stays clean — no version badge in the UI.

### Documentation

- README (EN + PL) rewritten: requirements (including the fact that the card imports
  `lit-element` from unpkg.com and therefore needs internet access in the browser),
  the entity table with real example ids, slider/write behaviour, reset defaults,
  a troubleshooting table, and the **stale `.js.gz` trap** — Home Assistant serves a
  pre-compressed sibling to every browser, so replacing the `.js` alone can leave the
  old card running indefinitely.

## 1.0.0 — 2026-11-30

- First release: 7 days × 4 ventilation episodes + ventilation start time, visual
  editor, PL/EN, light/dark themes, reset to defaults.
