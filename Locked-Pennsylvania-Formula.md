# Locked Pennsylvania Formula

> **\*2026 figures are UNOFFICIAL.** The Pennsylvania Department of State (DOS) election returns site (electionreturns.pa.gov) lists the November 3, 2026 General Election with status "U" (unofficial) as of Nov 19, 2026 11:52 AM CST; 2026 vote counts are not certified. 2022 figures are DOS official (certified) returns. Governor race. **Denominator:** DOS publishes no county-level "total ballots cast" for the 2022 or 2026 general election, so these pages divide by the **governor-race total** (all governor candidates on the DOS returns; DOS reports no governor write-ins). Registration is the DOS Voter Registration Statistics for the Nov 8, 2022 Election and the Nov 3, 2026 General Election (certified). Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. These pages measure a pattern; they make no claim about intent, fraud or cause.

Method origin: the [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit).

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
