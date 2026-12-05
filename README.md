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
  (`LIS RES ERA SUB WM AIP DUP ULG`), per-file license verification on the file
  page (winner and reserve), the human relevance gate (per-shot
  `klaim_narasi` + `bukti_terlihat`), the gap-strategy ladder, the eight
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

- **1.2.0** (2026-12-05) — a second rights layer beside per-file licence verification: new §13 *Hak-pakai saduran* (adaptation-use rights), planted from a three-round copyright study. The two-test doctrine — lawful under copyright law ≠ safe from platform claims, an asset must pass both; a verdict matrix per source type (press clippings, news pages/clips, amateur/UGC footage, agency archives), an adaptation-use checklist, a standard attribution form, internal portion limits, a blacklist plus rejected myths, and two standing treatment standards (the newspaper-clipping class; small source text). The depth material ships as `references/hak-cipta-saduran.md` (jurisdiction and term maps, industry-practice categories, archive & licence routes, closed routes, incident response). §13 loosens no existing gate: an asset that fails §4.2/§5 still fails, and one that passes §13 must still pass G-FOOTAGE, per-file verification, and the relevance gate. The REKONSTRUKSI route (PARALLAX-2.5D + THREEJS-3D engines) is also named in §3.5. Status remains [T].
- **1.1.0** (2026-12-03) — asset repetition budget and contract tightening, from an Opus-led fix round against a combined three-lens critique: new `ULG` rejection code and a per-asset appearance budget — the ledger records `tampil_di` per asset, G-FOOTAGE reports every asset used in ≥3 shots, and a third use is legal only as a written `crop_detail` exception with a different claim (the same budget is enforced at plan time by story-and-shots and at assembly by video-creator). `shot_plan.json` is now the stated primary gate input, and the human relevance gate's observation column is renamed `bukti_visual` → `bukti_terlihat` to end its collision with the plan's demanded-evidence field — the gate itself (a human fills and signs it) is unchanged. The PETA/SKEMA standard paragraphs in §3.5 are replaced by references to the single canonical text, and the Juliane case narrative is condensed to its lessons (each verified to exist as a rule).
- **1.0.0** (2026-12-03) — initial release: the G-FOOTAGE sourcing gate,
  ranked candidates with per-file license verification, the relevance gate,
  the eight visual classes, and the PETA map execution standard (real
  geographic data, structured spec, locked theme, source line; route
  geometry fed as real geometry). Distilled from the Juliane v2,
  Juliane-Fern, Tambora, Mount St. Helens, and Peraliya documentary
  productions.

## License

Proprietary — all rights reserved. See `LICENSE`.
