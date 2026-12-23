# Souhrn zpoždění – 2026-12-04 až 2026-12-21

Vytvořeno skriptem `zpracuj_data.py` ze 18 dní. Jednotkou je **průjezd vozidla zastávkou** (zpoždění hlášené při odjezdu z poslední zastávky), zpoždění v celých minutách, „zpožděný“ = aspoň 3 min.

## Podle typu vozidla

| typ_vozidla | pruchodu | prumer_min | median_min | p90_min | podil_nad_3_min |
|---|---|---|---|---|---|
| tramvaj | 1074735 | 0.96 | 0 | 3 | 11.5% |
| trolejbus | 540056 | 1.14 | 1 | 3 | 13.5% |
| regionální autobus | 1714856 | 1.58 | 1 | 4 | 21.9% |
| autobus MHD | 1304648 | 1.6 | 1 | 4 | 20.6% |
| vlak | 170293 | 1.83 | 0 | 5 | 19.4% |

## Brněnská MHD – průměrné zpoždění podle hodiny (pracovní dny)

Hodiny s méně než 200 průjezdy jsou prázdné.

| hodina | tramvaj | trolejbus | autobus MHD |
|---:|---:|---:|---:|
| 0 |  |  | 1.12 |
| 1 |  |  | 0.85 |
| 2 |  |  | 0.73 |
| 3 |  |  | 0.93 |
| 4 | 0.24 | 0.25 | 1.16 |
| 5 | 0.57 | 0.51 | 1.12 |
| 6 | 0.70 | 0.68 | 0.90 |
| 7 | 1.10 | 1.40 | 1.63 |
| 8 | 1.13 | 1.83 | 2.02 |
| 9 | 0.94 | 0.92 | 1.24 |
| 10 | 0.87 | 0.83 | 1.20 |
| 11 | 0.84 | 0.89 | 1.28 |
| 12 | 0.97 | 0.92 | 1.46 |
| 13 | 1.02 | 1.10 | 1.76 |
| 14 | 1.16 | 1.49 | 2.17 |
| 15 | 1.32 | 2.05 | 3.42 |
| 16 | 1.50 | 2.17 | 3.54 |
| 17 | 1.38 | 1.48 | 2.26 |
| 18 | 1.13 | 1.15 | 1.24 |
| 19 | 0.97 | 0.96 | 1.37 |
| 20 | 0.77 | 0.80 | 1.01 |
| 21 | 0.84 | 1.13 | 1.16 |
| 22 | 0.59 | 0.72 | 1.03 |
| 23 | 0.74 | 0.47 | 1.79 |

## Brněnská MHD – nejvíc zpožděné linky (aspoň 500 průjezdů)

| typ_vozidla | linka | pruchodu | prumer_min | p90_min | podil_nad_3_min |
|---|---|---|---|---|---|
| autobus MHD | E50 | 13751 | 3.11 | 8 | 32.1% |
| autobus MHD | 69 | 41882 | 3.02 | 9 | 35.3% |
| tramvaj | H4 | 1118 | 2.87 | 13 | 20.6% |
| autobus MHD | 84 | 68744 | 2.66 | 7 | 33.5% |
| autobus MHD | 67 | 75197 | 2.6 | 7 | 37.8% |
| autobus MHD | 49 | 57627 | 2.28 | 6 | 33.2% |
| autobus MHD | 44 | 70664 | 2.17 | 6 | 29.9% |
| autobus MHD | N95 | 14018 | 1.95 | 4 | 30.3% |
| autobus MHD | 47 | 7988 | 1.93 | 5 | 28.7% |
| autobus MHD | 77 | 31301 | 1.87 | 4 | 24.1% |
| autobus MHD | N93 | 21349 | 1.79 | 4 | 27.4% |
| autobus MHD | 211 | 3097 | 1.78 | 3 | 13.2% |
| autobus MHD | N98 | 21339 | 1.78 | 4 | 26.9% |
| autobus MHD | 600 | 7608 | 1.77 | 4 | 22.8% |
| autobus MHD | 40 | 28429 | 1.73 | 4 | 24.1% |

## Brněnská MHD – nejpřesnější linky (aspoň 500 průjezdů)

| typ_vozidla | linka | pruchodu | prumer_min | p90_min | podil_nad_3_min |
|---|---|---|---|---|---|
| autobus MHD | 39 | 609 | 0.35 | 1 | 3.8% |
| autobus MHD | 66 | 4482 | 0.35 | 1 | 2.7% |
| trolejbus | 35 | 7589 | 0.36 | 1 | 0.7% |
| autobus MHD | 35 | 675 | 0.38 | 1 | 2.1% |
| autobus MHD | 302 | 1412 | 0.44 | 1 | 4.0% |
| tramvaj | 181 | 2516 | 0.45 | 2 | 5.0% |
| trolejbus | 39 | 15617 | 0.48 | 1 | 4.0% |
| trolejbus | 32 | 19391 | 0.5 | 1 | 2.3% |
| autobus MHD | 54 | 18162 | 0.57 | 2 | 5.6% |
| autobus MHD | 37 | 1931 | 0.59 | 2 | 4.1% |

## Pokrytí dnů

| datum | typ_dne | zaznamu | pruchodu | vozidel | linek | neplatnych_zpozdeni |
|---|---|---|---|---|---|---|
| 2026-12-04 | pracovní den | 1781535 | 323527 | 1660 | 342 | 84 |
| 2026-12-05 | sobota | 853081 | 168272 | 984 | 287 | 47 |
| 2026-12-06 | neděle a svátek | 841461 | 167077 | 977 | 288 | 46 |
| 2026-12-07 | pracovní den | 1761515 | 322657 | 1649 | 339 | 38 |
| 2026-12-08 | pracovní den | 1768347 | 322914 | 1662 | 340 | 149 |
| 2026-12-09 | pracovní den | 1775574 | 322055 | 1665 | 339 | 117 |
| 2026-12-10 | pracovní den | 1770253 | 322005 | 1648 | 339 | 51 |
| 2026-12-11 | pracovní den | 1769149 | 323097 | 1650 | 339 | 39 |
| 2026-12-12 | sobota | 845196 | 166060 | 988 | 284 | 36 |
| 2026-12-13 | neděle a svátek | 838655 | 165644 | 962 | 282 | 36 |
| 2026-12-14 | pracovní den | 1758101 | 321627 | 1640 | 339 | 74 |
| 2026-12-15 | pracovní den | 1519815 | 282428 | 1630 | 340 | 114 |
| 2026-12-16 | pracovní den | 1762611 | 323240 | 1690 | 340 | 56 |
| 2026-12-17 | pracovní den | 1757263 | 322779 | 1690 | 340 | 52 |
| 2026-12-18 | pracovní den | 1766532 | 323574 | 1696 | 340 | 79 |
| 2026-12-19 | sobota | 841373 | 166456 | 1011 | 282 | 43 |
| 2026-12-20 | neděle a svátek | 833121 | 166145 | 1004 | 284 | 85 |
| 2026-12-21 | pracovní den | 1651384 | 296228 | 1548 | 335 | 51 |
