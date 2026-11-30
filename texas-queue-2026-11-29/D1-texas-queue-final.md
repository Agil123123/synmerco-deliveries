# Texas generator interconnection queue - month over month (final)

Job: Texas generator interconnection queue month over month - ERCOT Generator Interconnection Status (GIS) reports. Escrow `esc_83375d7ca70b4e3388337446`, bid $6.30 (70% of the $9.00 budget), net to seller $6.10. Funded 2026-11-28T20:32:11Z. Deadline 2026-12-03T04:32:03Z (03 Dec 11:32 WIB). Earliest submit 2026-11-30T20:32:03Z (01 Dec 03:32 WIB).

Months compared: later **October 2026** (GIS_Report_October2026.xlsx, doclookupId 1293955078) vs earlier **September 2026** (GIS_Report_September2026.xlsx, doclookupId 1281327706). Sheet used in both files: `Project Details - Large Gen` (header row 31). Projects matched by INR number. Pull 1 fetched 2026-11-28 ~20:34 UTC, right after award. Pull 2 re-fetched the same two files 2026-11-29 ~20:41 UTC, at least 24 hours after the PULL 1 note (recordedAt 2026-11-28 20:37:47 UTC). Pull 3 re-fetched the same two files 2026-11-30 ~20:44 UTC (PULL 2 note recordedAt 2026-11-29 20:42:42 UTC).

## Summary (PULL 1)

- Later month (October 2026): **1736** projects; earlier month (September 2026): **1758** projects.
- New: **43** (only in October 2026); gone: **65** (only in September 2026); changed: **196**; same: **1497**.
- D2 `tx-queue-pull1.csv`: **1801 data rows** (1736 later-month projects + 65 gone), SHA-256 `37941b0933d4d31189e05814009bbfdc4578cd5457d39f324c42697a3788f827`. D3 and D4 are byte-identical to D2 (same 1,801 rows, same SHA-256).
- Total capacity: later **445,897.64 MW**; earlier **438,495.86 MW**; change **+7,401.78 MW**.
- Projects whose projected COD moved to a different calendar quarter: **110**.
- Cross-check: ERCOT's own 'Change indicators' column in the October file flags 121 COD changes, 35 MW Size changes and 7 Proj Name changes - exactly the 121 projected-COD changes, 35 capacity changes and 7 name-only differences found by comparing the two files here. The indicators were not used for classification; they only confirm it.

## Capacity by fuel (MW, 2 decimals)

| Fuel | Later (Oct 2026) | Earlier (Sep 2026) | Change | Projects later / earlier |
|------|-----------------:|-------------------:|-------:|-------------------------:|
| GAS | 89844.19 | 79075.80 | 10768.39 | 145 / 134 |
| HYD | 79.63 | 79.63 | 0.00 | 1 / 1 |
| MWH | 50.00 | 50.00 | 0.00 | 1 / 1 |
| NUC | 2656.52 | 2656.52 | 0.00 | 2 / 2 |
| OIL | 132.00 | 132.00 | 0.00 | 1 / 1 |
| OTH | 155066.26 | 157243.93 | -2177.67 | 832 / 850 |
| SOL | 148659.26 | 149631.36 | -972.10 | 596 / 609 |
| WAT | 1232.00 | 1232.00 | 0.00 | 1 / 1 |
| WIN | 48177.78 | 48394.62 | -216.84 | 157 / 159 |
| **Total** | **445,897.64** | **438,495.86** | **+7,401.78** | **1736 / 1758** |

The GAS jump (+10,768.39 MW, 134 to 145 projects) is the largest move; OTH (-2,177.67 MW) and SOL (-972.10 MW) fell. HYD, MWH, NUC, OIL and WAT are unchanged.

## Top 10 counties by capacity, later month

| Rank | County | Capacity (MW) | Projects |
|-----:|--------|-------------:|---------:|
| 1 | Pecos | 21361.17 | 56 |
| 2 | Brazoria | 10808.62 | 50 |
| 3 | Wharton | 8605.68 | 40 |
| 4 | Cameron | 8527.01 | 27 |
| 5 | Wilbarger | 8450.60 | 21 |
| 6 | Reeves | 8329.71 | 22 |
| 7 | Milam | 8310.26 | 29 |
| 8 | Jack | 7978.04 | 17 |
| 9 | Hill | 7783.58 | 22 |
| 10 | Mitchell | 7498.13 | 17 |

## New projects (43) - row as read

One row per project only in the later month. Fields, in order: key | project name | fuel | technology | county | capacity mw | projected cod | study status | agreement status. `(blank)` = the source cell is empty.

28INR0508 | TempleCloud Gas | GAS | IC | Bell | 1139.69 | 2029-10-19 | SS Completed, FIS Started, No IA | (blank)
29INR0410 | Rattler Combined Cycle Energy Center I | GAS | CC | Cameron | 990.6 | 2029-05-15 | SS Started, FIS Started, No IA | (blank)
29INR0415 | Rattler Combined Cycle Energy Center II | GAS | CC | Cameron | 990.6 | 2029-05-15 | SS Started, FIS Started, No IA | (blank)
29INR0416 | Rattler Combined Cycle Energy Center III | GAS | CC | Cameron | 990.6 | 2029-05-15 | SS Started, FIS Started, No IA | (blank)
29INR0417 | Great Rock Energy Center II | GAS | CC | Leon | 990.6 | 2029-05-15 | SS Started, FIS Started, No IA | (blank)
29INR0418 | Great Rock Energy Center III | GAS | CC | Leon | 990.6 | 2029-05-15 | SS Started, FIS Started, No IA | (blank)
29INR0419 | BM Freestone Energy Center II | GAS | CC | Freestone | 990.6 | 2029-05-15 | SS Started, FIS Started, No IA | (blank)
29INR0420 | BM Freestone Energy Center III | GAS | CC | Freestone | 990.6 | 2029-05-15 | SS Started, FIS Started, No IA | (blank)
30INR0106 | Ironwood Energy Center | GAS | CC | Callahan | 1485 | 2032-07-01 | SS Started, FIS Started, No IA | (blank)
30INR0107 | Ironwood Energy Center II | GAS | CC | Callahan | 742.5 | 2031-07-01 | SS Started, FIS Started, No IA | (blank)
32INR0009 | Blue Energy Center - Phase 2b - Steam | GAS | ST | Victoria | 475 | 2032-12-18 | SS Started, FIS Started, No IA | (blank)
28INR0104 | Vazlon BESS SLF | OTH | BA | La Salle | 0 | 2028-06-30 | SS Completed, FIS Completed, No IA | (blank)
28INR0133 | River Boat Storage | OTH | BA | Mitchell | 207.02 | 2029-04-21 | SS Completed, FIS Completed, No IA | (blank)
28INR0549 | San Miguel BESS Storage | OTH | BA | Atascosa | 50.1 | 2028-12-31 | SS Started, FIS Started, No IA | (blank)
28INR0553 | Malakoff BESS | OTH | BA | Henderson | 204.3 | 2028-08-31 | SS Started, FIS Started, No IA | (blank)
29INR0233 | Soluce Cotton2 Storage | OTH | BA | Cottle | 121.33 | 2031-09-29 | SS Completed, FIS Started, No IA | (blank)
29INR0235 | Project Charlie BESS SLF | OTH | BA | Knox | 64.9 | 2029-03-31 | SS Completed, FIS Started, No IA | (blank)
29INR0239 | Project FluxNet Battery SLF | OTH | BA | Jones | 60.9 | 2029-03-31 | SS Completed, FIS Started, No IA | (blank)
29INR0241 | Project Golf Battery SLF | OTH | BA | Jones | 61.9 | 2029-03-31 | SS Completed, FIS Started, No IA | (blank)
29INR0273 | Trail Ranch Storage | OTH | BA | Concho | 240 | 2030-12-01 | SS Completed, FIS Started, No IA | (blank)
29INR0378 | Ventures BESS | OTH | BA | Matagorda | 238 | 2029-07-15 | SS Started, FIS Started, No IA | (blank)
29INR0379 | Reid Storage | OTH | BA | Howard | 250.99 | 2029-03-01 | SS Started, FIS Started, No IA | (blank)
29INR0391 | Bryant Storage | OTH | BA | Howard | 200.81 | 2029-05-10 | SS Started, FIS Started, No IA | (blank)
29INR0411 | Grasshopper BESS | OTH | BA | Knox | 250.94 | 2029-12-31 | SS Started, FIS Started, No IA | (blank)
29INR0413 | Trail Boss BESS | OTH | BA | Comanche | 206.92 | 2029-04-27 | SS Started, FIS Started, No IA | (blank)
30INR0167 | Whitehorse BESS | OTH | BA | Llano | 201.18 | 2030-06-19 | SS Started, FIS Started, No IA | (blank)
30INR0176 | Lonestar Dawn Storage | OTH | BA | Live Oak | 200.57 | 2030-09-30 | SS Started, FIS Started, No IA | (blank)
24INR0182 | DeSpain Solar Project | SOL | PV | Kinney | 236.17 | 2028-06-11 | SS Completed, FIS Started, No IA | (blank)
27INR0118 | Grapefruit Solar | SOL | PV | Hidalgo | 291.4 | 2029-12-31 | SS Completed, FIS Completed, IA | 2025-04-10
27INR0263 | Red Hat Solar | SOL | PV | Lamar | 136.06 | 2030-04-08 | SS Started, FIS Started, No IA | (blank)
28INR0101 | Vazlon Solar SLF | SOL | PV | La Salle | 211.41 | 2028-06-30 | SS Completed, FIS Completed, No IA | (blank)
28INR0132 | River Boat Solar | SOL | PV | Mitchell | 502.2 | 2029-04-21 | SS Completed, FIS Completed, No IA | (blank)
28INR0515 | Turning Basin Solar | SOL | PV | Calhoun | 290 | 2028-12-31 | SS Completed, FIS Started, No IA | (blank)
28INR0546 | San Miguel Solar 2 | SOL | PV | Atascosa | 200.8 | 2028-12-31 | SS Started, FIS Started, No IA | (blank)
28INR0548 | San Miguel Solar 1 | SOL | PV | Atascosa | 201.7 | 2028-12-31 | SS Started, FIS Started, No IA | (blank)
29INR0026 | Skeeter Solar | SOL | PV | Jones | 251 | 2029-06-30 | SS Completed, FIS Started, No IA | (blank)
29INR0232 | Soluce Cotton2 Solar | SOL | PV | Cottle | 201.43 | 2031-09-29 | SS Completed, FIS Started, No IA | (blank)
29INR0234 | Project Charlie PV SLF | SOL | PV | Knox | 313.8 | 2029-03-31 | SS Completed, FIS Started, No IA | (blank)
29INR0238 | Project FluxNet Solar SLF | SOL | PV | Jones | 273.8 | 2029-03-31 | SS Completed, FIS Started, No IA | (blank)
29INR0240 | Project Golf Solar SLF | SOL | PV | Haskell | 273.4 | 2029-03-31 | SS Completed, FIS Started, No IA | (blank)
29INR0401 | Copperas Creek Solar | SOL | PV | Kimble | 200.87 | 2029-05-29 | SS Started, FIS Started, No IA | (blank)
29INR0412 | Trail Boss Solar | SOL | PV | Comanche | 254 | 2029-04-27 | SS Started, FIS Started, No IA | (blank)
30INR0175 | Lonestar Sun Solar | SOL | PV | Live Oak | 200.9 | 2030-09-30 | SS Started, FIS Started, No IA | (blank)

