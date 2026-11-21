# Graphs

> **\*2026 figures are UNOFFICIAL.** The Pennsylvania Department of State (DOS) election returns site (electionreturns.pa.gov) lists the November 3, 2026 General Election with status "U" (unofficial) as of Nov 19, 2026 11:52 AM CST; 2026 vote counts are not certified. 2022 figures are DOS official (certified) returns. Governor race. **Denominator:** DOS publishes no county-level "total ballots cast" for the 2022 or 2026 general election, so these pages divide by the **governor-race total** (all governor candidates on the DOS returns; DOS reports no governor write-ins). Registration is the DOS Voter Registration Statistics for the Nov 8, 2022 Election and the Nov 3, 2026 General Election (certified). Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. These pages measure a pattern; they make no claim about intent, fraud or cause.

Method origin: the [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit). All charts use the verified 67-county table; counties are in population order (largest to smallest) unless a chart says otherwise.

## 1. County slope chart

![Each line is one county, G 2022 to G 2026. G rose in all 67 counties; ceiling Pike and floor Perry highlighted.](https://raw.githubusercontent.com/mbenson8989/Pennsylvania-Election-Analysis/main/PA_Slope_G2022_to_G2026_County_Slope_Chart.png)

*Each line is one county, G 2022 to G 2026\*. G rose in all 67 counties; ceiling Pike and floor Perry highlighted.*

## 2. Stacked bars

![2022 Democratic share plus the 2022 → 2026 change, all 67 counties in population order.](https://raw.githubusercontent.com/mbenson8989/Pennsylvania-Election-Analysis/main/PA_governor_stacked_share_by_population.png)

*2022 Democratic share plus the 2022 → 2026\* change, all 67 counties in population order.*

![Vote-share change (above the line) and Democratic registration-share loss (below the line); black dots are ΔG.](https://raw.githubusercontent.com/mbenson8989/Pennsylvania-Election-Analysis/main/PA_governor_stacked_share_with_Dem_registration_loss_by_population.png)

*Vote-share change (above the line) and Democratic registration-share loss (below the line); black dots are ΔG\*.*

## 3. ΔG by population order

![All 67 counties in population order, colored by region. Floor: Perry (+3.28). Ceiling: Pike (+10.28).](https://raw.githubusercontent.com/mbenson8989/Pennsylvania-Election-Analysis/main/PA_deltaG_by_county_population_order_-_floor_Perry_ceiling_Pike.png)

*All 67 counties in population order, colored by region. Floor: Perry (+3.28\*). Ceiling: Pike (+10.28\*).*

## 4. Pennsylvania constant

![ΔG against the registration-share drop, colored by region, marker size by population. Line: ΔG = +4.60 + 0.55 × drop (R² 0.22, n = 67).](https://raw.githubusercontent.com/mbenson8989/Pennsylvania-Election-Analysis/main/PA_DeltaG_vs_Registration_Share_Drop_PA_Constant.png)

*ΔG\* against the registration-share drop, colored by region, marker size by population. Line: ΔG = +4.60 + 0.55 × drop (R² 0.22, n = 67).*

## 5. Vote-share bars sorted by 2022 Democratic share

![All 67 counties sorted by 2022 Democratic vote share. Blue is 2022; orange is the 2026 gain (red = loss; Cameron only).](https://raw.githubusercontent.com/mbenson8989/Pennsylvania-Election-Analysis/main/PA_governor_2022_Dem_share_vs_gain_bar_chart.png)

*All 67 counties sorted by 2022 Democratic vote share. Blue is 2022; orange is the 2026\* gain (red = loss; Cameron only).*

## 6. Ceiling and floor counties

![Top 5 and bottom 5 ΔG counties, population order.](https://raw.githubusercontent.com/mbenson8989/Pennsylvania-Election-Analysis/main/PA_Ceiling_and_Floor_Counties_DeltaG_by_Population.png)

*Top 5 and bottom 5 ΔG\* counties, population order.*

## 7. Texas-style over-ballot check

![(D + R) ÷ governor-race total (top) and ÷ registered voters (bottom), both years. No county crosses 100%.](https://raw.githubusercontent.com/mbenson8989/Pennsylvania-Election-Analysis/main/PA_over_ballot_check_dem_plus_rep.png)

*(D + R) ÷ governor-race total (top) and ÷ registered voters (bottom), both years. No county crosses 100%.*

## 8. Share equation (S vs D)

![S = m × (D/100) + b for all 67 counties: 2022 S = 11.76 × (D/100) +4.66; 2026 S = 20.33 × (D/100) +8.73.](https://raw.githubusercontent.com/mbenson8989/Pennsylvania-Election-Analysis/main/PA_Share_Equation_S_vs_D_Forward_Fit.png)

*S = m × (D/100) + b for all 67 counties: 2022 S = 11.76 × (D/100) +4.66; 2026\* S = 20.33 × (D/100) +8.73.*


---
**Related:** [Reverse Math](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Reverse-Math) · [Floor and Ceiling](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Floor-and-Ceiling) · [Locked Pennsylvania Formula](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Locked-Pennsylvania-Formula) · [Home](https://github.com/mbenson8989/Pennsylvania-Election-Analysis/wiki/Home) · [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
