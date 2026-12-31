<p align="center"><img src="assets/banner.svg" width="100%" alt="Habitat and species: 19,415 API endpoints for AI agents. agentpopulation.com."></p>

# Habitat and species API endpoints

**19,415 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 2,757 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Habitat_and_species_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 19,415.

Selection rule: rows whose title contains one of these words: `habitat, species, wildlife, biodiversity`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Habitat_and_species_API_Endpoints_AgentPopulation_part01.csv.gz` | 19,415 |
| `data/Habitat_and_species_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Habitat_and_species_API_Services_AgentPopulation.csv` | 2,757 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| National Audubon Society (ArcGIS Online) | services1.arcgis.com | 955 |
| GIS Online at UCLA (ArcGIS Online) | services7.arcgis.com | 861 |
| wxs.ofb.fr | wxs.ofb.fr | 303 |
| gis1.lsa.net | gis1.lsa.net | 284 |
| ArcGIS organization SR1muQK0r6SVF2nb | services1.arcgis.com | 249 |
| geospatial.alberta.ca | geospatial.alberta.ca | 245 |
| opendata.maryland.gov | opendata.maryland.gov | 235 |
| gis.chesapeakebay.net | gis.chesapeakebay.net | 230 |
| gis.ecan.govt.nz | gis.ecan.govt.nz | 186 |
| maps-cartes.ec.gc.ca | maps-cartes.ec.gc.ca | 170 |

## Examples

- [NSW National Parks and Wildlife Service (NPWS) Estate](https://mapprod3.environment.nsw.gov.au/arcgis/services/EDP/Estate/MapServer/WFSServer?request=GetCapabilities&service=WFS) · mapprod3.environment.nsw.gov.au · 2026-12-16
- [ESI Marine Mammal Habitat Areas](https://services2.arcgis.com/RQcpPaCpMAXzUI5g/arcgis/rest/services/death_map_WFL1/FeatureServer/5/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization RQcpPaCpMAXzUI5g · 2026-12-17
- [Macroinvertebrate Habitat VIC HWS2018](https://services6.arcgis.com/6cWkEIAYsIBPrRMb/arcgis/rest/services/GPT_Stormwater_Infrastructure_and_Hydrology_Public/FeatureServer/37/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization 6cWkEIAYsIBPrRMb · 2026-12-19
- [Water Body Habitat](https://services.arcgis.com/unxYrwb3eK5uevNZ/arcgis/rest/services/MCWD_Mapper_V2_WFL1/FeatureServer/6/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization unxYrwb3eK5uevNZ · 2026-12-20
- [WT\_TMDL/WY\_HWHQW\_AW\_STATEWIDE\_EXT / Habitat Condition Index (Riparian Buffer)](https://dnrmaps.wi.gov/arcgis/rest/services/WT_TMDL/WY_HWHQW_AW_STATEWIDE_EXT/MapServer/24/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · dnrmaps.wi.gov · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 18,264, geojson 633, xml 413, csv 105.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