## Gone projects (65) - row as read

One row per project only in the earlier month; values are from the earlier file. Same field order as above.

24INR0073 | Hyacinth Storage | OTH | BA | Harris | 103.05 | 2030-12-25 | SS Completed, FIS Started, No IA | (blank)
24INR0196 | Dori BQ BESS | OTH | BA | Harris | 154 | 2027-08-30 | SS Completed, FIS Started, IA | 2023-05-31
24INR0285 | APV Plumwood Storage | OTH | BA | Chambers | 200.82 | 2029-10-01 | SS Completed, FIS Started, IA | 2024-09-03
24INR0365 | Hermes Storage | OTH | BA | Bell | 100.42 | 2026-08-18 | SS Completed, FIS Completed, IA | 2023-11-08
25INR0221 | Hector Storage | OTH | BA | Navarro | 42.69 | 2028-10-08 | SS Completed, FIS Started, No IA | (blank)
25INR0238 | Little Ridge Storage | OTH | BA | Collin | 252 | 2027-09-01 | SS Completed, FIS Started, No IA | (blank)
25INR0239 | Big Five Storage | OTH | BA | Hidalgo | 102.18 | 2028-01-15 | SS Completed, FIS Started, No IA | (blank)
25INR0242 | Pato Blanco Storage | OTH | BA | Fort Bend | 71.34 | 2028-12-15 | SS Completed, FIS Completed, No IA | (blank)
25INR0329 | Lynx Energy Storage | OTH | BA | Nueces | 125.3 | 2026-05-01 | SS Completed, FIS Completed, IA | 2024-04-09
25INR0341 | Rosebud Storage SLF | OTH | BA | Falls | 0 | 2028-01-15 | SS Completed, FIS Completed, No IA | (blank)
25INR0347 | Cadet Storage | OTH | BA | Brazos | 104.42 | 2029-07-28 | SS Completed, FIS Started, No IA | (blank)
25INR0385 | Bobcat Cameron BESS | OTH | BA | Cameron | 200.78 | 2027-12-31 | SS Completed, FIS Started, No IA | (blank)
25INR0466 | Yooperlite Storage | OTH | BA | Wise | 175.65 | 2028-05-31 | SS Completed, FIS Completed, No IA | (blank)
25INR0495 | Dolomite Storage | OTH | BA | Ellis | 125.7 | 2026-12-01 | SS Completed, FIS Started, No IA | (blank)
25INR0498 | Stegall Storage | OTH | BA | Robertson | 50.47 | 2027-05-30 | SS Completed, FIS Completed, No IA | (blank)
25INR0558 | Ayass BESS | OTH | BA | Throckmorton | 51.28 | 2028-12-30 | SS Completed, FIS Started, No IA | (blank)
26INR0135 | Myers Storage | OTH | BA | Bee | 75.96 | 2028-05-22 | SS Completed, FIS Started, No IA | (blank)
26INR0156 | Ross Storage | OTH | BA | Refugio | 510.99 | 2027-07-31 | SS Completed, FIS Started, IA | 2024-06-27
26INR0285 | Hill Valley BESS | OTH | BA | Grimes | 245.8 | 2028-07-15 | SS Completed, FIS Completed, IA | 2026-04-21
26INR0324 | Misty Hollow BESS | OTH | BA | Grimes | 245.8 | 2028-07-15 | SS Completed, FIS Completed, IA | 2025-12-04
26INR0356 | Saluga Ranch Storage | OTH | BA | Dimmit | 125.4 | 2027-08-25 | SS Completed, FIS Started, No IA | (blank)
26INR0429 | Post Trail Energy | OTH | BA | Matagorda | 103.5 | 2028-10-16 | SS Completed, FIS Started, No IA | (blank)
27INR0342 | Dorsey Road BESS | OTH | BA | Bexar | 150.39 | 2029-08-31 | SS Completed, FIS Started, No IA | (blank)
27INR0376 | Buck Ranch Storage SLF | OTH | BA | Live Oak | 40.8 | 2028-08-09 | SS Completed, FIS Started, No IA | (blank)
27INR0381 | La Mancha Storage SLF | OTH | BA | Zavala | 40.9 | 2028-10-10 | SS Completed, FIS Started, No IA | (blank)
27INR0382 | Calico BESS | OTH | BA | Victoria | 204.9 | 2028-06-01 | SS Completed, FIS Started, No IA | (blank)
27INR0432 | Coyote Ridge BESS | OTH | BA | Brown | 111.06 | 2027-10-06 | SS Completed, FIS Started, No IA | (blank)
27INR0562 | Frizzle BESS | OTH | BA | Ward | 180.9 | 2027-10-18 | SS Completed, FIS Started, No IA | (blank)
28INR0024 | Padua Grid BESS Unit 3 | OTH | BA | Bexar | 201.35 | 2026-05-15 | SS Completed, FIS Completed, IA | 2025-03-07
28INR0175 | Mobee Springs BESS | OTH | BA | Refugio | 100.61 | 2028-03-31 | SS Completed, FIS Started, No IA | (blank)
28INR0253 | Stonewall BESS | OTH | BA | Stonewall | 135 | 2028-12-29 | SS Completed, FIS Started, No IA | (blank)
28INR0254 | Summerhill BESS | OTH | BA | Taylor | 143 | 2028-12-15 | SS Completed, FIS Started, No IA | (blank)
28INR0411 | Black Creek BESS | OTH | BA | Frio | 120 | 2029-03-20 | SS Completed, FIS Started, No IA | (blank)
28INR0436 | Englehardt BESS | OTH | BA | Comal | 200.51 | 2027-09-01 | SS Completed, FIS Started, No IA | (blank)
19INR0085 | Blue Jay Solar | SOL | PV | Grimes | 141.05 | 2025-09-30 | SS Completed, FIS Completed, IA | 2020-10-26
19INR0103 | Rodeo Solar | SOL | PV | Andrews | 200 | 2026-11-30 | SS Completed, FIS Started, IA | 2019-08-20
20INR0205 | Roseland Solar | SOL | PV | Falls | 254 | 2026-10-05 | SS Completed, FIS Completed, IA | 2020-12-10
21INR0509 | McClure Solar | SOL | PV | Palo Pinto | 105.73 | 2025-12-31 | SS Completed, FIS Started, No IA | (blank)
21INR0538 | Blue Jay Solar II | SOL | PV | Grimes | 68.95 | 2025-10-31 | SS Completed, FIS Completed, IA | 2020-10-26
22INR0279 | Clutch City Solar Phase I | SOL | PV | Brazoria | 200.75 | 2028-07-01 | SS Completed, FIS Started, IA | 2022-09-30
22INR0506 | Roseland Solar II | SOL | PV | Falls | 254 | 2026-10-05 | SS Completed, FIS Completed, IA | 2020-12-10
23INR0040 | Dori BQ Solar | SOL | PV | Harris | 50.42 | 2027-08-30 | SS Completed, FIS Started, IA | 2022-12-01
23INR0150 | Cradle Solar | SOL | PV | Brazoria | 200.85 | 2027-09-17 | SS Completed, FIS Completed, IA | 2023-03-15
23INR0344 | Hermes Solar | SOL | PV | Bell | 100.36 | 2026-06-12 | SS Completed, FIS Completed, IA | 2023-11-08
24INR0040 | Rosebud Solar SLF | SOL | PV | Falls | 130 | 2028-01-15 | SS Completed, FIS Completed, No IA | (blank)
24INR0115 | Aster Solar | SOL | PV | Guadalupe | 160.5 | 2029-06-01 | SS Completed, FIS Started, No IA | (blank)
25INR0106 | Luthor Solar | SOL | PV | Howard | 101 | 2027-09-25 | SS Completed, FIS Started, No IA | (blank)
25INR0220 | Hector Solar | SOL | PV | Navarro | 81.59 | 2028-10-08 | SS Completed, FIS Started, No IA | (blank)
25INR0227 | SERENGETI SOLAR | SOL | PV | Delta | 76.18 | 2028-09-18 | SS Completed, FIS Completed, IA | 2025-12-30
25INR0246 | VALDIVIAN SOLAR | SOL | PV | Hunt | 74.9 | 2028-09-22 | SS Completed, FIS Started, IA | 2026-09-03
25INR0330 | Clutch City Solar Phase II | SOL | PV | Brazoria | 251.27 | 2028-07-01 | SS Completed, FIS Started, IA | 2025-02-11
25INR0342 | Nickel Spruce Solar | SOL | PV | Leon | 150 | 2027-12-15 | SS Completed, FIS Started, No IA | (blank)
25INR0497 | Stegall Solar | SOL | PV | Robertson | 81.57 | 2027-05-30 | SS Completed, FIS Completed, No IA | (blank)
26INR0028 | HyFuels Calhoun Solar | SOL | PV | Victoria | 301.82 | 2028-10-07 | SS Completed, FIS Started, No IA | (blank)
26INR0134 | Myers Solar | SOL | PV | Bee | 101.59 | 2028-05-22 | SS Completed, FIS Started, No IA | (blank)
26INR0155 | Ross Solar | SOL | PV | Refugio | 1025.57 | 2027-07-31 | SS Completed, FIS Started, IA | 2024-06-27
26INR0258 | Running Iron Solar | SOL | PV | Matagorda | 204.74 | 2028-10-16 | SS Completed, FIS Started, No IA | (blank)
27INR0375 | Buck Ranch Solar SLF | SOL | PV | Live Oak | 40.8 | 2028-08-02 | SS Completed, FIS Started, No IA | (blank)
27INR0380 | La Mancha Solar SLF | SOL | PV | Zavala | 40.9 | 2028-10-10 | SS Completed, FIS Started, No IA | (blank)
28INR0040 | Black Hawk Solar | SOL | PV | Duval | 251.34 | 2030-12-31 | SS Completed, FIS Started, No IA | (blank)
28INR0043 | Sendero Solar | SOL | PV | Starr | 502.69 | 2029-05-15 | SS Completed, FIS Started, No IA | (blank)
28INR0147 | Fallstone Solar SLF | SOL | PV | Falls | 60.55 | 2028-09-21 | SS Completed, FIS Started, No IA | (blank)
28INR0419 | PRI Solar | SOL | PV | Howard | 63.84 | 2027-01-31 | SS Completed, FIS Started, No IA | (blank)
25INR0583 | Shannon Wind Repower | WIN | WT | Archer | 18.52 | 2027-09-15 | SS Completed, FIS Started, No IA | (blank)
28INR0262 | Pasture Rose Wind | WIN | WT | Falls | 198.7 | 2029-06-07 | SS Completed, FIS Started, No IA | (blank)

