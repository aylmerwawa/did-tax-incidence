# Tax Incidence of Pass-Through Entity Taxation: A Symmetric DID from Taiwan

Who really pays when the government taxes business owners? This project estimates how taxes levied on owners of **pass-through entities** (sole proprietorships and partnerships, taxed at the owner's personal income tax rate) are shifted onto **employee wages**, using two opposite-direction Taiwanese tax reforms as a symmetric natural experiment. Team capstone for Public Finance (Soochow University, Spring 2026, team leader), graded "Excellent". Research design modeled on Risch (2020).

## Identification

Taiwan's tax history provides a rare **symmetric reversal**:

| Reform | Personal income tax (top rate) | Corporate income tax |
|---|---|---|
| 2015 "rich tax" | 40% → **45%** | 17% (unchanged) |
| 2018 reform | 45% → **40%** | 17% → **20%** |

Treatment intensity is the industry-level share of pass-through entities. The model is a two-way fixed effects DID:

$$\ln(Wage_{it}) = \alpha + \beta_1(Treat_i \times Post2015_t) + \beta_2(Treat_i \times Post2018_t) + \gamma_i + \delta_t + \epsilon_{it}$$

with industry and year fixed effects and **clustered standard errors** by industry. The sample is truncated at 2019 to avoid COVID-19 contamination.

![Tax rate trajectory](figures/tax_rate_trajectory.png)

## Data engineering

- Ministry of Finance business census (`data/tt30.xls`, 5 sheets stitched with pandas) — industry composition of legal forms;
- DGBAS wage platform export (`data/薪情平臺匯出資料_*.xlsx`) — industry-level regular wages;
- merged on Taiwan standard industry classification codes.

## Findings

![Parallel trends](figures/parallel_trends.png)

![Dynamic DID vs minimum wage](figures/dynamic_did_vs_minwage.png)

- **Parallel trends hold**: pre-2014 interaction coefficients are statistically indistinguishable from zero, even across minimum-wage hikes — ruling out the main confounder.
- **2018 tax cut: wages rebound +5.8%** (significant at 10%) in high pass-through industries relative to controls.
- **2015 tax hike: wages *rose* +3.1%** — the counterintuitive sign is explained by wage deductibility: the owner's marginal cost of 1 dollar of wages is (1 − τ), so a higher τ makes paying wages cheaper and incentivizes **income shifting** from taxable profit into wage expense.
- Policy takeaway: a blunt "rich tax" triggers avoidance distortions; the structured 2018 reform produced the cleaner wage response.

![Regression coefficients](figures/regression_coefficients.png)

## Repository layout

```
notebooks/did_analysis.ipynb   # data cleaning, baseline DID, dynamic DID (event study), all figures
data/                          # public government source data (MoF census, DGBAS wages)
figures/                       # parallel trends, dynamic DID vs minimum wage, coefficient plots, ...
report/final_report_zh.pdf     # full presentation write-up (Chinese)
```

## Reference

Risch, M. (2020). *Does Taxing Business Owners Affect Employees?* — methodological blueprint (US S-corporation surtax → Taiwan pass-through entities).
