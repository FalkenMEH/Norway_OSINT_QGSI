# Norway OSINT & GIS sources for QGIS

A curated catalogue of map services, open data and QGIS plugins for investigations and OSINT work in Norway, with worldwide sources where Norway has gaps. Every source has its access level and the exact address to paste into QGIS, and the `qgis/` folder lets you add all the open services in a few clicks.

> Addresses come from the publishers' own catalogue entries and were last reviewed in December 2026. A GitHub Action checks the links every week. If a service has moved, search its name in [Geonorge kartkatalog](https://kartkatalog.geonorge.no).

## Quick start: add the services to QGIS

The files in `qgis/` are QGIS connection files. Importing one adds every service in it to your QGIS browser.

1. Download this repository (green **Code** button → **Download ZIP**) and unzip it.
2. In QGIS, find the **Browser** panel (**View → Panels → Browser** if it is hidden).
3. Right-click the entry that matches the file, choose **Load Connections…**, pick the file, click **Select All**, then **Import**:

| File | Right-click this in the Browser | Contents |
| --- | --- | --- |
| `qgis/wms-wmts.xml` | WMS/WMTS | Base maps, sea charts, terrain, property, police districts, statistics, imagery |
| `qgis/wfs.xml` | WFS / OGC API - Features | Objects you can filter and measure: schools, police districts, place names, parcels |
| `qgis/wcs.xml` | WCS | Raw height values from the national terrain and surface models |
| `qgis/xyz-tiles.xml` | XYZ Tiles | Fast tile base maps (Kartverket topo, Sentinel-2 cloudless) |

The services then appear under those entries. Expand one and double-click a layer to add it to the map.

Connections marked **[restricted]** need Norge digitalt access and will ask for a login.

## What's in this repository

| Path | What it is |
| --- | --- |
| `README.md` | The full catalogue (this page) |
| `data/sources.csv` | Every source in one table: section, name, description, kind, access, address |
| `qgis/` | QGIS connection files to import |
| `.github/workflows/link-check.yml` | Weekly check that every link still answers |

## Contents