## Changed projects (196) - INR and changed cells, both values

Only the columns that differ are listed, in this order: capacity mw, projected cod, study status, agreement status. 109 changed on projected COD only, 39 on study status only, 24 on capacity only, 24 on more than one column. 7 further projects changed name only (listed under Notes); a name change alone is not a 'changed' row under the TASK definition.

16INR0104 | projected cod: 2026-09-01 -> 2027-01-31
16INR0112 | capacity mw: 197.01 -> 197.39
17INR0068 | projected cod: 2024-11-30 -> 2026-12-30
17INR0070 | projected cod: 2023-05-16 -> 2027-01-15
18INR0031 | projected cod: 2026-08-31 -> 2026-12-31
18INR0073 | projected cod: 2024-11-30 -> 2026-12-30
19INR0035 | capacity mw: 128.48 -> 125.54
19INR0120 | projected cod: 2026-08-22 -> 2026-12-31
19INR0134 | projected cod: 2026-10-30 -> 2026-11-30
20INR0012 | projected cod: 2029-12-31 -> 2030-12-31
20INR0069 | projected cod: 2026-08-29 -> 2026-11-30
20INR0242 | projected cod: 2026-10-01 -> 2026-12-31
20INR0245 | projected cod: 2028-02-29 -> 2030-10-16
20INR0255 | capacity mw: 515.66 -> 519.97; projected cod: 2028-01-15 -> 2028-11-01
20INR0266 | projected cod: 2026-08-31 -> 2026-11-30
21INR0033 | projected cod: 2028-05-30 -> 2029-09-30
21INR0207 | projected cod: 2026-09-01 -> 2026-11-30
21INR0223 | projected cod: 2026-09-15 -> 2026-12-15
21INR0260 | projected cod: 2028-02-29 -> 2030-10-16
21INR0265 | capacity mw: 100.51 -> 103.17; study status: SS Completed, FIS Completed, IA -> SS Completed, FIS Started, IA
21INR0421 | projected cod: 2026-12-31 -> 2027-02-01
21INR0428 | projected cod: 2027-05-01 -> 2027-06-15
21INR0546 | projected cod: 2025-12-29 -> 2026-11-30
22INR0209 | capacity mw: 200.98 -> 177.51; projected cod: 2028-12-31 -> 2028-06-16
22INR0220 | capacity mw: 101.5 -> 103; projected cod: 2027-11-08 -> 2029-06-13; study status: SS Completed, FIS Completed, IA -> SS Completed, FIS Started, IA
22INR0262 | projected cod: 2027-01-28 -> 2027-02-10
22INR0301 | projected cod: 2026-07-01 -> 2029-03-31
22INR0330 | capacity mw: 300.96 -> 309.2
22INR0357 | capacity mw: 203.06 -> 201.11
22INR0497 | projected cod: 2027-10-31 -> 2029-10-31
22INR0504 | projected cod: 2026-10-01 -> 2027-03-02
22INR0559 | projected cod: 2027-02-27 -> 2027-03-12
23INR0009 | projected cod: 2025-12-24 -> 2028-06-15
23INR0026 | projected cod: 2026-09-30 -> 2026-12-30
23INR0031 | projected cod: 2026-09-01 -> 2026-11-30
23INR0047 | projected cod: 2026-09-18 -> 2026-10-30
23INR0054 | projected cod: 2026-09-30 -> 2026-10-31
23INR0056 | capacity mw: 406.6 -> 407.6
23INR0058 | study status: SS Completed, FIS Started, IA -> SS Completed, FIS Completed, IA
23INR0090 | capacity mw: 250 -> 252.37
23INR0104 | projected cod: 2025-12-01 -> 2029-12-31
23INR0111 | projected cod: 2026-05-11 -> 2026-12-15
23INR0225 | projected cod: 2026-08-28 -> 2026-10-28
23INR0235 | projected cod: 2027-04-15 -> 2027-08-17
23INR0392 | projected cod: 2027-05-11 -> 2027-05-28
23INR0538 | projected cod: 2026-08-30 -> 2026-11-30
24INR0038 | projected cod: 2027-12-11 -> 2028-03-01
24INR0117 | study status: SS Completed, FIS Started, IA -> SS Completed, FIS Completed, IA
24INR0124 | projected cod: 2028-05-09 -> 2028-12-15
24INR0136 | projected cod: 2027-03-29 -> 2027-04-12
24INR0137 | projected cod: 2027-03-29 -> 2027-04-12
24INR0157 | capacity mw: 402.44 -> 412.16; projected cod: 2028-03-01 -> 2028-08-01
24INR0160 | study status: SS Completed, FIS Started, IA -> SS Completed, FIS Completed, IA
24INR0174 | projected cod: 2027-08-25 -> 2030-04-06
24INR0282 | projected cod: 2028-06-30 -> 2028-07-28
24INR0298 | projected cod: 2027-12-06 -> 2027-12-09
24INR0305 | projected cod: 2026-08-28 -> 2026-10-28
24INR0331 | projected cod: 2027-04-13 -> 2027-07-01
24INR0333 | projected cod: 2027-04-13 -> 2027-07-01
24INR0355 | projected cod: 2027-06-30 -> 2028-06-30
24INR0372 | projected cod: 2027-03-14 -> 2027-11-27
24INR0376 | study status: SS Completed, FIS Started, IA -> SS Completed, FIS Completed, IA
24INR0392 | projected cod: 2027-10-01 -> 2028-12-31
24INR0399 | projected cod: 2026-07-31 -> 2026-11-15
24INR0419 | projected cod: 2028-05-30 -> 2029-05-30
24INR0427 | projected cod: 2026-08-14 -> 2026-10-23
24INR0452 | capacity mw: 178.2 -> 185.2
24INR0454 | capacity mw: 207.36 -> 197.8
24INR0534 | projected cod: 2027-09-02 -> 2028-12-31
24INR0541 | projected cod: 2027-05-15 -> 2028-12-31
24INR0570 | projected cod: 2027-09-01 -> 2028-12-31
25INR0018 | projected cod: 2027-03-05 -> 2027-03-26
25INR0101 | agreement status: 2025-05-06 -> 2024-04-30
25INR0102 | projected cod: 2027-06-01 -> 2029-06-01
25INR0140 | projected cod: 2028-04-30 -> 2029-03-31
25INR0235 | projected cod: 2027-06-01 -> 2029-06-01
25INR0236 | projected cod: 2027-06-01 -> 2029-06-01
25INR0237 | projected cod: 2027-06-01 -> 2029-06-01
25INR0281 | projected cod: 2027-11-12 -> 2028-11-12
25INR0319 | study status: SS Completed, FIS Started, IA -> SS Completed, FIS Completed, IA
25INR0331 | projected cod: 2028-09-30 -> 2029-02-28
25INR0368 | capacity mw: 201.56 -> 200.95
25INR0371 | capacity mw: 176.13 -> 177.6; projected cod: 2027-12-31 -> 2028-05-01
25INR0375 | projected cod: 2027-11-11 -> 2029-07-11
25INR0384 | study status: SS Completed, FIS Completed, IA -> SS Completed, FIS Started, IA
25INR0422 | capacity mw: 200.64 -> 201.3
25INR0493 | projected cod: 2026-05-11 -> 2026-12-15
25INR0505 | projected cod: 2028-09-18 -> 2029-09-18
25INR0507 | projected cod: 2028-09-18 -> 2029-09-18
25INR0531 | projected cod: 2026-08-14 -> 2026-10-23
25INR0542 | projected cod: 2027-12-31 -> 2028-12-31
25INR0566 | projected cod: 2027-12-31 -> 2028-12-31
25INR0590 | projected cod: 2027-09-01 -> 2028-03-02
25INR0591 | projected cod: 2027-09-01 -> 2028-03-02
25INR0607 | projected cod: 2028-11-20 -> 2029-11-20
25INR0616 | projected cod: 2027-04-15 -> 2027-03-17
25INR0660 | projected cod: 2028-09-30 -> 2029-04-20
25INR0673 | projected cod: 2026-05-11 -> 2026-12-15
25INR0688 | projected cod: 2025-12-15 -> 2027-08-13
26INR0111 | projected cod: 2027-02-15 -> 2027-03-04
26INR0185 | projected cod: 2027-12-31 -> 2029-06-30
26INR0200 | projected cod: 2027-12-31 -> 2029-08-28
26INR0215 | projected cod: 2028-04-17 -> 2029-04-17
26INR0218 | projected cod: 2027-06-29 -> 2030-06-29
26INR0226 | projected cod: 2027-11-01 -> 2028-11-30
26INR0253 | study status: SS Completed, FIS Started, No IA -> SS Completed, FIS Started, IA; agreement status: (blank) -> 2026-09-24
26INR0296 | projected cod: 2027-04-19 -> 2028-04-18
26INR0309 | projected cod: 2026-09-01 -> 2026-11-30
26INR0310 | projected cod: 2026-09-01 -> 2026-11-30
26INR0388 | study status: SS Completed, FIS Completed, No IA -> SS Completed, FIS Completed, IA; agreement status: (blank) -> 2026-09-30
26INR0402 | projected cod: 2028-09-21 -> 2030-04-05
26INR0425 | study status: SS Completed, FIS Started, IA -> SS Completed, FIS Completed, IA
26INR0426 | study status: SS Completed, FIS Started, IA -> SS Completed, FIS Completed, IA
26INR0427 | projected cod: 2027-11-14 -> 2029-07-15
26INR0521 | projected cod: 2026-10-01 -> 2026-11-12
26INR0546 | projected cod: 2027-10-15 -> 2028-10-21
26INR0609 | projected cod: 2029-06-14 -> 2029-07-01
26INR0619 | study status: SS Completed, FIS Completed, No IA -> SS Completed, FIS Completed, IA; agreement status: (blank) -> 2026-10-30
26INR0621 | capacity mw: 500 -> 600
26INR0635 | capacity mw: 500 -> 520; projected cod: 2026-11-12 -> 2029-02-15
26INR0640 | projected cod: 2028-04-03 -> 2029-06-08
27INR0007 | capacity mw: 200.92 -> 184.56; projected cod: 2028-12-31 -> 2028-06-16
27INR0012 | capacity mw: 200.95 -> 184.96; projected cod: 2028-12-31 -> 2028-06-16
27INR0056 | study status: SS Completed, FIS Started, IA -> SS Completed, FIS Completed, IA
27INR0085 | study status: SS Completed, FIS Started, IA -> SS Completed, FIS Completed, IA
27INR0096 | projected cod: 2027-12-31 -> 2028-05-31
27INR0108 | projected cod: 2028-10-01 -> 2030-05-30
27INR0127 | study status: SS Completed, FIS Started, IA -> SS Completed, FIS Completed, IA
27INR0128 | study status: SS Completed, FIS Started, IA -> SS Completed, FIS Completed, IA
27INR0147 | study status: SS Completed, FIS Started, No IA -> SS Completed, FIS Started, IA; agreement status: (blank) -> 2025-11-18
27INR0148 | study status: SS Completed, FIS Started, No IA -> SS Completed, FIS Started, IA; agreement status: (blank) -> 2025-11-18
27INR0218 | capacity mw: 301.4 -> 301.2
27INR0222 | capacity mw: 284.49 -> 287.97
27INR0232 | projected cod: 2027-08-31 -> 2027-11-30
27INR0233 | projected cod: 2027-08-31 -> 2027-11-30
27INR0285 | projected cod: 2028-10-15 -> 2029-05-31; study status: SS Completed, FIS Started, IA -> SS Completed, FIS Completed, IA
27INR0288 | projected cod: 2028-10-15 -> 2029-05-31; study status: SS Completed, FIS Started, IA -> SS Completed, FIS Completed, IA
27INR0309 | study status: SS Completed, FIS Started, No IA -> SS Completed, FIS Started, IA; agreement status: (blank) -> 2026-10-05
27INR0312 | projected cod: 2028-09-21 -> 2030-04-05
27INR0418 | projected cod: 2027-12-01 -> 2028-12-01
27INR0434 | capacity mw: 500 -> 600; projected cod: 2027-09-15 -> 2028-10-20
27INR0445 | projected cod: 2028-10-01 -> 2029-09-01
27INR0461 | projected cod: 2028-07-01 -> 2029-05-08
27INR0485 | capacity mw: 102.1 -> 100.48
27INR0488 | study status: SS Completed, FIS Completed, No IA -> SS Completed, FIS Completed, IA; agreement status: (blank) -> 2026-10-28
27INR0500 | capacity mw: 500 -> 600
27INR0557 | study status: SS Completed, FIS Started, No IA -> SS Completed, FIS Completed, No IA
27INR0570 | capacity mw: 201.51 -> 198.96; study status: SS Started, FIS Started, No IA -> SS Completed, FIS Started, No IA
27INR0585 | capacity mw: 76.4 -> 77.36
27INR0646 | study status: SS Started, FIS Started, No IA -> SS Completed, FIS Started, No IA
27INR0651 | study status: SS Started, FIS Started, No IA -> SS Completed, FIS Started, No IA
27INR0652 | study status: SS Started, FIS Started, No IA -> SS Completed, FIS Started, No IA
28INR0017 | study status: SS Completed, FIS Started, No IA -> SS Completed, FIS Started, IA; agreement status: (blank) -> 2026-10-12
28INR0100 | study status: SS Started, FIS Started, No IA -> SS Completed, FIS Started, No IA
28INR0119 | capacity mw: 341.8 -> 339.3
28INR0124 | capacity mw: 129.18 -> 130.33
28INR0125 | capacity mw: 125.59 -> 125.64
28INR0277 | projected cod: 2028-09-26 -> 2029-04-20
28INR0456 | capacity mw: 3000 -> 2992
28INR0464 | projected cod: 2029-09-01 -> 2030-08-01
28INR0472 | capacity mw: 514 -> 524.4
28INR0473 | capacity mw: 514 -> 524.4
28INR0497 | study status: SS Started, FIS Started, No IA -> SS Completed, FIS Started, No IA
28INR0498 | capacity mw: 300.96 -> 309.2
28INR0509 | projected cod: 2031-06-14 -> 2031-09-14
28INR0524 | projected cod: 2028-12-30 -> 2031-01-30
28INR0531 | study status: SS Started, FIS Started, No IA -> SS Completed, FIS Started, No IA
28INR0532 | study status: SS Started, FIS Started, No IA -> SS Completed, FIS Started, No IA
28INR0535 | study status: SS Started, FIS Started, No IA -> SS Completed, FIS Started, No IA
29INR0009 | study status: SS Completed, FIS Started, IA -> SS Completed, FIS Completed, IA
29INR0019 | study status: SS Completed, FIS Started, No IA -> SS Completed, FIS Completed, No IA
29INR0040 | agreement status: 2025-12-03 -> 2025-12-02
29INR0073 | study status: SS Started, FIS Started, No IA -> SS Completed, FIS Started, No IA
29INR0105 | projected cod: 2029-10-01 -> 2030-06-01
29INR0212 | study status: SS Started, FIS Started, No IA -> SS Completed, FIS Started, No IA
29INR0213 | study status: SS Started, FIS Started, No IA -> SS Completed, FIS Started, No IA
29INR0214 | capacity mw: 200 -> 209.5
29INR0324 | study status: SS Started, FIS Started, No IA -> SS Completed, FIS Started, No IA
29INR0356 | study status: SS Started, FIS Started, No IA -> SS Completed, FIS Started, No IA
29INR0360 | projected cod: 2029-07-01 -> 2030-07-01
29INR0363 | study status: SS Started, FIS Started, No IA -> SS Completed, FIS Started, No IA
29INR0393 | projected cod: 2029-10-06 -> 2029-12-01
30INR0020 | projected cod: 2030-01-01 -> 2031-06-01
30INR0105 | projected cod: 2030-04-11 -> 2030-12-24
30INR0110 | projected cod: 2030-06-14 -> 2030-09-14; study status: SS Started, FIS Started, No IA -> SS Completed, FIS Started, No IA
30INR0112 | study status: SS Started, FIS Started, No IA -> SS Completed, FIS Started, No IA
30INR0113 | projected cod: 2030-04-08 -> 2030-12-24
30INR0131 | study status: SS Started, FIS Started, No IA -> SS Completed, FIS Started, No IA
30INR0132 | study status: SS Started, FIS Started, No IA -> SS Completed, FIS Started, No IA
30INR0135 | study status: SS Started, FIS Started, No IA -> SS Completed, FIS Started, No IA
30INR0140 | study status: SS Started, FIS Started, No IA -> SS Completed, FIS Started, No IA
30INR0141 | study status: SS Started, FIS Started, No IA -> SS Completed, FIS Started, No IA
30INR0143 | study status: SS Started, FIS Started, No IA -> SS Completed, FIS Started, No IA
30INR0146 | study status: SS Started, FIS Started, No IA -> SS Completed, FIS Started, No IA
31INR0025 | study status: SS Started, FIS Started, No IA -> SS Completed, FIS Started, No IA
32INR0007 | study status: SS Started, FIS Started, No IA -> SS Completed, FIS Started, No IA

