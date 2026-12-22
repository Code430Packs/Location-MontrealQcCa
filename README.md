# Rive-Nord, Quebec, Canada

The Rive-Nord (Montreal's North Shore) for [Code 430](https://github.com/Code430Game/Code430Game), one
map pack per district, built from OpenStreetMap.

| District | Pack | Area | Version |
|---|---|---|---|
| Sainte-Thérèse | `packs/sainte-therese` (`code430.rive-nord-sainte-therese`) | chunks x -7..6, z -14..-1 (about 3.6 × 3.6 km), inland from the river: Sainte-Thérèse, Boisbriand, part of Blainville | 0.2.0 |
| Riverfront | `packs/riverfront` (`code430.rive-nord-riverfront`) | chunks x -7..6, z 0..6 (about 3.6 × 1.8 km), the strip along the Rivière des Mille Îles: the Boisbriand and Rosemère waterfront and the A-15 bridge, ending in the river | 0.2.0 |

The grid is turned 45° anticlockwise (`grid_rotation_deg: -45`) so the split between the two
districts runs along the river; the game keeps north north on its maps and for the sun. The
pinned origin is lat 45.6229223, lon -73.8194275. Districts join where their borders meet
(add-district-stitching), and more districts join as their own packs on the same origin, grid
and rotation; see `regions/README.md`.

## Rebuild a district
From a checkout of the game at the commit in `code430.json`:

```
cd <game>/tools
uv run python -m osm_import --region <this repo>/regions/sainte-therese.json \
  --pack-out <this repo>/packs/sainte-therese --pack-version <next version> --build-stamp
```

The importer refuses a re-export that would move the origin or turn the grid. Bump the version
as the template says (`python -m pack_tools version check` tells you which bump a change needs),
then open a pull request.

## Releases
0.1.0 used the ids `code430.montreal-*`; 0.2.0 renamed them to `code430.rive-nord-*` (the repository was `Location-MontrealQcCa`).

Tag `<district>-v<version>` (for example `riverfront-v0.1.0`); CI validates the pack and
publishes a zip and its sha256. The game pins a release in its `packs.lock.json`.

## Licence
The map data is © OpenStreetMap contributors and available under the
[Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/) (see `LICENSE.md`).
Elevation: High Resolution Digital Elevation Model (HRDEM), Natural Resources Canada, under the
[Open Government Licence - Canada](https://open.canada.ca/en/open-government-licence-canada).
