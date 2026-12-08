# Comores — OpenStreetMap places and cities

The named places and the cities of **Comores** (KM), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 2,228 places in 1 part(s) of this repository
- 301 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **7 cities**, **27 towns** and 267 smaller settlements, 301 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| M'djoiezi Hambou مدجويزي هامبو | city | -11.8363 | 43.3132 |
| Mitsoudjé ميتسودجي | city | -11.8129 | 43.2810 |
| Moroni موروني | city | -11.7040 | 43.2519 |
| Mutsamudu موتسامودو | city | -12.1689 | 44.3943 |
| Mzaki مزاكي | city | -11.7348 | 43.2660 |
| Salimani Itsandra سليماني إتسندرا | city | -11.6828 | 43.2748 |
| فومبوني Fomboni | city | -12.2841 | 43.7427 |
| Adda-Douéni أدا-دويني | town | -12.2975 | 44.4935 |
| Akibani أكيباني | town | -12.1961 | 44.3474 |
| Bambao بامبو | town | -12.2023 | 44.5167 |
| Bazimini بازيميني | town | -12.1805 | 44.4494 |
| Chandra شاندرا | town | -12.1999 | 44.4641 |
| Domoni دوموني | town | -12.2586 | 44.5288 |
| Foumbouni فومبوني | town | -11.8654 | 43.4952 |
| Foumbouni فومبوني | town | -11.8652 | 43.4930 |
| Hahaya هاهايا | town | -11.5645 | 43.2713 |
| Hajoho هاجهو | town | -12.1244 | 44.4888 |
| Harembo هارمبو | town | -12.1509 | 44.4977 |
| Hoani هواني | town | -12.2584 | 43.6750 |
| Iconi أيقونات | town | -11.7452 | 43.2378 |
| Ikoni | town | -11.7376 | 43.2394 |
| Jimilimé جيميليم | town | -12.0974 | 44.4630 |
| Miringoni ميرينكوني | town | -12.3023 | 43.6366 |
| Mohoro موهورو | town | -11.8279 | 43.4548 |
| Ouani أواني | town | -12.1340 | 44.4272 |
| Pidjani بيدجاني | town | -11.7633 | 43.4516 |
| Pomoni بوموني | town | -12.2836 | 44.4101 |
| Tsembéhou تسيمبيهو | town | -12.2080 | 44.4671 |
| جويزي Djoiezi | town | -12.3025 | 43.7719 |
| دوموني Domoni | town | -12.2580 | 43.6431 |
| سيما Sima | town | -12.1981 | 44.2733 |
| ندروندروني Ndrondroni | town | -12.3476 | 43.6782 |
| نيومشوا Nioumachoua | town | -12.3644 | 43.7179 |
| والله Ouallah | town | -12.3271 | 43.6625 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
