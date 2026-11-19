# Reverse Math

> **\*2026 figures are UNOFFICIAL.** The Pennsylvania Department of State (DOS) election returns site (electionreturns.pa.gov) lists the November 3, 2026 General Election with status "U" (unofficial) as of Nov 19, 2026 11:52 AM CST; 2026 vote counts are not certified. 2022 figures are DOS official (certified) returns. Governor race. **Denominator:** DOS publishes no county-level "total ballots cast" for the 2022 or 2026 general election, so these pages divide by the **governor-race total** (all governor candidates on the DOS returns; DOS reports no governor write-ins). Registration is the DOS Voter Registration Statistics for the Nov 8, 2022 Election and the Nov 3, 2026 General Election (certified). Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. These pages measure a pattern; they make no claim about intent, fraud or cause.

Method origin: the [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit). The same arithmetic used in the Cedar County audit work, applied to Pennsylvania's 67 counties. Same equation, a different constant per state: Pennsylvania's numbers come only from Pennsylvania DOS files.

## Step 1: the locked gap

**G = (Democratic governor votes ÷ governor-race total) − (Democratic registered voters ÷ total registered voters)**, in percentage points. Positive G means the Democratic share of votes is above the Democratic share of registration.

**ΔG = G 2026\* − G 2022.** Statewide: G +10.88 → +17.62\*, **ΔG +6.74\***. Across the 67 counties: mean **+6.32**, median **+6.21**, range +3.28 (Perry) to +10.28 (Pike). ΔG is positive in all 67.

## Step 2: the reverse-factoring step

A separate, labeled step on top of the locked gap. It subtracts the expected loss from the drop in Democratic registration share, then solves backward for votes:

- **Residual = ΔG − registration-share drop**, where registration-share drop = R 2022 − R 2026. Algebraically the residual equals S 2026 − S 2022 (the vote-share surplus).
- **Implied injected/offset votes = residual × 2026 governor-race total ÷ 100.**
- **Gap in votes = D 2026 − D 2022 × (Dem registered 2026 ÷ Dem registered 2022)**, the Nebraska gap: 2026 Democratic votes minus what 2022 votes would be if they had shrunk with Democratic registration.
- Only counties whose Democratic registration **count** fell run the residual step (63 of 67). The 4 non-loss counties (Montgomery, Chester, Union, Snyder) get raw numbers only.

**Statewide worked example:** S 56.49% → 60.56%\*; R 45.61% → 42.94% (drop 2.66); ΔG +6.74\*; residual +6.74 − 2.66 = **+4.08\***; implied votes +4.08 × 5,019,054 ÷ 100 = **+204,657\***; gap in votes 3,039,717 − 3,031,137 × (3,887,465 ÷ 4,046,694) = **+127,849\***.

Summed over the 63 loss counties: implied votes **+151,267\***. Gap in votes summed over all 67: **+121,872\***.

> **Hypothesis label.** Reading the residual as injected or offset votes is Morissa Benson's hypothesis. The arithmetic cannot test it: the same number reflects turnout changes, crossover voting, candidate differences (Mastriano 2022 vs Garrity 2026) and any other cause. Candidate votes are not turnout.

## Step 3: Pennsylvania's constant

Fitting ΔG against the registration-share drop across all 67 counties (ordinary least squares, Pennsylvania data only):

**ΔG = +4.60 + 0.55 × registration-share drop** (intercept 95% CI +3.72 to +5.48; slope SE 0.13, 95% CI 0.29 to 0.81; R² 0.22; residual SD 1.48 points).