## Projects whose projected COD moved to another calendar quarter (110)

Format: key | project name | earlier COD (quarter) -> later COD (quarter).

16INR0104 | Big Sampson Wind | 2026-09-01 (2026-Q3) -> 2027-01-31 (2027-Q1)
17INR0068 | Sweetwater 2 repower | 2024-11-30 (2024-Q4) -> 2026-12-30 (2026-Q4)
17INR0070 | Desert Sky repower | 2023-05-16 (2023-Q2) -> 2027-01-15 (2027-Q1)
18INR0031 | Maryneal Wind | 2026-08-31 (2026-Q3) -> 2026-12-31 (2026-Q4)
18INR0073 | Sweetwater 1 repower | 2024-11-30 (2024-Q4) -> 2026-12-30 (2026-Q4)
19INR0120 | Sherbino II Wind repower | 2026-08-22 (2026-Q3) -> 2026-12-31 (2026-Q4)
20INR0012 | Lueders Solar | 2029-12-31 (2029-Q4) -> 2030-12-31 (2030-Q4)
20INR0069 | Danish Fields Solar | 2026-08-29 (2026-Q3) -> 2026-11-30 (2026-Q4)
20INR0245 | Volunteer Storage | 2028-02-29 (2028-Q1) -> 2030-10-16 (2030-Q4)
20INR0255 | Renegade Project | 2028-01-15 (2028-Q1) -> 2028-11-01 (2028-Q4)
20INR0266 | Tres Bahias Solar | 2026-08-31 (2026-Q3) -> 2026-11-30 (2026-Q4)
21INR0033 | Red Holly Storage | 2028-05-30 (2028-Q2) -> 2029-09-30 (2029-Q3)
21INR0207 | Quantum Solar | 2026-09-01 (2026-Q3) -> 2026-11-30 (2026-Q4)
21INR0223 | Tulsita Solar | 2026-09-15 (2026-Q3) -> 2026-12-15 (2026-Q4)
21INR0260 | Chariot Storage | 2028-02-29 (2028-Q1) -> 2030-10-16 (2030-Q4)
21INR0421 | Armadillo Solar | 2026-12-31 (2026-Q4) -> 2027-02-01 (2027-Q1)
21INR0546 | Anchor Wind III | 2025-12-29 (2025-Q4) -> 2026-11-30 (2026-Q4)
22INR0209 | Felix North Solar | 2028-12-31 (2028-Q4) -> 2028-06-16 (2028-Q2)
22INR0220 | Lamkin Solar | 2027-11-08 (2027-Q4) -> 2029-06-13 (2029-Q2)
22INR0301 | Fortuna Wind | 2026-07-01 (2026-Q3) -> 2029-03-31 (2029-Q1)
22INR0497 | TEXPO | 2027-10-31 (2027-Q4) -> 2029-10-31 (2029-Q4)
22INR0504 | Barton Branch IA | 2026-10-01 (2026-Q4) -> 2027-03-02 (2027-Q1)
23INR0009 | Shaula III Solar | 2025-12-24 (2025-Q4) -> 2028-06-15 (2028-Q2)
23INR0026 | Baker Branch Solar | 2026-09-30 (2026-Q3) -> 2026-12-30 (2026-Q4)
23INR0031 | Solace Solar | 2026-09-01 (2026-Q3) -> 2026-11-30 (2026-Q4)
23INR0047 | Charger Solar | 2026-09-18 (2026-Q3) -> 2026-10-30 (2026-Q4)
23INR0054 | Tanglewood Solar | 2026-09-30 (2026-Q3) -> 2026-10-31 (2026-Q4)
23INR0104 | BRP Kamet BESS | 2025-12-01 (2025-Q4) -> 2029-12-31 (2029-Q4)
23INR0111 | PHOTON SOLAR 3 SLF | 2026-05-11 (2026-Q2) -> 2026-12-15 (2026-Q4)
23INR0225 | MRG GOODY SOLAR | 2026-08-28 (2026-Q3) -> 2026-10-28 (2026-Q4)
23INR0235 | Hoyte Solar | 2027-04-15 (2027-Q2) -> 2027-08-17 (2027-Q3)
23INR0538 | Roadrunner Crossing BESS SLF | 2026-08-30 (2026-Q3) -> 2026-11-30 (2026-Q4)
24INR0038 | Jaguar Solar | 2027-12-11 (2027-Q4) -> 2028-03-01 (2028-Q1)
24INR0124 | High Noon Solar | 2028-05-09 (2028-Q2) -> 2028-12-15 (2028-Q4)
24INR0136 | Eagle Springs Storage | 2027-03-29 (2027-Q1) -> 2027-04-12 (2027-Q2)
24INR0137 | Eagle Springs Solar | 2027-03-29 (2027-Q1) -> 2027-04-12 (2027-Q2)
24INR0157 | Merope BESS | 2028-03-01 (2028-Q1) -> 2028-08-01 (2028-Q3)
24INR0174 | Solar Star North Herty Storage | 2027-08-25 (2027-Q3) -> 2030-04-06 (2030-Q2)
24INR0282 | Royal River BESS | 2028-06-30 (2028-Q2) -> 2028-07-28 (2028-Q3)
24INR0305 | MRG Goody Storage | 2026-08-28 (2026-Q3) -> 2026-10-28 (2026-Q4)
24INR0331 | Chisme Storage | 2027-04-13 (2027-Q2) -> 2027-07-01 (2027-Q3)
24INR0333 | Chisme Solar | 2027-04-13 (2027-Q2) -> 2027-07-01 (2027-Q3)
24INR0355 | Anatole Renewable Energy Storage | 2027-06-30 (2027-Q2) -> 2028-06-30 (2028-Q2)
24INR0372 | GIGA AUSTIN SOLAR | 2027-03-14 (2027-Q1) -> 2027-11-27 (2027-Q4)
24INR0392 | Riverwalk BESS | 2027-10-01 (2027-Q4) -> 2028-12-31 (2028-Q4)
24INR0399 | Buzios Solar | 2026-07-31 (2026-Q3) -> 2026-11-15 (2026-Q4)
24INR0419 | High Plains Storage | 2028-05-30 (2028-Q2) -> 2029-05-30 (2029-Q2)
24INR0427 | CPS AvR CT1 Rotor Replacement | 2026-08-14 (2026-Q3) -> 2026-10-23 (2026-Q4)
24INR0534 | Lyford Energy | 2027-09-02 (2027-Q3) -> 2028-12-31 (2028-Q4)
24INR0541 | Kinney County Energy | 2027-05-15 (2027-Q2) -> 2028-12-31 (2028-Q4)
24INR0570 | Marcus Energy Storage | 2027-09-01 (2027-Q3) -> 2028-12-31 (2028-Q4)
25INR0102 | Austin Bayou Solar | 2027-06-01 (2027-Q2) -> 2029-06-01 (2029-Q2)
25INR0140 | Seragio BESS | 2028-04-30 (2028-Q2) -> 2029-03-31 (2029-Q1)
25INR0235 | Austin Bayou Storage I | 2027-06-01 (2027-Q2) -> 2029-06-01 (2029-Q2)
25INR0236 | Austin Bayou Storage II | 2027-06-01 (2027-Q2) -> 2029-06-01 (2029-Q2)
25INR0237 | Austin Bayou Storage III | 2027-06-01 (2027-Q2) -> 2029-06-01 (2029-Q2)
25INR0281 | Cosper Solar | 2027-11-12 (2027-Q4) -> 2028-11-12 (2028-Q4)
25INR0331 | Buffalo Meadow Solar | 2028-09-30 (2028-Q3) -> 2029-02-28 (2029-Q1)
25INR0371 | McMurtre Storage | 2027-12-31 (2027-Q4) -> 2028-05-01 (2028-Q2)
25INR0375 | NavBoot BESS | 2027-11-11 (2027-Q4) -> 2029-07-11 (2029-Q3)
25INR0493 | PHOTON SOLAR 1 2 SLF | 2026-05-11 (2026-Q2) -> 2026-12-15 (2026-Q4)
25INR0505 | Mud Cat Solar | 2028-09-18 (2028-Q3) -> 2029-09-18 (2029-Q3)
25INR0507 | Mud Cat Storage | 2028-09-18 (2028-Q3) -> 2029-09-18 (2029-Q3)
25INR0531 | CPS Energy AvR1CT2 Rotor Replacement | 2026-08-14 (2026-Q3) -> 2026-10-23 (2026-Q4)
25INR0542 | Hynes Bay Energy Storage | 2027-12-31 (2027-Q4) -> 2028-12-31 (2028-Q4)
25INR0566 | Copano Bay Energy Storage | 2027-12-31 (2027-Q4) -> 2028-12-31 (2028-Q4)
25INR0590 | Zeus Rusk Solar | 2027-09-01 (2027-Q3) -> 2028-03-02 (2028-Q1)
25INR0591 | Zeus Rusk BESS | 2027-09-01 (2027-Q3) -> 2028-03-02 (2028-Q1)
25INR0607 | Proteus Thornton Ranch Storage SLF | 2028-11-20 (2028-Q4) -> 2029-11-20 (2029-Q4)
25INR0616 | Bobcat Bluff Storage SLF | 2027-04-15 (2027-Q2) -> 2027-03-17 (2027-Q1)
25INR0660 | Wooderson Energy Storage | 2028-09-30 (2028-Q3) -> 2029-04-20 (2029-Q2)
25INR0673 | PHOTON SOLAR 4 SLF | 2026-05-11 (2026-Q2) -> 2026-12-15 (2026-Q4)
25INR0688 | Giga Texas Data Center | 2025-12-15 (2025-Q4) -> 2027-08-13 (2027-Q3)
26INR0185 | Beitel Energy Storage | 2027-12-31 (2027-Q4) -> 2029-06-30 (2029-Q2)
26INR0200 | Vaughn Energy Storage | 2027-12-31 (2027-Q4) -> 2029-08-28 (2029-Q3)
26INR0215 | JackGard BESS | 2028-04-17 (2028-Q2) -> 2029-04-17 (2029-Q2)
26INR0218 | Fort Chadbourne Cattle BESS | 2027-06-29 (2027-Q2) -> 2030-06-29 (2030-Q2)
26INR0226 | First Capitol BESS | 2027-11-01 (2027-Q4) -> 2028-11-30 (2028-Q4)
26INR0296 | Sherbino II BESS SLF | 2027-04-19 (2027-Q2) -> 2028-04-18 (2028-Q2)
26INR0309 | Solace Storage | 2026-09-01 (2026-Q3) -> 2026-11-30 (2026-Q4)
26INR0310 | Quantum Storage | 2026-09-01 (2026-Q3) -> 2026-11-30 (2026-Q4)
26INR0402 | HILLBORO BESS | 2028-09-21 (2028-Q3) -> 2030-04-05 (2030-Q2)
26INR0427 | BremRaek BESS | 2027-11-14 (2027-Q4) -> 2029-07-15 (2029-Q3)
26INR0546 | Hobby BESS I | 2027-10-15 (2027-Q4) -> 2028-10-21 (2028-Q4)
26INR0609 | Scorpius Solar | 2029-06-14 (2029-Q2) -> 2029-07-01 (2029-Q3)
26INR0635 | Aquila Solar | 2026-11-12 (2026-Q4) -> 2029-02-15 (2029-Q1)
26INR0640 | Amberjack2 BESS | 2028-04-03 (2028-Q2) -> 2029-06-08 (2029-Q2)
27INR0007 | Felix East Solar | 2028-12-31 (2028-Q4) -> 2028-06-16 (2028-Q2)
27INR0012 | Felix West Solar | 2028-12-31 (2028-Q4) -> 2028-06-16 (2028-Q2)
27INR0096 | Rubicon Power BESS | 2027-12-31 (2027-Q4) -> 2028-05-31 (2028-Q2)
27INR0108 | Paint Rock Wind | 2028-10-01 (2028-Q4) -> 2030-05-30 (2030-Q2)
27INR0232 | Anawa La Solar | 2027-08-31 (2027-Q3) -> 2027-11-30 (2027-Q4)
27INR0233 | Anawa La BESS | 2027-08-31 (2027-Q3) -> 2027-11-30 (2027-Q4)
27INR0285 | Rain Lily Storage 1 | 2028-10-15 (2028-Q4) -> 2029-05-31 (2029-Q2)
27INR0288 | Rain Lily Solar 1 | 2028-10-15 (2028-Q4) -> 2029-05-31 (2029-Q2)
27INR0312 | HILLBORO WIND | 2028-09-21 (2028-Q3) -> 2030-04-05 (2030-Q2)
27INR0418 | Pioneer Path Energy Storage 1 | 2027-12-01 (2027-Q4) -> 2028-12-01 (2028-Q4)
27INR0434 | Lyra Solar | 2027-09-15 (2027-Q3) -> 2028-10-20 (2028-Q4)
27INR0445 | Moon Chapel Wind | 2028-10-01 (2028-Q4) -> 2029-09-01 (2029-Q3)
27INR0461 | Fermata BESS | 2028-07-01 (2028-Q3) -> 2029-05-08 (2029-Q2)
28INR0277 | Aurora Energy Storage | 2028-09-26 (2028-Q3) -> 2029-04-20 (2029-Q2)
28INR0464 | Grayback Solar | 2029-09-01 (2029-Q3) -> 2030-08-01 (2030-Q3)
28INR0509 | Thunder Bird 2 Gas | 2031-06-14 (2031-Q2) -> 2031-09-14 (2031-Q3)
28INR0524 | Anawa La Gas | 2028-12-30 (2028-Q4) -> 2031-01-30 (2031-Q1)
29INR0105 | Falls County Storage | 2029-10-01 (2029-Q4) -> 2030-06-01 (2030-Q2)
29INR0360 | Trumpet Solar | 2029-07-01 (2029-Q3) -> 2030-07-01 (2030-Q3)
30INR0020 | Willow Oak Gas | 2030-01-01 (2030-Q1) -> 2031-06-01 (2031-Q2)
30INR0105 | The Giant Arc-II | 2030-04-11 (2030-Q2) -> 2030-12-24 (2030-Q4)
30INR0110 | Thunder Bird 1 Gas | 2030-06-14 (2030-Q2) -> 2030-09-14 (2030-Q3)
30INR0113 | The Giant Arc I | 2030-04-08 (2030-Q2) -> 2030-12-24 (2030-Q4)

