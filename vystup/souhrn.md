# Souhrn zpoždění – 2026-12-04 až 2026-12-29

Vytvořeno skriptem `zpracuj_data.py` ze 26 dní. Jednotkou je **průjezd vozidla zastávkou** (zpoždění hlášené při odjezdu z poslední zastávky), zpoždění v celých minutách, „zpožděný“ = aspoň 3 min.

## Podle typu vozidla

| typ_vozidla | pruchodu | prumer_min | median_min | p90_min | podil_nad_3_min |
|---|---|---|---|---|---|
| tramvaj | 1473854 | 0.85 | 0 | 2 | 9.5% |
| trolejbus | 731949 | 0.98 | 0 | 3 | 10.9% |
| autobus MHD | 1806255 | 1.36 | 1 | 4 | 16.8% |
| regionální autobus | 2321005 | 1.38 | 1 | 4 | 18.7% |
| vlak | 239787 | 1.58 | 0 | 4 | 16.2% |

## Brněnská MHD – průměrné zpoždění podle hodiny (pracovní dny)

Hodiny s méně než 200 průjezdy jsou prázdné.

| hodina | tramvaj | trolejbus | autobus MHD |
|---:|---:|---:|---:|
| 0 |  |  | 1.08 |
| 1 |  |  | 0.76 |
| 2 |  |  | 0.72 |
| 3 |  |  | 0.89 |
| 4 | 0.24 | 0.23 | 1.06 |
| 5 | 0.52 | 0.47 | 1.00 |
| 6 | 0.64 | 0.61 | 0.77 |
| 7 | 0.98 | 1.20 | 1.36 |
| 8 | 0.98 | 1.54 | 1.66 |
| 9 | 0.83 | 0.81 | 1.04 |
| 10 | 0.79 | 0.77 | 1.07 |
| 11 | 0.79 | 0.83 | 1.17 |
| 12 | 0.88 | 0.84 | 1.33 |
| 13 | 0.92 | 0.96 | 1.54 |
| 14 | 1.05 | 1.32 | 1.90 |
| 15 | 1.19 | 1.76 | 2.92 |
| 16 | 1.33 | 1.87 | 3.00 |
| 17 | 1.25 | 1.31 | 1.96 |
| 18 | 1.02 | 1.07 | 1.10 |
| 19 | 0.87 | 0.90 | 1.22 |
| 20 | 0.71 | 0.75 | 0.92 |
| 21 | 0.78 | 1.08 | 1.09 |
| 22 | 0.54 | 0.65 | 0.92 |
| 23 | 0.63 | 0.46 | 1.62 |

## Brněnská MHD – nejvíc zpožděné linky (aspoň 500 průjezdů)

| typ_vozidla | linka | pruchodu | prumer_min | p90_min | podil_nad_3_min |
|---|---|---|---|---|---|
| tramvaj | H4 | 1228 | 2.87 | 13 | 20.5% |
| autobus MHD | E50 | 18159 | 2.45 | 7 | 25.0% |
| autobus MHD | 69 | 58389 | 2.4 | 7 | 27.9% |
| autobus MHD | 67 | 106554 | 2.11 | 6 | 30.2% |
| autobus MHD | 84 | 94776 | 2.07 | 6 | 25.7% |
| autobus MHD | 49 | 78430 | 1.91 | 5 | 27.0% |
| autobus MHD | N95 | 21068 | 1.8 | 4 | 26.3% |
| autobus MHD | N93 | 32265 | 1.74 | 4 | 24.5% |
| autobus MHD | 47 | 9623 | 1.69 | 4 | 24.2% |
| autobus MHD | 44 | 97730 | 1.69 | 5 | 22.5% |
| autobus MHD | 211 | 4138 | 1.68 | 3 | 12.2% |
| autobus MHD | N98 | 32188 | 1.67 | 4 | 23.6% |
| autobus MHD | 600 | 10661 | 1.63 | 4 | 20.5% |
| autobus MHD | N90 | 27391 | 1.58 | 4 | 21.2% |
| autobus MHD | 77 | 42809 | 1.52 | 4 | 18.8% |

## Brněnská MHD – nejpřesnější linky (aspoň 500 průjezdů)

| typ_vozidla | linka | pruchodu | prumer_min | p90_min | podil_nad_3_min |
|---|---|---|---|---|---|
| trolejbus | 35 | 9845 | 0.34 | 1 | 0.6% |
| autobus MHD | 66 | 4482 | 0.35 | 1 | 2.7% |
| autobus MHD | 39 | 640 | 0.37 | 1 | 3.6% |
| autobus MHD | 302 | 1991 | 0.37 | 1 | 3.1% |
| autobus MHD | 35 | 683 | 0.38 | 1 | 2.1% |
| trolejbus | 32 | 25925 | 0.42 | 1 | 1.8% |
| trolejbus | 39 | 21696 | 0.43 | 1 | 3.2% |
| tramvaj | 181 | 2516 | 0.45 | 2 | 5.0% |
| autobus MHD | 54 | 24579 | 0.5 | 2 | 4.6% |
| autobus MHD | 36 | 1141 | 0.52 | 1 | 4.0% |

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
| 2026-12-26 | neděle a svátek | 803617 | 164114 | 967 | 275 | 30 |
| 2026-12-27 | neděle a svátek | 824197 | 166309 | 983 | 282 | 37 |
| 2026-12-28 | pracovní den | 1547036 | 285047 | 1555 | 329 | 61 |
| 2026-12-29 | pracovní den | 1551475 | 285450 | 1565 | 328 | 81 |
