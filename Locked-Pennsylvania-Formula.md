# Locked Pennsylvania Formula

> **\*2026 figures are UNOFFICIAL.** The Pennsylvania Department of State (DOS) election returns site (electionreturns.pa.gov) lists the November 3, 2026 General Election with status "U" (unofficial) as of Nov 19, 2026 11:52 AM CST; 2026 vote counts are not certified. 2022 figures are DOS official (certified) returns. Governor race. **Denominator:** DOS publishes no county-level "total ballots cast" for the 2022 or 2026 general election, so these pages divide by the **governor-race total** (all governor candidates on the DOS returns; DOS reports no governor write-ins). Registration is the DOS Voter Registration Statistics for the Nov 8, 2022 Election and the Nov 3, 2026 General Election (certified). Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. These pages measure a pattern; they make no claim about intent, fraud or cause.

Method origin: the [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit).

## Pennsylvania equation (final fitted)

**Pennsylvania equation: ΔG = +4.60 + 0.55 × (Democratic registration-share drop, points)**

This is the **locked (primary) Pennsylvania equation**: ordinary least squares across **all 67 counties**, the same all-county fit of ΔG on the registration-share drop used to set each state's own constant. Pennsylvania data only.

| Term | Meaning | Units |
|---|---|---|
| ΔG | G 2026\* − G 2022, where G = S − R (see [The equation](#the-equation)) | percentage points |
| Registration-share drop | R 2022 − R 2026 (Democratic registered ÷ total registered × 100; positive = share fell) | percentage points |
| +4.60 (constant) | Expected ΔG in a county whose Democratic registration share did not change | percentage points |
| 0.55 (multiplier) | Added ΔG for each 1 point of registration-share drop | points of ΔG per point of drop |

| Fit | Constant (95% CI) | Multiplier (95% CI) | n | R² |
|---|---|---|---|---|
| **Locked: all 67 counties** | **+4.60** (+3.72 to +5.48) | **0.55** (0.29 to 0.81) | 67 | 0.22 |
| Sensitivity: 8 narrowed-out counties removed | +4.47 (+3.43 to +5.52) | 0.60 (0.29 to 0.91) | 59 | 0.21 |

Narrowed-out counties: Philadelphia, Montgomery, Delaware, Chester, Lackawanna, Fayette, Fulton, Cameron (reasons on [Floor and Ceiling](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Floor-and-Ceiling#counties-to-narrow-out)).

**Regional variant (supplementary, not the locked equation):** one shared multiplier **0.60** with regional constants: Northeast / Lehigh Valley +6.30; Southeast (Philadelphia + collar) +4.76; South Central +4.45; Central / T (rest of state) +3.97; Southwest +3.72 (R² 0.50). See [Reverse Math, Step 4](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Reverse-Math#step-4-regional-constants).

**Worked example (Pike):** registration-share drop 3.18 → expected ΔG = +4.60 + 0.55 × 3.18 = **+6.35**; actual ΔG = **+10.28\*** (2026 unofficial), +3.93 above the line. Computed from unrounded values.

## Pennsylvania share equation (S = m × D/100 + b)

The share version of the locked formula, fitted by ordinary least squares across **all 67 counties**, Pennsylvania DOS data only:

- **D** = Democratic registration share, percent (0–100): Democratic registered ÷ total registered × 100 (DOS election-day registration statistics)
- **S** = surplus, percentage points: Democratic governor vote share (Democratic votes ÷ governor-race total × 100) minus D. This is the same number as **G** below.

**2026\* Pennsylvania share equation: S = 20.33 × (D/100) +8.73**

**2022 Pennsylvania share equation: S = 11.76 × (D/100) +4.66**

| Year | Multiplier m | Offset b | R² | Mean absolute residual | Largest residual | Counties within ±2 / ±5 pts | n |
|---|---|---|---|---|---|---|---|
| 2022 (official) | 11.76 | +4.66 | 0.07 | 3.54 pts | Fayette -11.32 | 28 / 49 | 67 |
| 2026\* (unofficial) | 20.33 | +8.73 | 0.24 | 3.06 pts | Fayette -9.22 | 22 / 55 | 67 |

**Worked example (Philadelphia, 2026\*):** D = 71.34 → predicted S = 20.33 × 0.7134 +8.73 = **+23.24**; actual S = **+17.76\***; residual -5.48. Computed from unrounded values.

How well it fits: registration share explains about 7% (2022) and 24% (2026\*) of the county-to-county differences in S, so the line is a weak predictor for any single county; the typical county sits about 3 points off it. Fayette is the farthest below the line in both years. The line moved up and steepened from 2022 to 2026\* (the ΔG equation above measures that change directly).

Verified two ways: an independent script re-parsed the raw DOS files and refit the line with exact arithmetic; it matches the main analysis (statsmodels on the verified county table) to within 1e-9 for m, b and R² in both years, and every county residual matches the values behind the charts. Report: [verification/share_fit_check.json](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/blob/main/verification/share_fit_check.json).

![S against D for all 67 counties with the fitted share line, 2022 (left) and 2026 (right); largest residual (Fayette) labeled.](https://raw.githubusercontent.com/mbenson8989/Pennsylvania-Election-Analysis/main/PA_Share_Equation_S_vs_D_Forward_Fit.png)

*S against D for all 67 counties with the fitted share line, 2022 (left) and 2026\* (right); largest residual (Fayette) labeled.*

## The equation

- **S** (Democratic vote share) = Democratic governor votes ÷ governor-race total (all candidates) × 100. *The brief calls for total ballots cast; DOS publishes no county ballots-cast figure for the 2022 or 2026 general election, so the governor-race total stands in. Nebraska found the two denominators give nearly identical ΔG (r = 0.999).*
- **R** (Democratic registration share) = Democratic registered voters ÷ total registered voters × 100 (DOS election-day registration statistics)
- **G** = S − R
- **ΔG** = G(2026) − G(2022) = (S2026 − S2022) − (R2026 − R2022)
- **Reverse step (registration-loss subtraction):** residual = ΔG − (R2022 − R2026) = vote-share surplus
- **Implied injected/offset votes** = residual × 2026 governor-race total ÷ 100
- **Gap in votes:** D2026 − D2022 × (RegDem2026 ÷ RegDem2022)
- **Pennsylvania constant (PA data only):** ΔG = +4.60 + 0.55 × (R2022 − R2026); narrowed: +4.47 + 0.60 × drop

## Blank template

| Line | Item | 2022 | 2026\* |
|---|---|---|---|
| 1 | Democratic governor votes | ______ | ______ |
| 2 | Governor-race total (all candidates) | ______ | ______ |
| 3 | S = line 1 ÷ line 2 × 100 | ______ | ______ |
| 4 | Democratic registered voters (DOS election statistics) | ______ | ______ |
| 5 | Total registered voters | ______ | ______ |
| 6 | R = line 4 ÷ line 5 × 100 | ______ | ______ |
| 7 | G = line 3 − line 6 | ______ | ______ |
| 8 | ΔG = G 2026 − G 2022 | | ______ |
| 9 | Registration-share change = R 2026 − R 2022 | | ______ |
| 10 | Did Democratic registration fall? (line 4: 2026 < 2022) | | Yes / No |
| 11 | If yes: residual = line 8 − \|line 9\| | | ______ |
| 12 | If yes: implied votes = line 11 × line 2 (2026) ÷ 100 | | ______ |
| 13 | Gap in votes = D2026 − D2022 × (line 4 2026 ÷ line 4 2022) | | ______ |
| 14 | Expected ΔG from PA constant = 4.60 + 0.55 × (−line 9) | | ______ |

## Rules for using this formula

1. **If a county lost Democratic registration, run the residual step** (lines 11–12). 63 of 67 Pennsylvania counties did. **Non-loss counties** (Montgomery, Chester, Union, Snyder gained registered Democrats) skip lines 11–12 and get raw numbers only; their registration *share* still fell because total registration grew faster.
2. **The starting point is different in every state.** Pennsylvania's constant comes from Pennsylvania DOS files only. Compare Pennsylvania counties against Pennsylvania's own range (+3.28 to +10.28), not against another state's figures.
3. **Always pull out the ceiling and floor counties.** In Pennsylvania the ceiling is Pike (+10.28\*) and the floor is Perry (+3.28\*). See [Floor and Ceiling](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Floor-and-Ceiling).

## Worked example: Pike (ceiling county)

| Line | Item | 2022 | 2026\* |
|---|---|---|---|
| 1 | Democratic governor votes | 10,339 | 11,699\* |
| 2 | Governor-race total | 25,133 | 24,253\* |
| 3 | S | 41.14 | 48.24\* |
| 4 | Democratic registered | 14,285 | 13,719 |
| 5 | Total registered | 44,667 | 47,641 |
| 6 | R | 31.98 | 28.80 |
| 7 | G | +9.16 | +19.44\* |
| 8 | ΔG | | +10.28\* |
| 9 | Registration-share change | | -3.18 |
| 10 | Registration fell? | | Yes |
| 11 | Residual | | +7.10\* |
| 12 | Implied votes | | +1,722\* |
| 13 | Gap in votes | | +1,770\* |
| 14 | Expected ΔG from PA constant | | +6.35 (actual is +3.93 above) |

Residual and implied votes are computed from unrounded shares.

---
**Related:** [Reverse Math](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Reverse-Math) · [Floor and Ceiling](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Floor-and-Ceiling) · [Graphs](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Graphs) · [Home](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Home) · [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
