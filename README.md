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

## References

1. C. Thapa, J. W. Tang, A. Abuadbba, Y. Gao, S. Camtepe, S. Nepal, M. Almashor and Y. Zheng, "Evaluation of Federated Learning in Phishing Email Detection," *Sensors*, vol. 23, no. 9, p. 4346, 2023. https://doi.org/10.3390/s23094346

**Data**

2. B. Klimt and Y. Yang, "The Enron Corpus: A New Dataset for Email Classification Research," *ECML*, 2004.
3. The Apache SpamAssassin Project, "SpamAssassin Public Corpus," 2003. https://spamassassin.apache.org/old/publiccorpus/
4. J. Nazario, "The Online Phishing Corpus," 2004–2025. https://monkey.org/~jose/phishing/
5. D. Radev, "CLAIR Collection of Fraud Email," ACL Data and Code Repository, ADCR2008T001, 2008.
6. A. I. Champa, M. F. Rabbi and M. F. Zibran, "Curated Datasets and Feature Analysis for Phishing Email Detection with Machine Learning," *IEEE ICMI*, 2024. https://doi.org/10.1109/ICMI60790.2024.10585821
7. R. Toth, T. Bisztray and N. Gruschka, "The Phish, the Spam, and the Valid: Generating Feature-Rich Emails for Benchmarking LLMs," arXiv:2511.21448, 2026.
