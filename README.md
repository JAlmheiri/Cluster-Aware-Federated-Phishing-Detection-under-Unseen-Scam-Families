# Cluster-Aware Federated Phishing Detection

Group 5, Data Mining course project.

**Team:** 

Jawaher Almheiri
U26104622@sharjah.ac.ae

Lojain Al Kaddah
U25200327@sharjah.ac.ae

Maitha Alawadhi
U25200153@sharjah.ac.ae

Reena Sabouh
U26104620@sharjah.ac.ae

## Abstract

Federated learning for phishing detection often fo-
cuses on characterizing data in terms of client data distributions.
In this work, we specifically investigate the performance of feder-
ated phishing detectors when certain types of attacks are absent
in the training data in any client. We implemented an existing fed-
erated phishing detection approach using a smaller classifier on
top of sentence embeddings. We also grouped the phishing emails
into six scam families using k-means and showed that similar
families could be found using k-FED without clients sharing their
emails. Using leave-one-family-out evaluation, which removes
each of the phishing scam families one at a time from the training
and validation data and found that, at 1% false positive rate
budget, the centralized detector’s recall went down from 95.2%
on the remaining five families to 75.7% on the excluded family.
For FedAvg, this reduction resulted in almost 20 percentage point
drop in recall. Implementing client models specific to sub-sets of
clients helped improve detection for certain families but resulted
in worse performance in terms of overall unseen recall compared
to FedProx. A novelty gate that we built on the scam families
did not improve the detection of unseen families. We found that
the number of models available to the aggregation server does
not significantly affect recall in the random split but increases
the estimated communication cost considerably. In case of AI
generated emails, the detection performances were more skewed
towards legitimate emails compared to phishing emails. Hence,
it is important to evaluate federated phishing detectors under
more realistic scenarios than just a random split.

## Repository structure

    overleaf zip file
    pptx presentation
    config.json     shared settings (seed 123, 8 clients, alphas, rounds, K range)
    src/            code for each phase (01 to 08)
    results/        result tables (CSV)
    figures/        plots used in the report
    data/          
    embeddings/     
    families/       family assignments
    folds/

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
