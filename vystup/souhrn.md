# Souhrn zpoždění – 2026-12-04 až 2026-12-28

Vytvořeno skriptem `zpracuj_data.py` ze 25 dní. Jednotkou je **průjezd vozidla zastávkou** (zpoždění hlášené při odjezdu z poslední zastávky), zpoždění v celých minutách, „zpožděný“ = aspoň 3 min.

## Podle typu vozidla

| typ_vozidla | pruchodu | prumer_min | median_min | p90_min | podil_nad_3_min |
|---|---|---|---|---|---|
| tramvaj | 1410482 | 0.86 | 0 | 2 | 9.8% |
| trolejbus | 703341 | 1 | 0 | 3 | 11.2% |
| autobus MHD | 1735429 | 1.39 | 1 | 4 | 17.3% |
| regionální autobus | 2208715 | 1.41 | 1 | 4 | 19.2% |
| vlak | 229514 | 1.6 | 0 | 4 | 16.5% |

## Brněnská MHD – průměrné zpoždění podle hodiny (pracovní dny)

Hodiny s méně než 200 průjezdy jsou prázdné.

| hodina | tramvaj | trolejbus | autobus MHD |
|---:|---:|---:|---:|
| 0 |  |  | 1.11 |
| 1 |  |  | 0.80 |
| 2 |  |  | 0.73 |
| 3 |  |  | 0.91 |
| 4 | 0.24 | 0.24 | 1.08 |
| 5 | 0.53 | 0.48 | 1.03 |
| 6 | 0.65 | 0.63 | 0.80 |
| 7 | 1.01 | 1.25 | 1.42 |
| 8 | 1.02 | 1.60 | 1.74 |
| 9 | 0.85 | 0.84 | 1.09 |
| 10 | 0.81 | 0.80 | 1.12 |
| 11 | 0.80 | 0.86 | 1.22 |
| 12 | 0.91 | 0.87 | 1.38 |
| 13 | 0.94 | 1.00 | 1.61 |
| 14 | 1.07 | 1.36 | 1.98 |
| 15 | 1.22 | 1.83 | 3.05 |
| 16 | 1.37 | 1.94 | 3.13 |
| 17 | 1.29 | 1.35 | 2.04 |
| 18 | 1.05 | 1.09 | 1.14 |
| 19 | 0.90 | 0.92 | 1.26 |
| 20 | 0.73 | 0.76 | 0.94 |
| 21 | 0.80 | 1.08 | 1.11 |
| 22 | 0.56 | 0.67 | 0.95 |
| 23 | 0.66 | 0.44 | 1.66 |

## Brněnská MHD – nejvíc zpožděné linky (aspoň 500 průjezdů)

| typ_vozidla | linka | pruchodu | prumer_min | p90_min | podil_nad_3_min |
|---|---|---|---|---|---|
| tramvaj | H4 | 1228 | 2.87 | 13 | 20.5% |
| autobus MHD | E50 | 17077 | 2.59 | 7 | 26.5% |
| autobus MHD | 69 | 55829 | 2.49 | 8 | 29.0% |
| autobus MHD | 67 | 102148 | 2.17 | 6 | 31.1% |
| autobus MHD | 84 | 91067 | 2.14 | 6 | 26.6% |
| autobus MHD | 49 | 75184 | 1.97 | 5 | 28.0% |
| autobus MHD | N95 | 20373 | 1.82 | 4 | 26.8% |
| autobus MHD | N93 | 31201 | 1.77 | 4 | 25.1% |
| autobus MHD | 47 | 9213 | 1.75 | 4 | 25.2% |
| autobus MHD | 44 | 93852 | 1.74 | 5 | 23.3% |
| autobus MHD | N98 | 31108 | 1.7 | 4 | 24.1% |
| autobus MHD | 211 | 3881 | 1.7 | 3 | 12.5% |
| autobus MHD | 600 | 10145 | 1.65 | 4 | 20.9% |
| autobus MHD | N90 | 26477 | 1.6 | 4 | 21.6% |
| autobus MHD | 77 | 40517 | 1.59 | 4 | 19.8% |

## Brněnská MHD – nejpřesnější linky (aspoň 500 průjezdů)

| typ_vozidla | linka | pruchodu | prumer_min | p90_min | podil_nad_3_min |
|---|---|---|---|---|---|
| autobus MHD | 66 | 4482 | 0.35 | 1 | 2.7% |
| trolejbus | 35 | 9281 | 0.35 | 1 | 0.6% |
| autobus MHD | 39 | 624 | 0.36 | 1 | 3.7% |
| autobus MHD | 302 | 1915 | 0.37 | 1 | 3.2% |
| autobus MHD | 35 | 683 | 0.38 | 1 | 2.1% |
| trolejbus | 32 | 24874 | 0.43 | 1 | 1.9% |
| trolejbus | 39 | 20871 | 0.44 | 1 | 3.3% |
| tramvaj | 181 | 2516 | 0.45 | 2 | 5.0% |
| autobus MHD | 54 | 23684 | 0.51 | 2 | 4.7% |
| autobus MHD | 32 | 577 | 0.53 | 1 | 3.6% |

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
