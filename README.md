# Greater Ghent — a Subway Builder map

![Greater Ghent: the 2,261 demand points, from mostly homes (blue) to mostly jobs (amber), with the 28 train stations as rings](images/cover.webp)

The first Flemish map on [Railyard](https://subwaybuildermodded.com/railyard), and the second Belgian one after Brussels. Ghent with all its sub-municipalities and the towns around it, from Eeklo and Zelzate to Deinze, Aalter and Wetteren: finally give the City of Artevelde a metro.

City code `GENT` · version 0.1.1 · tested on Subway Builder 1.8.12 · difficulty hard

## Coverage

- **Area:** 3.399–3.938°E, 50.920–51.232°N (about 1,300 km²). The core is Ghent and the nine municipalities around it as they are since the 2025 mergers: Evergem, Lochristi, Destelbergen, Merelbeke-Melle, Nazareth-De Pinte, Sint-Martens-Latem, Deinze, Lievegem and Zelzate. The edges of the map are filled too, so the border is not empty.
- **Residents:** 720,505 in the whole map (Statbel, 1 January 2025).
- **Simulated commuters:** 354,287 in 23,767 groups at 2,261 points: 324,227 workers living in the map, and 30,060 train travellers who arrive from outside it.
- **Map:** OpenStreetMap tiles and Overture building footprints with their heights; landmarks such as the Belfry (91 m) at their real height.

## Data and methodology

| Part | Source | How |
|---|---|---|
| Residents | [Statbel](https://statbel.fgov.be/en/open-data): population per statistical sector, 2025 | Each sector's population is spread over its residential buildings by floor area (Overture footprints × storeys). |
| Workers | — | Residents × 0.45. This employment rate is an assumption, not an official figure. |
| Jobs | No official workplace data | Floor area per building type, divided by typical m² per job. Shops, offices, cafés and practices that OpenStreetMap puts in a building count as workplaces there; buildings on hospital and university sites count as such; halls without a known number of floors count as one storey. UZ Gent is set to its 7,052 staff in 2025 ([UZ Gent](https://www.uzgent.be/nl/over-het-uz-gent)). All jobs together equal the number of workers (a closed region). |
| Trains | NMBS/SNCB, "2025 Reizigersaantallen – Nombre de voyageurs" | All 28 stations in the map are outside connections, with half the journeys that begin there on an average weekday: the other half are residents leaving, who are already workers. Gent-Sint-Pieters: 19,260 a day, Gent-Dampoort: 3,120. These two take in the demand points within 350 m and 200 m. Points that sat under a station's bubble in the game are moved straight out, by at most 211 m, until at least half of their own bubble shows; everyone keeps their home and job. |
| Commutes | — | A doubly constrained gravity model, calibrated on a mean commute of 9 km (straight line × 1.3). Driving times and distances by road with OSRM: on average 10.0 km and 13.6 minutes. |

**Not included:** students and school trips, hospital visitors and other leisure trips, and commuters from outside the map other than by train. In the base game, cities of this size (0.2–0.6 million commuters) are rated hard or very hard; this map is rated hard.

**Left-hand running:** for the purists: mainline trains in Belgium (NMBS/SNCB, diesel and electric, including the suburban S trains) run on the left on double track. Metros and trams run on the right.

## Install

Through Railyard, once the listing is live.

The files Railyard installs are attached to every release: `GENT.zip`, with `manifest.json` and `SHA256SUMS` to check it. The newest version is always under [Releases → latest](https://github.com/davevancauwenberghe/sb-greater-ghent/releases/latest).

## Feedback

Something wrong or missing in the map, such as a station, a road or demand that looks off? [Open an issue](https://github.com/davevancauwenberghe/sb-greater-ghent/issues/new/choose).

## License and attribution

The map data is made available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/); the full text is in [LICENSE](LICENSE), the attribution in [NOTICE](NOTICE). It contains:

- data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, ODbL;
- buildings from the [Overture Maps Foundation](https://overturemaps.org/), ODbL;
- [Statbel open data](https://statbel.fgov.be/en/open-data) (statistical sectors and population);
- NMBS/SNCB passenger counts 2025;
- UZ Gent's staff figure for 2025.

The map files were made with [Depot](https://github.com/Subway-Builder-Modded/depot).
