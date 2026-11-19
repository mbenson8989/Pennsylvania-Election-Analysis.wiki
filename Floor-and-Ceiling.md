# Floor and Ceiling

> **\*2026 figures are UNOFFICIAL.** The Pennsylvania Department of State (DOS) election returns site (electionreturns.pa.gov) lists the November 3, 2026 General Election with status "U" (unofficial) as of Nov 19, 2026 11:52 AM CST; 2026 vote counts are not certified. 2022 figures are DOS official (certified) returns. Governor race. **Denominator:** DOS publishes no county-level "total ballots cast" for the 2022 or 2026 general election, so these pages divide by the **governor-race total** (all governor candidates on the DOS returns; DOS reports no governor write-ins). Registration is the DOS Voter Registration Statistics for the Nov 8, 2022 Election and the Nov 3, 2026 General Election (certified). Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. These pages measure a pattern; they make no claim about intent, fraud or cause.

Method origin: the [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit).

## How to read floor and ceiling counties

Look for the pattern at both ends. The **floor** is the most Republican baseline: counties whose Democratic base is too small for the pattern to show. The **ceiling** is the heavily Democratic end, plus the counties with the largest ΔG. In Pennsylvania:

- **The ΔG floor** (single lowest ΔG) is **Perry, +3.28\***.
- **The ΔG ceiling** (single highest ΔG) is **Pike, +10.28\***.

Every Pennsylvania county falls between those two. Unlike Nebraska, no Pennsylvania county has a negative ΔG.

## Terminology

- **Baseline floor counties (most Republican baseline):** Fulton, Bedford, Potter, Jefferson, Somerset. Rule: 2022 Dem vote share <= 10th percentile (29.54%) AND G2022 <= 25th percentile (+5.69). Fulton is the most Republican baseline in the state (2022 Democratic vote share 17.94%).
- **Baseline ceiling counties (most Democratic baseline):** Philadelphia, Montgomery, Allegheny, Delaware, Chester (the five highest 2022 Democratic vote shares). Philadelphia is the single baseline ceiling.
- **ΔG ceiling counties:** Pike +10.28\*, Monroe +10.04\*, Greene +9.28\*, Mercer +9.17\*, Carbon +9.08\*. Pike, Monroe and Carbon are in the Northeast / Lehigh Valley group, Greene in the Southwest, Mercer in the Central / T group; all five lost registered Democrats.
- **ΔG floor counties:** Perry +3.28\*, Cameron +3.83\*, Juniata +3.87\*, Crawford +3.91\*, Cumberland +4.25\*.
- **Non-loss counties** (gained registered Democrats; raw numbers only, no residual step): Montgomery (304,890 → 308,473 registered; votes 285,712 → 286,373\*), Chester (160,320 → 162,997 registered; votes 160,796 → 165,916\*), Union (7,899 → 7,955 registered; votes 6,898 → 6,949\*), Snyder (4,924 → 4,981 registered; votes 4,867 → 4,865\*).
- **Registration fell and Democratic votes fell too** (42 counties, raw numbers only): Allegheny, Westmoreland, Erie, Washington, Butler, Beaver, Centre, Lebanon, Schuylkill, Cambria, Fayette, Blair, Lycoming, Mercer, Northumberland, Lawrence, Indiana, Crawford, Clearfield, Somerset, Armstrong, Bradford, Venango, Bedford, Perry, Mifflin, Jefferson, Huntingdon, McKean, Susquehanna, Clinton, Warren, Clarion, Greene, Elk, Wyoming, Juniata, Montour, Fulton, Forest, Sullivan, Cameron.

## Baseline floor detail

| County | Population | Dem reg share 2022 | Dem vote share 2022 | G 2022 | G 2026\* | ΔG\* | Dem reg 2022 → 2026 | Dem gov votes 2022 → 2026\* |
|---|---|---|---|---|---|---|---|---|
| Somerset | 72,004 | 25.46% | 29.08% | +3.62 | +10.36\* | **+6.74**\* | 12,435 → 10,516 | 9,473 → 8,608\* |
| Bedford | 47,480 | 18.73% | 21.25% | +2.51 | +8.22\* | **+5.70**\* | 6,178 → 5,276 | 4,721 → 4,570\* |
| Jefferson | 43,255 | 22.60% | 28.27% | +5.67 | +11.90\* | **+6.23**\* | 6,357 → 5,478 | 5,038 → 4,722\* |
| Potter | 15,897 | 18.58% | 21.29% | +2.71 | +9.71\* | **+7.00**\* | 2,043 → 1,754 | 1,513 → 1,594\* |
| Fulton | 14,483 | 17.57% | 17.94% | +0.37 | +5.62\* | **+5.24**\* | 1,604 → 1,476 | 1,128 → 1,015\* |

