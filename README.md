![Look At Me Maps banner](https://raw.githubusercontent.com/zees-games/lam-maps/main/docs/banner.png)

Maps for [mg-look-at-me](https://github.com/zees-games/mg-look-at-me), the Look At Me game. Each house is a converted Steam Workshop map: its walls and floors are the source's geometry (every texture, model and sound mapped to a free or own one), with rooms read off the same geometry, joined by doors and stairs, with doors, keys, chests, levers, fuse boxes and witches. The game's builder deals them and proves each house can be solved.

## Download / Getting started

This is a content pack for a GameSpice game, not a standalone download. Install [Godot 4.7](https://godotengine.org/download), then let [gs-bootstrap](https://github.com/gamespice-platform/bootstrap) clone the game and link this pack into it:

```bash
git clone https://github.com/gamespice-platform/bootstrap.git
cd gs-bootstrap
./bootstrap.sh
```

A ready-to-play bundle is not available yet; it is planned with the games' next release.

## What's in it

| What | Count | Which |
| --- | --- | --- |
| Maps (`provides.json`) | 4 | Villa by Night, Functionalist Night, Deco Mansion by Night, The Forgotten Wing |

## Maps

| Map id | What it is |
| --- | --- |
| `lam_villa_night` | A villa at night. You start on a walled terrace. A hedge maze lies west, a fountain court in the middle, the villa behind. Heavy fog, dark ambient light, a few warm rooms. |
| `lam_functionalist_night` | A modernist house and grounds at night, on three levels: a ground floor with a long hall, radio room, sauna and garage workshop; an upper floor with a lounge, balcony, roof terrace, bedrooms, music room and library (the gold key is here); and an underground level reached by a lift, with a wine cellar, plant room and a secret garage whose door has no power until a switch is flipped. |
| `lam_deco_mansion_night` | A three-storey mansion at night. You start on the south lawn. The ground floor has the entrance hall, ballroom, library and service rooms. The great stairs go up to the bedrooms and gallery, the back stairs to the attic, where the gold key is. |
| `lam_forgotten_wing` | An abandoned asylum on four storeys, 82 rooms in one level. You start in the long east corridor of the main floor. Wards, day rooms, hydrotherapy, a chapel, refectory and kitchen run west and south off it, with boiler rooms and offices to the north. Three dark doorways lead where no stairs do: down to the basement, up to the upper wing and on to the attic. Dark, damp and narrow. |

## Using a map

The game's `.gitignore` has a `bootstrap-link` line, so [gs-bootstrap](https://github.com/gamespice-platform/bootstrap) links `houses/<id>` into the game's `houses/`. After adding a map, run the game's test command.

## Layout of this repository

| Path | What it is |
| --- | --- |
| `tools/convert/` | The conversion: a spec per map (`lam_*.json`) and the free-asset mapping tables (`textures.tsv`, `models.tsv`, `sounds.tsv`) for gs-map-convert's `bsp.py regen` and `bsp_house.py` |
| `houses/<id>/world/<pack>/` | The converted world mesh, collision and textures the level is drawn and walked on |
| `tools/layouts/<id>.json` | The plan traced from the converted map by `bsp_house.py`: rooms, kinds, positions, light, and an optional `mood` (fog and ambient light) |
| `houses/<id>/` | The generated house (`house.json` and the level document). Do not edit by hand. |
| `tools/build.sh` | Regenerates every house from its plan with the game's `tools/build_levels.py --layout`. `--check` fails when a house is stale. |
| `tools/bsp_layout.py`, `tools/bsp_read.py` | Launchers for the shared BSP reader and plan tracer in gs-map-convert. They print a floor plan of a source map to lay a plan out by hand. |
| `tools/stage_packs.sh`, `tools/check_packs.py` | Stage the pack and check it (see below) |
| `provides.json` | The gs-cloud entry; the game accepts it as a `lookatme` map |

`tools/stage_packs.sh OUT [id...]` stages the pack into `OUT/lam-maps/` (provides.json, licence.json, LICENSE, README.md and the house JSON, nothing else) and runs `tools/check_packs.py` on it. The check rejects source textures, models, sounds, scripts and outside assets, and wants a licence row for every house. Maps whose licence is "none stated" print as HOLD; add `--strict-licence` to make them fail. `python3 tools/test_check_packs.py` runs the checker's own tests.

## Shared props

| What | Where |
|---|---|
| Models and PBR sets shared by the games | [zees-games/common-props](https://github.com/zees-games/common-props), checked out beside this repository |
| Staging them as `.stores/` | gs-map-convert `tools/stage_stores.sh <this repository>` (takes `../common-props` by default) |

## Quality and ongoing improvement

The models, textures, animations, sounds and maps in this pack are improved automatically and recursively by AI agents. [Nightly](https://github.com/gamemann/nightly) keeps a board of improvement items. Agents pick up an item, make the change, render fresh frames and check them with a visual judge. Judge findings become new items, and the loop repeats until the result is production quality. Improvements ship as new pack versions, and the screenshots in this README are re-shot each time. Some assets are still low quality today.

## Status

- This pack is still a big work in progress and in development. A lot of it works, but it is not ready for general release or use yet.
- [GameSpice](https://gamespice.net) and the games together are now over 1.5 million lines of code as a whole. There is a lot to it, and that is a big part of why things take time.
- It is developed by one person right now, [gamemann](https://github.com/gamemann).
- Expect rough edges, crashes and breaking changes.
- Report problems on the [issue tracker](https://github.com/zees-games/lam-maps/issues).

## Credits

Each plan is a loose reconstruction of the room arrangement of a Steam Workshop map. Nothing of the original is shipped: no geometry, textures, models or sounds. Furniture comes from the game's CC0 Kenney props.

| Map | Author | Source | Licence |
| --- | --- | --- | --- |
| `lam_villa_night` | korka007 | [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2633639653) | none stated |
| `lam_deco_mansion_night` | Gastly_Furby_777 | [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3698815153) | none stated |
| `lam_functionalist_night` | VITAPLEX | [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3382694345) | none stated |
| `lam_forgotten_wing` | WhiteKnuckles | [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=1682965311) | none stated |

If you made one of these maps and want it removed, open an issue at <https://github.com/zees-games/lam-maps/issues> and it goes. See [licence.json](licence.json).

Everything else is MIT, see [LICENSE](LICENSE).

## Publishing

No pack is published until the owner decides the licence question above.
