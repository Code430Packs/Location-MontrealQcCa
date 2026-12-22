# Road network validation: Rive-Nord Riverfront

- Nodes: 795, edges: 1073, total length: 61.18 km
- Connected components: 3 (largest has 766 nodes)
- Largest strongly connected component: 749 nodes
- Dead ends: bbox_edge 48, declared_noexit 8, likely_real 91, suspicious 0, parking 52
- Ramp problems: 1; one-way traps: 0 (plus 2 one-way stubs that simply dead-end, counted under dead ends)
- Defaulted fields: lanes 579, speed_kph 525, width 1073

## Edge classes

| Class | Edges |
|---|---|
| motorway | 11 |
| motorway_link | 10 |
| parking | 256 |
| primary | 85 |
| primary_link | 15 |
| residential | 366 |
| secondary | 89 |
| secondary_link | 6 |
| service | 215 |
| tertiary | 20 |

## Connected components

| Nodes | Edges | Likely cause | Classes | Sample names | Sample way ids |
|---|---|---|---|---|---|
| 766 | 1045 | main network | motorway 6, motorway_link 7, parking 256, primary 85, primary_link 15, residential 346, secondary 89, secondary_link 6, service 215, tertiary 20 | 1re Avenue, 2e Avenue, 3e Avenue, 4e Avenue, 5e Avenue, 6e Avenue, 9e Avenue, Autoroute des Laurentides | 23322912, 23348391, 23502024, 23526430, 23796392, 25124223, 25124240, 25124241 |
| 20 | 20 | cut by bbox edge | residential 20 | Avenue Hiwatha, Avenue Kawartha, Avenue Kepawa, Avenue Nipigon, Boulevard Mattawa, Rue Kioka, Rue Winona | 45800051, 45800055, 45800056, 45800058, 45800060, 45800066, 504408858, 504408860 |
| 9 | 8 | cut by bbox edge | motorway 5, motorway_link 3 | Autoroute des Laurentides | 23482659, 23526404, 438345284, 455247754, 676836223, 936532420, 1087239530, 1087239531 |

## Dead ends

### bbox_edge (48)

48 entries; listed in the JSON report only.

### declared_noexit (8)

| Node | Way | Class | Name |
|---|---|---|---|
| 13882397049 | 1522567715 | service | - |
| 480261370 | 39974003 | residential | Rue Oliver |
| 482795087 | 40115283 | residential | Rue de l'Île-Bélair Ouest |
| 482795099 | 40115285 | residential | Rue Louis-Philippe-Hébert |
| 482795125 | 40115293 | service | - |
| 529744676 | 1203517122 | residential | Chemin de l'Île-Malouin |
| 583074803 | 45795564 | residential | Rue Chambrier |
| 9999459175 | 1091826207 | service | - |

### likely_real (91)

91 entries; listed in the JSON report only.

### suspicious (0)

none

### parking (52)

| Node | Way | Class | Name |
|---|---|---|---|
| 11339345037 | 1222587813 | parking | - |
| 11339345038 | 1222587814 | parking | - |
| 11421438500 | 1231534172 | parking | - |
| 11421438558 | 1231534179 | parking | - |
| 11421438562 | 1231534180 | parking | - |
| 11421473577 | 1231541487 | parking | - |
| 2910180481 | 287417069 | parking | - |
| 6127189998 | 653821141 | parking | - |
| 6127189999 | 653821142 | parking | - |
| 6127190008 | 653821137 | parking | - |
| 6579961596 | 700676037 | parking | - |
| 8662744352 | 934759874 | parking | - |
| 8665318379 | 935094768 | parking | - |
| 8665318391 | 935094770 | parking | - |
| 8665318396 | 935094771 | parking | - |
| 8665392840 | 935094775 | parking | - |
| 9987266744 | 1090363269 | parking | - |
| 9988067692 | 1090461347 | parking | - |
| 9988093933 | 1090461376 | parking | - |
| 9988093979 | 1090461389 | parking | - |
| 9988093981 | 1090461390 | parking | - |
| 9988093995 | 1090461397 | parking | - |
| 9988093998 | 1090461398 | parking | - |
| 9988094013 | 1090461399 | parking | - |
| 9988094027 | 1090461402 | parking | - |
| 9988094028 | 1090461403 | parking | - |
| 9988094045 | 1090461407 | parking | - |
| 9988094047 | 1090461408 | parking | - |
| 9988094049 | 1090461409 | parking | - |
| 9988094057 | 1090461411 | parking | - |
| 9988094070 | 1090461413 | parking | - |
| 9988141237 | 1090468506 | parking | - |
| 9988141264 | 1090468511 | parking | - |
| 9988141267 | 1090468512 | parking | - |
| 9988152929 | 1090468519 | parking | - |
| 9988152970 | 1090468528 | parking | - |
| 9988152978 | 1090468529 | parking | - |
| 9988152990 | 1090468532 | parking | - |
| 9988152991 | 1090468532 | parking | - |
| 9988170715 | 1090475358 | parking | - |
| 9988386080 | 1090502856 | parking | - |
| 9988386085 | 1090502857 | parking | - |
| 9988399444 | 1090502883 | parking | - |
| 9988399619 | 1090502908 | parking | - |
| 9988399693 | 1090502914 | parking | - |
| 9988399695 | 1090502915 | parking | - |
| 9988449002 | 1090508897 | parking | - |
| 9988449116 | 1090508923 | parking | - |
| 9998513247 | 1091709424 | parking | - |
| 9998513267 | 1091709431 | parking | - |
| 9998513270 | 1091709434 | parking | - |
| 9998513272 | 1091709435 | parking | - |