- [1. How to add each kind of source](#1-how-to-add-each-kind-of-source)
- [2. Norwegian base maps and nautical charts](#2-norwegian-base-maps-and-nautical-charts)
- [3. Aerial and historical imagery](#3-aerial-and-historical-imagery)
- [4. Elevation and terrain](#4-elevation-and-terrain)
- [5. Addresses, place names, property and buildings](#5-addresses-place-names-property-and-buildings)
- [6. Boundaries and statistics](#6-boundaries-and-statistics)
- [7. Roads, traffic and public transport](#7-roads-traffic-and-public-transport)
- [8. Maritime and aviation](#8-maritime-and-aviation)
- [9. Telecom and power](#9-telecom-and-power)
- [10. Weather, daylight and environment](#10-weather-daylight-and-environment)
- [11. Places where children are](#11-places-where-children-are)
- [12. Worldwide sources](#12-worldwide-sources)
- [13. QGIS plugins worth installing](#13-qgis-plugins-worth-installing)
- [Sources](#sources)
- [Licence and attribution](#licence-and-attribution)

---

**Start with these six:** Kartverket's topo WMTS (section 2), the police districts WFS (6), the address API through the Søk plugin (5 and 13), the 1 m terrain model from hoydedata.no (4), schools and kindergartens (11), and Esri Wayback for dated imagery (12).

## 1. How to add each kind of source

Every entry in this list is one of five kinds. The kind decides where in QGIS you paste the address.

| Kind | What you get | Where in QGIS |
| --- | --- | --- |
| WMS | A finished map picture, redrawn for each view | Layer → Add Layer → Add WMS/WMTS Layer → New → paste the GetCapabilities URL → Connect → pick a layer |
| WMTS | A finished map in fast pre-cut tiles | Same dialog as WMS |
| WFS / OGC API Features | The real objects (points, lines, areas) with attributes you can filter and measure | Layer → Add Layer → Add WFS / OGC API Features Layer → New → paste URL |
| XYZ tiles | Pre-cut map tiles from a URL pattern with {x} {y} {z} | Browser panel → right-click XYZ Tiles → New Connection |
| Download | A file (GeoPackage, GeoTIFF, CSV, GML) you keep in your project folder | Drag the file into QGIS |

WMS and WMTS are pictures: you can look but not select or count objects. When you need to filter, measure or join, use WFS or a download. For evidence, a download is best, because it is a fixed copy you can hash and cite with a date.

The Geonorge map catalogue (kartkatalog.geonorge.no) is the search engine for Norwegian datasets. Each dataset page lists its WMS, WFS and download links and its access rules.

### Access labels used in this list

| Label | Meaning |
| --- | --- |
| Open | Free, no login. Usually licensed CC BY 4.0 or NLOD, so credit the source |
| Account | Free, but you must register for an API key or login |
| Norge digitalt | Restricted to Norge digitalt partners (public bodies in Norway's spatial data infrastructure). If you work for one, ask your organisation's GIS contact |
| Paid | Commercial |

Stay within your legal basis and your organisation's rules. Some services log requests, and a lookup of a specific address can itself reveal what you are looking into.

## 2. Norwegian base maps and nautical charts

Start every Norwegian project with Kartverket's topo WMTS: one connection gives you colour topo, greyscale topo, raster topo and the raster sea chart. Add the maritime borders when jurisdiction at sea matters.

| Source | What it shows | Kind | Access | Address |
| --- | --- | --- | --- | --- |
| Topografisk norgeskart (cache) | Four layers: Topo (colour), Topo (greyscale), Topo (raster) and Sjøkartraster. Built from N50–N2000, FKB, height and depth data | WMTS | Open | `https://cache.kartverket.no/v1/wmts/1.0.0/WMTSCapabilities.xml` |
| Same, alternative form | Use if the address above fails | WMTS | Open | `https://cache.kartverket.no/v1/service?service=WMTS&request=GetCapabilities` |
| Same, as XYZ | Fast tiles in web mercator; swap `topo` for `topograatone` or `toporaster` | XYZ | Open | `https://cache.kartverket.no/v1/wmts/1.0.0/topo/default/webmercator/{z}/{y}/{x}.png` |
| Topografisk Norgeskart WMS | Same map as a WMS, CC BY 4.0 | WMS | Open | `https://wms.geonorge.no/skwms1/wms.topo?service=wms&request=getcapabilities` |
| Topografisk Norgeskart gråtone WMS | Greyscale version: good under coloured case data | WMS | Open | `https://wms.geonorge.no/skwms1/wms.topograatone?service=wms&request=getcapabilities` |
| Sjøkart – raster | Main chart series, normally 1:50,000, from the Swedish border to Grense-Jakobselv | WMS | Open | `https://wms.geonorge.no/skwms1/wms.sjokartraster2?service=wms&version=1.3.0&request=getcapabilities` |
| Sjøkart – dybdedata | Depth contours and depth areas, free to use | WMS | Open | `https://wms.geonorge.no/skwms1/wms.dybdedata2?service=WMS&request=GetCapabilities` |
| Sjøkart – maritim infrastruktur | Quays, piers and other coastal infrastructure as objects | WFS | Open | `https://wfs.geonorge.no/skwms1/wfs.maritiminfrastruktur?service=WFS&request=GetCapabilities` |
| Norges maritime grenser | Baseline, 12 nm territorial limit, 200 nm limit, internal waters | WMS | Open | `https://wms.geonorge.no/skwms1/wms.nmg?service=wms&request=getcapabilities` |
| Electronic nautical charts (ENC) | Official navigation charts | WMS | Norge digitalt | `https://wms.geonorge.no/skwms1/wms.ecc_enc?service=WMS&request=GetCapabilities` |

For analysis rather than viewing, download N50 Kartdata (roads, buildings, water, land cover as vector objects) from Geonorge's download page and load the GeoPackage. Kartverket moved its cache services to new addresses in 2024–2025, so older guides that use `opencache.statkart.no` no longer work.

## 3. Aerial and historical imagery

Norge i bilder holds Norway's official aerial photos, but its map services are restricted to Norge digitalt partners. Partners get access through their organisation. The historical maps service is open to everyone.

| Source | What it shows | Kind | Access | Address |
| --- | --- | --- | --- | --- |
| Norge i bilder – ortofoto | Newest aerial photo mosaic for all of Norway | WMS | Norge digitalt | `https://wms.geonorge.no/skwms1/wms.nib?service=WMS&request=GetCapabilities` |
| Norge i bilder – prosjekter | Each photo project (year and area) as its own layer. Use it to compare dates | WMS | Norge digitalt | `https://wms.geonorge.no/skwms1/wms.nib-prosjekter?SERVICE=WMS&REQUEST=GetCapabilities` |
| Norge i bilder – web mercator | The mosaic as fast tiles | WMTS | Norge digitalt | `https://tilecache.norgeibilder.no/wmts/webmercator?SERVICE=WMTS&REQUEST=GetCapabilities` |
| NIB-ortofoto-prosjekt (QGIS plugin by NIBIO) | Fetches every orthophoto, satellite and infrared project inside your map view as separate layers | Plugin | Norge digitalt | Install from Plugins → Manage and Install Plugins. The project must be in UTM 32, 33 or 35 |
| norgeibilder.no | Viewer with current and historical aerial photos, including thousands of scanned photos from the 1940s on | Web only | Open | `https://www.norgeibilder.no` |
| Historiske kart | Georeferenced historical county maps (amtskart), mostly 1870–1920, plus first-edition economic map sheets | WMS | Open | `https://wms.geonorge.no/skwms1/wms.historiskekart?request=GetCapabilities&service=WMS` |
| N5 raster | Older 1:5,000 map sheets, listed with the historical maps | WMS | Open | `https://wms.geonorge.no/skwms1/wms.n5raster2?service=wms&request=getcapabilities` |

Always note the photo date, not just the service. In a project layer the date is in the layer name or its metadata. "Was the shed there in 2019?" is only answered by a photo from 2019.

When Norge i bilder is not available, use Esri World Imagery and its Wayback archive of older imagery (section 12). These are lower resolution in rural Norway, and their capture dates must be checked per area.

## 4. Elevation and terrain

Norway has a free 1 m laser height model for the whole country, finished in 2022 and still being updated. Use the DTM (bare ground) for terrain and sound, and the DOM (surface with buildings and trees) for anything about what can be seen.

| Source | What it gives you | Kind | Access | Address |
| --- | --- | --- | --- | --- |
| hoydedata.no | Download DTM and DOM at 1 m as GeoTIFF, plus laser point clouds (LAZ). Draw an area and order it | Download | Open | `https://hoydedata.no` |
| Height data ATOM feed | The same data as fixed 15 km tiles, good for scripts | Download | Open | `https://nedlasting.geonorge.no/geonorge/ATOM/hoydedata/Hoydedata_ServiceFeed.atom` |
| DTM seamless | Real height values (not a picture) in best available resolution, streamed into QGIS | WCS | Open | `https://wcs.geonorge.no/skwms1/wcs.hoyde-dtm_somlos` |
| DOM seamless | Surface heights including buildings and vegetation | WCS | Open | `https://wcs.geonorge.no/skwms1/wcs.hoyde-dom_somlos` |
| DTM per UTM zone | National DTM in zone 32 (Trøndelag and south) | WCS | Open | `https://wcs.geonorge.no/skwms1/wcs.hoyde-dtm-nhm-25832?service=wcs&request=getcapabilities` |
| DOM per UTM zone | National DOM in zone 33 (whole country) | WCS | Open | `https://wcs.geonorge.no/skwms1/wcs.hoyde-dom-nhm-25833?service=wcs&request=getcapabilities` |
| DTM prosjekt WMS | Per scan project: colour height, hillshade, slope in degrees and percent | WMS | Open | `https://wms.geonorge.no/skwms1/wms.hoyde-dtm-prosjekt?request=GetCapabilities&service=WMS` |
| DTM lokal høyde gråtone | Local relief: hollows dark, bumps light. Shows ditches, paths, tracks and disturbed ground under forest | WMS | Open | `https://wms.geonorge.no/skwms1/wms.hoyde-dtm-lokal-hoyde-graatone?request=GetCapabilities&service=WMS` |
| Topobathy terrain model | Hillshade over land and sea floor together (zone 32 shown; 25833 and 25835 versions exist) | WMS | Open | `https://wms.geonorge.no/skwms1/wms.hoyde-dtm-nhm-topobathy-25832?request=getcapabilities&service=wms` |
| Sea floor shadow relief | Seabed hillshade, best in northern Norway | WMS | Open | `https://wms.geonorge.no/skwms1/wms.havbunnraster3?service=WMS&request=GetCapabilities` |

Add WCS through Layer → Add Layer → Add WCS Layer. For evidence work, download the tiles instead, so the heights you used are fixed and hashable.

### Tools for terrain questions

- **Elevation profile** (View → Elevation Profile): draw a line and see the height profile along it, for example between a witness and an event.
- **Hillshade** (Raster → Analysis → Hillshade): make your own shaded relief from a downloaded DTM.
- **Visibility Analysis** plugin: what can be seen from an observer point over a height model. Use the DOM so buildings and trees block the view ([plugin docs](https://landscapearchaeology.org/qgis-visibility-analysis/)).
- **LoS Tools** plugin: point-to-point lines of sight and horizon lines, for questions like "could this camera see that door?" ([plugin page](https://plugins.qgis.org/plugins/los_tools/)).
- **Sample raster values** (Processing): add the ground height to every point in a layer, for example a Doppler search grid.

The laser data shows the ground on the day it was scanned. Note the project year before you claim a building, path or tree stood there at the time of an incident.

## 5. Addresses, place names, property and buildings

The address API turns a list of addresses into points, or finds every address within a radius of a point. Property boundaries are open; owner details are not, and come through the MatrikkelAPI agreement or official property lookups.

| Source | What it gives you | Kind | Access | Address |
| --- | --- | --- | --- | --- |
| Adresse REST-API | Search official addresses by text (`sok`), or find addresses within a radius of a point, sorted by distance (`punktsok`). Updated daily from the Matrikkel | API | Open | `https://ws.geonorge.no/adresser/v1` |
| Kartverket adresse-API (QGIS plugin by Morten Sickel) | Runs address searches from inside QGIS and adds the results as points; max 10,000 per search | Plugin | Open | Plugins → Manage and Install Plugins |
| Matrikkelen – Adresse | Every official address as points, also at apartment level (leilighetsnivå), with yearly historical versions | Download / WFS | Open | Geonorge download page for "Matrikkelen - Adresse" |
| Matrikkelkart WMS | Property boundaries, building points and addresses drawn together | WMS | Open | `https://wms.geonorge.no/skwms1/wms.matrikkelkart?service=wms&request=getcapabilities` |
| Matrikkelen Enkel WMS | Simple property map from the daily extract | WMS | Open | `https://wms.geonorge.no/skwms1/wms.matrikkel?service=wms&request=getcapabilities` |
| Matrikkelen – Eiendomskart Teig | Property parcels as objects you can select and join, plus yearly versions back to 2020 | WFS / Download | Open | `https://wfs.geonorge.no/skwms1/wfs.matrikkelen-eiendomskart-teig?Service=WFS&Request=GetCapabilities` |
| MatrikkelAPI | Full register: buildings, units, owners | API | Norge digitalt (agreement) | Through Kartverket agreement |
| Stedsnavn API | Search the official place-name register; returns the first 5,000 hits | API | Open | `https://ws.geonorge.no/stedsnavn/v1` |
| Stedsnavn WFS | All place names with full details as objects | WFS | Open | `https://wfs.geonorge.no/skwms1/wfs.stedsnavn50?service=WFS&version=2.0.0&request=GetCapabilities` |
| INSPIRE Geographical Names | Place names as a map layer | WMS | Open | `https://wms.geonorge.no/skwms1/wms.inspire_gn?service=WMS&version=1.3.0&request=GetCapabilities` |
| FKB-Bygning | Detailed building outlines | WMS / Download | Norge digitalt | Geonorge kartkatalog, "FKB-Bygning" |

### Useful in investigations

- **Many addresses at once**: put them in a CSV and run them through the address plugin to get points. Check every hit, because similar street names exist in many municipalities.
- **Who lives near a point**: `punktsok` with a radius gives every address around a scene or a phone fix, already sorted by distance.
- **Place names from a chat or statement**: local names like a bay, hill or farm are often in the place-name register even when they are not on the map.
- **Old boundaries**: the yearly Teig and address versions show property and address situations as they were at the time of an incident.

For a quick lookup outside QGIS, seeiendom.kartverket.no shows property, building and address information in the browser.

## 6. Boundaries and statistics

Police districts and police zones are an open Kartverket dataset (CC0), so you can load the exact district borders as objects. Pair them with municipal boundaries and SSB's 250 m population grid to see who lives where.

| Source | What it gives you | Kind | Access | Address |
| --- | --- | --- | --- | --- |
| Politisoner og -distrikter | Police districts, main police zones and police zones | WMS | Open (CC0) | `https://wms.geonorge.no/skwms1/wms.politisonerdistrikter?request=GetCapabilities&service=WMS` |
| Politisoner og -distrikter | The same as objects you can select and join | WFS | Open (CC0) | `https://wfs.geonorge.no/skwms1/wfs.politisonerdistrikter?service=WFS&Version=2.0.0&request=GetCapabilities` |
| Administrative enheter | Counties, municipalities, national and territorial borders; current, future and historical | WMS | Open | `https://wms.geonorge.no/skwms1/wms.adm_enheter2?service=wms&request=GetCapabilities` |
| Administrative enheter kommuner / fylker | Download as GeoJSON and other formats, CC BY 4.0, with historical versions | Download | Open | Geonorge download page, "Administrative enheter kommuner" |
| Statistiske enheter grunnkretser | Basic statistical units, the smallest areas SSB reports on | WMS | Open | `https://wms.geonorge.no/skwms1/wms.grunnkretser?request=GetCapabilities&service=WMS` |
| Befolkning på rutenett | Residents per 250 m, 1 km and 5 km square, every year since 2001. The 1 km grid adds men, women and average age. NLOD | WMS | Open | `https://kart.ssb.no/api/mapserver/v1/wms/befolkning_paa_rutenett?service=WMS&version=1.3.0&request=GetCapabilities` |
| SSB WFS | All SSB map datasets as objects, including previous years | WFS | Open | `https://ogc.ssb.no/wfs.ashx?request=GetCapabilities&service=WFS` |
| kart.ssb.no | SSB's map portal: population, buildings, dwellings and businesses on grids, plus urban settlements (tettsteder) | Web / Download | Open | `https://kart.ssb.no` |
| Sivilforsvarsdistrikter and other DSB data | Civil defence districts and DSB's other open layers | WFS | Open | `https://ogc.dsb.no/wfs.ashx?SERVICE=WFS&REQUEST=GetCapabilities` |

The population grid is built from registered residents linked to address points. It shows where people are registered, not where they are at a given hour.

## 7. Roads, traffic and public transport

The national road database (NVDB) holds every toll station, speed camera point and road barrier as an object with a position. Traffic counts by hour and road webcams come from Statens vegvesen too, and Entur publishes every public transport stop in Norway.

| Source | What it gives you | Kind | Access | Address |
| --- | --- | --- | --- | --- |
| NVDB API Les v4 | The national road database: roads, speed limits, tunnels, bridges and hundreds of other object types. NLOD | API | Open | `https://nvdbapiles.atlas.vegvesen.no/` |
| Vegkart | Browser view of NVDB. Search an object type, filter by area, export to CSV | Web | Open | `https://vegkart.atlas.vegvesen.no` |
| NVDB Les (QGIS plugin) | Reads NVDB objects straight into QGIS | Plugin | Open | Plugins → Manage and Install Plugins, search "NVDB" |
| Trafikkdata API | Counts per hour at traffic registration points on state, county and some municipal roads. NLOD | API | Open | `https://trafikkdata-api.atlas.vegvesen.no/` |
| trafikkdata.no | The same counts in map and tables | Web | Open | `https://trafikkdata.no` |
| Webkamera (CCTV) | Position and latest image of Statens vegvesen's road cameras, mostly at mountain passes, ferry quays and busy towns | DATEX / WMS / WFS | Account | `https://datex-server-get-v3-1.atlas.vegvesen.no/datexapi/GetCCTVSiteTable/pullsnapshotdata` |
| Entur stop places (NSR) | Every public transport stop in Norway, updated daily, as NeTEx or GTFS | Download | Open | `https://developer.entur.no/open-data/stops` |
| Entur timetables | All routes and departures, NeTEx and GTFS | Download | Open | `https://developer.entur.no/open-data/timetable` |
| stoppested.entur.org | Browser view of the stop register | Web | Open | `https://stoppested.entur.org` |

### NVDB object types worth knowing

| Object type | ID | Why it matters |
| --- | --- | --- |
| Bomstasjon (toll station) | 45 | AutoPASS passages put a vehicle at a known point and time; the toll operator holds the records |
| ATK-punkt (speed camera point) | 162 | Fixed automatic traffic control positions and the direction they cover |
| Vegsperring (road barrier) | 607 | Gates and barriers that close a road, sometimes only at set hours |

Load a GTFS stop file as a delimited text layer: `stops.txt` has `stop_lat` and `stop_lon` columns. To check a claim like "I took the 22:40 bus", match the stop and the timetable for that date, not today's.

## 8. Maritime and aviation

Ship movements along the Norwegian coast are open data through Kystverket, with historical AIS searchable at kystdatahuset.no. As a public authority you can also apply for the full, closed AIS feed. For aircraft, ADS-B archives give you flight tracks, and Avinor publishes airports and drone zones.

### Ships

| Source | What it gives you | Kind | Access | Address |
| --- | --- | --- | --- | --- |
| Kystdatahuset | Historical AIS: ship positions and tracks, searchable and downloadable | Web / Download | Open | `https://kystdatahuset.no` |
| AIS download, 12 nm from baseline | Ship positions inside a drawn area as CSV | Download | Open | `https://ais-public.kystverket.no/ais-download/` |
| NAIS | Kystverket's live and historical AIS viewer | Web | Open | `https://nais.kystverket.no` |
| BarentsWatch AIS API | Live positions and recent tracks for scripts; open data covers the last 14 days | API | Account | `https://developer.barentswatch.no/docs/AIS/live-ais-api` |
| Full AIS (closed component) | All AIS data, mainly shared with public authorities; apply with a stated purpose | Data access | Application | `https://kystverket.no/en/navigation-and-monitoring/ais/access-to-ais-data` |
| Kystverket WMS | Fairways, fishing harbours, ISPS port facilities, anchorage areas, pilot boarding, emergency depots | WMS | Open | `https://services.kystverket.no/wms.ashx?SERVICE=WMS&VERSION=1.3.0&REQUEST=GetCapabilities` |
| BarentsWatch WFS | Coast and ocean layers as objects | WFS | Open | `https://geo.barentswatch.no/geoserver/bw/ows?request=GetCapabilities&service=WFS` |

Load an AIS CSV as a delimited text layer, then use Points to path grouped by MMSI and ordered by time to draw each ship's track. AIS can be switched off, spoofed or missing in poor coverage, so a gap is not proof that a ship was elsewhere.

### Aircraft and drones

| Source | What it gives you | Kind | Access | Address |
| --- | --- | --- | --- | --- |
| Lufthavnpunkt Avinor | Reference point for every Avinor airport | WFS | Open | `https://wfs.geonorge.no/skwms1/wfs.lufthavnpunkt_avinor?Service=WFS&Request=GetCapabilities` |
| Avinor noise zones and restriction plans | Approach noise zones and obstacle surfaces around airports | WMS / Download | Open | Geonorge kartkatalog, search "Avinor" |
| Avidrone | Where drones may fly, airport zones and contact details | Web | Open | `https://avidrone.avinor.no` |
| adsb.lol history | Every ADS-B track for a day, one file per aircraft, ODbL | Download | Open | `https://github.com/adsblol/globe_history_2026` |
| OpenSky history database | Research-grade ADS-B history | Database | Account (approval) | `https://opensky-network.org` |

For drone cases, the no-fly zones show where a flight was illegal on its face. Flight tracks from adsb.lol load as CSV or JSON and draw with Points to path grouped by the aircraft's ICAO address.

## 9. Telecom and power

No open Norwegian dataset gives exact mast positions with sector directions, so for evidence use the operator's cell list obtained in the case. Public sources are good for orientation and for spotting masts and power lines in photos and video.

### Mobile network

| Source | What it gives you | Kind | Access | Address |
| --- | --- | --- | --- | --- |
| Operator cell list | Cell ID, position, azimuth and sector for the cells in your case data | Case material | Legal process | From the operator |
| Finnsenderen | Nkom's address search for nearby base stations. An older service, so check it is still online | Web | Open | `https://www.finnsenderen.no` |
| Nkom statistics | Coverage and subscription figures by service, as XLSX and CSV | Download | Open | `https://nkom.no/statistikk/nedlasting-av-datasett` |
| OpenCelliD | Crowd-sourced cell positions worldwide, CC BY-SA 4.0; free API key needed to download | Download | Account | `https://opencellid.org` |
| CellMapper | Crowd-sourced coverage and tower map | Web | Open | `https://www.cellmapper.net/map` |

Crowd-sourced positions are averages of where phones measured a cell, not where the mast stands. They can be hundreds of metres off. With an operator cell list, draw each sector with Processing → Create wedge buffers (azimuth, beam width, radius).

### Power and energy

| Source | What it gives you | Kind | Access | Address |
| --- | --- | --- | --- | --- |
| NVE Nettanlegg | Overhead lines, sea cables, transformer stations and masts in the transmission, regional and high-voltage distribution grid (not low voltage). NLOD | WMS / WFS / Download | Open | Search "Nettanlegg" in `https://kartkatalog.nve.no/#wms` |
| NVE Vindkraft | Wind power plants and turbines | WMS | Open | `https://nve.geodataonline.no/arcgis/services/Vindkraft2/MapServer/WmsServer?request=GetCapabilities&service=WMS` |
| NVE Vannkraft | Hydropower plants, dams and reservoirs | WMS | Open | `https://nve.geodataonline.no/arcgis/services/Vannkraft1/MapServer/WmsServer?request=GetCapabilities&service=WMS` |

Power lines, pylons and wind turbines are strong landmarks for geolocating photos and video: their routes and positions are fixed and mapped. Line and turbine layers also help when you match a skyline.

## 10. Weather, daylight and environment

MET Norway's Frost API gives the measured weather at about 2,200 stations, and its Sunrise API gives the sun's position for any place and date. Together they answer "was it dark, wet or windy at that time and place?" and help date photos from shadows.

| Source | What it gives you | Kind | Access | Address |
| --- | --- | --- | --- | --- |
| Frost API | Historical observations: temperature, precipitation, wind and more, down to 10-minute resolution at many stations. Free client ID with an email address | API | Account | `https://frost.met.no` |
| Seklima | The same observations in a browser, with export | Web | Open | `https://seklima.met.no` |
| Sunrise 3.0 | Sunrise, sunset, solar noon and midnight with the sun's elevation and azimuth, for any position and date; moon too | API | Open | `https://api.met.no/weatherapi/sunrise/3.0/sun?lat=60.88&lon=11.56&date=2026-12-10&offset=+01:00` |
| NOAA Solar Calculator | Sun elevation and azimuth at any minute, for shadow checks | Web | Open | `https://gml.noaa.gov/grad/solcalc/` |
| Statens vegvesen road weather | Measured weather at road weather stations, with station positions | DATEX | Account | `https://datex-server-get-v3-1.atlas.vegvesen.no/datexapi/GetMeasurementWeatherSiteTable/pullsnapshotdata` |
| NIBIO AR50 | Land cover for all of Norway: forest, bog, farmland, open land | WMS | Open | `https://wms.nibio.no/cgi-bin/ar50?SERVICE=WMS&VERSION=1.3.0&REQUEST=GetCapabilities` |
| NIBIO FKB-AR5 | Detailed land cover at 1:5,000 below the tree line | WMS / Download | Norge digitalt | Geonorge kartkatalog, "FKB-AR5" |
| Kilden | NIBIO's map viewer with land cover, forest and agricultural properties | Web | Open | `https://kilden.nibio.no` |
| NVE map services | Flood zones, landslide and avalanche hazard, rivers and lakes | WMS | Open (NLOD) | `https://kartkatalog.nve.no/#wms` |

### Light levels worth knowing

| Phase | Sun elevation | What it means on scene |
| --- | --- | --- |
| Civil twilight | 0° to −6° | Outdoor activity usually possible without artificial light |
| Nautical twilight | −6° to −12° | Horizon still visible, most detail lost |
| Astronomical twilight | −12° to −18° | Effectively dark to the eye |

Norway is far north, so twilight lasts long and sun times shift fast between seasons. NOAA notes that its sunrise and sunset errors grow closer to the poles, so for Finnmark in midwinter or midsummer, check against MET's Sunrise service.

## 11. Places where children are

Every school and kindergarten in Norway is an open dataset with positions, built from Udir's national registers. Playgrounds and sports pitches are not in any official register, so take them from OpenStreetMap (section 12).

| Source | What it gives you | Kind | Access | Address |
| --- | --- | --- | --- | --- |
| Skoler WFS | All primary, lower secondary and upper secondary schools, public and private, with address and pupil numbers | WFS | Open | `https://wfs.geonorge.no/skwms1/wfs.grunnskoler_vgs?Service=WFS&Request=GetCapabilities` |
| Grunnskoler / Videregående skoler | The same as downloads (GDB, SQL, GML, SOSI) | Download | Open | Geonorge download page, "Grunnskoler" |
| Barnehager | Every kindergarten with position and contact details, from barnehagefakta.no | WFS / Download | Open | Geonorge kartkatalog, "Barnehager" |
| Nasjonalt skoleregister (NSR) API | The school register itself, NLOD | API | Open | `https://data-nsr.udir.no` |
| Nasjonalt barnehageregister (NBR) API | The kindergarten register, NLOD | API | Open | `https://data-nbr.udir.no` |
| Barnehagefakta API | Address, position and key figures for each kindergarten | API | Open | `https://www.barnehagefakta.no/swagger` |
| Nasjonalt register for SFO (NFR) | Before- and after-school care facilities | Web / API | Open | `https://nfr.udir.no` |

Some school positions are approximate, as the dataset itself notes, so check the point against the map before you measure distances from it. A common use is a buffer around an address or along a phone's movements, then Select by location to list the schools and kindergartens inside it. School buildings and kindergarten playgrounds also help when geolocating an image: the dataset gives you every candidate in an area to check against aerial photos.

## 12. Worldwide sources

For work outside Norway, or when a Norwegian service is restricted, these cover the same needs globally. Esri's Wayback archive is the most useful for investigations, because it lets you step back through dated satellite imagery to 2014.

### Imagery

| Source | What it gives you | Kind | Access | Address |
| --- | --- | --- | --- | --- |
| Esri World Imagery Wayback | Every published version of Esri's world imagery since 20 February 2014 | WMTS | Open (Esri terms) | `https://wayback.maptiles.arcgis.com/arcgis/rest/services/World_Imagery/MapServer/WMTS/1.0.0/WMTSCapabilities.xml` |
| Wayback Explorer (QGIS plugin) | Timeline slider over all Wayback releases; adds any release as a layer and streams only, as Esri's terms require | Plugin | Open | Plugins → Manage and Install Plugins |
| Sentinel-2 cloudless (EOX) | Cloud-free yearly mosaic of the world from Sentinel-2, one per year from 2018. Free for non-commercial use with attribution | WMTS | Open | `https://tiles.maps.eox.at/wmts/1.0.0/WMTSCapabilities.xml` |
| Same, as XYZ | Swap 2024 for another year | XYZ | Open | `https://tiles.maps.eox.at/wmts/1.0.0/s2cloudless-2024_3857/default/g/{z}/{y}/{x}.jpg` |
| Copernicus Browser | Individual dated Sentinel-1 and Sentinel-2 scenes, every few days, for checking what changed between two dates | Web | Account (free) | `https://browser.dataspace.copernicus.eu` |

A Wayback release date is when Esri published the version, not when the photo was taken. Check the capture date for the exact spot before you rely on it.

### Elevation

| Source | What it gives you | Kind | Access | Address |
| --- | --- | --- | --- | --- |
| Copernicus DEM GLO-30 | 30 m surface model of the world, including buildings and vegetation. Free licence worldwide except Armenia and Azerbaijan | Download | Open | `s3://copernicus-dem-30m/` (no AWS account needed), or OpenTopography |

### Objects: buildings, places, roads

| Source | What it gives you | Kind | Access | Address |
| --- | --- | --- | --- | --- |
| OpenStreetMap via QuickOSM | Any OSM object by key and value, e.g. `leisure=playground`, `man_made=surveillance` (mapped CCTV cameras), `amenity=atm` | Plugin | Open (ODbL) | Plugins → Manage and Install Plugins → QuickOSM |
| Overture Maps | Global buildings, places (businesses, schools, hospitals and more), addresses and roads as GeoParquet; mostly CDLA Permissive v2 | Download | Open | `https://docs.overturemaps.org/getting-data` |
| GeoParquet Downloader (QGIS plugin) | Pulls Overture data for your map view straight into QGIS, saved as GeoPackage if needed | Plugin | Open | Plugins → Manage and Install Plugins |

### Street-level imagery

| Source | What it gives you | Kind | Access | Address |
| --- | --- | --- | --- | --- |
| Mapillary | Crowd-sourced street-level photos, CC BY-SA, with capture dates | Web / API | Account (free token) | `https://www.mapillary.com` |
| Mapillary Click Preview (QGIS plugin) | Click the map to see the nearest Mapillary photo, filter by year | Plugin | Account | Plugins → Manage and Install Plugins |
| Panoramax | Federated open street-level imagery, no account needed | Web | Open | `https://panoramax.fr` |

### Events

| Source | What it gives you | Kind | Access | Address |
| --- | --- | --- | --- | --- |
| NASA FIRMS | Satellite fire and hotspot detections worldwide, updated every 15 minutes, with history | WMS / WFS / Download | Account (free MAP\_KEY) | `https://firms.modaps.eosdis.nasa.gov/map` |

Google Satellite is often added as an XYZ layer, but Google's terms do not allow that use. Keep it out of anything official.

## 13. QGIS plugins worth installing

Install these from Plugins → Manage and Install Plugins. The Norwegian ones save you from pasting service addresses by hand.

### Norwegian

| Plugin | What it does |
| --- | --- |
| Bakgrunnskart | Lists Kartverket and Geonorge map services, lets you pick base maps and tile sets, and adds them as a group |
| Søk | Searches addresses, properties, counties, municipalities and place names through Kartverket's open APIs, works in QGIS 3 and 4, and saves hits as layers |
| Kartverket adresse-API | Batch address search, up to 10,000 hits per search, with wildcards |
| SOSI Import | Converts SOSI files (the Norwegian exchange format many Geonorge downloads use) to GeoPackage |
| NIB-ortofoto-prosjekt | Fetches all Norge i bilder photo projects in your view (needs Norge digitalt access) |
| NVDB Les | Reads the national road database into QGIS |
| DigDok | Base maps plus cultural heritage, geology and land resource layers (experimental) |

### General

| Plugin | What it does |
| --- | --- |
| QuickOSM | Fetches any OpenStreetMap objects by key and value through the Overpass API |
| QuickMapServices | One-click menu of many global base maps |
| Wayback Explorer | Timeline slider over Esri's dated world imagery since 2014 |
| GeoParquet Downloader | Downloads Overture Maps buildings, places and roads for your view |
| Visibility Analysis | Viewsheds: what can be seen from a point over a height model |
| LoS Tools | Point-to-point lines of sight and horizon lines |
| Mapillary Click Preview | Shows the nearest street-level photo where you click |

Two built-in tools are worth knowing too: Processing → Import geotagged photos turns a folder of photos with GPS into points, and the Temporal Controller plays timestamped layers as an animation.

## Sources

- [Geonorge register: Topografisk norgeskart WMTS, changed URL (2025)](https://register.geonorge.no/varsler/topografisk-norgeskart-wmts-cache/63a7a1b9-e9c0-49d8-ac58-4657d66e8123)
- [Geonorge register: Bakgrunnskart forenklet cache, removed service](https://register.geonorge.no/varsler/bakgrunnskart-forenklet-cache/21598cba-04cc-4704-affd-29f8885b4fa8)
- [INSPIRE Geoportal: Topographic Norgeskart WMS (CC BY 4.0)](https://inspire-geoportal.ec.europa.eu/srv/api/records/f004268c-d4a1-4801-91cb-daa46236fab7)
- [Geonorge: Sjøkart – raster WMS](https://geonorge.no/geonetworktest/srv/api/records/3089e311-e933-47f7-bc62-ba42e58fa739)
- [data.norge.no: Norges maritime grenser WMS](https://data.norge.no/en/data-services/dda17955-7e85-3c41-a83f-7cdb8cf72f89)
- [data.norge.no: Norge i bilder WMTS (restricted)](https://data.norge.no/en/data-services/12bd8b27-ec3a-3f2a-8b80-572539773205)
- [QGIS plugin: NIB-ortofoto-prosjekt](https://plugins.qgis.org/plugins/get_nib-main/)
- [data.norge.no: Historiske kart](https://data.norge.no/en/datasets/7278170b-df3a-4745-bea9-45a5f8d4a34b/historiske-kart)
- [OpenTopography: Norway 1 m DEM metadata](https://object.cloud.sdsc.edu/v1/AUTH_opentopography/www/metadata/NO_1mDEM_metadata.pdf)
- [INSPIRE Geoportal: Elevation data – DTM WCS](https://inspire-geoportal.ec.europa.eu/srv/api/records/311782b2-26fe-4d1d-93e9-c90b45d5bd8b)
- [Geonorge: Adresse REST-API](https://geonorge.no/geonetworktest/srv/api/records/44eeffdc-6069-4000-a49b-2d6bfc59ac61)
- [INSPIRE Geoportal: Matrikkelen – Eiendomskart Teig WFS](https://inspire-geoportal.ec.europa.eu/srv/api/records/339d49c3-06a5-4310-9605-fced1fe465cb)
- [Geonorge: MatrikkelAPI access terms](https://geonorge.no/geonetworktest/srv/api/records/51627b36-c619-4e6d-89ef-472cc248c1c4)
- [data.norge.no: Stedsnavn (komplett SSR)](https://data.norge.no/en/datasets/f855246a-fdb0-367d-98dd-684d59195887)
- [data.norge.no: Politisoner og -distrikter (CC0)](https://data.norge.no/en/datasets/b04f7abd-68b3-3c4e-96c2-94aa40e06118)
- [Geonorge produktark: Befolkning på rutenett](https://dokument.geonorge.no/produktark/befolkningsstatistikk-på-rutenett/18.11.2025/befolkning-på-rutenett.pdf)
- [NVDB API Les v4](https://nvdbapiles.atlas.vegvesen.no/)
- [NVDB product specification: Bomstasjon (45)](https://www.vegvesen.no/nvdb/datakatalog/eksport/produktspesifikasjon/45.pdf)
- [NVDB product specification: ATK-punkt (162)](https://www.vegvesen.no/nvdb/datakatalog/eksport/produktspesifikasjon/162.pdf)
- [data.norge.no: Traffic data API](https://data.norge.no/en/datasets/396c112c-682a-45d7-b8aa-293ab1bc7973)
- [Statens vegvesen: DATEX CCTV publication](https://www.vegvesen.no/en/about-us/about-us/open-data/datex/publications/cctv/)
- [Entur: Stop place data](https://developer.entur.no/open-data/stops)
- [Kystverket: AIS Norge](https://kystverket.no/en/navigation-and-monitoring/ais/ais-norge)
- [Kystverket: Access to all AIS data](https://kystverket.no/en/navigation-and-monitoring/ais/access-to-ais-data)
- [BarentsWatch: Live AIS API](https://developer.barentswatch.no/docs/AIS/live-ais-api)
- [Geonorge: Lufthavnpunkt Avinor WFS](https://geonorge.no/geonetworktest/srv/api/records/113f3651-cfbd-4a9e-b9fe-54d49021c87f)
- [Geonorge produktark: NVE Nettanlegg](https://dokument.geonorge.no/produktark/nettanlegg/06052025/nettanlegg.pdf)
- [Wikipedia: OpenCelliD](https://en.wikipedia.org/wiki/OpenCelliD)
- [MET Norway: Frost API](https://frost.met.no)
- [MET Norway: Sunrise 3.0](https://api.met.no/weatherapi/sunrise/3.0/)
- [NOAA: Solar calculator glossary](https://gml.noaa.gov/grad/solcalc/glossary.html)
- [Geonorge: AR50 WMS](https://geonorge.no/geonetworktest/srv/api/records/8f191dcd-bcec-4044-8259-a2a1b43cfb85)
- [Geonorge: Skoler WFS](https://geonorge.no/geonetworktest/srv/api/records/8e1765d3-6ec0-4745-8ff5-4aaa51fb9f2f)
- [data.norge.no: Barnehager](https://data.norge.no/en/datasets/2832686d-7843-3a37-8647-0845b707a6b6/barnehager)
- [Udir: API for national registers](https://udir.no/api/PdfApi/PrintPageAsPdfDocument/137216)
- [Esri: Wayback server connection](https://www.esri.com/arcgis-blog/products/arcgis-living-atlas/imagery/wayback-server-connection-in-pro)
- [QGIS plugin: Wayback Explorer](https://plugins.qgis.org/plugins/wayback_explorer/)
- [OpenStreetMap wiki: Sentinel-2 (EOX cloudless URLs)](https://wiki.openstreetmap.org/wiki/Sentinel-2)
- [AWS Open Data: Copernicus DEM](https://registry.opendata.aws/copernicus-dem/)
- [QuickOSM documentation](https://quickosm.github.io/QuickOSM)
- [Overture Maps: Getting data](https://docs.overturemaps.org/getting-data)
- [QGIS plugin: Mapillary Click Preview](https://plugins.qgis.org/plugins/MapillaryClickPreview/)
- [NASA Earthdata: FIRMS WMS/WFS in QGIS](https://www.earthdata.nasa.gov/learn/tutorials/ingest-firms-wfs-qgis-customize-symbology)
- [QGIS plugin: Bakgrunnskart](https://plugins.qgis.org/plugins/bakgrunnskart/)
- [QGIS plugin: Søk](https://plugins.qgis.org/plugins/kvseek/)
- [QGIS plugin: Visibility Analysis docs](https://landscapearchaeology.org/qgis-visibility-analysis/)
- [QGIS plugin: LoS Tools](https://plugins.qgis.org/plugins/los_tools/)

---

## Licence and attribution

The text, tables and connection files in this repository are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The data itself belongs to each provider and keeps its own licence (for example NLOD, CC BY 4.0, CC0, ODbL or Esri's terms of use). Credit the provider when you use their data.

This is an independent list. It is not affiliated with, or endorsed by, any of the agencies or companies named in it.
