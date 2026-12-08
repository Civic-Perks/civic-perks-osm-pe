# Peru — OpenStreetMap places and cities

The named places and the cities of **Peru** (PE), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 319,960 places in 28 part(s) of this repository
- 90,463 cities, towns, villages and hamlets in 7 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **34 cities**, **522 towns** and 89,907 smaller settlements, 90,463 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Abancay | city | -13.6373 | -72.8789 |
| Andahuaylas | city | -13.6564 | -73.3899 |
| Arequipa | city | -16.3989 | -71.5370 |
| Ayacucho | city | -13.1604 | -74.2257 |
| Cajamarca | city | -7.1567 | -78.5173 |
| Callao | city | -12.0523 | -77.1391 |
| Chiclayo | city | -6.7716 | -79.8387 |
| Chimbote | city | -9.0745 | -78.5936 |
| Chincha Alta | city | -13.4176 | -76.1326 |
| Cuzco | city | -13.5171 | -71.9785 |
| Huacho | city | -11.1085 | -77.6103 |
| Huancayo | city | -12.0681 | -75.2101 |
| Huaral | city | -11.4955 | -77.2070 |
| Huaraz | city | -9.5298 | -77.5290 |
| Huánuco | city | -9.9293 | -76.2395 |
| Ica | city | -14.0641 | -75.7291 |
| Iquitos | city | -3.7494 | -73.2444 |
| Jaén | city | -5.7086 | -78.8076 |
| Juliaca | city | -15.4932 | -70.1356 |
| Lima | city | -12.0460 | -77.0306 |
| Moquegua | city | -17.1938 | -70.9346 |
| Nuevo Chimbote | city | -9.1221 | -78.5310 |
| Paita | city | -5.0852 | -81.1137 |
| Pisco | city | -13.7100 | -76.2030 |
| Piura | city | -5.1971 | -80.6267 |
| Pucallpa | city | -8.3821 | -74.5387 |
| Puerto Maldonado | city | -12.5939 | -69.1867 |
| Puno | city | -15.8407 | -70.0284 |
| Sullana | city | -4.8901 | -80.6874 |
| Tacna | city | -18.0139 | -70.2511 |
| Talara | city | -4.5797 | -81.2712 |
| Tarapoto | city | -6.4877 | -76.3599 |
| Trujillo | city | -8.1117 | -79.0288 |
| Tumbes | city | -3.5708 | -80.4596 |
| Acobamba | town | -12.8425 | -74.5692 |
| Acolla | town | -11.7314 | -75.5465 |
| Acomayo | town | -13.9192 | -71.6835 |
| Aguaytía | town | -9.0389 | -75.5096 |
| Ahuac | town | -12.0852 | -75.3199 |
| Aija | town | -9.7802 | -77.6107 |
| Alexander Von Humboldt | town | -8.8284 | -75.0506 |
| Alianza / Pampa Hermosa | town | -6.1118 | -76.2738 |
| Alto Larán | town | -13.4423 | -76.0828 |
| Alto Salaverry | town | -8.1863 | -78.9863 |
| Ambo | town | -10.1292 | -76.2043 |
| Andahuaylillas | town | -13.6739 | -71.6776 |
| Anta | town | -13.4708 | -72.1491 |
| Antabamba | town | -14.3648 | -72.8778 |
| Aplao | town | -16.0765 | -72.4921 |
| Ascope | town | -7.7133 | -79.1069 |
| Assis Brasil | town | -10.9409 | -69.5672 |
| Atalaya | town | -10.7299 | -73.7549 |
| Aucallama | town | -11.5620 | -77.1730 |
| Aucayacu | town | -8.9317 | -76.1160 |
| Ayabaca | town | -4.6401 | -79.7152 |
| Ayaviri | town | -14.8818 | -70.5900 |
| Azángaro | town | -14.9095 | -70.1956 |
| Bagua | town | -5.6391 | -78.5317 |
| Bagua Grande | town | -5.7542 | -78.4422 |
| Bajo Pichanaqui | town | -10.9257 | -74.8729 |

The other 496 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
