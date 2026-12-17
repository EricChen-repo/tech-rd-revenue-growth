# R&D Spending and Revenue Growth in Big Tech

### Business Task
Evaluate whether higher R&D spending is associated with higher revenue growth at large-cap tech companies, a question a finance analyst might ask as firms invest heavily in AI. 10-K filings don't break out AI spending, so R&D is used as a proxy for innovation investment.

The analysis answers three questions:
1. How do R&D and SG&A spending compare to revenue across 20 tech companies?
2. Is a company's R&D share of revenue related to its revenue growth the following year?
3. How do Amazon's R&D and SG&A spending compare to the sample average?

### Data Set
- Annual 10-K filings for 20 large-cap tech companies, fiscal years 2020-2025, from the [SEC EDGAR API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) (company facts endpoint).
- XBRL tags used: `ResearchAndDevelopmentExpense`, `SellingGeneralAndAdministrativeExpense` and `Revenue`. Where a company reports under a different tag, the fallbacks are `GeneralAdministrativeExpense` and `RevenueFromContractWithCustomerExcludingAssessedTax`.
- Values were standardized to billions of dollars. Derived columns: R&D to revenue ratio, SG&A to revenue ratio, and year-over-year growth of revenue, R&D and SG&A. A separate table holds the industry average for each year.

### Tools
- Python (pandas) for data extraction, transformation and analysis
- SQL for filtering to 10-K forms and building the ratio and growth columns
- plotnine for visualization
- SEC EDGAR API for the source data

### Key Findings
- **R&D intensity varies widely.** As a share of revenue, Snowflake spends the most (roughly 40%), Nvidia varies the most from year to year (about 10% to 27%), and Apple and Tesla spend the least (under about 10%).
- **SG&A is steadier.** Most companies spend roughly 10% of revenue or less on SG&A with little change across years. Palantir (about 15% to 40%) and IBM (about 30%) are the exceptions.
- **R&D share and next-year growth are only weakly related.** The correlation is $r \approx 0.25$ across 78 company-years, and about $0.27$ after removing two Nvidia observations with growth above 100%. R&D spending alone does not explain revenue growth.
- **Amazon's R&D grew faster than its peers'.** Amazon's R&D spending grew about 18% a year (30.6% in 2022, about 3% in 2024) while revenue grew about 11% a year. Its R&D-to-revenue ratio rose about 6.6% a year on average against 3.2% for the sample, roughly twice as fast, yet its R&D share of revenue (about 12% to 15%) is still in line with its peers'.
- **Across the sample,** the R&D-to-revenue ratio rose in 2022 and 2023 and slipped slightly in 2024 and 2025.

**Limits and next steps:** The analysis shows association, not causation. It covers 20 companies and 78 observations, with several observations per company. A year of low revenue can inflate a ratio, and no formal significance test was run. Next steps are a regression with company fixed effects, longer lags between spending and growth, and a significance test.

### Team
- Ethan Chu: pulled the EDGAR API data and analyzed expense-to-revenue ratios
- Eric Chen: extracted, transformed and loaded the data, ran the Amazon comparison, and wrote the abstract, introduction and summary
- Javier Martinez: analyzed the correlation between revenue and R&D expenses

### Report
- Read the full write-up: [STA141B Final Project Report](STA141B_Final_Project_Report.pdf)
