# Peru — OpenStreetMap places and cities

The named places and the cities of **Peru** (PE), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 320,091 places in 28 part(s) of this repository
- 90,471 cities, towns, villages and hamlets in 7 file(s) under `cities/`
- 9,132 transport stops and 1,534 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **34 cities**, **522 towns** and 89,915 smaller settlements, 90,471 rows in all:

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
| Bambamarca | town | -6.6796 | -78.5193 |
| Barranca | town | -10.7541 | -77.7609 |
| Batanes | town | -5.1430 | -80.1049 |
| Batán Grande | town | -6.4839 | -79.6525 |
| Baños del Inca | town | -7.1638 | -78.4648 |
| Becará | town | -5.4569 | -80.8104 |
| Bella Unión | town | -15.4502 | -74.6578 |
| Bellavista | town | -7.0554 | -76.5882 |
| Bellavista | town | -5.6655 | -78.6791 |
| Bernal | town | -5.4629 | -80.7424 |
| Bernales | town | -13.7422 | -75.9662 |
| Boca Colorado | town | -12.6182 | -70.3944 |
| Bolívar | town | -7.1539 | -77.7026 |
| Buenos Aires | town | -5.2671 | -79.9676 |
| Caballococha | town | -3.9068 | -70.5152 |
| Cabana | town | -8.3929 | -78.0091 |
| Cacatachi | town | -6.4624 | -76.4514 |
| Cajabamba | town | -7.6238 | -78.0462 |
| Cajatambo | town | -10.4726 | -76.9930 |
| Calca | town | -13.3217 | -71.9560 |
| Caleta Cruz | town | -3.6370 | -80.5894 |
| California | town | -8.4099 | -78.8105 |
| Calzada | town | -6.0295 | -77.0667 |
| Camaná | town | -16.6248 | -72.7114 |
| Cambio Puente | town | -8.9979 | -78.5551 |
| Campanilla | town | -7.4826 | -76.6499 |
| Campo Verde | town | -8.4723 | -74.8057 |
| Cancas | town | -3.9458 | -80.9404 |
| Candarave | town | -17.2682 | -70.2503 |
| Cangallo | town | -13.6294 | -74.1436 |
| Canta | town | -11.4674 | -76.6243 |
| Cantera | town | -13.0625 | -76.3013 |
| Caravelí | town | -15.7736 | -73.3665 |
| Caraz | town | -9.0485 | -77.8101 |
| Carhuamayo | town | -10.9225 | -76.0578 |
| Carhuaz | town | -9.2818 | -77.6463 |
| Carmen Alto | town | -13.0327 | -76.3321 |
| Cartavio | town | -7.8926 | -79.2215 |
| Casa Blanca | town | -14.2043 | -75.7149 |
| Casa Grande | town | -7.7446 | -79.1879 |
| Casagrande | town | -5.3159 | -80.7529 |
| Cascas | town | -7.4794 | -78.8194 |
| Casma | town | -9.4758 | -78.3054 |
| Castrovirreyna | town | -13.2818 | -75.3184 |
| Catacaos | town | -5.2655 | -80.6761 |
| Cayaltí | town | -6.8922 | -79.5620 |
| Cayhuachahua | town | -13.9293 | -73.2354 |
| Caylloma | town | -15.1886 | -71.7730 |
| Celendín | town | -6.8654 | -78.1456 |
| Cerro Alegre | town | -13.0392 | -76.3516 |
| Cerro Azul | town | -13.0249 | -76.4792 |
| Cerro de Pasco | town | -10.6836 | -76.2561 |
| Chacas | town | -9.1621 | -77.3661 |
| Chachapoyas | town | -6.2293 | -77.8715 |
| Chacoche | town | -13.9420 | -72.9902 |
| Chala | town | -15.8659 | -74.2468 |
| Chalhuanca | town | -14.2945 | -73.2442 |
| Challhuahuacho | town | -14.1187 | -72.2465 |
| Chancay | town | -11.5628 | -77.2700 |
| Chao | town | -8.5391 | -78.6790 |
| Chapairá | town | -5.1225 | -80.6042 |
| Chatito | town | -5.3806 | -80.6958 |
| Chavinillo | town | -9.8587 | -76.6084 |
| Chazuta | town | -6.5737 | -76.1381 |
| Chepén | town | -7.2285 | -79.4278 |
| Chicama | town | -7.8458 | -79.1464 |
| Chiclín | town | -7.8372 | -79.1617 |
| Chilca | town | -12.5186 | -76.7382 |
| Chincha Baja | town | -13.4591 | -76.1616 |
| Chinchero | town | -13.3958 | -72.0518 |
| Chincheros | town | -13.5181 | -73.7227 |
| Chiquián | town | -10.1520 | -77.1568 |
| Chivay | town | -15.6367 | -71.6022 |
| Chocope | town | -7.7919 | -79.2227 |
| Chongos Bajo | town | -12.1337 | -75.2675 |
| Chongoyape | town | -6.6435 | -79.3851 |
| Chosica | town | -11.9368 | -76.6969 |
| Chota | town | -6.5615 | -78.6502 |
| Chulucanas | town | -5.0965 | -80.1609 |
| Chupaca | town | -12.0617 | -75.2876 |
| Chuquibamba | town | -15.8389 | -72.6518 |
| Chuquibambilla | town | -14.1047 | -72.7074 |
| Churcampa | town | -12.7391 | -74.3866 |
| Ciudad Constitución | town | -9.8573 | -75.0175 |
| Ciudad de Dios | town | -7.3038 | -79.4807 |
| Ciudad de Dios | town | -6.7743 | -79.9212 |
| Ciudad del Pescador | town | -5.7662 | -80.8547 |
| Coasa | town | -13.9873 | -70.0183 |
| Cocachacra | town | -17.0894 | -71.7592 |
| Cococho | town | -6.1909 | -78.3304 |
| Coishco | town | -9.0227 | -78.6153 |
| Concepción | town | -11.9184 | -75.3130 |
| Conchucos | town | -8.2672 | -77.8536 |
| Congata / Cerro Verde | town | -16.4477 | -71.6182 |
| Contamana | town | -7.3505 | -75.0091 |
| Contumazá | town | -7.3660 | -78.8055 |
| Coracora | town | -15.0170 | -73.7810 |
| Corongo | town | -8.5704 | -77.8981 |
| Cotahuasi | town | -15.2129 | -72.8890 |
| CP. SAN MIGUEL ARCANGEL | town | -11.1175 | -77.3161 |
| Cristo Rey / La Florida | town | -16.5118 | -71.8109 |
| Cruce San Martin de Porres | town | -7.3326 | -79.4831 |
| Crucero | town | -14.3612 | -70.0235 |
| Cruz del Médano | town | -6.5131 | -79.9590 |
| Cucungará | town | -5.3203 | -80.6637 |
| Curahuasi | town | -13.5423 | -72.6959 |
| Curimaná | town | -8.4340 | -75.1532 |
| Cutervo | town | -6.3774 | -78.8182 |
| Delta 1 | town | -12.7882 | -70.5233 |
| Desaguadero | town | -16.5648 | -69.0401 |
| Dos Altos | town | -5.3755 | -80.7353 |
| Dos Pueblos | town | -5.4637 | -80.7653 |
| El Alto | town | -4.2679 | -81.2191 |
| El Pedregal | town | -16.3620 | -72.1909 |
| El Rosario | town | -14.1153 | -75.6752 |
| El Triunfo | town | -16.4965 | -71.8386 |
| Estación de Pucará | town | -15.0336 | -70.3381 |
| Etén | town | -6.9075 | -79.8628 |
| Ferreñafe | town | -6.6392 | -79.7880 |
| Florida | town | -5.8262 | -77.9692 |
| Guadalupe | town | -13.9860 | -75.7729 |
| Guadalupe | town | -7.2433 | -79.4704 |
| Habitat La Pampa | town | -16.6207 | -72.6838 |
| Haquira | town | -14.2141 | -72.1883 |
| Hector Tejada | town | -14.8906 | -71.2097 |
| Herbay Alto | town | -13.1361 | -76.3467 |
| Huacapuy | town | -16.6015 | -72.7489 |
| Huacaybamba | town | -9.0379 | -76.9526 |
| Huacrachuco | town | -8.6046 | -77.1493 |
| Hualhuas | town | -11.9716 | -75.2511 |
| Huallanca | town | -9.8993 | -76.9417 |
| Huamachuco | town | -7.8155 | -78.0487 |
| Huamancaca Chico | town | -12.0810 | -75.2421 |
| Huancabamba | town | -13.7341 | -73.3510 |
| Huancabamba | town | -5.2389 | -79.4506 |
| Huancané | town | -15.2041 | -69.7614 |
| Huancapi | town | -13.7524 | -74.0663 |
| Huancasancos | town | -13.9199 | -74.3339 |
| Huancavelica | town | -12.7873 | -74.9731 |
| Huanchaco | town | -8.0800 | -79.1205 |
| Huangalá | town | -4.8398 | -80.6008 |
| Huanta | town | -12.9399 | -74.2480 |
| Huaquillas | town | -3.4800 | -80.2388 |
| Huari | town | -9.3485 | -77.1723 |
| Huariaca | town | -10.4420 | -76.1895 |
| Huarmaca | town | -5.5678 | -79.5240 |
| Huarmey | town | -10.0687 | -78.1522 |
| Huasahuasi | town | -11.2653 | -75.6504 |
| Huasao | town | -13.5700 | -71.8125 |
| Huaura | town | -11.0701 | -77.5993 |
| Huayllay | town | -11.0023 | -76.3648 |
| Huaytará | town | -13.6040 | -75.3530 |
| Huayucachi | town | -12.1378 | -75.2229 |
| Huepetuhe | town | -12.9944 | -70.5270 |
| Huicungo | town | -7.3168 | -76.7769 |
| Humaya | town | -11.0977 | -77.4082 |
| Iberia | town | -11.4071 | -69.4892 |
| Ilave | town | -16.0868 | -69.6386 |
| Ilo | town | -17.6459 | -71.3452 |
| Imperial | town | -13.0610 | -76.3529 |
| Independencia | town | -13.6939 | -76.0239 |
| Indiana | town | -3.4997 | -73.0419 |
| Irrigación Santa Rosa | town | -11.2342 | -77.3787 |
| Iñapari | town | -10.9472 | -69.5767 |
| Jauja | town | -11.7752 | -75.5000 |
| Jayanca | town | -6.3922 | -79.8228 |
| Jepelacio | town | -6.1080 | -76.9150 |
| Jesús | town | -10.0776 | -76.6316 |
| Jesús | town | -7.2490 | -78.3795 |
| Juan Guerra | town | -6.5834 | -76.3305 |
| Juanjuí | town | -7.1794 | -76.7281 |
| Julcán | town | -8.0432 | -78.4874 |
| Juli | town | -16.2133 | -69.4592 |
| Junín | town | -11.1613 | -75.9981 |
| Jíbito | town | -4.9043 | -80.7464 |
| Kimbiri | town | -12.6204 | -73.7885 |
| La Arena | town | -5.3466 | -80.7109 |
| La Cruceta | town | -4.8388 | -80.2684 |
| La Encantada | town | -5.0940 | -80.1979 |
| La Florida | town | -13.0851 | -76.2822 |
| La Florida Atico | town | -16.2269 | -73.6137 |
| La Huaca | town | -4.9101 | -80.9617 |
| La Joya | town | -16.4235 | -71.8178 |
| La Legua | town | -5.2350 | -80.6578 |
| La Matanza | town | -5.2107 | -80.0884 |
| La Merced | town | -11.0561 | -75.3283 |
| La Oroya | town | -11.5201 | -75.9014 |
| La Pampa | town | -16.6140 | -72.6993 |
| La Punta | town | -12.1145 | -75.1753 |
| La Rita | town | -5.0088 | -80.3021 |
| La Tortuga | town | -5.2804 | -81.1227 |
| La Unión | town | -9.8285 | -76.8013 |
| La Unión | town | -5.4044 | -80.7439 |
| La Venta Baja | town | -14.2870 | -75.6803 |
| Lagunas | town | -5.2270 | -75.6797 |
| Lamas | town | -6.4221 | -76.5164 |
| Lambayeque | town | -6.7030 | -79.9065 |
| Lampa | town | -15.3644 | -70.3666 |
| Laredo | town | -8.0864 | -78.9594 |
| Las Lomas | town | -4.6578 | -80.2433 |
| Las Malvinas | town | -5.3619 | -80.7191 |
| Leticia | town | -4.2099 | -69.9380 |
| Letirá | town | -5.4392 | -80.8067 |
| Limoncarro | town | -7.3019 | -79.4165 |
| Lircay | town | -12.9893 | -74.7231 |
| Llacuabamba | town | -8.0324 | -77.4572 |
| Llamellín | town | -9.1011 | -77.0168 |
| Llata | town | -9.5500 | -76.8156 |
| Llochegua | town | -12.4098 | -73.9060 |
| Lluyllucucha | town | -6.0202 | -76.9826 |
| Locumba | town | -17.6138 | -70.7624 |
| Los Delfines | town | -3.8466 | -73.3387 |
| Los Órganos | town | -4.1796 | -81.1287 |
| Lámud | town | -6.1390 | -77.9519 |
| Machupicchu Pueblo | town | -13.1543 | -72.5256 |
| Macusani | town | -14.0685 | -70.4314 |
| Mala | town | -12.6578 | -76.6323 |
| Mallares | town | -4.8622 | -80.7703 |
| Mallaritos | town | -4.8692 | -80.7177 |
| Marcavelica | town | -4.8816 | -80.7034 |
| Matahuasi | town | -11.8938 | -75.3440 |
| Matarani | town | -17.0008 | -72.0978 |
| Matucana | town | -11.8447 | -76.3861 |
| Mazamari | town | -11.3288 | -74.5307 |
| Mazuko | town | -13.1009 | -70.3677 |
| Mazán | town | -3.4977 | -73.0895 |
| Medio Mundo | town | -10.9309 | -77.6529 |
| Mendoza | town | -6.3959 | -77.4822 |
| Mesapata | town | -9.5111 | -76.7727 |
| Miramar | town | -8.1795 | -78.9938 |
| Moche | town | -8.1714 | -79.0089 |
| Mochumí | town | -6.5475 | -79.8646 |
| Mocupe | town | -6.9912 | -79.6222 |
| Moho | town | -15.3608 | -69.4998 |
| Mollendo | town | -17.0293 | -72.0155 |
| Monsefú | town | -6.8778 | -79.8720 |
| Monte Alegre | town | -8.6394 | -74.9646 |
| Monte Castillo | town | -5.2792 | -80.7131 |
| Moro | town | -9.1389 | -78.1830 |
| Morropón | town | -5.1843 | -79.9717 |
| Motupe | town | -6.1544 | -79.7171 |
| Moyobamba | town | -6.0347 | -76.9747 |
| Máncora | town | -4.1030 | -81.0481 |
| Mórrope | town | -6.5404 | -80.0154 |
| Naranjillo | town | -9.2487 | -75.9937 |
| Naranjillo | town | -5.8053 | -77.3964 |
| Naranjos | town | -5.7396 | -77.5038 |
| Nasca | town | -14.8277 | -74.9371 |
| Nauta | town | -4.5070 | -73.5740 |
| Negritos | town | -4.6544 | -81.3056 |
| Nueva Cajamarca | town | -5.9408 | -77.3092 |
| Nuevo Cañete | town | -13.2551 | -76.2792 |
| Nuevo Chao | town | -8.5110 | -78.6837 |
| Nuevo Chato Grande | town | -5.3708 | -80.6138 |
| Nuevo Imperial | town | -13.0763 | -76.3177 |
| Nuevo Lucre | town | -13.9563 | -73.2214 |
| Nuevo Progreso | town | -8.4510 | -76.3260 |
| Nuñoa | town | -14.4765 | -70.6361 |
| Ocongate | town | -13.6270 | -71.3884 |
| Ocros | town | -10.4035 | -77.3967 |
| Ocucaje | town | -14.3471 | -75.6718 |
| Olmos | town | -5.9882 | -79.7473 |
| Olmos | town | -5.9882 | -79.7477 |
| Olof Palme | town | -12.4638 | -76.7478 |
| Omate | town | -16.6739 | -70.9701 |
| Orcopampa | town | -15.2674 | -72.3435 |
| Orcotuna | town | -11.9689 | -75.3098 |
| Orellana | town | -6.9114 | -75.1583 |
| Oropesa | town | -13.5945 | -71.7635 |
| Otuzco | town | -7.9025 | -78.5657 |
| Oxapampa | town | -10.5744 | -75.4044 |
| Oyotún | town | -6.8456 | -79.3025 |
| Oyón | town | -10.6684 | -76.7702 |
| Pacanga | town | -7.1714 | -79.4858 |
| Pacanguilla | town | -7.1546 | -79.4436 |
| Pacasmayo | town | -7.4029 | -79.5685 |
| Paccha | town | -5.0122 | -80.2243 |
| Pacora | town | -6.4283 | -79.8390 |
| Paiján | town | -7.7343 | -79.3033 |
| Palmapampa | town | -12.7684 | -73.6563 |
| Palominos | town | -4.9291 | -80.2488 |
| Palpa | town | -14.5337 | -75.1851 |
| Pampa de Tate | town | -14.1525 | -75.6916 |
| Pampa Libre | town | -11.5134 | -77.2892 |
| Pampas | town | -12.3987 | -74.8684 |
| Panao | town | -9.8980 | -75.9935 |
| Parachique | town | -5.7637 | -80.8643 |
| Paramonga | town | -10.6752 | -77.8185 |
| Paruro | town | -13.7613 | -71.8474 |
| Pativilca | town | -10.6964 | -77.7798 |
| Patria | town | -12.9695 | -71.4236 |
| Paucara | town | -12.7300 | -74.6662 |
| Paucartambo | town | -13.3176 | -71.5960 |
| Paucartambo | town | -10.7746 | -75.8135 |
| Pausa | town | -15.2790 | -73.3444 |
| Pedregal Grande | town | -5.3064 | -80.6852 |
| Pedro Ruiz Gallo | town | -5.9460 | -77.9779 |
| Perené | town | -10.9489 | -75.2264 |
| Pichari | town | -12.5201 | -73.8282 |
| Picota | town | -6.9202 | -76.3304 |
| Picsi | town | -6.7181 | -79.7702 |
| Pilcomayo | town | -12.0494 | -75.2504 |
| Pimentel | town | -6.8358 | -79.9358 |
| Pisac | town | -13.4210 | -71.8505 |
| Piscobamba | town | -8.8653 | -77.3576 |
| Pitumarca | town | -13.9804 | -71.4173 |
| Pomabamba | town | -8.8205 | -77.4604 |
| Pomacanchi | town | -14.0348 | -71.5710 |
| Pomalca | town | -6.7674 | -79.7775 |
| Primavera | town | -11.0105 | -77.6098 |
| Pucalá | town | -6.7814 | -79.6107 |
| Pucará | town | -6.0418 | -79.1301 |
| Pucchun | town | -16.5987 | -72.7746 |
| Pucusana | town | -12.4816 | -76.7978 |
| Pueblo Libre | town | -5.8759 | -77.1215 |
| Pueblo Nuevo | town | -7.1884 | -79.5149 |
| Pueblo Nuevo de Colán | town | -4.9100 | -81.0595 |
| Pueblo Nuevo de Conta | town | -13.0178 | -76.3391 |
| Puente Virú | town | -8.4241 | -78.7803 |
| Puerto Alegría | town | -1.0049 | -74.0136 |
| Puerto Arica | town | -2.1476 | -71.7540 |
| Puerto Bermúdez | town | -10.2957 | -74.9369 |
| Puerto Esperanza | town | -9.7723 | -70.7101 |
| Puerto Inca | town | -9.3785 | -74.9648 |
| Puerto Leguízamo | town | -0.1950 | -74.7807 |
| Puerto Malabrigo | town | -7.7020 | -79.4372 |
| Puerto Nariño | town | -3.7799 | -70.3640 |
| Puerto Nariño | town | -3.7799 | -70.3637 |
| Puerto Pizarro | town | -3.5028 | -80.3915 |
| Puerto Rosario de Laberinto | town | -12.7173 | -69.5869 |
| Punta de Bombón | town | -17.1721 | -71.7905 |
| Puquio | town | -14.6940 | -74.1242 |
| Putina | town | -14.9141 | -69.8685 |
| Pátapo | town | -6.7381 | -79.6391 |
| Querecotillo | town | -4.8400 | -80.6490 |
| Querobamba | town | -14.0113 | -73.8388 |
| Quilcas | town | -11.9375 | -75.2593 |
| Quillabamba | town | -12.8634 | -72.6930 |
| Quilmaná | town | -12.9495 | -76.3833 |
| Quiruvilca | town | -8.0017 | -78.3099 |
| Quistococha | town | -3.8232 | -73.3259 |
| Recuay | town | -9.7220 | -77.4562 |
| Relave | town | -15.6145 | -74.0577 |
| Reque | town | -6.8653 | -79.8187 |
| Requena | town | -5.0637 | -73.8564 |
| Ricardo Palma | town | -11.9238 | -76.6649 |
| Rioja | town | -6.0627 | -77.1677 |
| Roma | town | -7.7656 | -79.1468 |
| Río Negro | town | -11.2084 | -74.6597 |
| Río Seco | town | -5.1386 | -80.6138 |
| Sacobsa | town | -4.5792 | -81.1922 |
| Salas | town | -6.2740 | -79.6057 |
| Salaverry | town | -8.2241 | -78.9764 |
| Salitral | town | -4.8575 | -80.6812 |
| Saltur | town | -6.8133 | -79.6383 |
| Salvación | town | -12.8353 | -71.3649 |
| San Agustín de Cajas | town | -11.9901 | -75.2440 |
| San Alejandro | town | -8.8283 | -75.2129 |
| San Antonio | town | -12.6408 | -76.6515 |
| San Antonio del Estrecho | town | -2.4503 | -72.6685 |
| San Clemente | town | -13.6808 | -76.1575 |
| San Francisco | town | -12.6245 | -73.7877 |
| San Gregorio | town | -16.5730 | -72.7162 |
| San Ignacio | town | -5.1459 | -79.0036 |
| San Isidro | town | -3.6147 | -80.5129 |
| San Jacinto | town | -9.1474 | -78.2801 |
| San Jacinto | town | -4.8459 | -80.8718 |
| San Jacinto | town | -3.6422 | -80.4486 |
| San Jerónimo | town | -13.6515 | -73.3655 |
| San Jerónimo de Tunán | town | -11.9490 | -75.2827 |
| San José | town | -16.5797 | -71.8372 |
| San José | town | -8.4489 | -78.7360 |
| San José | town | -7.3500 | -79.4550 |
| San José | town | -6.7693 | -79.9683 |
| San José de Los Molinos | town | -13.9329 | -75.6710 |
| San José de Sisa | town | -6.6139 | -76.6949 |
| San Juan | town | -8.3228 | -74.6041 |
| San Juan de Juta | town | -13.9333 | -73.2540 |
| San Juan de Marcona | town | -15.3620 | -75.1671 |
| San Lorenzo | town | -4.8316 | -76.5546 |
| San Luis | town | -9.0944 | -77.3291 |
| San Luis de Cañete | town | -13.0511 | -76.4305 |
| San Luis La Cano | town | -16.5242 | -71.9175 |
| San Marcos | town | -9.5241 | -77.1572 |
| San Marcos | town | -7.3360 | -78.1705 |
| San Marcos de la Aguada | town | -12.6648 | -76.6182 |
| San Martín de Pangoa | town | -11.4284 | -74.4886 |
| San Mateo de Huanchor | town | -11.7586 | -76.3000 |
| San Miguel | town | -13.0122 | -73.9807 |
| San Miguel | town | -4.8490 | -80.8916 |
| San Miguel de Pallaques | town | -7.0008 | -78.8504 |
| San Pablo | town | -7.1178 | -78.8232 |
| San Pablo de Loreto | town | -4.0204 | -71.1034 |
| San Pedro de Lloc | town | -7.4247 | -79.5033 |
| San Pedro de los Incas | town | -3.6012 | -80.4807 |
| San Ramón | town | -11.1214 | -75.3521 |
| San Vicente de Cañete | town | -13.0778 | -76.3875 |
| San Vicente de Piedra Rodada | town | -4.8308 | -80.5850 |
| Sandia | town | -14.3225 | -69.4658 |
| Santa | town | -8.9875 | -78.6137 |
| Santa Ana | town | -4.9516 | -80.4526 |
| Santa Ana de Tusi | town | -10.4722 | -76.3538 |
| Santa Clara | town | -6.0294 | -76.9552 |
| Santa Clara | town | -3.7845 | -73.3397 |
| Santa Cruz | town | -13.8319 | -76.1403 |
| Santa Cruz de Succhabamba | town | -6.6266 | -78.9442 |
| Santa Cruz de Villacurí | town | -13.9304 | -75.9208 |
| Santa Eulalia | town | -11.9012 | -76.6641 |
| Santa Lucía | town | -15.6988 | -70.6066 |
| Santa María de la Colina | town | -16.3415 | -72.1747 |
| Santa María del Valle | town | -9.8628 | -76.1700 |
| Santa Rita de Siguas | town | -16.4941 | -72.0944 |
| Santa Rosa | town | -16.6819 | -71.8693 |
| Santa Rosa | town | -12.6882 | -73.7355 |
| Santa Rosa | town | -6.8793 | -79.9225 |
| Santa Rosa de Sacco | town | -11.5536 | -75.9456 |
| Santa Sofía | town | -4.8841 | -80.8379 |
| Santiago | town | -14.1876 | -75.7142 |
| Santiago de Chuco | town | -8.1454 | -78.1733 |
| Santo Tomás | town | -14.4497 | -72.0822 |
| Sapallanga | town | -12.1412 | -75.1578 |
| Saposoa | town | -6.9318 | -76.7725 |
| Saramiriza | town | -4.5640 | -77.4175 |
| Satipo | town | -11.2538 | -74.6373 |
| Sauce | town | -6.6903 | -76.2173 |
| Sausal | town | -7.7338 | -79.0087 |
| Saylla | town | -13.5702 | -71.8271 |
| Sayán | town | -11.1334 | -77.1934 |
| Saño | town | -11.9573 | -75.2573 |
| Sechura | town | -5.5575 | -80.8223 |
| Secocha | town | -15.9826 | -73.1693 |
| Segunda Jerusalén | town | -5.9884 | -77.2785 |
| Sepahua | town | -11.1379 | -73.0452 |
| Sicaya | town | -12.0145 | -75.2805 |
| Sicuani | town | -14.2729 | -71.2265 |
| Sihuas | town | -8.5547 | -77.6313 |
| Simbilá | town | -5.2463 | -80.6502 |
| Sivia | town | -12.5116 | -73.8588 |
| Sojo | town | -4.9022 | -80.8154 |
| Somate Bajo | town | -4.7441 | -80.5334 |
| Soritor | town | -6.1393 | -77.1022 |
| Subtanjalla | town | -14.0185 | -75.7584 |
| Supe | town | -10.7957 | -77.7166 |
| Supe Puerto | town | -10.8046 | -77.7429 |
| Tabalosos | town | -6.3896 | -76.6343 |
| Tabatinga | town | -4.2301 | -69.9290 |
| Tablazo Norte | town | -5.3806 | -80.7626 |
| Tablazo Sur | town | -5.3949 | -80.7590 |
| Talavera | town | -13.6537 | -73.4290 |
| Tamarindo | town | -4.8781 | -80.9758 |
| Tambo | town | -12.9482 | -74.0202 |
| Tambo de Mora | town | -13.4584 | -76.1826 |
| Tambobamba | town | -13.9462 | -72.1745 |
| Tambogrande | town | -4.9353 | -80.3424 |
| Tamshiyacu | town | -4.0030 | -73.1606 |
| Tarata | town | -17.4747 | -70.0321 |
| Tarma | town | -11.4200 | -75.6877 |
| Tate de la Capilla | town | -14.1556 | -75.7077 |
| Tayabamba | town | -8.2759 | -77.2963 |
| Tembladera | town | -7.2532 | -79.1308 |
| Tingo María | town | -9.2984 | -76.0003 |
| Tocache | town | -8.1888 | -76.5103 |
| Tres de Diciembre | town | -12.1096 | -75.2457 |
| Tumán | town | -6.7502 | -79.7034 |
| Túcume | town | -6.5098 | -79.8594 |
| Túpac Amaru Inca | town | -13.7134 | -76.1491 |
| Uchiza | town | -8.4590 | -76.4618 |
| Urcos | town | -13.6879 | -71.6256 |
| Uripa | town | -13.5328 | -73.6779 |
| Urubamba | town | -13.3059 | -72.1160 |
| Velille | town | -14.5101 | -71.8846 |
| Vice | town | -5.4216 | -80.7743 |
| Victor Raúl | town | -8.4051 | -78.8227 |
| Viejo Lucre | town | -13.9502 | -73.2255 |
| Vilcas Huamán | town | -13.6531 | -73.9538 |
| Villa Rica | town | -10.7351 | -75.2676 |
| Viques | town | -12.1597 | -75.2323 |
| Virú | town | -8.4143 | -78.7522 |
| Viviate | town | -4.9227 | -80.9224 |
| Végueta | town | -11.0233 | -77.6442 |
| Yanahuanca | town | -10.4913 | -76.5166 |
| Yanaoca | town | -14.2169 | -71.4320 |
| Yapatera | town | -5.0616 | -80.1392 |
| Yapato | town | -5.3734 | -80.7778 |
| Yauri | town | -14.7930 | -71.4128 |
| Yauyos | town | -12.4597 | -75.9187 |
| Yungay | town | -9.1398 | -77.7446 |
| Yunguyo | town | -16.2442 | -69.0926 |
| Yuracyacu | town | -5.9306 | -77.2263 |
| Yurimaguas | town | -5.8952 | -76.1047 |
| Zapotillo | town | -4.3877 | -80.2439 |
| Zarumilla | town | -3.5006 | -80.2750 |
| Zaña | town | -6.9240 | -79.5836 |
| Zorritos | town | -3.6805 | -80.6797 |
| Ácora | town | -15.9736 | -69.7976 |
| Íllimo | town | -6.4741 | -79.8551 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
