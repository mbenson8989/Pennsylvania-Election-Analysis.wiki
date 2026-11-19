# Pennsylvania County PDF Information

> **\*2026 figures are UNOFFICIAL.** The Pennsylvania Department of State (DOS) election returns site (electionreturns.pa.gov) lists the November 3, 2026 General Election with status "U" (unofficial) as of Nov 19, 2026 11:52 AM CST; 2026 vote counts are not certified. 2022 figures are DOS official (certified) returns. Governor race. **Denominator:** DOS publishes no county-level "total ballots cast" for the 2022 or 2026 general election, so these pages divide by the **governor-race total** (all governor candidates on the DOS returns; DOS reports no governor write-ins). Registration is the DOS Voter Registration Statistics for the Nov 8, 2022 Election and the Nov 3, 2026 General Election (certified). Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. These pages measure a pattern; they make no claim about intent, fraud or cause.

Method origin: the [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit).

This 4-page PDF covers all 67 Pennsylvania counties, 2022 vs 2026\*, modeled on Nebraska's 93-county summary PDF. For each county it lists Democratic registration, Democratic governor votes and total ballots for both years, with each change as a number and a percent, plus the Democratic share of ballots and of registration. Counties are sorted by **2026 Democratic share of registration, highest first** (Philadelphia first, 71.3%). A **Statewide total** row closes each table. The residual and reverse-math results are on [Reverse Math](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Reverse-Math) and [Floor and Ceiling](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Floor-and-Ceiling).

**[Download the 67-County PDF (raw)](https://raw.githubusercontent.com/mbenson8989/Pennsylvania-Election-Analysis/main/pdf/Pennsylvania_67_County_Democratic_Registration_and_Vote_Change.pdf)** · [View the file on GitHub](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/blob/main/pdf/Pennsylvania_67_County_Democratic_Registration_and_Vote_Change.pdf)

## Columns

**Pages 1–2: registration, votes and ballots**

| Column | Meaning |
|---|---|
| Dem Reg Share 2026 % | Democratic registered voters ÷ all registered voters, Nov 3, 2026 (the sort key) |
| Dem Reg 2022 (Nov 8) / Dem Reg 2026 (Nov 3) | Democratic registered voters, DOS election statistics |
| Reg Change # / Reg Change % | 2026 minus 2022, and that change as a percent of 2022 |
| Dem Gov Votes 2022 / 2026\* | Votes for the Democratic governor candidate (Shapiro both years) |
| Vote Change # / Vote Change % (on 2022 base) | 2026\* minus 2022, and as a percent of 2022 |
| Total Ballots 2022 / 2026\* | **Governor-race total** (all governor candidates); DOS publishes no county total ballots cast for either election |
| Ballot Change # / Ballot Change % | 2026\* minus 2022, and as a percent of 2022 |

Row shading: blue = Democratic registration rose; orange = Democratic governor votes fell; purple = both (Snyder).

**Pages 3–4: shares**

| Column | Meaning |
|---|---|
| Dem Share of Ballots 2022 % / 2026\* % | Democratic governor votes ÷ total ballots (governor-race total) |
| Change (pts) | 2026\* share minus 2022 share, percentage points |
| Dem Share of Registration 2022 % / 2026 % | Democratic registered ÷ all registered |
| Total Registered 2022 (Nov 8) / 2026 (Nov 3) | All registered voters |

## Sources

- Votes: PA Department of State election returns (electionreturns.pa.gov); 2022 official, 2026 **UNOFFICIAL** (status "U", checked Nov 19, 2026 5:01 PM CST).
- Registration: DOS Voter Registration Statistics, Nov 8, 2022 Election and Nov 3, 2026 General Election (certified).
- **Cell-by-cell check against the raw DOS files:** before publishing, a separate script re-parsed the raw DOS files (results-site county files and the two registration PDFs), recomputed every figure, read every cell back out of this PDF, and compared them at the printed decimal: **1,360 of 1,360 cells matched, 0 mismatches**; county sort order and statewide totals (equal to the DOS registration Total rows and the DOS 2022 statewide official totals) also checked. Report: [verification/pdf_cell_check_raw.json](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/blob/main/verification/pdf_cell_check_raw.json).

---
**Related:** [Home](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Home) · [Floor and Ceiling](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Floor-and-Ceiling) · [Reverse Math](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Reverse-Math) · [Locked Pennsylvania Formula](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Locked-Pennsylvania-Formula) · [Graphs](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Graphs) · [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
