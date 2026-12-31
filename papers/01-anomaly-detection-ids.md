# Anomaly Detection for Intrusion Detection

Xu and Liu. (2025). *Robust Anomaly Detection in Network Traffic: Evaluating Machine Learning Models on CICIDS2017*. Journal or Conference. [Link](https://arxiv.org/abs/2506.19877)

## Part 1

### 1. Known vs unknown attack scenarios
The two scenarios were known attacks, and unknown (unseen) attacks purposely held out from training.

### 2. Supervised vs unsupervised models
MLP and CNN are supervised models. They learn from benign and known malicious examples, giving them strong performance on familiar attack patterns but weak recall on many unseen attacks.
On the unknown-attack test, OCSVM achieves the strongest reported combination of accuracy and F1-score. LOF catches a larger share of attacks than the supervised models but incurs more false alarms.

### 3. Why OCSVM balanced precision and recall best
OCSVM balanced precision and recall best because it has the strongest aggregate result on this unknown-attack test: accuracy is 0.7919, precision is 0.9072, recall is 0.6503, and F1-score is 0.7575. It therefore achieves a stronger balance of precision and recall than the other models in this scenario.

### 4. False alarms and the precision-recall tradeoff
The SOC Manager will be more careful about false alarms because accuracy, precision, recall, and F1-score reveal different aspects of detection. High precision can coexist with low recall, so a model may issue reliable alerts while missing many attacks.

**Takeaway:** Supervised models memorize known attacks, unsupervised models generalize better to unseen attacks.

## Part 2: Dataset, Features, Limitations

(1). The comparison uses the CICIDS2017 network-traffic dataset. It contains more than 2.8 million records, over 80 traffic features, and 15 labeled categories: benign traffic and multiple kinds of malicious traffic. The attack categories include denial-of-service (DoS), distributed denial-of-service (DDoS), brute-force, infiltration, botnet, and web-based attacks. CICIDS2017 is criticized for labeling errors, duplicate records, unrealistic traffic patterns, and being from 2017, so it misses modern attacks.

(2). The models used flow statistics in training. A signature-based IDS matches activity against known attack patterns; an anomaly-based IDS flags substantial departures from learned normal behavior. The CICIDS2017 experiment compares four models on both a mixed test set and a test set containing attacks withheld entirely from training.

(3). The authors admitted no hybrid model was tested; combining supervised and unsupervised models is proposed as ideal future work. The broader lesson is that an IDS should be judged not only by how well it recognizes known attacks, but also by how it behaves when attack patterns change.
