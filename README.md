# Cluster-Aware Federated Phishing Detection

Group 5, Data Mining course project.

**Team:** [names]

## Abstract

[Add from the report]

## Repository structure

    config.json     shared settings (seed 123, 8 clients, alphas, rounds, K range)
    src/            code for each phase (01 to 08)
    results/        result tables (CSV)
    figures/        plots used in the report
    data/          
    embeddings/     
    families/       family assignments
    predictions/ 

## Data
`data/emails.parquet` holds the cleaned email table (text, label, source, family, split), 35,874 emails. URLs and email addresses are masked as [URL] and [EMAIL].

| Source | Label | Train | Val | Test | AI orig. | AI test | Total |
|---|---|---|---|---|---|---|---|
| Enron | Legit | 6,823 | 967 | 1,949 | – | – | 9,739 |
| SpamAssassin | Legit | 2,775 | 394 | 794 | 156 | – | 4,119 |
| Nazario | Phish | 3,444 | 460 | 917 | 1,061 | – | 5,882 |
| 419 fraud | Phish | 2,245 | 283 | 630 | 8 | – | 3,166 |
| PhishFuzzer | Legit | – | – | – | – | 6,481 | 6,481 |
| PhishFuzzer | Phish | – | – | – | – | 6,487 | 6,487 |
| **Total** | | 15,287 | 2,104 | 4,290 | 1,225 | 12,968 | 35,874 |

## Results

The result tables are in `results/` and the full discussion is in the report.

## Reference

-  Thapa et al., "Evaluation of Federated Learning in Phishing Email Detection," Sensors, 2023.
