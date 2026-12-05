<p align="center"><img src="https://github.com/smithoshayra-tech/smithoshayra-tech/raw/main/assets/banner.svg" alt="Sharon Smith, Business Analyst" width="100%"></p>

<p align="center"><img src="https://github.com/smithoshayra-tech/smithoshayra-tech/raw/main/assets/stats.svg" alt="6 end-to-end projects, public data, caveats stated beside each result, M.S. December 2026" width="100%"></p>

I take a public dataset, ask one question a team would actually ask, and answer it in SQL and Python, with the limits stated next to the result. Each project below has a plain-language finding, charts, code you can rerun, and a Limits section that says what the data cannot show.

**Stack:** Python · SQL (SQLite, MySQL, DuckDB) · pandas · statsmodels · scikit-learn · Power BI · Tableau · Excel  
**Reach me:** [LinkedIn](https://www.linkedin.com/in/sharon-smith-analyst) · smithnaoye@gmail.com · open to relocation

<p align="center"><img src="https://github.com/smithoshayra-tech/smithoshayra-tech/raw/main/assets/divider.svg" alt="" width="100%"></p>

## ✦ Selected work

<table>
<tr>
<td width="50%" valign="top">

### [Chicago procurement spend](https://github.com/smithoshayra-tech/Chicago-Procurement-Spend)
491,881 city payments, $121.6B. How much of it is direct vouchers to payees that could be procurement, and which definition of "contract award" can you trust?

**Finding:** the latest-revision award fails on 10 of the 12 largest contracts. The sum of revisions fails on none.

*SQL (DuckDB), Python, 2-page memo*

<a href="https://github.com/smithoshayra-tech/Chicago-Procurement-Spend"><img src="https://github.com/smithoshayra-tech/Chicago-Procurement-Spend/raw/main/docs/figures/fig2_award_definition.png" alt="Contract award definitions tested against the 12 largest contracts"></a>

</td>
<td width="50%" valign="top">

### [Auto loan delinquency and remarketing](https://github.com/smithoshayra-tech/Auto-Delinquency-Remarketing)
90+ day auto delinquency is at a record share of balances. Is it 2009 again?

**Finding:** no, but 38.1% of balances that hit 30 days late now reach 90+, the 4th highest of 94 quarters. Since mid-2024 the stock is rising mostly because loans stay delinquent longer.

*Python, public Fed data*

<a href="https://github.com/smithoshayra-tech/Auto-Delinquency-Remarketing"><img src="https://github.com/smithoshayra-tech/Auto-Delinquency-Remarketing/raw/main/outputs/figures/fig04_roll_rate.png" alt="Auto loan roll rate to 90+ days"></a>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Kentucky ICU capacity, 2020 to 2024](https://github.com/smithoshayra-tech/Kentucky-ICU-capacity-Analysis)
When patient volume surged, which hospitals ran out of room, and was Kentucky under more strain than its seven border states?

**Finding:** a typical Kentucky hospital ran ICU at 90%+ in 33.6% of weeks against 18.9% for border-state hospitals (95% CI on the gap: 7.6 to 22.2 points).

*SQL, Python, interactive HTML dashboard*

<a href="https://github.com/smithoshayra-tech/Kentucky-ICU-capacity-Analysis"><img src="https://github.com/smithoshayra-tech/Kentucky-ICU-capacity-Analysis/raw/main/outputs/figures/01_icu_occupancy_ky_vs_peers.png" alt="ICU occupancy, Kentucky vs border states"></a>

</td>
<td width="50%" valign="top">

### [OTR trucking cost and fuel pass-through](https://github.com/smithoshayra-tech/OTR-Trucking-Capacity-Cost)
How much of a diesel move shows up in trucking prices, and how fast?

**Finding:** about 0.22% per 1% diesel change within three months. The famous 0.91 year-over-year correlation is a trend artifact. On month-over-month changes, fuel explains 27%.

*SQL, Python, statsmodels*

<a href="https://github.com/smithoshayra-tech/OTR-Trucking-Capacity-Cost"><img src="https://github.com/smithoshayra-tech/OTR-Trucking-Capacity-Cost/raw/main/outputs/01_diesel_vs_trucking_prices.png" alt="Diesel and trucking prices, 2019 to 2026"></a>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Card fraud: review capacity](https://github.com/smithoshayra-tech/Card-Fraud-Risk-Monitor)
If a fraud team can review a small slice of transactions, which ones, and what is each extra review worth?

**Finding:** reviewing 1 in 200 transactions catches 110 of 131 test-period frauds (84%). A simple SQL rule at the same capacity finds 10.

*SQL, Python, 283,726 transactions*

<a href="https://github.com/smithoshayra-tech/Card-Fraud-Risk-Monitor"><img src="https://github.com/smithoshayra-tech/Card-Fraud-Risk-Monitor/raw/main/docs/images/frauds_caught_by_budget.png" alt="Frauds caught by review capacity"></a>

</td>
<td width="50%" valign="top">

### [ETSU retention and graduation vs. peers](https://github.com/smithoshayra-tech/Etsu-Retention-Outcomes)
How do ETSU's retention and six-year graduation rates compare with public peers since 2013?

**Finding:** the retention gap closed from 12 points to 2. Graduation still trails the regional median by 4.5 points.

*SQL, Python, Power BI tables, IPEDS*

<a href="https://github.com/smithoshayra-tech/Etsu-Retention-Outcomes"><img src="https://github.com/smithoshayra-tech/Etsu-Retention-Outcomes/raw/main/outputs/figures/model_error_by_year.png" alt="Model error by year"></a>

</td>
</tr>
</table>

<p align="center"><img src="https://github.com/smithoshayra-tech/smithoshayra-tech/raw/main/assets/divider.svg" alt="" width="100%"></p>

## ✦ How I work

- **One question per project.** If I can't say it in a sentence, I'm not ready to build it.
- **I test the definition before I trust the number.** In the Chicago project, three ways of defining a contract award gave three different answers, so I checked each against the largest contracts before reporting anything.
- **Negative results stay in.** My ICU forecast did not beat "next week equals this week." The README says so.
- **Limits sit next to the result.** Sample size, data age, and assumptions I made up (like review costs in the fraud project) are labeled as mine.
- **AI use is stated.** Where I used an AI assistant, the README says so, and I check the rules and definitions myself.

## ✦ Background

Before ETSU I worked as an analyst at Ghana Airports Company Limited, where I received the 2023 Award for Operational Excellence, and at Vaness Ventures in Ghana. At ETSU I teach AI literacy, data literacy and computational thinking, and build dashboards for student success. First Class Honours in Business Administration from KNUST.
