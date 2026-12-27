# Souhrn zpoždění – 2026-12-04 až 2026-12-25

Vytvořeno skriptem `zpracuj_data.py` ze 22 dní. Jednotkou je **průjezd vozidla zastávkou** (zpoždění hlášené při odjezdu z poslední zastávky), zpoždění v celých minutách, „zpožděný“ = aspoň 3 min.

## Podle typu vozidla

| typ_vozidla | pruchodu | prumer_min | median_min | p90_min | podil_nad_3_min |
|---|---|---|---|---|---|
| tramvaj | 1266872 | 0.9 | 0 | 3 | 10.5% |
| trolejbus | 632213 | 1.06 | 1 | 3 | 12.2% |
| regionální autobus | 2017502 | 1.47 | 1 | 4 | 20.2% |
| autobus MHD | 1551142 | 1.49 | 1 | 4 | 18.9% |
| vlak | 204410 | 1.69 | 0 | 4 | 17.5% |

## Brněnská MHD – průměrné zpoždění podle hodiny (pracovní dny)

Hodiny s méně než 200 průjezdy jsou prázdné.

| hodina | tramvaj | trolejbus | autobus MHD |
|---:|---:|---:|---:|
| 0 |  |  | 1.13 |
| 1 |  |  | 0.81 |
| 2 |  |  | 0.73 |
| 3 |  |  | 0.92 |
| 4 | 0.24 | 0.23 | 1.11 |
| 5 | 0.54 | 0.48 | 1.05 |
| 6 | 0.66 | 0.64 | 0.83 |
| 7 | 1.04 | 1.30 | 1.48 |
| 8 | 1.05 | 1.67 | 1.83 |
| 9 | 0.88 | 0.87 | 1.14 |
| 10 | 0.83 | 0.83 | 1.17 |
| 11 | 0.82 | 0.89 | 1.28 |
| 12 | 0.93 | 0.91 | 1.45 |
| 13 | 0.97 | 1.04 | 1.69 |
| 14 | 1.10 | 1.41 | 2.06 |
| 15 | 1.25 | 1.90 | 3.18 |
| 16 | 1.41 | 2.02 | 3.26 |
| 17 | 1.30 | 1.39 | 2.11 |
| 18 | 1.07 | 1.11 | 1.17 |
| 19 | 0.91 | 0.94 | 1.30 |
| 20 | 0.74 | 0.78 | 0.97 |
| 21 | 0.81 | 1.10 | 1.13 |
| 22 | 0.57 | 0.69 | 0.97 |
| 23 | 0.69 | 0.44 | 1.69 |

## Brněnská MHD – nejvíc zpožděné linky (aspoň 500 průjezdů)

| typ_vozidla | linka | pruchodu | prumer_min | p90_min | podil_nad_3_min |
|---|---|---|---|---|---|
| tramvaj | H4 | 1228 | 2.87 | 13 | 20.5% |
| autobus MHD | E50 | 15946 | 2.76 | 7 | 28.4% |
| autobus MHD | 69 | 49805 | 2.72 | 8 | 31.9% |
| autobus MHD | 67 | 90130 | 2.36 | 6 | 34.0% |
| autobus MHD | 84 | 81216 | 2.34 | 7 | 29.3% |
| autobus MHD | 49 | 67618 | 2.09 | 5 | 30.1% |
| autobus MHD | N95 | 17851 | 1.92 | 4 | 28.9% |
| autobus MHD | 44 | 83600 | 1.91 | 5 | 25.9% |
| autobus MHD | N93 | 27306 | 1.86 | 4 | 27.3% |
| autobus MHD | N98 | 27254 | 1.81 | 4 | 26.5% |
| autobus MHD | 47 | 8807 | 1.8 | 4 | 26.3% |
| autobus MHD | 211 | 3620 | 1.74 | 3 | 13.0% |
| autobus MHD | 77 | 36910 | 1.7 | 4 | 21.5% |
| autobus MHD | 600 | 9132 | 1.7 | 4 | 21.9% |
| autobus MHD | N90 | 23168 | 1.67 | 4 | 23.5% |

## Brněnská MHD – nejpřesnější linky (aspoň 500 průjezdů)

| typ_vozidla | linka | pruchodu | prumer_min | p90_min | podil_nad_3_min |
|---|---|---|---|---|---|
| autobus MHD | 66 | 4482 | 0.35 | 1 | 2.7% |
| trolejbus | 35 | 8708 | 0.35 | 1 | 0.6% |
| autobus MHD | 39 | 624 | 0.36 | 1 | 3.7% |
| autobus MHD | 35 | 683 | 0.38 | 1 | 2.1% |
| autobus MHD | 302 | 1695 | 0.41 | 1 | 3.6% |
| tramvaj | 181 | 2516 | 0.45 | 2 | 5.0% |
| trolejbus | 39 | 18542 | 0.45 | 1 | 3.6% |
| trolejbus | 32 | 22541 | 0.46 | 1 | 2.1% |
| autobus MHD | 54 | 21218 | 0.53 | 2 | 5.0% |
| autobus MHD | 37 | 2028 | 0.57 | 2 | 3.9% |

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
| 2026-12-22 | pracovní den | 1644616 | 297743 | 1616 | 335 | 110 |
| 2026-12-23 | pracovní den | 1568464 | 286827 | 1554 | 331 | 68 |
| 2026-12-24 | neděle a svátek | 598029 | 121714 | 928 | 276 | 40 |
| 2026-12-25 | neděle a svátek | 785047 | 161537 | 951 | 274 | 52 |
