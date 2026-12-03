# footage-finder

**Footage Finder** (skill name `footage-finder`) — a standalone sourcing
stage that runs *before* production: for every shot on a locked shot list it
delivers a visual file that is the right subject, the right era/variant,
high enough resolution, and clear of the consuming project's license
whitelist — or it states in writing that the shot is a gap and which
gap-closing strategy was chosen. Its gate is **G-FOOTAGE**: production does
not start until every shot is FILLED or carries a written gap decision.

The skill is written in Bahasa Indonesia. It consumes a locked script or
shot plan (e.g. from `script-forge` / `story-and-shots`) and hands an
asset package — chosen files, reserves, and ledger-ready metadata — plus a
gap report to the production stage (`video-creator`).

## Contents

- `SKILL.md` — the skill (≈300 lines): the G-FOOTAGE gate, per-shot ranked
  candidates, quality floors and the rejection taxonomy
  (`LIS RES ERA SUB WM AIP DUP`), per-file license verification on the file
  page (winner and reserve), the human relevance gate (per-shot
  `klaim_narasi` + `bukti_visual`), the gap-strategy ladder, the eight
  legitimate visual classes (§3.5 — footage, video cuts, archive stills,
  newspaper cuts, generated illustration, maps, schemas, data artifacts,
  animation), and the map execution standard: a PETA-class shot is
  satisfied only by a real cartographic rendering from accurate geographic
  data, built to a structured spec with a locked theme and a mandatory
  source line.
- `references/peta-sumber.md` — the source map: where each visual class is
  sourced, in priority order.
- `references/sumber-terbukti.md` — the proven-source registry: sources
  verified in past productions, with their license and quality notes.

## Version history

- **1.0.0** (2026-12-03) — initial release: the G-FOOTAGE sourcing gate,
  ranked candidates with per-file license verification, the relevance gate,
  the eight visual classes, and the PETA map execution standard (real
  geographic data, structured spec, locked theme, source line; route
  geometry fed as real geometry). Distilled from the Juliane v2,
  Juliane-Fern, Tambora, Mount St. Helens, and Peraliya documentary
  productions.

## License

Proprietary — all rights reserved. See `LICENSE`.
