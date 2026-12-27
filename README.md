# hafugeshem-map

Backup background map for [הפוגשם](https://bambiker.github.io/hafugeshem/), used only when OpenStreetMap's own tile servers do not answer.

- `israel.pmtiles`: vector map of Israel and its surroundings, zoom 0–13, cut from the [Protomaps](https://protomaps.com) build of 2026-12-26.
- Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the Open Database License (ODbL).

To refresh it:

    pmtiles extract https://build.protomaps.com/YYYYMMDD.pmtiles israel.pmtiles --bbox=34.0,29.35,36.0,33.6 --maxzoom=13
