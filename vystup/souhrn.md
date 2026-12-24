# Souhrn zpoždění – 2026-12-04 až 2026-12-22

Vytvořeno skriptem `zpracuj_data.py` ze 19 dní. Jednotkou je **průjezd vozidla zastávkou** (zpoždění hlášené při odjezdu z poslední zastávky), zpoždění v celých minutách, „zpožděný“ = aspoň 3 min.

## Podle typu vozidla

| typ_vozidla | pruchodu | prumer_min | median_min | p90_min | podil_nad_3_min |
|---|---|---|---|---|---|
| tramvaj | 1138028 | 0.95 | 0 | 3 | 11.3% |
| trolejbus | 569000 | 1.12 | 1 | 3 | 13.2% |
| regionální autobus | 1838483 | 1.54 | 1 | 4 | 21.3% |
| autobus MHD | 1375715 | 1.57 | 1 | 4 | 20.2% |
| vlak | 180995 | 1.77 | 0 | 5 | 18.7% |

## Brněnská MHD – průměrné zpoždění podle hodiny (pracovní dny)

Hodiny s méně než 200 průjezdy jsou prázdné.

| hodina | tramvaj | trolejbus | autobus MHD |
|---:|---:|---:|---:|
| 0 |  |  | 1.11 |
| 1 |  |  | 0.81 |
| 2 |  |  | 0.73 |
| 3 |  |  | 0.92 |
| 4 | 0.24 | 0.23 | 1.14 |
| 5 | 0.56 | 0.50 | 1.10 |
| 6 | 0.68 | 0.66 | 0.87 |
| 7 | 1.08 | 1.35 | 1.56 |
| 8 | 1.09 | 1.75 | 1.93 |
| 9 | 0.91 | 0.90 | 1.19 |
| 10 | 0.86 | 0.84 | 1.19 |
| 11 | 0.84 | 0.91 | 1.30 |
| 12 | 0.96 | 0.92 | 1.48 |
| 13 | 1.00 | 1.08 | 1.76 |
| 14 | 1.13 | 1.46 | 2.14 |
| 15 | 1.29 | 1.99 | 3.33 |
| 16 | 1.46 | 2.10 | 3.42 |
| 17 | 1.34 | 1.44 | 2.20 |
| 18 | 1.10 | 1.14 | 1.21 |
| 19 | 0.94 | 0.96 | 1.34 |
| 20 | 0.75 | 0.80 | 0.98 |
| 21 | 0.83 | 1.13 | 1.15 |
| 22 | 0.58 | 0.72 | 1.02 |
| 23 | 0.71 | 0.46 | 1.75 |

## Brněnská MHD – nejvíc zpožděné linky (aspoň 500 průjezdů)

| typ_vozidla | linka | pruchodu | prumer_min | p90_min | podil_nad_3_min |
|---|---|---|---|---|---|
| autobus MHD | 69 | 44484 | 2.97 | 9 | 34.7% |
| autobus MHD | E50 | 14836 | 2.94 | 8 | 30.4% |
| tramvaj | H4 | 1173 | 2.88 | 13 | 20.5% |
| autobus MHD | 84 | 72535 | 2.57 | 7 | 32.6% |
| autobus MHD | 67 | 79589 | 2.56 | 7 | 37.3% |
| autobus MHD | 49 | 60879 | 2.25 | 6 | 32.7% |
| autobus MHD | 44 | 74553 | 2.09 | 6 | 28.6% |
| autobus MHD | N95 | 14709 | 1.93 | 4 | 29.7% |
| autobus MHD | 47 | 8398 | 1.87 | 4 | 27.6% |
| autobus MHD | 77 | 33593 | 1.82 | 4 | 23.3% |
| autobus MHD | N93 | 22425 | 1.76 | 4 | 26.7% |
| autobus MHD | N98 | 22420 | 1.75 | 4 | 26.3% |
| autobus MHD | 211 | 3355 | 1.74 | 3 | 12.8% |
| autobus MHD | 600 | 8113 | 1.74 | 4 | 22.3% |
| autobus MHD | 40 | 29972 | 1.7 | 4 | 23.5% |

## Brněnská MHD – nejpřesnější linky (aspoň 500 průjezdů)

| typ_vozidla | linka | pruchodu | prumer_min | p90_min | podil_nad_3_min |
|---|---|---|---|---|---|
| autobus MHD | 66 | 4482 | 0.35 | 1 | 2.7% |
| autobus MHD | 39 | 624 | 0.36 | 1 | 3.7% |
| trolejbus | 35 | 8153 | 0.36 | 1 | 0.7% |
| autobus MHD | 35 | 683 | 0.38 | 1 | 2.1% |
| autobus MHD | 302 | 1487 | 0.43 | 1 | 3.8% |
| tramvaj | 181 | 2516 | 0.45 | 2 | 5.0% |
| trolejbus | 39 | 16472 | 0.48 | 1 | 4.0% |
| trolejbus | 32 | 20445 | 0.49 | 1 | 2.2% |
| autobus MHD | 54 | 19066 | 0.56 | 2 | 5.5% |
| autobus MHD | 37 | 1963 | 0.59 | 2 | 4.1% |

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
