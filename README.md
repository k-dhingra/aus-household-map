# Households in NSW & Vic

An interactive map of modelled households for every residential address in New South Wales and Victoria: 7.13 million
addresses and 5.19 million households. It's a work in progress.

**Live map:** https://k-dhingra.github.io/aus-household-map/

The page is about 73 MB in total (a small page plus binary data files it downloads), so it takes a little while to open.
After that it runs entirely in the browser.

## What it shows

The most detailed Census tables in Australia stop at the SA1 level (areas of roughly 200 to 800 people). This model
goes one step further and estimates, for each address, the probability of each household type, dwelling type,
number of bedrooms, tenure and weekly income band.

It starts from the SA1 Census tables and shifts each address's odds using what the address itself suggests:
the building it sits in, floor area per dwelling, whether it has a unit number, and land value (NSW) or land area and
planning zone (Victoria). Households are then drawn from those odds, so the totals match the Census in every SA1, and
the dwellings and residents at each address add up to the Census count for its mesh block (the smallest Census area,
which publishes only those two counts).

Tap an address to see its odds. The bar is that address; the tick is the average across its SA1. Units in one building usually share a single map point; tapping it lists every address there, grouped by their odds. In the synthetic households view, tap a dot to see that household's drawn type, dwelling, bedrooms, tenure and income.

These are modelled probabilities, not records of who lives where. They are best at dwelling type, bedrooms and
household type, and weakest at telling renters from owners.

## Data

- ABS Census of Population and Housing 2021, General Community Profile and mesh block counts, © Commonwealth of
  Australia (ABS), CC BY 4.0
- Incorporates or developed using G-NAF © Geoscape Australia, licensed by the Commonwealth of Australia under the
  Open Geo-coded National Address File (G-NAF) End User Licence Agreement
- ABS ASGS 2021 boundaries (SA1, mesh blocks, LGAs, states), CC BY 4.0
- NSW Valuer General land values and NSW Spatial Services property boundaries (model inputs only)
- Vicmap Property, Vicmap Planning and DTP Housing Development Data, © State of Victoria, CC BY 4.0 (model inputs only)
- Building footprints: Overture Maps Foundation (release 2026-11-18.0) and Microsoft Global ML Building Footprints (ODbL)
- Basemap: Overture Maps Foundation (release 2026-11-18.0), including data © OpenStreetMap contributors, available under
  the Open Database Licence (ODbL)

Map rendering uses deck.gl (MIT).
