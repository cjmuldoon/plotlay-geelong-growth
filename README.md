# Where did Geelong's 133,000 new people go?

The Australian Bureau of Statistics' estimates of the resident population of the 23 statistical areas (SA2) of its Geelong region, every year from 2001 to 2025, and where the growth went. Made with [Plotlay](https://www.getplotlay.com) on its Dusk base map: the showcase page is [getplotlay.com/showcase/geelong-growth](https://www.getplotlay.com/showcase/geelong-growth/) and the project opens in the app at [app.plotlay.io/?example=geelong-growth](https://app.plotlay.io/?example=geelong-growth).

![The Geelong region's areas coloured by the people added since 2001](visuals/map_added_16x9.png)

## What it shows

- **The Geelong region had 222,969 people in 2001 and 355,990 in 2025** (30 June; 2025 preliminary): **133,021 more, up 59.7%.**
- **Three areas on the southern edge took 31.2% of the growth** (41,559 people): Charlemont, Grovedale and Mount Duneed, and Barwon Heads and Armstrong Creek.
- **Charlemont went from 1,177 people to 15,110.** Torquay added the most of any area (16,356).
- Central Geelong added 1,775; Norlane is the one area with fewer people than in 2001 (-434).

| Area (SA2) | Part of (SA3) | 2001 | 2015 | 2025 | Added |
|---|---|---|---|---|---|
| Torquay | Surf Coast - Bellarine Peninsula | 10,225 | 18,365 | 26,581 | +16,356 |
| Grovedale - Mount Duneed | Geelong | 13,320 | 18,995 | 28,585 | +15,265 |
| Charlemont | Geelong | 1,177 | 3,209 | 15,110 | +13,933 |
| Barwon Heads - Armstrong Creek | Surf Coast - Bellarine Peninsula | 3,388 | 7,200 | 15,749 | +12,361 |
| Lara | Geelong | 13,075 | 17,996 | 23,952 | +10,877 |
| Highton | Geelong | 15,469 | 22,390 | 25,794 | +10,325 |
| Ocean Grove | Surf Coast - Bellarine Peninsula | 12,208 | 15,547 | 20,792 | +8,584 |
| Clifton Springs | Surf Coast - Bellarine Peninsula | 10,204 | 13,074 | 17,912 | +7,708 |
| Bannockburn | Barwon - West | 2,569 | 6,192 | 8,395 | +5,826 |
| Leopold | Geelong | 8,074 | 12,544 | 13,869 | +5,795 |
| Portarlington | Surf Coast - Bellarine Peninsula | 5,391 | 7,276 | 10,874 | +5,483 |
| Golden Plains - South | Barwon - West | 5,111 | 6,786 | 8,954 | +3,843 |
| Geelong West - Hamlyn Heights | Geelong | 18,634 | 19,756 | 22,415 | +3,781 |
| North Geelong - Bell Park | Geelong | 13,578 | 14,710 | 15,724 | +2,146 |
| Point Lonsdale - Queenscliff | Surf Coast - Bellarine Peninsula | 4,124 | 4,218 | 6,053 | +1,929 |
| Geelong | Geelong | 11,944 | 12,955 | 13,719 | +1,775 |
| Winchelsea | Barwon - West | 5,418 | 5,805 | 7,079 | +1,661 |
| Lorne - Anglesea | Surf Coast - Bellarine Peninsula | 4,748 | 5,211 | 6,307 | +1,559 |
| Corio - Lovely Banks | Geelong | 17,178 | 17,949 | 18,486 | +1,308 |
| Newcomb - Moolap | Geelong | 13,933 | 14,858 | 15,187 | +1,254 |
| Belmont | Geelong | 14,160 | 14,175 | 15,227 | +1,067 |
| Newtown (Vic.) | Geelong | 9,774 | 10,368 | 10,393 | +619 |
| Norlane | Geelong | 9,267 | 8,857 | 8,833 | -434 |

## Method

1. **People**: ABS Regional population 2024-25 (cat. 3218.0), data cube 32180DS0003, Table 1: the estimated resident population of every SA2 at 30 June, 2001 to 2025, on the 2021 boundaries. The 23 SA2s of the Geelong SA4 (203) are kept.
2. **Areas**: the same SA2s from the ABS ASGS Edition 3 (2021), read with Plotlay's built-in boundaries (Use boundaries) and simplified for display.
3. **In Plotlay**: the people by area and year linked to the areas as a time series (a row per area and year), so the time slider steps the years; coloured by the people added since 2001 on the Dusk map; numbered badges on the five areas that added the most.
4. **The numbers**: sums of the ABS figures, worked out again in the notebook.

## Read it carefully

- **Estimates, not counts**: built by the ABS from the Census, births, deaths and migration. 2025 is preliminary and will be revised.
- **Today's boundaries** for every year: an area's homes may have been farmland in 2001.
- **The colour is people added**, not people per hectare, so the big rural areas look bigger than they are.
- **The region is the ABS's**: the Geelong SA4 takes in the City of Greater Geelong, the Borough of Queenscliffe, the Surf Coast and the south of Golden Plains.

## In this repository

- `data/tables/`: `people_by_year.csv` (each area and year: people, people added since 2001) and `areas.csv` (each area: its SA3, area, people in 2001, 2015 and 2025, people added, growth, southern edge, a point inside it).
- `data/geometry/sa2_geelong.geojson`: the 23 areas.
- `data/numbers.json`: every number on the showcase page.
- `python/geelong_growth.ipynb`: a narrated notebook that gets the numbers again from `data/` and maps the areas.
- `powerbi/`: a Power BI Project (`.pbip`) with the region's cards, a map with a point in each area (Azure Maps), the areas by people added and the years; see `powerbi/OPEN-ME.md` to open it.
- `visuals/`: the map pictures and charts, made in Plotlay.

## Sources and licences

- Australian Bureau of Statistics, [Regional population, 2024-25](https://www.abs.gov.au/statistics/people/population/regional-population/latest-release), CC BY 4.0. Source: ABS.
- Australian Bureau of Statistics, [ASGS Edition 3](https://www.abs.gov.au/statistics/standards/australian-statistical-geography-standard-asgs-edition-3) SA2 boundaries 2021, CC BY 4.0.
- The visuals' base map: © OpenStreetMap contributors ([ODbL](https://www.openstreetmap.org/copyright)), tiles Protomaps; place names in Archivo Black (SIL Open Font License).

The tables, shapes and visuals are CC BY 4.0 ([LICENSE-DATA](LICENSE-DATA)) and the code is MIT ([LICENSE](LICENSE)). Details and changes in [NOTICE](NOTICE). Independent work using open data, not endorsed by the ABS.