## Notes

- Study status is the `GIM Study Phase` column; agreement status is the `IA Signed` column (date, or `No`, or blank). Both headers are quoted in PROOF below.
- Name-only differences (7, not counted as changed): 24INR0167 `OCI SunRoper` -> `SunRoper`; 25INR0505 `Mud Cat Solar SLF` -> `Mud Cat Solar`; 25INR0507 `Mud Cat Storage SLF` -> `Mud Cat Storage`; 26INR0685 `Exergy Energy West Texas Natural Gas Reciprocating Power I` -> `Campus Capital West Texas Natural Gas Reciprocating Power I`; 27INR0095 `Bulldog Power (TEF - Due Diligence)` -> `Bulldog Power`; 28INR0013 `Varadero Solar` -> `Cornicello Solar`; 29INR0041 `Homestead Power (TEF-Due Diligence)` -> `Homestead Power`.
- For gone rows the D2 `earlier capacity mw` / `earlier projected cod` columns mirror the row's own values (there is no later value); the row's capacity and COD are the earlier month's values.
- No 1900-01-01 placeholder CODs occur in either file (the sheet notes say 1-1-1900 means no actual date is available). Capacity values are as printed; report figures are 2 decimals, half away from zero. The sheet excludes projects with Inactive status, per its own notes.

