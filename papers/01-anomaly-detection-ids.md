# Anomaly Detection for Intrusion Detection

1). The two scenarios were known attacks, and unknown (unseen) attacks purposely held out from training.

2). MLP and CNN are supervised models. They learn from benign and known malicious examples, giving them strong performance on familiar attack patterns but weak recall on many unseen attacks.
On the unknown-attack test, OCSVM achieves the strongest reported combination of accuracy and F1-score. LOF catches a larger share of attacks than the supervised models but incurs more false alarms.

3). OCSVM balanced precision and recall best because it has the strongest aggregate result on this unknown-attack test: accuracy is 0.7919, precision is 0.9072, recall is 0.6503, and F1-score is 0.7575. It therefore achieves a stronger balance of precision and recall than the other models in this scenario.

4). The SOC Manager will be more careful about false alarms because accuracy, precision, recall, and F1-score reveal different aspects of detection. High precision can coexist with low recall, so a model may issue reliable alerts while missing many attacks.

**Takeaway:** Supervised models memorize known attacks, unsupervised models generalize better to unseen attacks.
