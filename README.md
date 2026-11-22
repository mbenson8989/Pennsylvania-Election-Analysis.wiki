# Start Here: What This Pennsylvania Analysis Is (Plain-Language Guide)

Welcome! If you've never seen this project before, this page is for you. It takes a few minutes to read and explains what you're looking at, where the numbers came from, and how to check them yourself.

> **\*A quick note on the asterisks:** any 2026 number marked with \* is **unofficial**. The Pennsylvania Department of State had not certified the November 3, 2026 results when this analysis was run, so those vote counts can still change. The 2022 numbers are official, certified results.

## Where the numbers come from

**All data and numbers come directly from the Pennsylvania Department of State's official website.** Nothing was estimated, borrowed from another state, or taken from a news outlet or third party. The sources are:

- **Governor results by county, 2022 and 2026\*:** the Department of State's official election returns site, [electionreturns.pa.gov](https://www.electionreturns.pa.gov/).
- **Registered voters by party, 2022:** the Department of State's [2022 Voter Registration Statistics (PDF)](https://www.pa.gov/content/dam/copapwp-pagov/en/dos/resources/voting-and-elections/voting-and-election-statistics/voter-registration-statistics/2022%20Election%20VR%20Statistics.pdf).
- **Registered voters by party, 2026:** the Department of State's [certified 2026 General Election Voter Registration Statistics (PDF)](https://www.pa.gov/content/dam/copapwp-pagov/en/dos/resources/voting-and-elections/voting-and-election-statistics/voter-registration-statistics/certified%20voter%20registration%20stats%20general%20election%202026%20-%20final.pdf).

The only non-election number used anywhere is **county population**, from the [U.S. Census Bureau](https://www2.census.gov/programs-surveys/popest/datasets/2020-2025/counties/totals/co-est2025-alldata.csv). It's used only to list counties from largest to smallest. It doesn't enter any calculation.

## See the data for yourself

You don't have to take anyone's word for it. The **Pennsylvania County PDF** is in the sidebar on the right. It lists all 67 counties in one table: Democratic registration, Democratic votes and total votes for 2022 and 2026\*, and how each one changed.

- [Pennsylvania County PDF Information](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Pennsylvania-County-PDF-Information) explains each column.
- [Download the PDF directly](https://raw.githubusercontent.com/mbenson8989/Pennsylvania-Election-Analysis/main/pdf/Pennsylvania_67_County_Democratic_Registration_and_Vote_Change.pdf)

## What this is, and what it isn't

This analysis is a **hypothesis, not a settled conclusion**. It points to patterns in the official numbers that raise questions worth asking. It does not prove fraud, and it says nothing about who did what or why.

If election manipulation exists, it is likely **multifaceted**, meaning several methods working together rather than one single trick. This analysis is **one lens** on that larger question. It looks at a single kind of pattern: how votes line up with voter registration, county by county. Other lenses, such as audits, records requests, and on-the-ground observation, would be needed to explain any pattern found here.

## The story behind the numbers

Numbers alone don't tell you why someone went looking. Morissa's hypothesis write-up tells the story of what she thinks is going on and why this method matters, so the figures on these pages have context:

**[Read Morissa's hypothesis write-up: The Election Equation. And Plan (Nov 21, 2026)](https://moebenson.substack.com/p/the-election-equation-and-plan)**

The method began in Nebraska, with an audit of a single small county. That is the [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit), where Democratic votes for governor went up even though the number of registered Democrats went down.

## What you're looking at: the method in plain terms

The method is called **reverse-factoring**: you start from the final results and work backward to see what they imply. It takes three steps.

**1. Compare votes to registration, county by county.** For each county, take the share of governor votes that went to the Democratic candidate. Then subtract the share of registered voters who are Democrats. The difference is called the **gap**, or **G**. A positive gap means the Democratic candidate got a bigger share of the vote than Democrats' share of registered voters.

**2. See how the gap changed from 2022 to 2026\*.** Subtract the 2022 gap from the 2026\* gap. That change is called **ΔG** ("delta G"; the Greek letter Δ just means "change in").

**3. Work backward to votes.** Some of that change could simply come from fewer registered Democrats, so that part is subtracted out. Whatever is left over is turned back into a number of votes, to show roughly how many votes the change represents.

### What the Pennsylvania numbers show

Statewide, using official figures for 2022 and unofficial figures for 2026\*:

| | 2022 | 2026\* |
|---|---|---|
| Registered Democrats | 4,046,694 | 3,887,465 |
| Democratic votes for governor (Josh Shapiro both years) | 3,031,137 | 3,039,717\* |
| Democratic share of the governor vote | 56.49% | 60.56%\* |
| Democratic share of registered voters | 45.61% | 42.94% |
| Gap (G) | +10.88 points | +17.62 points\* |

- There were **159,229 fewer registered Democrats** in 2026, yet the Democratic candidate received **8,580\* more votes**.
- The gap grew by **ΔG = +6.74 points\*** statewide.
- **The gap grew in all 67 counties.** The smallest increase was Perry County (+3.28\*) and the largest was Pike County (+10.28\*).
- Worked backward (step 3), the statewide change works out to about **204,657\* votes** more than registration alone would suggest. That figure describes the size of the pattern. It is not a count of any particular ballots.
- **Over-ballot check:** no county had more Democratic plus Republican votes than it had registered voters, in either year.

### How Morissa derived these numbers

1. The raw files were downloaded straight from the Department of State's site and saved unchanged.
2. Each county's figures were calculated with the steps above. Every county was handled the same way, and only Pennsylvania's own data was used.
3. **Two independent verification passes** were run before anything was published. Each pass re-read the original Department of State files in a different way and recalculated every figure from scratch. Both passes matched **2,077 of 2,077** figures (67 counties × 31 figures each), with **0 discrepancies**.
4. The county PDF got its own check as well: all **1,360 of 1,360** cells were compared with figures recalculated from the raw Department of State files, and every one matched.

One honest limitation: the Department of State doesn't publish a "total ballots cast" figure for each county. So these pages use the total votes cast in the governor race as the closest available measure.

## Where to go next

- [Home](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Home): the statewide summary and key findings
- [Reverse Math](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Reverse-Math): the full calculation for every county
- [Floor and Ceiling](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Floor-and-Ceiling): the counties with the smallest and largest changes
- [Locked Pennsylvania Formula](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Locked-Pennsylvania-Formula): the fitted equation
- [Graphs](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Graphs): charts of the same numbers
- [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit): where the method began
- All data, scripts and verification reports: [the GitHub repository](https://github.com/mbenson8989/Pennsylvania-Election-Analysis)
