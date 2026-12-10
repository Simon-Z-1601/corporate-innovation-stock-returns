# Corporate Innovation and Future Stock Returns

An ACCT 3112 group project for Accounting Data Management and Analytics at the University of Hong Kong. [Read the full report](https://simon-z-1601.github.io/corporate-innovation-stock-returns/) or [view the R Markdown source](report.Rmd).

## Research questions

1. Is higher prior-year R&D spending associated with more U.S. utility patent grants in the following calendar year?
2. Is a higher grant count associated with better subsequent 12-month market-adjusted stock returns after accounting for R&D intensity and firm characteristics?

## Data and methods

The study combines 2011–2019 grant records and patent-to-firm links from WRDS U.S. Patents, financial statements and company information from Compustat, and security, market, and delisting returns from CRSP. The two samples contain 20,652 and 11,021 firm-year observations, respectively, and include firm-years with zero observed grants.

The analysis links the sources at firm-year level, screens for complete inputs, trims the tails of continuous model variables, and estimates ordinary least squares regressions with year and industry indicators. The return model measures the firm’s compounded return less the compounded market return from July of the year after the patent grant through the following June. Firm returns incorporate observed delisting returns.

## Main findings

- An additional US$10 million in prior-year R&D spending was associated with about 1.16 more utility patent grants in the following year in the full model.
- Ten additional patent grants were associated with a 0.58 percentage-point increase in subsequent 12-month market-adjusted returns in the full model. Its adjusted R² was about 0.041.

The estimates describe associations within the study samples. They have limited predictive power for individual firms’ returns.

## Source and data access

`index.html` is the rendered report. The analysis in `report.Rmd` requires R, R Markdown, and the original licensed extracts. If you have authorized access to those extracts, set `ACCT3112_DATA_DIR` to their directory or place them in a local `data/` directory alongside `report.Rmd`, then run `rmarkdown::render("report.Rmd", output_format = "html_document")`. The repository contains the source and report output only.
