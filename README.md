# Karan Baylav

Bocconi graduate (BSc International Politics and Government, October 2026), based in Milan. I use data and statistics to answer practical questions about credit risk, financial markets and public policy. I'm looking for an internship in Italy that starts now, and I'm open to any location in the country.

## About me

- Studied at Bocconi University, with a semester at Esade Business School in Barcelona (Financial Modeling, Data Analytics with Python, Data Analysis)
- About 65 of my 180 Bocconi credits are in economics, finance and statistics
- Long-term interest: data and analytics for finance and football
- Improving my Italian (B1 now, working towards B2)

## Featured project: Lending Club credit risk

**[lending-club-credit-risk](https://github.com/karanbaylav/lending-club-credit-risk)**: did Lending Club price risk correctly, and how well can public data predict default?

| Stage | What I built | Main finding |
|---|---|---|
| 1-2. Data and vintages | Cleaned 2.26M loans (2007-2018), vintage default curves, realised-return calculation | Risky-grade loans from 2015-16 defaulted faster. Grades C to G earned less than A and B |
| 3. Scorecard | Default scorecard with weight-of-evidence bins, tested out of time on 2016-17 loans | Gini 0.30 against 0.40 for Lending Club's own sub-grade. Predictions fall below observed default rates after 2014 |
| 4. Hazard model | Monthly default model on 7.75M loan-months, with and without unemployment and T-bill rates | Macro variables add little out-of-time accuracy, and the unemployment link points the wrong way |
| 5. Expected credit loss | Scenario-weighted, IFRS 9-style estimate with staging, prepayment and sensitivity analysis | About 8% of exposure under my assumptions (illustrative, not a real provision) |

Every number is reproduced by one command, every rule is written down before the results, and the code has unit tests. Stages 6-7 (profit-based approval cutoff, model risk) are next.

## Other projects

| Project | What it does | Stack |
|---|---|---|
| [NIS2 implementation across the EU27](https://github.com/karanbaylav/nis2-implementation-eu27) | Undergraduate thesis. Tests whether general administrative capacity or cyber-specific governance explains why member states transposed the NIS2 Directive at different speeds, using an original, hand-verified dataset covering all 27 member states | Python, survival and ordinal models |
| [The Profit Curve](https://github.com/karanbaylav/profit-curve-bank-profitability) | Tests whether U.S. bank profitability is an inverted-U function of the Federal Funds Rate, on about 640,000 bank-quarter observations, 2001-2023 | Python, panel fixed effects, Lasso, gradient boosting, SHAP |
| [What sets the price of a Barcelona flat?](https://github.com/karanbaylav/barcelona-housing-price-ml) | Explains and predicts about 46,000 Idealista asking prices: regression vs random forest vs XGBoost (R-squared 0.84 to 0.91 on held-out flats), with SHAP showing the centre premium | Python, statsmodels, scikit-learn, XGBoost, SHAP |
| [Milan Airbnb market analysis](https://github.com/karanbaylav/milan-airbnb-sql) | SQL analysis of Inside Airbnb data for Milan: July 2019 compared with September 2026, with data rules written before the results and a December 2025 replication | SQL (DuckDB), Python |

## Skills

- **Languages and data:** Python (pandas, NumPy, scikit-learn, XGBoost, statsmodels), SQL (DuckDB), Excel, Power BI
- **Methods:** logistic and hazard models, scorecards, out-of-time validation, panel regression, random forest and XGBoost, SHAP, vintage analysis, scenario analysis
- **Other:** financial modelling, policy evaluation, report writing
- **Spoken languages:** Turkish (native), English (C2), Italian (B1), Spanish (B1)

## Contact

[LinkedIn](https://www.linkedin.com/in/karan-baylav)
