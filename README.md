# Comparative Evaluation of PCA, DeepLog, and DabLog for HDFS Log Anomaly Detection

**CS 540 — AI for Cybersecurity | Group 7 Final Project**

This project compares three approaches to detecting abnormal event sequences in Hadoop Distributed File System (HDFS) logs:

1. **Principal Component Analysis (PCA):** A statistical baseline based on event counts that ignores event order.
2. **DeepLog-style unidirectional LSTM:** A sequence model that predicts the next event from preceding events.
3. **DabLog LSTM autoencoder:** A reconstruction model that examines entire event windows, including their temporal context.

The central question is **how much event order and sequence context improve anomaly detection compared with event-count statistics**.

## Dataset

We use **HDFS_v1 (SOSP 2009)** from [Loghub](https://github.com/logpai/loghub/tree/master/HDFS). The data contain HDFS block-level log sessions with normal/anomalous labels.

| Dataset characteristic | Value |
| --- | ---: |
| Log records | 11,175,629 |
| Total block sessions | 575,061 |
| Normal sessions | 558,223 |
| Anomalous sessions | 16,838 |
| Validation sessions used for model selection | 10,000 (293 anomalous) |
| Held-out test sessions | 20,000 (586 anomalous) |

**Important:** These labels indicate *system anomalies or failures*, not necessarily confirmed malicious intrusions.

## Repository Contents

| File | Model | Purpose |
| --- | --- | --- |
| [`PCA_HDFS.ipynb`](PCA_HDFS.ipynb) | PCA on event-count vectors | TF-IDF weighting, principal-component residual scores, and Q-statistic / validation-tuned thresholds. |
| [`Deeplog_HDFS.ipynb`](Deeplog_HDFS.ipynb) | DeepLog-style LSTM | Next-event prediction from the preceding 10 event keys with Top-K anomaly detection. |
| [`Dablog_HDFS.ipynb`](Dablog_HDFS.ipynb) | DabLog LSTM autoencoder | Sequence-window reconstruction with Top-K anomaly detection. |

## Methods

### 1. PCA: Event-Count Baseline

Each block session is converted into a vector counting occurrences of each log-event type. TF-IDF weighting emphasizes less-common events. PCA learns a normal subspace; the **squared prediction error (SPE)** in the residual subspace is the anomaly score. The main configuration uses a **Q-statistic threshold** at a nominal false-alarm level of 0.001. Alternative experiments tune the threshold on validation data.

Because event counts discard the original ordering, PCA cannot directly distinguish sequences containing the same events in different orders.

### 2. DeepLog-Style LSTM: Next-Event Prediction

Each HDFS block session is treated as an ordered sequence of event keys. A window of up to **10 preceding events** predicts the next key. Short histories are left-padded, and windows do not cross block boundaries.

- Training data: **30,000 normal sessions** (554,253 next-event windows).
- Architecture: **64-dimensional embeddings → two unidirectional LSTM layers (64 hidden units each) → event classifier**.
- Training: **5 epochs**, Adam optimizer, learning rate **0.001**, batch size **256**.
- Detection: If an observed next event is outside the model's **Top-K** candidates, the session is flagged. **K = 4** was selected using validation F1.

This is a **DeepLog-style adaptation**, not a reproduction of every original DeepLog feature (such as online updates and parameter-value modeling).

### 3. DabLog: Sequence Reconstruction

DabLog reconstructs an event window rather than predicting only the next event. A sequence is encoded and decoded, and each observed event is checked against the model's ranked reconstructions.

- Training data: **30,000 normal sessions**.
- Input: **10-event windows**, including sequence-boundary markers.
- Architecture: **64-dimensional embeddings → LSTM encoder (64, 32) → repeated latent representation → LSTM decoder (32, 64) → per-position softmax**.
- Training: **32 epochs**, Adam optimizer, batch size **256**.
- Detection: Top-K reconstruction criterion, with **K = 5** selected on validation data.

The encoder sees the full input window before reconstruction, allowing the model to use context on both sides of an event. The implementation uses LSTM encoder–decoder layers; this should not be confused with a standard bidirectional-LSTM wrapper.

## Experimental Results

All results below were reported on the **same held-out set of 20,000 HDFS block sessions**, after choosing thresholds or Top-K values on a separate validation set.

| Model / Configuration | Precision | Recall | F1-score | False-positive rate |
| --- | ---: | ---: | ---: | ---: |
| PCA — Q-statistic threshold | 96.8% | 45.7% | 62.1% | 0.05% |
| PCA — validation-tuned threshold | 71.9% | 89.4% | 79.7% | 1.06% |
| DeepLog-style LSTM — Top-4 | 84.62% | 76.96% | 80.61% | 0.42% |
| DabLog autoencoder — Top-5 | **95.16%** | **97.27%** | **96.20%** | **0.15%** |

**Selected test-set detection counts:**

| Model | True positives | False positives | False negatives | True negatives |
| --- | ---: | ---: | ---: | ---: |
| PCA — Q-statistic | 268 | 9 | 318 | 19,405 |
| DeepLog-style LSTM — Top-4 | 451 | 82 | 135 | 19,332 |
| DabLog autoencoder — Top-5 | 570 | 29 | 16 | 19,385 |

### Main Findings

- **PCA** generates very few false alarms using its statistical threshold but misses many incomplete or otherwise structurally anomalous sessions.
- **DeepLog-style LSTM** uses event order and achieves a more balanced precision–recall trade-off than the untuned PCA baseline. Its next-event formulation does not explicitly represent a missing end-of-session event.
- **DabLog** delivers the highest reported F1-score on this experiment and detects short incomplete sessions more reliably, aided by its reconstruction objective and start/end markers.
- Model comparisons should consider that the **training procedures are not identical**: PCA uses the full training partition, while the LSTM experiments train on subsets of normal sessions, and the two LSTM models use different epoch counts.

## How to Run

1. Download the required HDFS files from [Loghub's HDFS dataset](https://github.com/logpai/loghub/tree/master/HDFS). The experiments use block event traces and anomaly labels; the DabLog pipeline may also use raw `HDFS.log`.
2. Open a notebook in **Google Colab** or **Jupyter Notebook**.
3. Install the packages requested by that notebook and adjust its dataset path(s) to match your local or Colab environment.
4. Run notebook cells in order to preprocess the data, train or fit the model, select anomaly thresholds on validation data, and evaluate on the held-out test set.
5. Compare **precision, recall, F1-score, false-positive rate, and confusion matrices** across the three notebooks.

> **Reproducibility note:** The notebooks use different ML frameworks and preprocessing routines. Review the setup cells in each notebook before running; the data are not bundled in this repository. Results can vary with framework versions, random seeds, and training configuration.

## Limitations

- HDFS ground-truth labels identify abnormal system operation, not necessarily deliberate cybersecurity attacks.
- The two neural models use limited normal-training subsets and single-run configurations; results may change under other seeds, training budgets, or datasets.
- An unseen log template can trigger an anomaly alert even when it originates from a legitimate software update.
- Window-based detectors only observe a limited local context at a time.

## References

1. W. Xu, L. Huang, A. Fox, D. Patterson, and M. I. Jordan, “Detecting Large-Scale System Problems by Mining Console Logs,” *ACM SOSP*, 2009. https://doi.org/10.1145/1629575.1629587
2. M. Du, F. Li, G. Zheng, and V. Srikumar, “DeepLog: Anomaly Detection and Diagnosis from System Logs through Deep Learning,” *ACM CCS*, 2017. https://doi.org/10.1145/3133956.3134015
3. L.-P. Yuan, P. Liu, and S. Zhu, “Recomposition vs. Prediction: A Novel Anomaly Detection for Discrete Events Based on Autoencoder,” 2020. https://doi.org/10.48550/arXiv.2012.13972
4. J. Zhu, S. He, P. He, J. Liu, and M. R. Lyu, “Loghub: A Large Collection of System Log Datasets for AI-driven Log Analytics,” *IEEE ISSRE*, 2023. https://github.com/logpai/loghub
5. P. Liu et al., *AI for Cybersecurity: A Handbook of Use Cases*, Chapter 4. https://psucybersecuritylab.github.io/book.pdf

---

*Course project: CS 540 — AI for Cybersecurity. The results summarize experiments on HDFS system-log anomalies rather than confirmed attack attribution.*
