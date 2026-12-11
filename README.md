# Households in Australia

An interactive map of modelled households for every residential address in Australia's eight states and territories:
12.62 million addresses and 9.10 million households. It's a work in progress.

**Live map:** https://k-dhingra.github.io/aus-household-map/

The page opens with a light overview of about 13 MB: one real address for each small patch of ground, drawn in the
same colours. Zoom in to suburb level and it loads every address for the area on screen in small tiles, and drops
tiles you have moved away from. The basemap loads the same way. At close zoom every address and every synthetic
household is there.

## What it shows

The most detailed Census tables in Australia stop at the SA1 level, areas of roughly 200 to 800 people. This model
goes one step further and estimates, for each address, the probability of each household type, dwelling type,
number of bedrooms, tenure and weekly income band.

It starts from the SA1 Census tables and shifts each address's odds using what the address itself suggests:
the building it sits in, floor area per dwelling, whether it has a unit number, and the state's own property data,
such as land value, land area and planning zone.

It then anchors those odds to the mesh block, the smallest Census area and often a single street block. ABS
TableBuilder Pro has mesh block counts of dwelling type, bedrooms and tenure, but the ABS adds random noise to small
counts to protect privacy. Each mesh block moves toward its own counts only as far as the signal outweighs that noise
(Empirical Bayes shrinkage), and the model then rescales so every SA1 total still matches the Census. The model checked
each region by hiding some mesh blocks and testing whether their counts improved the fit. It uses dwelling type,
bedrooms and tenure in the capital cities, South East Queensland, regional NSW, Victoria and Tasmania, and the ACT. It
uses dwelling type only in the rest of Queensland and regional South Australia, and none of the three in regional
Western Australia or the Northern Territory outside Darwin. Household type and income are not anchored to mesh blocks.

Households are then drawn from those odds, so the totals match the Census in every SA1 and the number of households
in each mesh block matches the Census count.

Tap an address to see its odds. The bar is that address; the tick is the average across its SA1. Units in one building usually share a single map point; tapping it lists every address there, grouped by their odds. In the synthetic households view, tap a dot to see that household's drawn type, dwelling, bedrooms, tenure and income.

These are modelled probabilities, not records of who lives where. They are best at dwelling type, bedrooms and
household type, and weakest at telling renters from owners.

## Data

Sources are also listed in the map itself: click the up-arrow button in the bottom-left corner.

### National

- ABS Census of Population and Housing 2021, General Community Profile, mesh block counts and TableBuilder Pro mesh
  block tables (dwelling type, bedrooms, tenure), © Commonwealth of Australia (ABS), CC BY 4.0
- Incorporates or developed using G-NAF © Geoscape Australia, licensed by the Commonwealth of Australia under the
  Open Geo-coded National Address File (G-NAF) End User Licence Agreement
- ABS ASGS 2021 boundaries (SA1, mesh blocks, LGAs, states), CC BY 4.0
- Building footprints: Overture Maps Foundation (release 2026-11-18.0) and Microsoft Global ML Building Footprints (ODbL)
- Basemap: Overture Maps Foundation (release 2026-11-18.0), including data © OpenStreetMap contributors, available under
  the Open Database Licence (ODbL). Coastlines: OpenStreetMap land polygons from osmdata.openstreetmap.de (2026-10-06), ODbL.
  Land outside Australia: Natural Earth (public domain).

### NSW

- NSW Valuer General land values and NSW Spatial Services property boundaries (model inputs only)

### Victoria

- Vicmap Property, Vicmap Planning and DTP Housing Development Data, © State of Victoria, CC BY 4.0 (model inputs only)

### Queensland

- Queensland DCDB and QLUMP, © State of Queensland, CC BY 4.0, and council planning scheme zones (model inputs only)

### Western Australia

- Landgate Historical Cadastre, DPLH planning scheme zones and R-Codes, © Government of Western Australia, CC BY 4.0 (model inputs only)

### South Australia

- Planning and Design Code 2021 and Land Use Generalised 2021, © Government of South Australia, CC BY 4.0 (model inputs only)

### Tasmania

- theLIST cadastral properties, Housing Tasmania land, Land Use 2019 and planning scheme zones, © State of Tasmania, CC BY 3.0 AU (model inputs only)

### ACT

- ACTmapi blocks, addresses, units and Territory Plan land use zones, ACTmapi, CC BY 4.0, and ACT Revenue Office unimproved land values, CC BY 4.0 (model inputs only)

### Northern Territory

- NT cadastre, unit titles, planning zones and land values, NT Government DLPE, CC BY 4.0 (model inputs only)

Map rendering uses deck.gl (MIT).