## Baseline ceiling detail

| County | Population | Dem reg share 2022 | Dem vote share 2022 | G 2022 | G 2026\* | ΔG\* | Dem reg 2022 → 2026 | Dem gov votes 2022 → 2026\* |
|---|---|---|---|---|---|---|---|---|
| Philadelphia | 1,574,281 | 75.35% | 85.68% | +10.32 | +17.76\* | **+7.44**\* | 807,897 → 787,858 | 426,885 → 443,103\* |
| Allegheny | 1,225,035 | 56.87% | 68.68% | +11.81 | +16.49\* | **+4.69**\* | 534,256 → 508,722 | 393,386 → 372,994\* |
| Montgomery | 877,643 | 50.20% | 69.18% | +18.97 | +23.62\* | **+4.65**\* | 304,890 → 308,473 | 285,712 → 286,373\* |
| Delaware | 580,937 | 49.89% | 67.83% | +17.94 | +23.04\* | **+5.10**\* | 207,210 → 205,169 | 170,162 → 171,146\* |
| Chester | 557,116 | 41.93% | 62.32% | +20.39 | +26.29\* | **+5.90**\* | 160,320 → 162,997 | 160,796 → 165,916\* |

## ΔG ceiling detail (top 5)

| County | Population | Dem reg share 2022 | Dem vote share 2022 | G 2022 | G 2026\* | ΔG\* | Dem reg 2022 → 2026 | Dem gov votes 2022 → 2026\* |
|---|---|---|---|---|---|---|---|---|
| Monroe | 167,179 | 44.98% | 54.41% | +9.43 | +19.47\* | **+10.04**\* | 51,421 → 49,274 | 32,009 → 37,246\* |
| Mercer | 107,860 | 36.77% | 40.33% | +3.56 | +12.73\* | **+9.17**\* | 26,600 → 23,245 | 18,282 → 17,432\* |
| Carbon | 65,868 | 35.19% | 40.90% | +5.71 | +14.80\* | **+9.08**\* | 15,560 → 14,120 | 10,743 → 11,207\* |
| Pike | 62,808 | 31.98% | 41.14% | +9.16 | +19.44\* | **+10.28**\* | 14,285 → 13,719 | 10,339 → 11,699\* |
| Greene | 33,885 | 40.37% | 39.14% | -1.23 | +8.05\* | **+9.28**\* | 8,909 → 7,323 | 5,142 → 4,578\* |

## ΔG floor detail (bottom 5)

| County | Population | Dem reg share 2022 | Dem vote share 2022 | G 2022 | G 2026\* | ΔG\* | Dem reg 2022 → 2026 | Dem gov votes 2022 → 2026\* |
|---|---|---|---|---|---|---|---|---|
| Cumberland | 277,270 | 34.49% | 52.86% | +18.37 | +22.62\* | **+4.25**\* | 64,310 → 62,771 | 61,319 → 64,917\* |
| Crawford | 81,792 | 30.41% | 38.41% | +7.99 | +11.91\* | **+3.91**\* | 16,120 → 14,483 | 12,609 → 11,374\* |
| Perry | 46,806 | 20.93% | 34.15% | +13.22 | +16.50\* | **+3.28**\* | 6,258 → 6,058 | 6,912 → 6,425\* |
| Juniata | 23,403 | 21.05% | 28.27% | +7.22 | +11.08\* | **+3.87**\* | 2,954 → 2,546 | 2,761 → 2,396\* |
| Cameron | 4,211 | 27.25% | 33.81% | +6.56 | +10.39\* | **+3.83**\* | 818 → 662 | 639 → 537\* |

## Texas-style over-ballot check

Question: is there any county where Democratic + Republican governor votes exceed ballots cast?