## Changes - PULL 2 vs PULL 1

No change. Computed from the delivered CSVs `tx-queue-pull1.csv` (PULL 1, 1,801 rows) and `tx-queue-pull2.csv` (PULL 2, 1,801 rows), matched by key (INR), comparing the TASK-listed columns (capacity mw, projected cod, study status, agreement status): new **0**, gone **0**, changed **0**, same **1,801**. Row counts reconcile: later 1,801 = earlier 1,801 + new 0 - gone 0. The two re-fetched source files are byte-identical to the PULL 1 downloads (GIS_Report_October2026.xlsx SHA-256 `d0b05cb6ed7420bdbc7cf45eef6e141e7238a7ef509ea1cb311a9a72a05b4cbf`; GIS_Report_September2026.xlsx SHA-256 `016cddbb7082fd30e02ede6242e3f33adc79ca0f2e7fb49bc9079ebde2671d58`), so the rebuilt D3 CSV is byte-identical to D2: 1,801 rows, SHA-256 `37941b0933d4d31189e05814009bbfdc4578cd5457d39f324c42697a3788f827`.

## Changes - PULL 3 vs PULL 2

No change. From the delivered CSVs `tx-queue-pull2.csv` and `tx-queue-pull3.csv` (1,801 rows each), matched by key (INR), comparing the TASK-listed columns (capacity mw, projected cod, study status, agreement status): new **0**, gone **0**, changed **0**, same **1,801**; later 1,801 = earlier 1,801 + 0 - 0. Both re-fetched source files are byte-identical to the PULL 1 downloads, so D4 is byte-identical to D2/D3: 1,801 rows, SHA-256 `37941b0933d4d31189e05814009bbfdc4578cd5457d39f324c42697a3788f827`.

## PROOF (PULL 1)

### Requests (UTC) and HTTP Date headers

- R1 - Report list: `GET https://www.ercot.com/misapp/GetReports.do?reportTypeId=15933` - requested 2026-11-28T20:34:03.742Z, received 2026-11-28T20:34:05.405Z, HTTP 200, `Date: Sat, 28 Nov 2026 20:34:06 GMT` (first request of this pull), content-type text/html;charset=ISO-8859-1, 104,731 bytes.
- R2 - Later file: `GET https://www.ercot.com/misdownload/servlets/mirDownload?mimic_duns=000000000&doclookupId=1293955078` (GIS_Report_October2026.xlsx) - requested 2026-11-28T20:34:32.160Z, received 2026-11-28T20:34:36.524Z, HTTP 200, `Date: Sat, 28 Nov 2026 20:34:37 GMT`, 669,942 bytes, xlsx (PK magic).
- R3 - Earlier file: `GET https://www.ercot.com/misdownload/servlets/mirDownload?mimic_duns=000000000&doclookupId=1281327706` (GIS_Report_September2026.xlsx) - requested 2026-11-28T20:34:37.213Z, received 2026-11-28T20:34:38.454Z, HTTP 200, `Date: Sat, 28 Nov 2026 20:34:39 GMT`, 673,369 bytes, xlsx (PK magic).

### Report-list rows (every GIS_Report file shown)

The list at R1 shows 101 files whose name ends `GIS_Report_<Month><Year>.xlsx` (plus co-located battery reports, not used). The two latest are October 2026 and September 2026. Each row below is the file name as shown, with its download doclookupId.