## Ramp connectivity

| Class | Problem | Touches | Way ids |
|---|---|---|---|
| primary_link | connects at fewer than two points (leads nowhere) | primary, residential, service | 1090282656, 1090282658, 1362659730 |

## One-way traps

No traps: every node inside the bbox can reach and be reached from the main network.

## Junction clusters

- 188 merged junctions; each road keeps its own line through them. Largest arm offsets from the centroid:
  - c530287913 (OSM 530287913, 530719171, 9988742711, 9988742757, 9988742761, 9988742780, 9988742781, 9988742782, 9988742787, 9988742791, 9988742793, 9988742794): 28.146 m
  - c11166927626 (OSM 4516787495, 4516787496, 4519733433, 4519733437, 4519733441, 4519733457, 9986515059, 11166927626): 25.842 m
  - c10068419503 (OSM 10068419503, 10068419507, 10074018988, 10074018997, 10074031463, 10074031471): 24.856 m
  - c13503771964 (OSM 3057688238, 3778817059, 8662744350, 8662744358, 13503771964): 22.313 m
  - c489546242 (OSM 489546242, 489582354, 9986513591, 9988093878, 9988093879): 22.234 m
  - c254216198 (OSM 254216198, 9992612590, 9999459176, 9999459186, 9999459188): 20.419 m
  - c4697368504 (OSM 4697368504, 4697368508, 6127143069, 9986515056, 9988093845, 9988093945, 9988152960, 9988152961): 19.674 m
  - c10068325804 (OSM 10068325804, 10074031266, 10074031267, 10074031275, 10075662033): 19.006 m
  - c9988094035 (OSM 9988094035, 9988094036, 9988094042, 9988094043, 9988141245, 9988141247, 9988141262): 18.245 m
  - c9988715699 (OSM 9988715699, 9988715704, 9989106767, 9989300007, 9989300009): 18.071 m

## Water

- Polygons written: 4; relations or ways skipped: 0

## Barriers

- median 6, curb 207, parapet 16, roadblock 45

## Retaining walls

- 1 walls, 20.5 m in all, the tallest 3.47 m (27 of 52254 edge stations)

## Buildings

- Footprints written: 5485; height from tag/levels/default: {'default': 5459, 'levels': 27}
- With an entrance: 2048; by source: {'osm': 47, 'house_hint': 66, 'storefront': 52, 'street': 1883, 'override': 0}
- Without an entrance: 3437
- Reserved wall spans by kind: {'garage_portal': 0, 'entrance': 2048, 'storefront': 159}
- Overlapping spans trimmed or dropped (warning): 53
- Facade styles: brick_row 105, stone_heritage 2, apartment_block 720, office_glass 0, office_precast 56, institutional 41, industrial 118, house 4443
- Facade sources: tag 2, use 809, place 1686, override 0, default 2988

## Elevation

- Road height range: 20.669 m to 48.887 m
- Bridge/tunnel (fixed) vertices: 53; approach vertices raised or lowered to meet them: 55
- Conflicting bridge constraints: 0; bridge chains without a ground anchor: 0
- Vertices under a bridge footprint refilled from neighbours (DTM keeps decks): 60
- Worst residual grade: 0.1201; edges still over their class limit: 0
- Shared heights: 25 deck and 198 ground vertices; largest step before 0.72 m, left after 0.159 m
- Span chains raised again for clearance after sharing: 1
  w1099841977.0
- Decks short of their clearance over a road: 0
- Bridges inferred from untagged crossings: 1
  - w1099841977.0 (primary) over w1100729290.1 (parking), by class
