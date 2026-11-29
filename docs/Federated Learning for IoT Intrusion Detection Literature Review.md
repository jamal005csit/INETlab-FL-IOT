# Federated Learning for IoT Intrusion Detection: Literature Review

Nov 29, 2026 · @Jamal Hany El-Shenawy

## Summary

Federated learning (FL) can come close to centralized accuracy for IoT attack detection without pooling raw traffic. It is still weak on rare attack classes, uneven (non-IID) client data, poisoning and backdoors, and realistic evaluation.

1. **2016–2018:** FedAvg introduced FL; IoT detectors such as N-BaIoT were still trained centrally or per device.
2. **2018–2021:** First federated IoT detectors (DÏoT, DeepFed); first backdoor and gradient-leakage warnings.
3. **2021–2023:** Studies measured non-IID and poisoning damage; surveys found weak datasets and artificial client splits.
4. **2024–2026:** Work moved to rare-class aggregation, prototypes, personalization and stricter robustness testing.

**How to read this:** this is a selected review, not a systematic one. *Full text* means I opened the paper (very long ones only in part). *Excerpt* means I relied on the abstract or search extracts, so read it before citing. Numbers are the authors' own and are not comparable across different datasets and setups.

## Foundations and surveys

**\[1\]** McMahan, Moore, Ramage, Hampson, Agüera y Arcas. [Communication-Efficient Learning of Deep Networks from Decentralized Data](https://arxiv.org/abs/1602.05629). arXiv 2016; AISTATS 2017. *Excerpt.*

- **Concluded:** a shared model can be learned by aggregating local updates while data stays on devices (FedAvg).

**\[2\]** Li, Sahu, Zaheer, Sanjabi, Talwalkar, Smith. [Federated Optimization in Heterogeneous Networks](https://arxiv.org/abs/1812.06127). MLSys 2020. *Excerpt.*

- **Concluded:** FedProx converges more stably than FedAvg on heterogeneous data, with 22% higher average test accuracy in highly heterogeneous settings. These were general FL benchmarks, not intrusion data.

**\[3\]** Hernández-Ramos et al. [Intrusion Detection based on Federated Learning: a systematic review](https://arxiv.org/pdf/2308.09522). arXiv 2023; ACM Computing Surveys. *Full text, in part.*

- **Concluded:** across 104 works (2018–2022), many used pre-2017 data; NSL-KDD (2009) was the most used. Client splits were often artificial and unpublished, which blocks reproduction and fair comparison.

**\[4\]** Campos et al. [Evaluating Federated Learning for Intrusion Detection in IoT: Review and Challenges](https://arxiv.org/pdf/2108.00974). arXiv 2021, preprint submitted to Computer Networks. *Full text.*

- **Did:** multiclass logistic regression on ToN-IoT, FedAvg against Fed+, three client data distributions.
- **Concluded:** non-IID data hurts and Fed+ beat FedAvg (mixed scenario accuracy about 0.887 against 0.842).
- **Limits:** simulated deployment, simple model, 4–10 clients.

**\[5\]** Belenguer et al. [A review of Federated Learning in Intrusion Detection Systems for IoT](https://arxiv.org/abs/2204.12443). arXiv 2022. *Excerpt.*

- **Covers:** categorizes FL intrusion detection work and presents FL as a way to avoid sharing data or relying on heavy central infrastructure.

**\[6\]** Liu et al. [Generative AI and Federated Learning for Intrusion Detection Systems: A Survey](https://arxiv.org/abs/2607.01305). arXiv, July 2026. *Excerpt.*

- **Covers:** generative models for anomaly detection, synthetic traffic, augmentation, adversarial traffic and alert explanation, combined with FL.

## AI attack detection, classification and datasets

Binary detection scores far higher than naming the specific attack, and results often fail to transfer to new data.

**\[7\]** Meidan et al. [N-BaIoT: Network-based Detection of IoT Botnet Attacks Using Deep Autoencoders](https://arxiv.org/abs/1805.03409). IEEE Pervasive Computing 2018. *Excerpt.*

- **Did:** one autoencoder per device, trained on benign traffic from 9 commercial devices, tested against Mirai and BASHLITE.
- **Concluded:** attacks from infected devices were detected accurately and quickly.

**\[8\]** Neto et al. [CICIoT2023: A Real-Time Dataset and Benchmark for Large-Scale Attacks in IoT Environment](https://pmc.ncbi.nlm.nih.gov/articles/PMC10346235/). Sensors 23(13):5941, 2023. *Full text, in part.*

- **Did:** 105 devices, 33 attacks in 7 categories; five ML/DL methods in centralized training.
- **Concluded:** Random Forest and a deep network performed best on the harder tasks (table below).

| Random Forest task | Accuracy | F1 |
| --- | --- | --- |
| 2 classes | 99.68% | 96.5% |
| 8 classes | 99.44% | 71.9% |
| 34 classes | 99.16% | 71.4% |

- **Lesson:** accuracy hides weak rare classes, so report macro-F1 and per-class recall.

**\[9\]** Ferrag et al. [Edge-IIoTset: A New Comprehensive Realistic Cyber Security Dataset of IoT and IIoT Applications for Centralized and Federated Learning](https://doaj.org/article/72942bebe6e845e3a0fbefd31f12be06). IEEE Access 10, 2022. *Excerpt.*

- **Provides:** an IoT/IIoT testbed, 14 attacks in 5 threat groups, 61 features, centralized and federated baselines.

**\[10\]** Cantone, Marrocco, Bria. [On the Cross-Dataset Generalization of Machine Learning for Network Intrusion Detection](https://arxiv.org/pdf/2402.10974). arXiv 2024. *Excerpt.*

- **Concluded:** train on one dataset and test on another, and accuracy is mostly near chance, with few exceptions. The data were general network datasets.

**\[11\]** Arp et al. [Dos and Don'ts of Machine Learning in Computer Security](https://arxiv.org/abs/2010.09470). USENIX Security 2022. *Excerpt.*

- **Concluded:** ten common pitfalls, such as sampling bias, can overstate how well security ML works.

| Dataset | Useful for | Watch out for |
| --- | --- | --- |
| N-BaIoT \[7\] | Natural split by device | Only 9 devices, botnets only \[12\] |
| ToN-IoT \[4\] | Network and telemetry data | Skewed classes per client |
| CICIoT2023 \[8\] | Many attacks and devices | Rare web and brute-force classes \[13\] |
| Edge-IIoTset \[9\] | Built with FL in mind | Check how clients are split |

## Federated intrusion detection for IoT

Recent work shows that plain FedAvg can lose rare attacks, and targets that problem directly.

**\[12\]** Rey, Sánchez Sánchez, Huertas Celdrán, Bovet, Jaggi. [Federated Learning for Malware Detection in IoT Devices](https://arxiv.org/pdf/2104.09994). Computer Networks 204, 2022. *Full text.*

- **Did:** MLP and autoencoder on N-BaIoT, 8 clients plus 1 unseen device; poisoning tests.
- **Concluded:** FL matched centralized training. On the unseen device, unsupervised true-negative rate rose from about 60% (local only) to about 92%. One malicious client could ruin FedAvg; median aggregation helped but not enough.
- **Limits:** few clients, rebalanced data, labelled data assumed in the supervised case.

**\[13\]** Sun et al. [FedMADE: Robust Federated Learning for Intrusion Detection in IoT Networks Using a Dynamic Aggregation Method](https://arxiv.org/pdf/2408.07152). arXiv 2024. *Full text.*

- **Did:** clusters clients by per-class behaviour and optimizes aggregation weights; CICIoT2023, 63 clients.
- **Concluded:** rare-attack accuracy reached up to about 71%, where compared methods failed or stayed low. Round time rose 4.7% in the 50% participation setting. It also resisted the tested poisoning better than FedAvg.
- **Limits:** server needs a small labelled validation set; benign and reconnaissance accuracy dropped slightly.

**\[14\]** Chennoufi et al. [PROTEAN: Federated Intrusion Detection in Non-IID Environments through Prototype-Based Knowledge Sharing](https://arxiv.org/pdf/2507.05524). ESORICS 2025. *Full text.*

- **Did:** clients share model weights and one prototype per attack class; X-IIoTID and 5G-NIDD, 10 clients.
- **Concluded:** at the most skewed setting, macro accuracy was 93.4% against 87.3% for FedProx on X-IIoTID, and 80.0% against 71.7% on 5G-NIDD. It also detected attacks absent from a client's own data.
- **Limits:** simulated Dirichlet splits; poisoning resilience left to future work; prototypes reduce but do not remove privacy risk.

**\[15\]** Nguyen et al. [DÏoT: A Federated Self-learning Anomaly Detection System for IoT](https://arxiv.org/abs/1804.07474). ICDCS 2019. *Excerpt.*

- **Concluded:** device-type behaviour profiles detected Mirai-infected devices at 95.6% in about 257 ms, with no false alarms in a smart-home deployment.

**\[16\]** Li et al. [DeepFed: Federated Deep Learning for Intrusion Detection in Industrial Cyber–Physical Systems](https://ieeexplore.ieee.org/document/9195012). IEEE TII 17(8), 2021. *Excerpt.*

- **Concluded:** a federated CNN–GRU with Paillier-encrypted parameters was highly effective on a real industrial dataset.

**\[17\]** Mothukuri et al. [Federated-Learning-Based Anomaly Detection for IoT Security Attacks](https://digitalcommons.kennesaw.edu/facpubs/6750). IEEE IoT Journal 9(4), 2022. *Excerpt.*

- **Concluded:** federated GRU models kept data local and, by the authors' account, outperformed non-FL versions. \[4\] notes it used Modbus-based data.

**\[18\]** Singh et al. [Sentinel: Dynamic Knowledge Distillation for Personalized Federated Intrusion Detection in Heterogeneous IoT Networks](https://arxiv.org/abs/2510.23019). arXiv 2025. *Excerpt.*

- **Proposes:** a private teacher and a small shared student per client, targeting non-IID data, imbalance and communication cost. The authors report gains across IID and non-IID tests.

## Attacks on federated learning, defenses and privacy

Keeping data local does not by itself make FL private or secure.

**\[19\]** Bagdasaryan et al. [How To Backdoor Federated Learning](https://arxiv.org/abs/1807.00459). AISTATS 2020. *Excerpt.*

- **Concluded:** a malicious participant can plant a hidden backdoor through model replacement, far stronger than data poisoning alone. Secure aggregation hinders inspecting updates.

**\[20\]** Nguyen, Rieger, Miettinen, Sadeghi. [Poisoning Attacks on Federated Learning-based IoT Intrusion Detection System](https://www.ndss-symposium.org/wp-content/uploads/2020/04/diss2020-23003-paper.pdf). NDSS DISS workshop 2020. *Excerpt.*

- **Concluded:** an attacker controlling only IoT devices can slowly inject malicious traffic and backdoor the detector, without compromising the FL clients.

**\[21\]** Blanchard et al. [Byzantine-Tolerant Machine Learning (Krum)](https://arxiv.org/pdf/1703.02757). arXiv 2017; NeurIPS 2017 title: Machine Learning with Adversaries: Byzantine Tolerant Gradient Descent. *Excerpt.*

- **Concluded:** linear aggregation such as plain averaging cannot tolerate even one Byzantine worker; Krum is proposed instead.

**\[22\]** Cao, Fang, Liu, Gong. [FLTrust: Byzantine-robust Federated Learning via Trust Bootstrapping](https://arxiv.org/pdf/2012.13995v3.pdf). NDSS 2021. *Excerpt.*

- **Concluded:** a small clean server dataset can score client updates and resist the tested poisoning attacks.

**\[23\]** Nguyen et al. [FLAME: Taming Backdoors in Federated Learning](https://arxiv.org/abs/2101.02281). USENIX Security 2022. *Excerpt.*

- **Concluded:** clustering, clipping and calibrated noise removed backdoors with little loss, including in IoT intrusion detection tests.

**\[24\]** Luong et al. [Fed-LSAE: Thwarting Poisoning Attacks against Federated Cyber Threat Detection System via Autoencoder-based Latent Space Inspection](https://arxiv.org/pdf/2309.11053). arXiv 2023. *Excerpt.*

- **Concluded:** inspecting latent representations is a feasible poisoning defense, tested on CIC-ToN-IoT and N-BaIoT, including non-IID data.

**\[25\]** Tusar and Sazid. [When Does Trust Help? A Leakage-Free Evaluation of Representation- and Aggregation-Based Defenses Against Backdoors in Federated Intrusion Detection](https://arxiv.org/pdf/2610.14767). arXiv preprint, 2026. *Full text.*

- **Concluded:** with strong triggers, backdoors defeated the tested trust-based defenses on two of three datasets. Knowing the trigger cut attack success from 0.49 to 0.12, so oracle assumptions can inflate results. Differential privacy did not stop the backdoor.
- **Limits:** one MLP, one trigger family, 10 clients; FLAME \[23\] was not among the baselines.

**\[26\]** Zhu, Liu, Han. [Deep Leakage from Gradients](https://arxiv.org/abs/1906.08935). NeurIPS 2019. *Excerpt.*

- **Concluded:** shared gradients can reveal training data (shown on vision and language tasks); gradient pruning was the most effective defense tested.

## Research gaps and possible solutions

The gaps are drawn from the papers above. The solutions are proposals to test, not proven fixes.

| Gap | Evidence | Possible solution |
| --- | --- | --- |
| Rare attacks get lost in aggregation | \[8\], \[13\], \[14\] | Class-aware weights or prototypes; class-balanced loss; report per-class recall |
| Robust defenses may reject honest clients with unusual data | \[12\], \[25\] | Score updates per class or per client cluster; measure rare-class recall and attack success together |
| Strong or stealthy backdoors can get past defenses | \[20\], \[25\] | Layer clipping, clustering and trust checks; test without knowing the trigger; sweep trigger strength |
| Artificial client splits | \[3\], \[4\] | Split by device, MAC or IP; publish the split |
| Poor transfer to new networks | \[10\] | Train on some datasets, test on another; harmonize features; drop identifier shortcuts |
| Unknown (zero-day) attacks | \[12\], \[14\], \[15\] | Combine a benign-only anomaly detector with a classifier; hold out whole attack families |
| Labels are scarce on real devices | \[12\] | Semi-supervised or self-supervised pretraining on local unlabelled traffic |
| Update leakage | \[14\], \[26\] | Secure aggregation or differential privacy; measure reconstruction risk and utility |
| Secure aggregation hides updates from defenses | \[19\], \[23\] | Privacy-preserving defense computation, with its cost measured |
| Limited evidence on constrained hardware | \[4\], \[12\] | Run on a Raspberry Pi or gateway; report memory, latency, bytes per round |
| Device behaviour changes over time | \[4\] | Time-ordered evaluation, drift detection and controlled retraining |
| Weak comparability and evaluation leaks | \[3\], \[11\], \[25\] | Train-only scaling, time-aware splits, several seeds, significance tests, released code |

## Suggested research direction

A promising question is: **can a federated IoT detector resist backdoors without sacrificing rare attacks held by only a few clients?** I have not run a dedicated novelty search on it, so check that before committing.

- **Why it matters:** \[13\] and \[14\] improve rare classes, while \[25\] studies backdoor defenses. PROTEAN \[14\] leaves poisoning to future work.
- **Hypothesis:** class-level trust scoring keeps more rare-class recall than whole-model scoring at the same attack success rate.

* [ ] Read \[13\], \[14\] and \[25\] closely, then search for newer work on this exact combination
* [ ] Build a FedAvg and FedProx baseline on CICIoT2023, split by device as in \[13\]
* [ ] Add FLTrust, FLAME and median or Krum, with label-flipping and backdoor attacks
* [ ] Measure macro-F1, per-class recall, attack success rate and bytes per round over at least 5 seeds
* [ ] Design the class-aware defense and run ablations
* [ ] Repeat on a second dataset