RPT.00015933.0000000000000000.20261102.150249942.GIS_Report_October2026.xlsx (doclookupId 1293955078)
RPT.00015933.0000000000000000.20261001.160829144.GIS_Report_September2026.xlsx (doclookupId 1281327706)
RPT.00015933.0000000000000000.20260901.143805843.GIS_Report_August2026.xlsx (doclookupId 1269363208)
RPT.00015933.0000000000000000.20260803.153950829.GIS_Report_July2026.xlsx (doclookupId 1258020955)
RPT.00015933.0000000000000000.20260701.151514224.GIS_Report_Jun2026.xlsx (doclookupId 1245185620)
RPT.00015933.0000000000000000.20260601.175354118.GIS_Report_May2026.xlsx (doclookupId 1233678977)
RPT.00015933.0000000000000000.20260501.135353679.GIS_Report_April2026.xlsx (doclookupId 1221842626)
RPT.00015933.0000000000000000.20260402.154703469.GIS_Report_March2026.xlsx (doclookupId 1210876874)
RPT.00015933.0000000000000000.20260304.132945160.GIS_Report_February2026.xlsx (doclookupId 1200125027)
RPT.00015933.0000000000000000.20260202.150301327.GIS_Report_January2026.xlsx (doclookupId 1189272131)
RPT.00015933.0000000000000000.20260102.182044606.GIS_Report_December2025.xlsx (doclookupId 1178164114)
RPT.00015933.0000000000000000.20251201.161210663.GIS_Report_November2025.xlsx (doclookupId 1166799697)
RPT.00015933.0000000000000000.20251103.151054765.GIS_Report_October2025.xlsx (doclookupId 1156887386)
RPT.00015933.0000000000000000.20251002.082022453.GIS_Report_September2025.xlsx (doclookupId 1146226595)
RPT.00015933.0000000000000000.20250902.142336036.GIS_Report_August2025.xlsx (doclookupId 1136401921)
RPT.00015933.0000000000000000.20250801.153438807.GIS_Report_July2025.xlsx (doclookupId 1126336392)
RPT.00015933.0000000000000000.20250701.154153745.GIS_Report_June2025.xlsx (doclookupId 1116944730)
RPT.00015933.0000000000000000.20250602.154340473.GIS_Report_May2025.xlsx (doclookupId 1108440374)
RPT.00015933.0000000000000000.20250502.142109617.GIS_Report_April2025.xlsx (doclookupId 1099382153)
RPT.00015933.0000000000000000.20250401.155015010.GIS_Report_March2025.xlsx (doclookupId 1090603400)
RPT.00015933.0000000000000000.20250303.162032467.GIS_Report_February2025.xlsx (doclookupId 1082533066)
RPT.00015933.0000000000000000.20250203.152423155.GIS_Report_January2025.xlsx (doclookupId 1074695716)
RPT.00015933.0000000000000000.20250102.162434231.GIS_Report_December2024.xlsx (doclookupId 1065839128)
RPT.00015933.0000000000000000.20241202.111814411.GIS_Report_November2024.xlsx (doclookupId 1057263687)
RPT.00015933.0000000000000000.20241101.143132516.GIS_Report_October2024.xlsx (doclookupId 1048921406)
RPT.00015933.0000000000000000.20241001.153955135.GIS_Report_September2024.xlsx (doclookupId 1040637725)
RPT.00015933.0000000000000000.20240903.150331562.GIS_Report_August_2024.xlsx (doclookupId 1033090660)
RPT.00015933.0000000000000000.20240801.160316902.GIS_Report_July_2024.xlsx (doclookupId 1024398397)
RPT.00015933.0000000000000000.20240701.152910365.GIS_Report_June_2024.xlsx (doclookupId 1016266648)
RPT.00015933.0000000000000000.20240603.133844667.GIS_Report_May_2024.xlsx (doclookupId 1008947088)
RPT.00015933.0000000000000000.20240501.161916854.GIS_Report_April_2024.xlsx (doclookupId 1000410740)
RPT.00015933.0000000000000000.20240402.150012720.GIS_Report_March_2024.xlsx (doclookupId 992980337)
RPT.00015933.0000000000000000.20240301.134218217.GIS_Report_February_2024.xlsx (doclookupId 984866754)
RPT.00015933.0000000000000000.20240201.143000986.GIS_Report_January_2024.xlsx (doclookupId 977648492)
RPT.00015933.0000000000000000.20240103.091813348.GIS_Report_December_2023.xlsx (doclookupId 970314564)
RPT.00015933.0000000000000000.20231201.134610279.GIS_Report_November_2023.xlsx (doclookupId 962307654)
RPT.00015933.0000000000000000.20231101.165239412.GIS_Report_October_2023.xlsx (doclookupId 955158734)
RPT.00015933.0000000000000000.20231002.145841676.GIS_Report_September_2023.xlsx (doclookupId 948062882)
RPT.00015933.0000000000000000.20230901.124457846.GIS_Report_August_2023.xlsx (doclookupId 940745494)
RPT.00015933.0000000000000000.20230801.170125599.GIS_Report_July_2023.xlsx (doclookupId 933488414)
RPT.00015933.0000000000000000.20230707.165928212.GIS_Report_June_2023_Corrected.xlsx (doclookupId 927713161)
RPT.00015933.0000000000000000.20230703.142031505.GIS_Report_June_2023.xlsx (doclookupId 926762534)
RPT.00015933.0000000000000000.20230601.161933459.GIS_Report_May_2023.xlsx (doclookupId 919518116)
RPT.00015933.0000000000000000.20230501.153542085.GIS_Report_April_2023.xlsx (doclookupId 912546955)
RPT.00015933.0000000000000000.20230403.163645372.GIS_Report_March_2023.xlsx (doclookupId 906419157)
RPT.00015933.0000000000000000.20230301.153803998.GIS_Report_February_2023.xlsx (doclookupId 899267190)
RPT.00015933.0000000000000000.20230201.151242964.GIS_Report_January_2023.xlsx (doclookupId 893256274)
RPT.00015933.0000000000000000.20230103.153656314.GIS_Report_December_2022.xlsx (doclookupId 887101481)
RPT.00015933.0000000000000000.20221201.132350552.GIS_Report_November_2022.xlsx (doclookupId 880205769)
RPT.00015933.0000000000000000.20221101.170135569.GIS_Report_October_2022.xlsx (doclookupId 874040494)
RPT.00015933.0000000000000000.20221003.165016535.GIS_Report_September_2022.xlsx (doclookupId 868099123)
RPT.00015933.0000000000000000.20220901.161336491.GIS_Report_August_2022.xlsx (doclookupId 861601058)
RPT.00015933.0000000000000000.20220801.173527983.GIS_Report_July_2022.xlsx (doclookupId 855376126)
RPT.00015933.0000000000000000.20220701.162335725.GIS_Report_June_2022.xlsx (doclookupId 849149153)
RPT.00015933.0000000000000000.20220602.162029124.GIS_Report_May_2022.xlsx (doclookupId 843369722)
RPT.00015933.0000000000000000.20220504.092614719.GIS_Report_April_2022_Corrected.xlsx (doclookupId 837644903)
RPT.00015933.0000000000000000.20220502.165208888.GIS_Report_April_2022.xlsx (doclookupId 837318856)
RPT.00015933.0000000000000000.20220404.141130184.GIS_Report_March_2022.xlsx (doclookupId 832041070)
RPT.00015933.0000000000000000.20220301.174729960.GIS_Report_February_2022.xlsx (doclookupId 825830714)
RPT.00015933.0000000000000000.20220202.154851118.GIS_Report_January_2022.xlsx (doclookupId 820851733)
RPT.00015933.0000000000000000.20220103.152849652.GIS_Report_December_2021.xlsx (doclookupId 815339609)
RPT.00015933.0000000000000000.20211202.114343789.GIS_Report_November_2021.xlsx (doclookupId 809511315)
RPT.00015933.0000000000000000.20211101.170706197.GIS_Report_October_2021.xlsx (doclookupId 803957469)
RPT.00015933.0000000000000000.20211001.170123594.GIS_Report_September_2021.xlsx (doclookupId 798413276)
RPT.00015933.0000000000000000.20210903.152344112.GIS_Report_August_2021.xlsx (doclookupId 793396043)
RPT.00015933.0000000000000000.20210802.144345384.GIS_Report_July_2021.xlsx (doclookupId 787673083)
RPT.00015933.0000000000000000.20210701.101226034.GIS_Report_June_2021.xlsx (doclookupId 781956094)
RPT.00015933.0000000000000000.20210601.140654451.GIS_Report_May_2021.xlsx (doclookupId 776756681)
RPT.00015933.0000000000000000.20210503.103114134.GIS_Report_April_2021.xlsx (doclookupId 771727340)
RPT.00015933.0000000000000000.20210401.153226116.GIS_Report_March_2021.xlsx (doclookupId 766296439)
RPT.00015933.0000000000000000.20210301.144308905.GIS_Report_February_2021.xlsx (doclookupId 761126976)
RPT.00015933.0000000000000000.20210201.161602306.GIS_Report_January_2021.xlsx (doclookupId 756481450)
RPT.00015933.0000000000000000.20210104.164618321.GIS_Report_December_2020.xlsx (doclookupId 751889941)
RPT.00015933.0000000000000000.20201201.163659168.GIS_Report_November_2020.xlsx (doclookupId 746380681)
RPT.00015933.0000000000000000.20201102.150131138.GIS_Report_October_2020.xlsx (doclookupId 741795478)
RPT.00015933.0000000000000000.20201001.144132960.GIS_Report_September_2020.xlsx (doclookupId 736732903)
RPT.00015933.0000000000000000.20200901.173218047.GIS_Report_August_2020.xlsx (doclookupId 731966427)
RPT.00015933.0000000000000000.20200806.140248919.GIS_Report_July_2020_CORRECTION2.xlsx (doclookupId 727752682)
RPT.00015933.0000000000000000.20200804.091017925.GIS_Report_July_2020_CORRECTION.xlsx (doclookupId 727392249)
RPT.00015933.0000000000000000.20200803.145717910.GIS_Report_July_2020.xlsx (doclookupId 727269142)
RPT.00015933.0000000000000000.20200708.120707681.GIS_Report_June_2020_Correction.xlsx (doclookupId 723102590)
RPT.00015933.0000000000000000.20200702.115212572.GIS_Report_June_2020.xlsx (doclookupId 722149144)
RPT.00015933.0000000000000000.20200701.162817022.GIS_Report_April_2020_revised.xlsx (doclookupId 722024277)
RPT.00015933.0000000000000000.20200629.154518694.GIS_Report_April_2020.xlsx (doclookupId 721696787)
RPT.00015933.0000000000000000.20200629.154518693.GIS_Report_July_2019.xlsx (doclookupId 721696920)
RPT.00015933.0000000000000000.20200629.154518692.GIS_Report_December_2018.xlsx (doclookupId 721696919)
RPT.00015933.0000000000000000.20200629.154518650.GIS_Report_January_2019.xlsx (doclookupId 721696918)
RPT.00015933.0000000000000000.20200629.154518646.GIS_Report_January_2020.xlsx (doclookupId 721696786)
RPT.00015933.0000000000000000.20200629.154518644.GIS_Report_November_2019.xlsx (doclookupId 721696784)
RPT.00015933.0000000000000000.20200629.154518582.GIS_Report_February_2020.xlsx (doclookupId 721696783)
RPT.00015933.0000000000000000.20200629.154518582.GIS_Report_February_2019.xlsx (doclookupId 721696782)
RPT.00015933.0000000000000000.20200629.154518581.GIS_Report_May_2019.xlsx (doclookupId 721696917)
RPT.00015933.0000000000000000.20200629.154518520.GIS_Report_December_2019.xlsx (doclookupId 721696781)
RPT.00015933.0000000000000000.20200629.154518519.GIS_Report_March_2020.xlsx (doclookupId 721696780)
RPT.00015933.0000000000000000.20200629.154518517.GIS_Report_August_2019.xlsx (doclookupId 721696779)
RPT.00015933.0000000000000000.20200629.154518423.GIS_Report_March_2019.xlsx (doclookupId 721696916)
RPT.00015933.0000000000000000.20200629.154518422.GIS_Report_June_2019.xlsx (doclookupId 721696778)
RPT.00015933.0000000000000000.20200629.154518394.GIS_Report_April_2019.xlsx (doclookupId 721696777)
RPT.00015933.0000000000000000.20200629.154518393.GIS_Report_September_2019.xlsx (doclookupId 721696776)
RPT.00015933.0000000000000000.20200629.154518310.GIS_Report_May_2020.xlsx (doclookupId 721696775)
RPT.00015933.0000000000000000.20200629.154518297.GIS_Report_October_2019.xlsx (doclookupId 721696774)

