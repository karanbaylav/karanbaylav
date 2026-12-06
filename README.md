# Karan Baylav

Bocconi graduate (BSc International Politics and Government, October 2026), based in Milan. I use data and statistics to answer practical questions about credit risk, financial markets and public policy. I'm looking for an internship in Italy that starts now, and I'm open to any location in the country.

## About me

- Studied at Bocconi University, with a semester at Esade Business School in Barcelona (Financial Modeling, Data Analytics with Python, Data Analysis)
- About 65 of my 180 Bocconi credits are in economics, finance and statistics
- Founded an AI investment assistant for Turkish retail investors (Fynco), where I led market research and the business model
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

- **Thesis, NIS2 implementation in the EU:** built an original dataset covering the 27 member states to study why countries implement the same EU cybersecurity rules differently. Statistical models and robustness checks compare competing explanations.
- **The Profit Curve, interest rates and U.S. bank profitability, 2001-2023 (Esade):** analysed about 640,000 bank-quarter observations with econometric and machine-learning methods and presented the drivers with data visualisation.
- **Barcelona housing prices:** price model comparing OLS, random forest and XGBoost, with SHAP to explain the predictions.
- **Milan Airbnb:** SQL analysis project.

## Experience

- **Co-founder and Head of Business Strategy, Fynco Yatirim (May-Sep 2026):** market and user research, competitor analysis, willingness-to-pay research and a three-revenue-line business model for an AI investment assistant. The venture ended after a co-founder disagreement.
- **Summer intern, Arts and Events, Arkas Holding (Jul-Sep 2024):** helped open a new art centre and made social media materials.
- **Summer intern, Non-Fiction Production, BluTV, Warner Bros. Discovery
