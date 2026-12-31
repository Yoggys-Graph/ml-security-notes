# Adversarial Machine Learning Attacks Against Intrusion Detection Systems

Alotaibi and Rassam (2023), *Adversarial Machine Learning Attacks against Intrusion Detection Systems: A Survey on Strategies and Defense*, Future Internet. [link](https://www.mdpi.com/1999-5903/15/2/62)

## Part 1

### 1. What is an adversarial example?
An adversarial example is malicious network traffic modified (perturbed) to look like normal benign traffic, fooling the IDS into classifying it as benign while the attack still works.

### 2. Evasion vs poisoning
**Evasion Attack:** Injects adversarial samples at test time; does not affect training data. It misclassifies malware samples as benign while the model operates, and deceives classification regardless of the output class. It can also misclassify adversarial samples as a specific chosen class.

**Poisoning Attack:** One of six types of attacks against intrusion detection systems. The enemy contaminates training data with precisely planned samples, jeopardizing the learning process itself. It causes as many classification errors as possible, e.g., denial of service, and produces certain, specific misclassifications.

Overall, evasion acts at test time on the classifier, whereas poisoning corrupts training data so the learned model itself is compromised.

### 3. White-box vs black-box
**White-Box Attack** occurs especially when the ML model is open source and everyone has access to network architecture and parameters resulting from training. **Black-Box Attack** assumes no prior knowledge of the paradigm; vulnerability is analyzed using information from settings or previous inputs.

### 4. Two defenses
**Changing the Training Procedure and Input Data:** Adversarial training repeatedly exposes the model to adversarial samples during training and generates fresh adversarial samples at each stage. The goal is to increase regularity and robustness, not merely clean-data accuracy. Continually inputting varied hostile data can improve resilience when the training attacks represent deployment attacks well.

**Adding an Extra Network:** Additional-network defenses place a second model beside the main classifier. The extra network may detect adversarial samples, correct them, or provide a second opinion so a single manipulated decision does not determine the outcome.

## Part 2

### 1. Gap identified by the authors
According to the author the attack-defense relationship remains an arms race. A defense proposed against one attack may later fall to a modified version of that attack, and a successful attack in computer vision may fail or weaken against IDS because network features differ in structure and constraints.

Transferability is central to the problem. Adversarial examples created for one model often work on other models, which enables black-box attacks through substitute models. Defenders can sometimes impede transferability, but no comprehensive defense suits every ML or DL application.

### 2. SOC implication
SOC Analyst should in the end be able to balance it. ML remains a powerful engine for intrusion detection because it learns distinctions between normal and malicious activity at scale, but adversarial perturbations during training or testing can sharply alter predictions and classifications. Robust ML-based IDS therefore requires treating attack generation, dataset limits, attacker knowledge, and defense adaptation as parts of one continuous security problem, where clean accuracy alone never establishes trust.

I would also check the raw logs, because the model can be fooled but logs record what actually happened on the system.
