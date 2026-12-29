<p align="center"><img src="assets/banner.svg" width="100%" alt="South Africa: 7,046 API endpoints for AI agents. agentpopulation.com."></p>

# South Africa API endpoints

**7,046 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 101 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/South_Africa_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 7,046.

Selection rule: rows where `country` is `ZA` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/South_Africa_API_Endpoints_AgentPopulation_part01.csv.gz` | 7,046 |
| `data/South_Africa_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/South_Africa_API_Services_AgentPopulation.csv` | 101 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| University of Johannesburg (ArcGIS Online) | services6.arcgis.com | 1,297 |
| iX engineers (ArcGIS Online) | services9.arcgis.com | 483 |
| Pfukani Kusile Consulting (ArcGIS Online) | services7.arcgis.com | 448 |
| GEOWORX CONSULTING (PTY) LTD (ArcGIS Online) | services8.arcgis.com | 370 |
| NTG Solutions (ArcGIS Online) | services6.arcgis.com | 321 |
| Wild Bird Trust (ArcGIS Online) | services7.arcgis.com | 225 |
| Garden Route District Municipality (ArcGIS Online) | services5.arcgis.com | 194 |
| Danroc (Pty) Ltd (ArcGIS Online) | services2.arcgis.com | 191 |
| BGQS Consulting (ArcGIS Online) | services5.arcgis.com | 151 |
| Environmental Management Agency (ArcGIS Online) | services3.arcgis.com | 151 |

## Examples

- [UP Research Data Repository](https://api.figshare.com/v2/articles?institution=753) · api.figshare.com · 2026-12-16
- [ward 29](https://services6.arcgis.com/JDWzamIuD1Wgrxfk/arcgis/rest/services/GIS_Based_Urban_Information_System_for_Polokwane_Local_Municipality_WFL1/FeatureServer/28/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · University of Johannesburg (ArcGIS Online) · 2026-12-17
- [Bulk Sewer Upgrade planned](https://services9.arcgis.com/HFclzSImHGJKOhAX/arcgis/rest/services/Bulk_Sewer_Upgrade_planned/FeatureServer/207/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · iX engineers (ArcGIS Online) · 2026-12-19
- [Area22012026](https://services-eu1.arcgis.com/nmwiZ4xQoRhZF7Kh/arcgis/rest/services/Dia_22_WFL1/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · DEPARTAMENTO DE GEOGRAFIA - UEM (ArcGIS Online) · 2026-12-19
- [RentalUnits](https://services8.arcgis.com/IUrxBucPZdcGDYjw/arcgis/rest/services/hornbill/FeatureServer/6/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · GEOWORX CONSULTING (PTY) LTD (ArcGIS Online) · 2026-12-20

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 6,787, geojson 136, xml 123.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