With the 8 narrowed-out counties removed (see [Floor and Ceiling](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Floor-and-Ceiling#counties-to-narrow-out)): **ΔG = +4.47 + 0.60 × drop** (n = 59, slope 95% CI 0.29 to 0.91, R² 0.21). Narrowing barely moves the constant.

An intercept of about +4.6 means a Pennsylvania county with no registration-share drop would still be expected to show ΔG of about +4.6 points; each point of registration-share drop adds about 0.55 points. This is Pennsylvania's own constant; do not carry another state's number over.

Forward fit (G = m × D/100 + b, D = Dem registration share): 2022 m = +11.76, b = +4.66 (R² 0.07); 2026\* m = +20.33, b = +8.73 (R² 0.24).

## Step 4: regional constants

Working regions for this test (a grouping chosen for this analysis, not an official DOS region list): **Central / T (rest of state)** (32): Erie, Centre, Cambria, Blair, Lycoming, Mercer, Northumberland, Crawford, Clearfield, Somerset, Columbia, Bradford, Venango, Bedford, Mifflin, Jefferson, Huntingdon, Union, Tioga, Snyder, McKean, Clinton, Warren, Clarion, Elk, Juniata, Montour, Potter, Fulton, Forest, Sullivan, Cameron; **Northeast / Lehigh Valley** (11): Lehigh, Luzerne, Northampton, Lackawanna, Monroe, Schuylkill, Carbon, Pike, Wayne, Susquehanna, Wyoming; **South Central** (9): Lancaster, York, Berks, Dauphin, Cumberland, Franklin, Lebanon, Adams, Perry; **Southeast (Philadelphia + collar)** (5): Philadelphia, Montgomery, Bucks, Delaware, Chester; **Southwest** (10): Allegheny, Westmoreland, Washington, Butler, Beaver, Fayette, Lawrence, Indiana, Armstrong, Greene.

| Region | Counties | Mean ΔG\* | Own intercept | Own slope | R² | Intercept with shared slope (0.60) |
|---|---|---|---|---|---|---|
| Central / T (rest of state) | 32 | +5.91 | +4.80 | 0.35 (SE 0.21) | 0.08 | +3.97 |
| Northeast / Lehigh Valley | 11 | +8.35 | +5.93 | 0.71 (SE 0.50) | 0.18 | +6.30 |
| South Central | 9 | +5.62 | +2.95 | 1.37 (SE 0.35) | 0.69 | +4.45 |
| Southeast (Philadelphia + collar) | 5 | +5.74 | +4.87 | 0.54 (SE 0.25) | 0.61 | +4.76 |
| Southwest | 10 | +6.31 | +2.79 | 0.82 (SE 0.14) | 0.80 | +3.72 |

**Test:** letting each region have its own slope does not improve the fit (F = 1.43, p = 0.23); letting each region have its own intercept does (F = 8.54, p = 1.5e-05; R² rises from 0.22 to 0.50). So Pennsylvania has **one slope (0.60) with regional intercepts**: Northeast / Lehigh Valley runs about 2 points above the rest of the state. Southeast and South Central slopes rest on 5 and 9 counties; treat regional slopes as rough.

## All 67 counties (largest to smallest population)

Population: U.S. Census Bureau Vintage 2025 county estimates, July 1, 2025 (co-est2025-alldata.csv); used for sort order only. Res. = residual (points); Implied = implied injected/offset votes; Gap = gap in votes.

| County | Population | Region | Dem reg 2022 → 2026 | Dem reg share % | Reg-share drop | Dem gov votes 2022 → 2026\* | Race total 2022 → 2026\* | S % 2022 → 2026\* | G 2022 | G 2026\* | ΔG\* | Res.\* | Implied\* | Gap\* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Philadelphia | 1,574,281 | Southeast (Philadelphia + collar) | 807,897 → 787,858 | 75.35 → 71.34 | 4.01 | 426,885 → 443,103 | 498,260 → 497,309 | 85.68 → 89.10 | +10.32 | +17.76 | **+7.44** | +3.42 | +17,033 | +26,806 |
| Allegheny | 1,225,035 | Southwest | 534,256 → 508,722 | 56.87 → 54.95 | 1.91 | 393,386 → 372,994 | 572,813 → 522,045 | 68.68 → 71.45 | +11.81 | +16.49 | **+4.69** | +2.77 | +14,474 | -1,591 |
| Montgomery | 877,643 | Southeast (Philadelphia + collar) | 304,890 → 308,473 | 50.20 → 49.09 | 1.11 | 285,712 → 286,373 | 413,016 → 393,841 | 69.18 → 72.71 | +18.97 | +23.62 | **+4.65** | non-loss | n/a | -2,697 |
| Bucks | 647,828 | Southeast (Philadelphia + collar) | 204,177 → 195,535 | 42.37 → 40.12 | 2.26 | 185,339 → 190,507 | 314,041 → 305,486 | 59.02 → 62.36 | +16.64 | +22.24 | **+5.60** | +3.34 | +10,217 | +13,013 |
| Delaware | 580,937 | Southeast (Philadelphia + collar) | 207,210 → 205,169 | 49.89 → 49.57 | 0.32 | 170,162 → 171,146 | 250,855 → 235,710 | 67.83 → 72.61 | +17.94 | +23.04 | **+5.10** | +4.78 | +11,257 | +2,660 |
| Lancaster | 563,159 | South Central | 114,931 → 114,499 | 32.57 → 31.22 | 1.35 | 108,233 → 111,637 | 224,268 → 216,256 | 48.26 → 51.62 | +15.69 | +20.40 | **+4.71** | +3.36 | +7,271 | +3,811 |
| Chester | 557,116 | Southeast (Philadelphia + collar) | 160,320 → 162,997 | 41.93 → 41.55 | 0.38 | 160,796 → 165,916 | 258,025 → 244,588 | 62.32 → 67.83 | +20.39 | +26.29 | **+5.90** | non-loss | n/a | +2,435 |
| York | 473,197 | South Central | 99,219 → 97,657 | 31.81 → 29.58 | 2.23 | 83,649 → 87,835 | 186,476 → 180,690 | 44.86 → 48.61 | +13.05 | +19.03 | **+5.98** | +3.75 | +6,781 | +5,503 |
| Berks | 440,072 | South Central | 112,740 → 105,087 | 42.17 → 38.08 | 4.09 | 78,757 → 79,901 | 154,818 → 143,762 | 50.87 → 55.58 | +8.70 | +17.50 | **+8.80** | +4.71 | +6,768 | +6,490 |
| Lehigh | 384,383 | Northeast / Lehigh Valley | 115,201 → 113,557 | 46.87 → 44.21 | 2.65 | 79,991 → 88,490 | 136,334 → 138,164 | 58.67 → 64.05 | +11.80 | +19.83 | **+8.03** | +5.37 | +7,425 | +9,641 |
| Westmoreland | 349,324 | Southwest | 95,378 → 87,147 | 38.36 → 34.65 | 3.72 | 77,152 → 68,941 | 167,968 → 143,566 | 45.93 → 48.02 | +7.57 | +13.37 | **+5.80** | +2.09 | +2,997 | -1,553 |
| Luzerne | 332,126 | Northeast / Lehigh Valley | 93,198 → 86,733 | 45.56 → 41.40 | 4.16 | 57,598 → 60,178 | 116,064 → 111,664 | 49.63 → 53.89 | +4.06 | +12.49 | **+8.43** | +4.27 | +4,764 | +6,575 |
| Northampton | 324,411 | Northeast / Lehigh Valley | 99,451 → 97,703 | 44.19 → 41.61 | 2.59 | 72,269 → 79,128 | 129,901 → 128,429 | 55.63 → 61.61 | +11.44 | +20.01 | **+8.57** | +5.98 | +7,678 | +8,129 |
| Dauphin | 293,351 | South Central | 88,170 → 87,514 | 45.22 → 43.12 | 2.10 | 68,585 → 72,944 | 114,398 → 115,291 | 59.95 → 63.27 | +14.73 | +20.15 | **+5.42** | +3.32 | +3,824 | +4,869 |
| Cumberland | 277,270 | South Central | 64,310 → 62,771 | 34.49 → 33.83 | 0.66 | 61,319 → 64,917 | 116,002 → 114,995 | 52.86 → 56.45 | +18.37 | +22.62 | **+4.25** | +3.59 | +4,130 | +5,065 |
| Erie | 265,832 | Central / T (rest of state) | 84,400 → 76,842 | 47.21 → 43.82 | 3.39 | 63,081 → 58,498 | 105,599 → 95,330 | 59.74 → 61.36 | +12.53 | +17.54 | **+5.01** | +1.63 | +1,551 | +1,066 |
| Lackawanna | 216,502 | Northeast / Lehigh Valley | 81,404 → 77,583 | 55.71 → 51.37 | 4.33 | 54,442 → 56,748 | 88,843 → 86,354 | 61.28 → 65.72 | +5.57 | +14.34 | **+8.77** | +4.44 | +3,831 | +4,861 |
| Washington | 210,802 | Southwest | 58,625 → 52,924 | 40.56 → 36.30 | 4.26 | 45,030 → 41,560 | 93,617 → 82,209 | 48.10 → 50.55 | +7.54 | +14.25 | **+6.71** | +2.45 | +2,017 | +909 |
| Butler | 200,169 | Southwest | 40,371 → 39,693 | 29.39 → 27.46 | 1.93 | 40,065 → 39,147 | 93,461 → 85,771 | 42.87 → 45.64 | +13.47 | +18.18 | **+4.71** | +2.77 | +2,379 | -245 |
| Monroe | 167,179 | Northeast / Lehigh Valley | 51,421 → 49,274 | 44.98 → 41.47 | 3.51 | 32,009 → 37,246 | 58,827 → 61,119 | 54.41 → 60.94 | +9.43 | +19.47 | **+10.04** | +6.53 | +3,990 | +6,573 |
| Beaver | 166,032 | Southwest | 50,277 → 45,928 | 44.17 → 40.08 | 4.09 | 36,917 → 33,979 | 73,262 → 65,002 | 50.39 → 52.27 | +6.22 | +12.20 | **+5.97** | +1.88 | +1,224 | +255 |
| Franklin | 160,652 | South Central | 23,987 → 23,791 | 24.00 → 22.46 | 1.54 | 21,612 → 21,740 | 65,350 → 57,468 | 33.07 → 37.83 | +9.07 | +15.37 | **+6.30** | +4.76 | +2,735 | +305 |
| Centre | 157,393 | Central / T (rest of state) | 45,386 → 42,269 | 42.24 → 40.93 | 1.30 | 35,653 → 34,580 | 62,017 → 57,061 | 57.49 → 60.60 | +15.25 | +19.67 | **+4.42** | +3.11 | +1,776 | +1,376 |
| Lebanon | 146,380 | South Central | 26,701 → 25,754 | 29.17 → 27.19 | 1.99 | 23,646 → 23,319 | 56,466 → 51,240 | 41.88 → 45.51 | +12.70 | +18.32 | **+5.62** | +3.63 | +1,861 | +512 |
| Schuylkill | 145,085 | Northeast / Lehigh Valley | 28,059 → 25,527 | 31.63 → 27.49 | 4.14 | 21,203 → 20,311 | 55,435 → 48,037 | 38.25 → 42.28 | +6.62 | +14.79 | **+8.18** | +4.03 | +1,938 | +1,021 |
| Cambria | 128,968 | Central / T (rest of state) | 34,264 → 29,448 | 39.73 → 34.17 | 5.56 | 22,885 → 20,582 | 56,281 → 48,470 | 40.66 → 42.46 | +0.93 | +8.30 | **+7.36** | +1.80 | +873 | +914 |
| Fayette | 123,021 | Southwest | 35,245 → 29,492 | 44.36 → 37.01 | 7.35 | 20,120 → 17,300 | 46,877 → 39,277 | 42.92 → 44.05 | -1.43 | +7.04 | **+8.47** | +1.13 | +442 | +464 |
| Blair | 119,541 | Central / T (rest of state) | 20,561 → 19,943 | 26.28 → 24.37 | 1.91 | 17,716 → 16,539 | 50,334 → 44,005 | 35.20 → 37.58 | +8.92 | +13.22 | **+4.30** | +2.39 | +1,051 | -645 |
| Lycoming | 112,587 | Central / T (rest of state) | 19,657 → 18,393 | 27.31 → 25.19 | 2.12 | 15,643 → 15,386 | 46,285 → 40,454 | 33.80 → 38.03 | +6.49 | +12.84 | **+6.35** | +4.24 | +1,714 | +749 |
| Mercer | 107,860 | Central / T (rest of state) | 26,600 → 23,245 | 36.77 → 32.18 | 4.59 | 18,282 → 17,432 | 45,331 → 38,820 | 40.33 → 44.90 | +3.56 | +12.73 | **+9.17** | +4.57 | +1,776 | +1,456 |
| Adams | 107,594 | South Central | 19,559 → 19,388 | 26.99 → 25.13 | 1.86 | 18,821 → 19,075 | 46,459 → 42,525 | 40.51 → 44.86 | +13.52 | +19.73 | **+6.21** | +4.34 | +1,848 | +419 |
| Northumberland | 89,920 | Central / T (rest of state) | 18,515 → 15,413 | 31.58 → 27.75 | 3.83 | 12,052 → 11,686 | 32,951 → 28,185 | 36.58 → 41.46 | +5.00 | +13.71 | **+8.71** | +4.89 | +1,377 | +1,653 |
| Lawrence | 83,911 | Southwest | 22,147 → 19,730 | 39.28 → 34.33 | 4.95 | 16,023 → 14,268 | 36,294 → 31,310 | 44.15 → 45.57 | +4.86 | +11.24 | **+6.37** | +1.42 | +445 | -6 |
| Indiana | 82,878 | Southwest | 15,987 → 13,952 | 32.42 → 28.33 | 4.09 | 13,032 → 11,838 | 32,742 → 27,926 | 39.80 → 42.39 | +7.38 | +14.06 | **+6.68** | +2.59 | +723 | +465 |
| Crawford | 81,792 | Central / T (rest of state) | 16,120 → 14,483 | 30.41 → 27.27 | 3.15 | 12,609 → 11,374 | 32,829 → 29,036 | 38.41 → 39.17 | +7.99 | +11.91 | **+3.91** | +0.76 | +222 | +45 |
| Clearfield | 78,100 | Central / T (rest of state) | 13,830 → 12,091 | 28.51 → 24.31 | 4.19 | 10,326 → 9,247 | 31,411 → 26,963 | 32.87 → 34.30 | +4.37 | +9.98 | **+5.61** | +1.42 | +383 | +219 |
| Somerset | 72,004 | Central / T (rest of state) | 12,435 → 10,516 | 25.46 → 21.65 | 3.81 | 9,473 → 8,608 | 32,576 → 26,890 | 29.08 → 32.01 | +3.62 | +10.36 | **+6.74** | +2.93 | +788 | +597 |
| Columbia | 66,193 | Central / T (rest of state) | 12,746 → 11,855 | 32.48 → 29.05 | 3.42 | 10,148 → 10,401 | 24,703 → 22,513 | 41.08 → 46.20 | +8.60 | +17.15 | **+8.54** | +5.12 | +1,153 | +962 |
| Carbon | 65,868 | Northeast / Lehigh Valley | 15,560 → 14,120 | 35.19 → 30.78 | 4.41 | 10,743 → 11,207 | 26,264 → 24,588 | 40.90 → 45.58 | +5.71 | +14.80 | **+9.08** | +4.68 | +1,150 | +1,458 |
| Armstrong | 63,698 | Southwest | 12,152 → 10,666 | 28.31 → 24.39 | 3.92 | 9,523 → 8,146 | 28,457 → 24,000 | 33.46 → 33.94 | +5.16 | +9.55 | **+4.40** | +0.48 | +115 | -212 |
| Pike | 62,808 | Northeast / Lehigh Valley | 14,285 → 13,719 | 31.98 → 28.80 | 3.18 | 10,339 → 11,699 | 25,133 → 24,253 | 41.14 → 48.24 | +9.16 | +19.44 | **+10.28** | +7.10 | +1,722 | +1,770 |
| Bradford | 59,600 | Central / T (rest of state) | 8,643 → 7,858 | 22.95 → 20.12 | 2.83 | 7,389 → 7,050 | 23,479 → 20,991 | 31.47 → 33.59 | +8.52 | +13.46 | **+4.94** | +2.12 | +444 | +332 |
| Wayne | 51,703 | Northeast / Lehigh Valley | 9,521 → 8,795 | 26.81 → 23.84 | 2.96 | 8,466 → 8,975 | 22,743 → 21,519 | 37.22 → 41.71 | +10.42 | +17.86 | **+7.45** | +4.48 | +965 | +1,155 |
| Venango | 49,346 | Central / T (rest of state) | 9,027 → 8,066 | 27.77 → 24.46 | 3.31 | 7,777 → 6,941 | 20,919 → 18,147 | 37.18 → 38.25 | +9.40 | +13.78 | **+4.38** | +1.07 | +195 | -8 |
| Bedford | 47,480 | Central / T (rest of state) | 6,178 → 5,276 | 18.73 → 15.95 | 2.78 | 4,721 → 4,570 | 22,220 → 18,911 | 21.25 → 24.17 | +2.51 | +8.22 | **+5.70** | +2.92 | +552 | +538 |
| Perry | 46,806 | South Central | 6,258 → 6,058 | 20.93 → 19.30 | 1.63 | 6,912 → 6,425 | 20,240 → 17,947 | 34.15 → 35.80 | +13.22 | +16.50 | **+3.28** | +1.65 | +296 | -266 |
| Mifflin | 46,127 | Central / T (rest of state) | 6,014 → 5,409 | 22.57 → 19.86 | 2.71 | 5,119 → 4,649 | 16,847 → 14,333 | 30.39 → 32.44 | +7.81 | +12.57 | **+4.76** | +2.05 | +294 | +45 |
| Jefferson | 43,255 | Central / T (rest of state) | 6,357 → 5,478 | 22.60 → 19.41 | 3.19 | 5,038 → 4,722 | 17,820 → 15,082 | 28.27 → 31.31 | +5.67 | +11.90 | **+6.23** | +3.04 | +458 | +381 |
| Huntingdon | 43,001 | Central / T (rest of state) | 7,068 → 6,062 | 24.88 → 21.69 | 3.18 | 5,597 → 5,102 | 18,448 → 15,981 | 30.34 → 31.93 | +5.46 | +10.23 | **+4.77** | +1.59 | +253 | +302 |
| Union | 42,313 | Central / T (rest of state) | 7,899 → 7,955 | 30.05 → 29.88 | 0.16 | 6,898 → 6,949 | 16,113 → 14,282 | 42.81 → 48.66 | +12.76 | +18.77 | **+6.01** | non-loss | n/a | +2 |
| Tioga | 40,502 | Central / T (rest of state) | 5,504 → 4,963 | 21.00 → 18.46 | 2.54 | 4,494 → 4,604 | 16,658 → 14,742 | 26.98 → 31.23 | +5.98 | +12.77 | **+6.79** | +4.25 | +627 | +552 |
| Snyder | 39,655 | Central / T (rest of state) | 4,924 → 4,981 | 21.87 → 20.71 | 1.16 | 4,867 → 4,865 | 15,360 → 13,569 | 31.69 → 35.85 | +9.82 | +15.15 | **+5.33** | non-loss | n/a | -58 |
| McKean | 38,984 | Central / T (rest of state) | 5,961 → 5,362 | 23.79 → 21.13 | 2.66 | 4,392 → 4,304 | 14,712 → 12,502 | 29.85 → 34.43 | +6.07 | +13.30 | **+7.23** | +4.57 | +572 | +353 |
| Susquehanna | 38,237 | Northeast / Lehigh Valley | 6,859 → 6,173 | 25.44 → 22.44 | 3.00 | 5,768 → 5,661 | 17,316 → 15,294 | 33.31 → 37.01 | +7.87 | +14.57 | **+6.70** | +3.70 | +567 | +470 |
| Clinton | 37,870 | Central / T (rest of state) | 6,954 → 6,127 | 31.66 → 27.11 | 4.54 | 5,293 → 5,127 | 14,073 → 12,687 | 37.61 → 40.41 | +5.95 | +13.30 | **+7.34** | +2.80 | +355 | +463 |
| Warren | 37,038 | Central / T (rest of state) | 7,508 → 6,376 | 28.26 → 25.02 | 3.24 | 6,032 → 5,390 | 16,065 → 13,858 | 37.55 → 38.89 | +9.29 | +13.88 | **+4.59** | +1.35 | +187 | +267 |
| Clarion | 36,680 | Central / T (rest of state) | 6,084 → 5,077 | 25.75 → 21.78 | 3.97 | 5,114 → 4,394 | 15,407 → 12,882 | 33.19 → 34.11 | +7.44 | +12.33 | **+4.88** | +0.92 | +118 | +126 |
| Greene | 33,885 | Southwest | 8,909 → 7,323 | 40.37 → 33.58 | 6.78 | 5,142 → 4,578 | 13,139 → 10,997 | 39.14 → 41.63 | -1.23 | +8.05 | **+9.28** | +2.49 | +274 | +351 |
| Elk | 29,926 | Central / T (rest of state) | 6,767 → 5,800 | 33.46 → 28.25 | 5.21 | 4,843 → 4,291 | 13,678 → 11,685 | 35.41 → 36.72 | +1.95 | +8.48 | **+6.53** | +1.32 | +154 | +140 |
| Wyoming | 25,790 | Northeast / Lehigh Valley | 4,958 → 4,766 | 28.10 → 25.67 | 2.43 | 4,519 → 4,407 | 11,777 → 10,440 | 38.37 → 42.21 | +10.27 | +16.54 | **+6.28** | +3.84 | +401 | +63 |
| Juniata | 23,403 | Central / T (rest of state) | 2,954 → 2,546 | 21.05 → 18.05 | 2.99 | 2,761 → 2,396 | 9,768 → 8,223 | 28.27 → 29.14 | +7.22 | +11.08 | **+3.87** | +0.87 | +72 | +16 |
| Montour | 17,868 | Central / T (rest of state) | 4,037 → 3,797 | 32.82 → 30.58 | 2.24 | 3,640 → 3,534 | 7,857 → 6,956 | 46.33 → 50.81 | +13.51 | +20.23 | **+6.72** | +4.48 | +311 | +110 |
| Potter | 15,897 | Central / T (rest of state) | 2,043 → 1,754 | 18.58 → 15.89 | 2.70 | 1,513 → 1,594 | 7,105 → 6,227 | 21.29 → 25.60 | +2.71 | +9.71 | **+7.00** | +4.30 | +268 | +295 |
| Fulton | 14,483 | Central / T (rest of state) | 1,604 → 1,476 | 17.57 → 14.53 | 3.04 | 1,128 → 1,015 | 6,287 → 5,037 | 17.94 → 20.15 | +0.37 | +5.62 | **+5.24** | +2.21 | +111 | -23 |
| Forest | 6,614 | Central / T (rest of state) | 986 → 792 | 29.48 → 24.19 | 5.29 | 825 → 718 | 2,192 → 1,878 | 37.64 → 38.23 | +8.16 | +14.04 | **+5.88** | +0.60 | +11 | +55 |
| Sullivan | 5,856 | Central / T (rest of state) | 1,217 → 1,072 | 27.60 → 23.82 | 3.78 | 1,024 → 993 | 3,023 → 2,671 | 33.87 → 37.18 | +6.27 | +13.35 | **+7.08** | +3.30 | +88 | +91 |
| Cameron | 4,211 | Central / T (rest of state) | 818 → 662 | 27.25 → 22.95 | 4.30 | 639 → 537 | 1,890 → 1,611 | 33.81 → 33.33 | +6.56 | +10.39 | **+3.83** | -0.48 | -8 | +20 |

---
**Related:** [Locked Pennsylvania Formula](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Locked-Pennsylvania-Formula) · [Floor and Ceiling](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Floor-and-Ceiling) · [Graphs](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Graphs) · [Home](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Home) · [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
