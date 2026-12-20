# Souhrn zpoždění – 2026-12-04 až 2026-12-18

Vytvořeno skriptem `zpracuj_data.py` ze 15 dní. Jednotkou je **průjezd vozidla zastávkou** (zpoždění hlášené při odjezdu z poslední zastávky), zpoždění v celých minutách, „zpožděný“ = aspoň 3 min.

## Podle typu vozidla

| typ_vozidla | pruchodu | prumer_min | median_min | p90_min | podil_nad_3_min |
|---|---|---|---|---|---|
| tramvaj | 931843 | 0.99 | 0 | 3 | 12.0% |
| trolejbus | 469670 | 1.18 | 1 | 3 | 14.2% |
| regionální autobus | 1510659 | 1.63 | 1 | 4 | 22.7% |
| autobus MHD | 1119530 | 1.65 | 1 | 4 | 21.2% |
| vlak | 144236 | 1.89 | 0 | 5 | 20.3% |

## Brněnská MHD – průměrné zpoždění podle hodiny (pracovní dny)

Hodiny s méně než 200 průjezdy jsou prázdné.

| hodina | tramvaj | trolejbus | autobus MHD |
|---:|---:|---:|---:|
| 0 |  |  | 1.15 |
| 1 |  |  | 0.86 |
| 2 |  |  | 0.73 |
| 3 |  |  | 0.96 |
| 4 | 0.22 | 0.26 | 1.18 |
| 5 | 0.58 | 0.52 | 1.15 |
| 6 | 0.71 | 0.69 | 0.93 |
| 7 | 1.13 | 1.44 | 1.69 |
| 8 | 1.15 | 1.90 | 2.11 |
| 9 | 0.95 | 0.94 | 1.27 |
| 10 | 0.86 | 0.83 | 1.17 |
| 11 | 0.82 | 0.84 | 1.22 |
| 12 | 0.98 | 0.90 | 1.41 |
| 13 | 1.02 | 1.10 | 1.76 |
| 14 | 1.17 | 1.51 | 2.20 |
| 15 | 1.34 | 2.10 | 3.50 |
| 16 | 1.53 | 2.23 | 3.65 |
| 17 | 1.39 | 1.51 | 2.33 |
| 18 | 1.14 | 1.15 | 1.27 |
| 19 | 0.99 | 0.96 | 1.40 |
| 20 | 0.78 | 0.81 | 1.02 |
| 21 | 0.86 | 1.14 | 1.19 |
| 22 | 0.60 | 0.73 | 1.06 |
| 23 | 0.74 | 0.48 | 1.83 |

## Brněnská MHD – nejvíc zpožděné linky (aspoň 500 průjezdů)

| typ_vozidla | linka | pruchodu | prumer_min | p90_min | podil_nad_3_min |
|---|---|---|---|---|---|
| autobus MHD | E50 | 12618 | 3.32 | 9 | 34.5% |
| autobus MHD | 69 | 35840 | 3.3 | 10 | 38.1% |
| tramvaj | H4 | 914 | 2.86 | 13 | 20.6% |
| autobus MHD | 84 | 58898 | 2.85 | 8 | 35.8% |
| autobus MHD | 67 | 63130 | 2.71 | 7 | 39.1% |
| autobus MHD | 44 | 60421 | 2.34 | 6 | 32.3% |
| autobus MHD | 49 | 50035 | 2.28 | 6 | 33.1% |
| autobus MHD | 47 | 7579 | 1.97 | 5 | 29.4% |
| autobus MHD | N95 | 11492 | 1.95 | 4 | 30.1% |
| autobus MHD | 77 | 27698 | 1.93 | 5 | 25.1% |
| autobus MHD | 600 | 6632 | 1.83 | 4 | 24.0% |
| autobus MHD | 211 | 2828 | 1.81 | 3 | 13.5% |
| autobus MHD | 40 | 24465 | 1.76 | 4 | 24.6% |
| autobus MHD | N93 | 17436 | 1.76 | 4 | 26.7% |
| autobus MHD | N98 | 17465 | 1.76 | 4 | 26.6% |

## Brněnská MHD – nejpřesnější linky (aspoň 500 průjezdů)

| typ_vozidla | linka | pruchodu | prumer_min | p90_min | podil_nad_3_min |
|---|---|---|---|---|---|
| autobus MHD | 39 | 609 | 0.35 | 1 | 3.8% |
| autobus MHD | 66 | 4482 | 0.35 | 1 | 2.7% |
| trolejbus | 35 | 7027 | 0.36 | 1 | 0.7% |
| autobus MHD | 35 | 675 | 0.38 | 1 | 2.1% |
| tramvaj | 181 | 2516 | 0.45 | 2 | 5.0% |
| autobus MHD | 302 | 1183 | 0.45 | 1 | 4.3% |
| trolejbus | 39 | 13265 | 0.47 | 1 | 3.9% |
| autobus MHD | 36 | 876 | 0.49 | 2 | 3.2% |
| trolejbus | 32 | 17050 | 0.51 | 2 | 2.5% |
| autobus MHD | 37 | 1848 | 0.59 | 2 | 4.0% |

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