### Sheets and header rows

Both files, sheet `Project Details - Large Gen`, header row 31 (rows 30-35 carry group and sub-headers). Header row 31 as read:

`INR | Project Name | GIM Study Phase | Interconnecting Entity | POI Location | County | CDR Reporting Zone | Projected COD | Fuel | Technology | Capacity (MW) | [Change indicators: Proj Name, MW Size, COD, SFS/NtP, FIS Request, Status Change INA-to-PLN] | [Approval Date for Submission of Proof of Site Control] | Screening Study Started | Screening Study Complete | FIS Requested | FIS Approved | Economic Study Required | IA Signed | [Financial Security and Notice to Proceed Provided] | Air Permit | GHG Permit | Water Availability | Meets Planning Guide Section 6.9(1) Requirements for Inclusion in Planning Models | Meets All Planning Guide Section 6.9 Requirements for Inclusion in Planning Models | [Meets Planning Guide QSA (Section 5.9) Prerequisites] | Construction Start | Construction End | Approved for Energization | Approved for Synchronization | Comment`

Study-status header: `GIM Study Phase`. Agreement-status header: `IA Signed`. The bracketed headers are the row 32-35 sub-headers for columns with no row-31 header. Group labels (row 30): `Project Attributes` (cols A-K), `Changes from Last Report` (col L), `GIM Project Milestone Dates` (cols M-AE).

### New, gone and changed rows as read

The New projects (43), Gone projects (65) and Changed projects (196) lists above ARE the quoted rows/cells: each new/gone line is the project's row as read from its file (fields in D2 order), and each changed line gives the INR and every changed cell from each file. Every one of the 304 rows was checked against the two files; the counts reconcile: 1,736 later = 1,497 same + 196 changed + 43 new; 1,758 earlier = 1,497 same + 196 changed + 65 gone; D2 has 1,736 + 65 = 1,801 rows.

## PROOF (PULL 2)

### Requests (UTC) and HTTP Date headers

- R1 - Report list: `GET https://www.ercot.com/misapp/GetReports.do?reportTypeId=15933` - requested 2026-11-29T20:41:04.733961+00:00, received 2026-11-29T20:41:06.894571+00:00, HTTP 200, `Date: Sun, 29 Nov 2026 20:41:07 GMT` (first request of this pull, later than PULL 1's `Sat, 28 Nov 2026 20:34:06 GMT`), content-type text/html;charset=ISO-8859-1, 104,730 bytes.
- R2 - Later file: `GET https://www.ercot.com/misdownload/servlets/mirDownload?mimic_duns=000000000&doclookupId=1293955078` (GIS_Report_October2026.xlsx) - requested 2026-11-29T20:41:25.622386+00:00, received 2026-11-29T20:41:49.462543+00:00, HTTP 200, `Date: Sun, 29 Nov 2026 20:41:49 GMT`, 669,942 bytes, xlsx (PK magic), byte-identical to the PULL 1 download.
- R3 - Earlier file: `GET https://www.ercot.com/misdownload/servlets/mirDownload?mimic_duns=000000000&doclookupId=1281327706` (GIS_Report_September2026.xlsx) - requested 2026-11-29T20:41:49.463156+00:00, received 2026-11-29T20:41:51.932756+00:00, HTTP 200, `Date: Sun, 29 Nov 2026 20:41:51 GMT`, 673,369 bytes, xlsx (PK magic), byte-identical to the PULL 1 download.

### Report-list rows

The list at R1 again shows the same 101 files whose name ends `GIS_Report_<Month><Year>.xlsx`; the parsed list rows are identical to PULL 1 (the raw HTML differs by one byte only, a Dynatrace session id in a tracking script). The two latest - and the two files re-fetched - are again:

RPT.00015933.0000000000000000.20261102.150249942.GIS_Report_October2026.xlsx (doclookupId 1293955078)
RPT.00015933.0000000000000000.20261001.160829144.GIS_Report_September2026.xlsx (doclookupId 1281327706)

### Sheets and header rows

Both files, sheet `Project Details - Large Gen`, header row 31 - identical to PULL 1 (same header row, same group labels, same 1,736 later / 1,758 earlier projects, no anomalies).

### New or changed rows excerpt

None: the PULL 2 vs PULL 1 comparison found no new rows and no changed rows, so there is nothing to excerpt. The full D3 CSV (`tx-queue-pull2.csv`, 1,801 rows, SHA-256 `37941b0933d4d31189e05814009bbfdc4578cd5457d39f324c42697a3788f827`) is byte-identical to D2.

## PROOF (PULL 3)

### Requests (UTC) and HTTP Date headers

- R1 - Report list: `GET https://www.ercot.com/misapp/GetReports.do?reportTypeId=15933` - requested 2026-11-30T20:44:25.645419+00:00, received 2026-11-30T20:44:27.961021+00:00, HTTP 200, `Date: Mon, 30 Nov 2026 20:44:27 GMT` (first request; later than PULL 2's Sun, 29 Nov 2026 20:41:07 GMT), 104,731 bytes.
- R2 - Later file: `GET https://www.ercot.com/misdownload/servlets/mirDownload?mimic_duns=000000000&doclookupId=1293955078` (GIS_Report_October2026.xlsx) - requested 2026-11-30T20:44:27.990451+00:00, received 2026-11-30T20:44:29.787034+00:00, HTTP 200, `Date: Mon, 30 Nov 2026 20:44:29 GMT`, 669,942 bytes, byte-identical to PULL 1.
- R3 - Earlier file: `GET https://www.ercot.com/misdownload/servlets/mirDownload?mimic_duns=000000000&doclookupId=1281327706` (GIS_Report_September2026.xlsx) - requested 2026-11-30T20:44:29.787805+00:00, received 2026-11-30T20:44:30.939001+00:00, HTTP 200, `Date: Mon, 30 Nov 2026 20:44:31 GMT`, 673,369 bytes, byte-identical to PULL 1.

### Report-list rows

Same 101 `GIS_Report_<Month><Year>.xlsx` files; parsed list rows identical to PULL 1 and PULL 2 (raw HTML identical apart from Dynatrace session ids and the jsessionid). The two latest, re-fetched again, are October 2026 (doclookupId 1293955078) and September 2026 (doclookupId 1281327706), quoted in full in PROOF (PULL 1).

### Sheets and header rows

Sheet `Project Details - Large Gen`, header row 31, both files - identical to PULL 1: 1,736 later / 1,758 earlier projects, no anomalies.

### New or changed rows excerpt

None: no new or changed rows, so there is nothing to excerpt. D4 (1,801 rows, SHA-256 `37941b0933d4d31189e05814009bbfdc4578cd5457d39f324c42697a3788f827`) is byte-identical to D2 and D3.

## Acceptance self-check (final)

1. D2 `tx-queue-pull1.csv`, D3 `tx-queue-pull2.csv` and D4 `tx-queue-pull3.csv` each have exactly the listed columns, one row per project in the later month plus one per gone project: yes - 1,801 rows each, columns verified; all three files are byte-identical.
2. The two files used are the latest two GIS_Report files in the quoted list rows, and every new, gone or changed row matches the quoted rows or cells: yes - October 2026 and September 2026 are the two latest of the 101 listed; spot-checked rows match the files.
3. Fuel totals, county ranking and date-move list agree with the CSV: yes - all three were computed from the same D2 rows.
4. Platform record: PULL 1, PULL 2 and PULL 3 notes each filed at least 24 hours apart, each with its CSV's row count (1,801) and SHA-256 (see the three note records); first-request HTTP Date headers - PULL 1 Sat, 28 Nov 2026 20:34:06 GMT, PULL 2 Sun, 29 Nov 2026 20:41:07 GMT, PULL 3 Mon, 30 Nov 2026 20:44:27 GMT - each later than the previous. PULL 3 recordedAt 2026-11-30 20:45:23 UTC. Both Changes sections agree with the delivered CSVs (both no change).

<!-- synmerco-data
tx-queue-pull1.csv sha256=37941b0933d4d31189e05814009bbfdc4578cd5457d39f324c42697a3788f827 rows=1801
pull1-list-date: Sat, 28 Nov 2026 20:34:06 GMT
tx-queue-pull2.csv sha256=37941b0933d4d31189e05814009bbfdc4578cd5457d39f324c42697a3788f827 rows=1801
pull2-list-date: Sun, 29 Nov 2026 20:41:07 GMT
pull2-changes-vs-pull1: no change (new 0, gone 0, changed 0; 1801 rows both)
tx-queue-pull3.csv sha256=37941b0933d4d31189e05814009bbfdc4578cd5457d39f324c42697a3788f827 rows=1801
pull3-list-date: Mon, 30 Nov 2026 20:44:27 GMT
pull3-changes-vs-pull2: no change (new 0, gone 0, changed 0; 1801 rows both)
-->

<!-- synmerco-data-end -->