**DOS publishes no county-level ballots-cast figure for the 2022 or 2026 general election** (the DOS "vote history" summary files start with 2024; the 2022 and 2026 general bulk-data sections have none, and the results site's county ballot-count field is blank for 2026). So the check was run against the two DOS figures that do exist for every county:

| Check | 2022 (official) | 2026\* (unofficial) |
|---|---|---|
| Counties where D + R > governor-race total | **0** | **0** |
| Counties where D + R > total registered voters | **0** | **0** |
| Highest (D + R) ÷ race total | 98.93% (Fulton) | 99.20% (Philadelphia) |
| Highest (D + R) ÷ registered | 68.49% (Juniata) | 62.10% (Montgomery) |

Statewide 2026\*: D + R = 4,954,062, governor-race total 5,019,054, DOS results-site "ballots counted" 5,061,731 (statewide only). D + R is below ballots counted. **No over-ballot anomalies.** Against the race total the check cannot fail by construction (D and R are part of it), so the registered-voter check is the meaningful county test here. Also checked: every candidate's election-day + mail-in + provisional votes add exactly to the candidate total in every county, both years (0 mismatches).

## Pennsylvania constants

| Fit | Intercept | Slope | R² | n |
|---|---|---|---|---|
| ΔG on registration-share drop (PA constant) | +4.60 | 0.55 | 0.22 | 67 |
| Same, narrowed | +4.47 | 0.60 | 0.21 | 59 |
| Forward fit 2022: G on D/100 | +4.66 | +11.76 | 0.07 | 67 |
| Forward fit 2026\*: G on D/100 | +8.73 | +20.33 | 0.24 | 67 |
| Forward fit 2022, narrowed | +5.28 | +9.89 | 0.04 | 59 |
| Forward fit 2026\*, narrowed | +8.85 | +20.54 | 0.20 | 59 |

Regional constants: see [Reverse Math, Step 4](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Reverse-Math#step-4-regional-constants).

## Counties to narrow out

Rule: Cook's distance above 4/n (0.060) in the constant fit or either forward fit. Cook's D shown as constant / 2022 forward / 2026 forward.

| County | Region | Cook's D | Reason |
|---|---|---|---|
| Philadelphia | Southeast (Philadelphia + collar) | 0.002 / 0.104 / 0.413 | Baseline ceiling: 75% Democratic registration, 86% Democratic vote share in 2022, little room to move. Highest-influence county in the 2026 forward fit (Cook's D 0.41). |
| Montgomery | Southeast (Philadelphia + collar) | 0.004 / 0.094 / 0.056 | Non-loss county (gained registered Democrats). High influence in the 2022 and 2026 forward fits (top-5 Democratic vote share). |
| Delaware | Southeast (Philadelphia + collar) | 0.002 / 0.071 / 0.043 | Philadelphia-collar ceiling-type county (top-5 2022 Democratic vote share). High influence in the 2022 forward fit. |
| Chester | Southeast (Philadelphia + collar) | 0.022 / 0.069 / 0.092 | Non-loss county; largest gap between vote share and registration share in 2022 (G +20.4). High influence in both forward fits. |
| Lackawanna | Northeast / Lehigh Valley | 0.020 / 0.070 / 0.067 | High influence in both forward fits (2022 G +5.6 on 55.7% Democratic registration, well below the forward-fit line). |
| Fayette | Southwest | 0.001 / 0.096 / 0.061 | Largest Democratic registration-share drop in the state (7.35 points), so it sets the right end of the constant line; high influence in the 2022 forward fit. |
| Fulton | Central / T (rest of state) | 0.004 / 0.052 / 0.067 | Baseline floor: lowest 2022 Democratic vote share in the state (17.9%). High influence in both forward fits. |
| Cameron | Central / T (rest of state) | 0.060 / 0.001 / 0.007 | Smallest county (population 4,211; 1,611 governor votes in 2026\*). The only county where the Democratic vote share fell (−0.48), and the one county above the influence cutoff in the constant fit (Cook's D 0.060). |

Data caveats (kept in all tables, flagged): **Lawrence** 2022, the DOS results site (official, used here) shows 105 more Democratic and 140 more Republican governor votes than the DOS 2022 bulk precinct file; **Warren** 2022 differs by 1 minor-party vote. Six counties' 2022 registration in the DOS bulk precinct file differs from the DOS election-day PDF used here (Bucks, Cumberland, Juniata, Montgomery, Snyder, Somerset), a different snapshot.

![Ceiling (top 5 ΔG, orange) and floor (bottom 5 ΔG, green) counties, population order.](https://raw.githubusercontent.com/mbenson8989/Pennsylvania-Election-Analysis/main/PA_Ceiling_and_Floor_Counties_DeltaG_by_Population.png)

*Ceiling (top 5 ΔG, orange) and floor (bottom 5 ΔG, green) counties, population order.*

![All 67 counties, ΔG in population order; floor Perry and ceiling Pike marked.](https://raw.githubusercontent.com/mbenson8989/Pennsylvania-Election-Analysis/main/PA_deltaG_by_county_population_order_-_floor_Perry_ceiling_Pike.png)

*All 67 counties, ΔG in population order; floor Perry and ceiling Pike marked.*


---
**Related:** [Reverse Math](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Reverse-Math) · [Graphs](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Graphs) · [Locked Pennsylvania Formula](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Locked-Pennsylvania-Formula) · [Home](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Home) · [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
