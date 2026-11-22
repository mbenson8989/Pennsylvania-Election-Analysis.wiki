# Pennsylvania 2022 vs 2026 Governor Race: ΔG Method

**Version 1, built Nov 20 2026 08:26 PM CST**

> **\*2026 figures are UNOFFICIAL.** The Pennsylvania Department of State (DOS) election returns site (electionreturns.pa.gov) lists the November 3, 2026 General Election with status "U" (unofficial) as of Nov 19, 2026 11:52 AM CST; 2026 vote counts are not certified. 2022 figures are DOS official (certified) returns. Governor race. **Denominator:** DOS publishes no county-level "total ballots cast" for the 2022 or 2026 general election, so these pages divide by the **governor-race total** (all governor candidates on the DOS returns; DOS reports no governor write-ins). Registration is the DOS Voter Registration Statistics for the Nov 8, 2022 Election and the Nov 3, 2026 General Election (certified). Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. These pages measure a pattern; they make no claim about intent, fraud or cause.

Method developed by Morissa Benson. It began with the **Cedar County audit in Nebraska** ([Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)): a small county where Democratic governor votes rose while Democratic registration fell. This wiki applies the same county-by-county arithmetic to all 67 Pennsylvania counties using Pennsylvania Department of State numbers only. The Pennsylvania constant is computed from Pennsylvania data only; no other state's constant is reused.

## Contents

New here? Start with the [plain-language guide (README)](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/README).

1. [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit): where the method began (Nebraska wiki)
2. [Reverse Math](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Reverse-Math): statewide, then all 67 counties (largest to smallest population), the Pennsylvania constant and regional constants
3. [Locked Pennsylvania Formula](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Locked-Pennsylvania-Formula): the equation, with a blank fill-in template and a worked example
4. [Floor and Ceiling](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Floor-and-Ceiling): floor and ceiling counties, the Texas-style over-ballot check, counties to narrow out
5. [Graphs](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Graphs): slope chart, stacked bars, ΔG by population order, constant scatter, ceiling/floor bars, over-ballot check
6. [Pennsylvania County PDF Information](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Pennsylvania-County-PDF-Information): all 67 counties in one downloadable PDF (registration, votes and ballots, 2022 vs 2026\*)

## Statewide at a glance

| Measure | 2022 (official) | 2026\* (unofficial) | Change |
|---|---|---|---|
| Democratic registration (DOS election-day statistics) | 4,046,694 | 3,887,465 | -159,229 (-3.9%) |
| Republican registration | 3,497,126 | 3,639,404 | +142,278 (+4.1%) |
| Total registration | 8,873,144 | 9,052,695 | +179,551 |
| Democratic governor votes (Shapiro both years) | 3,031,137 | 3,039,717\* | +8,580\* (+0.3%) |
| Republican governor votes (Mastriano 2022, Garrity 2026) | 2,238,477 | 1,914,345\* | -324,132\* |
| Governor-race total (all candidates) | 5,366,179 | 5,019,054\* | -347,125\* |
| **S** = Dem votes ÷ governor-race total | 56.49% | 60.56%\* | +4.08\* |
| **R** = Dem registration share | 45.61% | 42.94% | -2.66 |
| **G** = S − R | +10.88 | +17.62\* | **ΔG = +6.74\*** |

## Key findings (2026 unofficial\*)

- **ΔG is positive in all 67 counties**, from +3.28 (Perry) to +10.28 (Pike); mean +6.32, median +6.21.
- Democratic registration **share** fell in all 67 counties; the Democratic registration **count** fell in 63 (the 4 non-loss counties are Montgomery, Chester, Union and Snyder).
- **Pennsylvania constant (PA data only):** ΔG = +4.60 + 0.55 × registration-share drop (n = 67, slope 95% CI 0.29 to 0.81, R² 0.22). With 8 influential counties narrowed out: ΔG = +4.47 + 0.60 × drop (n = 59, R² 0.21).
- **Regional constants:** regions share one slope (p = 0.23 for different slopes) but not one intercept (p = 1.5e-05). Northeast / Lehigh Valley sits highest (intercept +6.30, mean ΔG +8.35).
- **Ceiling (highest ΔG):** Pike +10.28\*, Monroe +10.04\*, Greene +9.28\*, Mercer +9.17\*, Carbon +9.08\*. **Floor (lowest ΔG):** Perry +3.28\*, Cameron +3.83\*, Juniata +3.87\*, Crawford +3.91\*, Cumberland +4.25\*.
- **Baseline floor (most Republican baseline):** Fulton, Bedford, Potter, Jefferson, Somerset (2022 Dem vote share <= 10th percentile (29.54%) AND G2022 <= 25th percentile (+5.69)). **Baseline ceiling:** Philadelphia (2022 Democratic share 85.68%, registration share 75.35%).
- **Texas-style over-ballot check:** counties where Democratic + Republican governor votes exceed the count they are checked against: **2022: 0, 2026\*: 0** (against the governor-race total and against registered voters). DOS has no county ballots-cast figure for either year; statewide 2026\* D + R = 4,954,062 vs DOS "ballots counted" 5,061,731.

## Verification

Every figure for all 67 counties was checked in **two independent passes** against the raw DOS files before anything was published: Pass 1 **2,077 of 2,077** figures matched, Pass 2 **2,077 of 2,077** matched, **0 discrepancies** in either pass. Data, scripts and both pass reports: [https://github.com/mbenson8989/Pennsylvania-Election-Analysis](https://github.com/mbenson8989/Pennsylvania-Election-Analysis).

## Sources

| Data | Source |
|---|---|
| 2022 governor results by county (official) | DOS election returns, electionreturns.pa.gov, 2022 General Election (status O) |
| 2026 governor results by county (UNOFFICIAL) | DOS election returns, electionreturns.pa.gov, 2026 General Election (status U) |
| 2022 registration by party | DOS "2022 Voter Registration Statistics, November 8, 2022 Election" (PDF) |
| 2026 registration by party | DOS "2026 Voter Registration Statistics, November 3, 2026 General Election" (certified, PDF) |
| Population (sort order only) | U.S. Census Bureau Vintage 2025 county estimates, July 1, 2025 (co-est2025-alldata.csv); used for sort order only. |

---
**Related:** [Reverse Math](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Reverse-Math) · [Locked Pennsylvania Formula](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Locked-Pennsylvania-Formula) · [Floor and Ceiling](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Floor-and-Ceiling) · [Graphs](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Graphs) · [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
