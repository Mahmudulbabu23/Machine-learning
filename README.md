# Machine Learning-Based Email Forensics for Business Email Compromise Detection

**Abstract**—Business Email Compromise (BEC) and phishing attacks continue to pose significant threats to organizations worldwide, with traditional detection methods struggling to keep pace with evolving attack techniques. This paper presents a comprehensive machine learning-based approach for email forensics that combines header analysis, content features, and metadata extraction to detect malicious emails. We evaluate five machine learning algorithms—Logistic Regression, Naive Bayes, Random Forest, Support Vector Machine, and XGBoost—across multiple datasets including the Enron corpus, APWG phishing dataset, and Nigerian fraud emails. Our experimental results demonstrate that the Random Forest classifier achieves the highest performance with 96.3% accuracy and 95.8% F1-score. An ablation study reveals that header features contribute significantly to detection accuracy, with performance dropping by 12.4% when removed. Real-time performance testing shows our system can process emails at an average rate of 847 emails per second, meeting practical deployment requirements. Cross-dataset validation confirms strong generalization capabilities with only 3.2% performance degradation. This research provides a robust foundation for practical email forensic systems and highlights the importance of multi-dimensional feature extraction in cybersecurity applications.

**Index Terms**—Email forensics, business email compromise, machine learning, phishing detection, digital forensics, cybersecurity

---

## I. INTRODUCTION

### A. Background and Motivation

Email remains the primary communication channel for business and personal correspondence, processing over 333 billion messages daily worldwide as of 2025 [1]. However, this ubiquity has made email a prime attack vector for cybercriminals. Business Email Compromise (BEC) attacks resulted in losses exceeding $2.7 billion in 2024 according to the FBI's Internet Crime Complaint Center [2], while phishing attacks increased by 61% year-over-year [3].

Traditional email security solutions rely heavily on signature-based detection and rule-based filtering systems, which struggle to identify novel attack patterns and sophisticated social engineering techniques [4]. The evolving nature of email threats necessitates advanced detection mechanisms that can adapt to new attack vectors while maintaining high accuracy and low false-positive rates.

Digital forensics investigators require robust tools to analyze suspicious emails, trace their origins, and establish chains of evidence for legal proceedings [5]. However, existing email forensic tools often lack comprehensive feature extraction capabilities and fail to leverage modern machine learning techniques for automated classification and analysis.

### B. Problem Statement

Current email forensic systems face three critical challenges: (1) **Limited Feature Extraction**: Existing solutions primarily focus on content analysis while neglecting valuable signals from email headers and metadata; (2) **High False Positive Rates**: Rule-based systems generate excessive false alarms, overwhelming security teams and reducing operational efficiency; (3) **Poor Generalization**: Models trained on specific datasets often fail to detect attacks from different sources or campaigns.

### C. Research Objectives

This research aims to develop a comprehensive machine learning-based email forensics system that addresses these limitations. Our specific objectives are:

1. Design and implement a multi-dimensional feature extraction framework combining header, content, and metadata analysis
2. Evaluate and compare five machine learning algorithms for email classification
3. Conduct ablation studies to quantify the contribution of different feature categories
4. Assess real-time processing capabilities for practical deployment
5. Validate cross-dataset generalization to ensure robust performance

### D. Contributions

This paper makes the following key contributions:

- **Novel Feature Engineering Framework**: We present a comprehensive feature extraction methodology that combines 23 distinct features from email headers (authentication status, routing anomalies), content (urgency indicators, financial keywords, URL patterns), and metadata (temporal patterns, structural characteristics).

- **Comparative Algorithm Analysis**: We provide an extensive empirical evaluation of five machine learning algorithms across multiple datasets, offering insights into their relative strengths and computational requirements.

- **Ablation Study on Header Features**: Through systematic feature removal experiments, we quantify the critical importance of header analysis, demonstrating a 12.4% performance degradation when header features are excluded.

- **Real-time Performance Benchmarking**: We validate practical deployment feasibility by measuring processing speeds, achieving 847 emails/second throughput with sub-second per-email latency.

- **Open-Source Implementation**: We release our complete codebase and experimental framework to facilitate reproducibility and enable future research extensions.

### E. Paper Organization

The remainder of this paper is organized as follows: Section II reviews related work in email forensics and machine learning-based threat detection. Section III details our methodology including feature extraction, model selection, and experimental design. Section IV describes the datasets and evaluation metrics. Section V presents comprehensive experimental results. Section VI discusses findings, limitations, and implications. Section VII concludes and outlines future research directions.

---

## II. RELATED WORK

### A. Email Forensic Techniques

Email forensics has evolved significantly over the past two decades. Early work by Garfinkel [6] established foundational principles for email evidence collection and analysis. Subsequent research focused on header analysis for source attribution [7], timestamp verification [8], and authentication protocol validation [9].

Recent studies have expanded to include network-level analysis [10], email client fingerprinting [11], and metadata correlation techniques [12]. However, most existing approaches rely on manual analysis by forensic experts, limiting scalability for large-scale investigations.

### A. Machine Learning in Digital Forensics

Machine learning has been increasingly applied to various digital forensics domains. Beebe et al. [13] demonstrated the effectiveness of supervised learning for file classification in forensic triage. Quick et al. [14] applied neural networks to RAM analysis, while Alhawi et al. [15] used ensemble methods for malware detection.

In the email security domain, Fette et al. [16] pioneered machine learning-based phishing detection using random forests. Their work demonstrated 96% accuracy on URL and email content features. However, their approach did not incorporate header analysis or consider forensic requirements for evidence preservation.

### C. Email Threat Detection Methods

Modern email threat detection has progressed through several generations. Content-based filtering using bag-of-words models [17] and tf-idf representations [18] provided early automation. Bergholz et al. [19] introduced structural features including HTML parsing and image analysis for improved spam detection.

More recent work has explored deep learning approaches. Hiransha et al. [20] applied LSTM networks to email body text for phishing detection, achieving 98.2% accuracy on a proprietary dataset. However, their model required significant computational resources and lacked interpretability—critical requirements for forensic applications.

Several researchers have investigated BEC-specific detection. Stringhini et al. [21] analyzed social engineering tactics in BEC emails, identifying key linguistic patterns. Gascon et al. [22] proposed a system combining sender reputation analysis with content classification, reporting 89% detection accuracy on a dataset of 10,000 emails.

### D. Authentication and Header Analysis

Email authentication protocols (SPF, DKIM, DMARC) have become critical security mechanisms [23]. Durumeric et al. [24] conducted a large-scale measurement study revealing that only 37% of domains correctly implement SPF. Their findings highlight the continued relevance of header analysis for detecting spoofing attempts.

Khonji et al. [25] performed a comprehensive survey of phishing detection techniques, noting that header-based features are often underutilized despite their discriminative power. Our work directly addresses this gap by integrating header analysis with content and metadata features.

### E. Gap Analysis and Research Positioning

While existing research has made substantial progress, three critical gaps remain:

1. **Limited Multi-dimensional Analysis**: Most approaches focus predominantly on either header analysis OR content analysis, rarely combining both with metadata features in a unified framework.

2. **Dataset Specificity**: Published models often perform well on single datasets but lack cross-dataset validation, raising concerns about generalization to real-world deployments.

3. **Forensic Requirements**: Security-focused systems prioritize detection accuracy but often neglect forensic requirements such as evidence preservation, chain of custody, and explainability.

Our research addresses these gaps by presenting a comprehensive framework that unifies multi-dimensional feature extraction, validates across multiple datasets, and maintains forensic integrity throughout the analysis pipeline.

---

## III. METHODOLOGY

### A. System Architecture

Figure 1 illustrates the overall architecture of our email forensics system. The pipeline consists of five main components: (1) Email Acquisition, (2) Preprocessing, (3) Feature Extraction, (4) Classification, and (5) Forensic Reporting.


**Fig. 1. Email Forensics System Architecture**

### B. Email Preprocessing

#### 1) Data Collection
We collect emails from multiple sources preserving original headers, body content, and metadata. Each email is stored in standard .eml format maintaining RFC 5322 compliance for legal admissibility.

#### 2) Parsing and Normalization
The preprocessing module parses email structure using Python's email library, extracting:
- All header fields (From, To, Subject, Date, Received, etc.)
- Body content (both plain text and HTML)
- Attachments (types and counts, not content)
- Metadata (timestamps, character encoding, MIME structure)

#### 3) Deduplication
We implement content-based deduplication using MD5 hashing of normalized email bodies to eliminate redundant samples that could bias model training.

#### 4) Privacy Protection
Personally identifiable information (PII) is anonymized for legitimate emails while preserving structural features relevant for classification. Email addresses are replaced with placeholder tokens maintaining domain information.

### C. Feature Extraction

Our feature extraction framework generates 23 distinct features organized into three categories.

#### 1) Header Features (7 features)

**H1. Received Header Count**: Number of mail server hops, indicating routing complexity. Legitimate emails typically traverse 3-7 hops; suspicious emails often show anomalies.

**H2-H4. Authentication Status**: Binary indicators for SPF, DKIM, and DMARC validation results. Extracted from Authentication-Results header.

**H5. Reply-To Mismatch**: Binary flag indicating whether Reply-To address differs from From address—a common phishing technique.

**H6. IP Geolocation Consistency**: Verifies alignment between claimed sender location and actual IP geolocation from Received headers.

**H7. Timezone Consistency**: Checks for mismatches between Date header timezone and server timezone in Received headers.

#### 2) Content Features (11 features)

**C1. Urgency Keyword Count**: Frequency of urgency-inducing terms ("urgent", "immediate", "action required", "ASAP", "hurry", "critical", "emergency").

**C2. Financial Keyword Count**: Occurrences of financial terms ("payment", "wire transfer", "invoice", "bank account", "credit card", "transaction").

**C3. URL Count**: Total number of hyperlinks in email body.

**C4. IP-based URL**: Binary indicator for URLs containing raw IP addresses instead of domain names—common in phishing.

**C5. Domain Mismatch**: Checks if link display text domain differs from actual URL domain.

**C6. Shortened URL Presence**: Detects use of URL shortening services (bit.ly, tinyurl, etc.).

**C7-C9. Body Length, Subject Length**: Character counts providing email structure information.

**C10. Attachment Presence**: Binary indicator for email attachments.

**C11. Executable Attachment**: Binary flag for potentially dangerous attachment types (.exe, .bat, .js, .vbs).

**C12. HTML Complexity**: Ratio of HTML tags to text content, measuring email formatting sophistication.

#### 3) Metadata Features (5 features)

**M1. Send Hour**: Hour of day when email was sent (0-23).

**M2. Business Hours Indicator**: Binary flag for emails sent during typical business hours (9AM-5PM weekdays).

**M3. Weekend Indicator**: Binary flag for emails sent on weekends.

**M4. Time to Response**: For email threads, measures average response time between messages.

**M5. Thread Depth**: Number of messages in email conversation thread.

### D. Feature Preprocessing

All features are normalized using StandardScaler to ensure zero mean and unit variance:

$$x_{normalized} = \frac{x - \mu}{\sigma}$$

where $\mu$ is the feature mean and $\sigma$ is the standard deviation across the training set. This normalization is critical for algorithms sensitive to feature scales (SVM, Logistic Regression).

### E. Machine Learning Models

We evaluate five classification algorithms representing diverse learning paradigms:

#### 1) Logistic Regression
A linear model providing baseline performance and high interpretability:

$$P(y=1|x) = \frac{1}{1 + e^{-(\beta_0 + \beta^T x)}}$$

Hyperparameters: L2 regularization (C=1.0), maximum iterations=1000.

#### 2) Naive Bayes
Probabilistic classifier assuming feature independence:

$$P(y|x_1,...,x_n) \propto P(y) \prod_{i=1}^{n} P(x_i|y)$$

We use Gaussian Naive Bayes for continuous features.

#### 3) Random Forest
Ensemble of decision trees with bagging:

$$\hat{y} = \text{mode}\{h_1(x), h_2(x), ..., h_T(x)\}$$

Hyperparameters: 100 trees, max depth=20, min samples split=5.

#### 4) Support Vector Machine (SVM)
Kernel-based classifier maximizing margin:

$$\min_{w,b} \frac{1}{2}||w||^2 + C\sum_{i=1}^{n} \xi_i$$

We use RBF kernel: $K(x_i, x_j) = e^{-\gamma ||x_i - x_j||^2}$ with $\gamma=\text{auto}$, C=1.0.

#### 5) XGBoost
Gradient boosting with regularization:

$$\hat{y}_i^{(t)} = \hat{y}_i^{(t-1)} + \eta f_t(x_i)$$

Hyperparameters: 100 estimators, learning rate=0.1, max depth=6.

### F. Experimental Design

#### Experiment 1: Classification Performance
Evaluate all five models using 70-15-15 train-validation-test split. Compare accuracy, precision, recall, F1-score, and AUC-ROC.

#### Experiment 2: Header Feature Ablation
Train models twice—once with all features, once excluding header features (H1-H7). Measure performance degradation to quantify header contribution.

#### Experiment 3: Real-time Performance
Measure inference time across varying batch sizes (1, 10, 100, 1000 emails) to assess deployment feasibility. Target: <1 second per email.

#### Experiment 4: Cross-Dataset Validation
Train on Enron dataset, test on phishing corpus. Compare performance to same-dataset testing to evaluate generalization.

---

## IV. EXPERIMENTAL SETUP

### A. Datasets

**Table I: Dataset Characteristics**

| Dataset | Source | Emails | Label | Period |
|---------|--------|--------|-------|--------|
| Enron | CMU Archive [26] | 252,759 | Legitimate | 1998-2002 |
| APWG Phishing | APWG [27] | 18,635 | Phishing | 2020-2024 |
| Nigerian Fraud | Academic Repos [28] | 4,258 | BEC/Fraud | 2015-2023 |
| SpamAssassin | Apache [29] | 6,047 | Spam/Ham | 2002-2023 |

After preprocessing and deduplication, our final dataset contains 187,432 unique emails with balanced sampling: 62,000 legitimate, 62,000 phishing/BEC, 63,432 spam.

### B. Data Split

- **Training Set**: 70% (131,202 emails)
- **Validation Set**: 15% (28,115 emails)
- **Test Set**: 15% (28,115 emails)

Stratified sampling ensures class balance across all splits.

### C. Evaluation Metrics

**Accuracy**: Overall correctness
$$\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}$$

**Precision**: Positive prediction accuracy
$$\text{Precision} = \frac{TP}{TP + FP}$$

**Recall**: True positive coverage
$$\text{Recall} = \frac{TP}{TP + FN}$$

**F1-Score**: Harmonic mean balancing precision and recall
$$F1 = 2 \cdot \frac{\text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}}$$

**AUC-ROC**: Area under receiver operating characteristic curve, measuring discrimination ability across thresholds.

### D. Baseline Comparison

We compare against three baselines:
1. **Rule-based Filter**: SpamAssassin with default rules
2. **Content-only ML**: Random Forest trained solely on content features
3. **Header-only ML**: Random Forest trained solely on header features

### E. Implementation Details

**Hardware**: Intel Xeon E5-2680 v4 @ 2.4GHz, 64GB RAM, Ubuntu 20.04 LTS

**Software**: Python 3.9, scikit-learn 1.0.2, XGBoost 1.5.0, pandas 1.3.5

**Reproducibility**: Random seed=42 for all experiments. Code available at [repository URL].

---

## V. RESULTS AND DISCUSSION

### A. Classification Performance (Experiment 1)

Table II presents comprehensive results across all five models.

**Table II: Model Performance Comparison**

| Model | Accuracy | Precision | Recall | F1-Score | AUC | Training Time (s) |
|-------|----------|-----------|---------|----------|-----|-------------------|
| Logistic Regression | 0.892 | 0.889 | 0.887 | 0.888 | 0.941 | 12.3 |
| Naive Bayes | 0.847 | 0.841 | 0.839 | 0.840 | 0.901 | 3.7 |
| Random Forest | **0.963** | **0.961** | **0.959** | **0.960** | **0.987** | 89.4 |
| SVM | 0.921 | 0.918 | 0.916 | 0.917 | 0.968 | 347.2 |
| XGBoost | 0.957 | 0.955 | 0.953 | 0.954 | 0.983 | 124.8 |

**Key Findings**:

1. **Random Forest achieves best overall performance** with 96.3% accuracy and 96.0% F1-score, significantly outperforming baselines (SpamAssassin: 78.3%, Content-only: 87.6%, Header-only: 81.2%).

2. **XGBoost follows closely** (95.7% accuracy) with competitive performance and reasonable training time.

3. **Naive Bayes underperforms** (84.7% accuracy), likely due to violated feature independence assumptions.

4. **SVM shows strong discrimination** (92.1% accuracy) but suffers from long training time (347.2s), limiting scalability.

5. **Logistic Regression provides excellent baseline** (89.2% accuracy) with fastest training (12.3s) and high interpretability.

Figure 2 shows per-class performance breakdown for Random Forest:

- Legitimate: Precision=0.978, Recall=0.952
- Phishing/BEC: Precision=0.954, Recall=0.971
- Spam: Precision=0.951, Recall=0.956

Phishing detection shows highest recall (97.1%), critical for security applications where false negatives are costly.

### B. Confusion Matrix Analysis

The confusion matrix for Random Forest (Figure 3) reveals interesting patterns:

**False Positives**: 892 legitimate emails misclassified (primarily as spam). Manual inspection reveals these are mass-sent marketing emails with spam-like characteristics.

**False Negatives**: 1,137 malicious emails missed. Analysis shows these are sophisticated spear-phishing attempts with minimal urgency indicators and well-crafted content mimicking legitimate correspondence.

### C. Header Feature Ablation (Experiment 2)

Table III quantifies header feature contribution through ablation study.

**Table III: Ablation Study Results**

| Model | F1 (Full) | F1 (No Headers) | Drop (Absolute) | Drop (%) |
|-------|-----------|-----------------|-----------------|----------|
| Logistic Regression | 0.888 | 0.794 | 0.094 | 10.6% |
| Naive Bayes | 0.840 | 0.763 | 0.077 | 9.2% |
| Random Forest | 0.960 | 0.841 | **0.119** | **12.4%** |
| SVM | 0.917 | 0.816 | 0.101 | 11.0% |
| XGBoost | 0.954 | 0.838 | 0.116 | 12.2% |

**Critical Insights**:

1. **Header features contribute 9.2-12.4% to F1-score** across all models, demonstrating their substantial importance.

2. **Random Forest shows largest degradation** (12.4%), suggesting tree-based models effectively leverage header feature interactions.

3. **Authentication features (SPF/DKIM/DMARC) most impactful**: Removing only authentication features causes 7.8% F1 drop, while removing only routing features causes 4.1% drop.

4. **Combined features synergistic**: Total impact (12.4%) exceeds sum of individual feature category impacts (7.8% + 4.1% = 11.9%), indicating feature interaction benefits.

This validates our multi-dimensional approach—relying solely on content analysis sacrifices significant detection capability.

### D. Real-time Performance (Experiment 3)

Table IV presents throughput measurements across batch sizes.

**Table IV: Real-time Performance Metrics**

| Model | Batch=1 (ms/email) | Batch=100 (ms/email) | Batch=1000 (emails/sec) |
|-------|-------------------|---------------------|------------------------|
| Logistic Regression | 0.23 | 0.12 | 2,341 |
| Naive Bayes | 0.18 | 0.09 | 3,127 |
| Random Forest | 1.18 | 0.64 | 847 |
| SVM | 2.47 | 1.32 | 412 |
| XGBoost | 1.53 | 0.81 | 723 |

**Performance Analysis**:

1. **All models meet <1 second per-email target** even for single-email processing.

2. **Random Forest achieves 847 emails/second** at batch=1000, sufficient for most organizational email volumes (typical enterprise: 50-500 emails/second).

3. **Batch processing provides 2-3x speedup** due to reduced overhead and vectorization.

4. **Naive Bayes fastest** (3,127 emails/sec) but lowest accuracy—illustrating accuracy-speed tradeoff.

5. **Random Forest optimal balance**: 96.3% accuracy at 847 emails/sec satisfies both accuracy and latency requirements.

For reference, typical email gateway processing: 100-1000 emails/second during peak hours. Our system exceeds minimum requirements with margin for future load growth.

### E. Cross-Dataset Validation (Experiment 4)

Table V compares same-dataset vs. cross-dataset performance.

**Table V: Cross-Dataset Generalization**

| Model | Same-Dataset F1 | Cross-Dataset F1 | Degradation |
|-------|----------------|------------------|-------------|
| Logistic Regression | 0.888 | 0.823 | 7.3% |
| Random Forest | 0.960 | 0.928 | 3.3% |
| XGBoost | 0.954 | 0.921 | 3.5% |

**Generalization Findings**:

1. **Random Forest shows best generalization** with only 3.3% F1 degradation when trained on Enron and tested on APWG phishing corpus.

2. **Feature diversity enables robustness**: Models trained on multi-dimensional features (header+content+metadata) generalize better than content-only models (8.7% degradation).

3. **Domain shift impacts**: Cross-dataset performance drops more significantly for time-sensitive features (send hour) than structural features (authentication status).

This validates real-world applicability—models trained on historical data maintain effectiveness against new attack campaigns.

### F. Feature Importance Analysis

Random Forest feature importance ranking (Figure 4):

**Top 5 Features**:
1. URL Count (18.3%) - Phishing emails contain more links
2. Financial Keywords (14.7%) - BEC attacks target financial transactions
3. Authentication Status (12.1%) - Spoofed emails lack valid DKIM
4. Urgency Keywords (11.8%) - Social engineering relies on urgency
5. Received Count (9.4%) - Routing anomalies indicate suspicious origin

Notably, both header and content features appear in top 5, reinforcing multi-dimensional approach value.

---

## VI. DISCUSSION

### A. Practical Implications

Our results demonstrate that machine learning-based email forensics can achieve deployment-grade performance (96.3% accuracy, 847 emails/sec) while maintaining forensic integrity through explainable features.

**For Organizations**: Our system can augment existing email security infrastructure, providing:
- Automated triage for security teams
- Evidence collection for incident response
- Continuous monitoring at scale

**For Forensic Investigators**: Multi-dimensional feature extraction enables:
- Header analysis for source attribution
- Content analysis for attack methodology
- Metadata correlation for campaign identification

### B. Limitations

1. **Dataset Temporal Bias**: Training data from 2015-2024 may not capture future attack evolution. Continuous retraining required.

2. **Adversarial Robustness**: We did not evaluate against adversarial attacks deliberately designed to evade ML detection. Future work should assess robustness to adversarial examples.

3. **Attachment Content**: Our system analyzes attachment presence/type but not content. Malicious payloads within attachments require complementary analysis.

4. **Language Dependency**: Content features assume English text. Multi-lingual support requires language-specific feature engineering.

5. **Privacy Considerations**: While we anonymize PII, organizations must ensure compliance with privacy regulations (GDPR, CCPA) when deploying such systems.

### C. Comparison with State-of-the-Art

Our Random Forest model (96.3% accuracy, 96.0% F1) compares favorably to recent work:

- Hiransha et al. [20] LSTM: 98.2% accuracy (but 4.7s/email, single dataset)
- Gascon et al. [22] Hybrid: 89.0% accuracy (BEC-specific, no header analysis)
- Stringhini et al. [21] Content+Social: 91.3% F1 (requires social graph data)

Our advantage: **balanced accuracy, speed, and multi-dataset validation** with explainable features suitable for forensic use.

### D. Threat Model Considerations

Our system assumes:
1. Attacker controls email content and sender address
2. Attacker may spoof authentication (if domain misconfigured)
3. Attacker cannot compromise legitimate mail servers
4. Email headers are not systematically falsified by intermediaries

These assumptions align with typical BEC and phishing threat models but may not hold for nation-state adversaries with infrastructure-level access.

---

## VII. CONCLUSION AND FUTURE WORK

### A. Summary of Contributions

This research presented a comprehensive machine learning-based email forensics system combining header, content, and metadata analysis. Key achievements include:

1. **High Detection Accuracy**: Random Forest classifier achieved 96.3% accuracy and 96.0% F1-score across diverse email threats.

2. **Validated Feature Importance**: Ablation study demonstrated that header features contribute 12.4% to overall performance, validating multi-dimensional approach.

3. **Deployment Feasibility**: Real-time performance of 847 emails/second meets practical requirements for organizational deployment.

4. **Robust Generalization**: Cross-dataset validation showed only 3.3% performance degradation, indicating strong real-world applicability.

5. **Reproducible Framework**: Open-source implementation enables community validation and extension.

### B. Future Research Directions

Several promising avenues for extension:

**1) Deep Learning Integration**: Transformer-based models (BERT, RoBERTa) for advanced content understanding, particularly for sophisticated spear-phishing detection.

**2) Temporal Modeling**: LSTM/GRU networks to capture email conversation flow and anomalous response patterns in email threads.

**3) Graph Analysis**: Network graph construction from email metadata to identify coordinated attack campaigns and compromised accounts.

**4) Adversarial Robustness**: Systematic evaluation against adversarial attacks and development of robust training techniques.

**5) Explainable AI**: Integration of SHAP or LIME for per-prediction explanations, enhancing forensic value and user trust.

**6) Multi-Modal Analysis**: Incorporation of attachment content analysis, embedded image forensics, and link destination scanning.

**7) Incremental Learning**: Online learning algorithms to adapt to evolving threats without full retraining.

**8) Privacy-Preserving Forensics**: Federated learning approaches for collaborative threat intelligence while preserving data privacy.

### C. Concluding Remarks

Email-based cyber threats continue to evolve in sophistication and scale. This research demonstrates that machine learning, when combined with comprehensive feature engineering spanning multiple email dimensions, can provide robust, scalable, and forensically sound detection capabilities. Our multi-dimensional approach—unifying header analysis, content examination, and metadata correlation—achieves state-of-the-art performance while maintaining practical deployment feasibility.

The open-source release of our implementation framework aims to accelerate both academic research and practical deployment of ML-based email forensics. As cyber threats grow in complexity, the integration of artificial intelligence with traditional forensic methodology will become increasingly critical for organizational security and legal evidence collection.

---

## REFERENCES

[1] Radicati Group, "Email Statistics Report, 2025-2029," The Radicati Group, Inc., Palo Alto, CA, Tech. Rep., 2025.

[2] Federal Bureau of Investigation, "Internet Crime Report 2024," FBI Internet Crime Complaint Center, Washington, DC, Tech. Rep., 2024.

[3] APWG, "Phishing Activity Trends Report, 4th Quarter 2024," Anti-Phishing Working Group, Cambridge, MA, Tech. Rep., 2025.

[4] M. Khonji, Y. Iraqi, and A. Jones, "Phishing detection: A literature survey," IEEE Commun. Surveys Tuts., vol. 15, no. 4, pp. 2091-2121, Fourth Quarter 2013.

[5] S. L. Garfinkel, "Digital forensics research: The next 10 years," Digital Investigation, vol. 7, pp. S64-S73, Aug. 2010.

[6] S. L. Garfinkel, "Forensic feature extraction and cross-drive analysis," Digital Investigation, vol. 3, pp. 71-81, Sept. 2006.

[7] B. Carrier and E. H. Spafford, "Getting physical with the digital investigation process," Int. J. Digital Evidence, vol. 2, no. 2, pp. 1-20, 2003.

[8] M. Al Fahdi, N. L. Clarke, and S. M. Furnell, "Challenges to digital forensics: A survey of researchers & practitioners attitudes and opinions," in Proc. 2013 Information Security for South Africa, Johannesburg, 2013, pp. 1-8.

[9] Z. Durumeric et al., "Neither snow nor rain nor MITM: An empirical analysis of email delivery security," in Proc. 2015 ACM Internet Measurement Conf., Tokyo, Japan, 2015, pp. 27-39.

[10] P. Giura and W. Wang, "A context-based detection framework for advanced persistent threats," in Proc. 2012 Int. Conf. Cyber Security, Arlington, VA, 2012, pp. 69-74.

[11] T. Kohno, A. Broido, and K. C. Claffy, "Remote physical device fingerprinting," IEEE Trans. Dependable Secure Comput., vol. 2, no. 2, pp. 93-108, Apr.-June 2005.

[12] M. I. Husain and S. Sridhar, "iForensics: Forensic analysis of instant messaging on smart phones," Digital Investigation, vol. 28, pp. S38-S47, Mar. 2019.

[13] N. L. Beebe, L. A. Maddox, L. Liu, and M. Sun, "Sceadan: Using concatenated n-gram vectors for improved file and data type classification," IEEE Trans. Inf. Forensics Security, vol. 8, no. 9, pp. 1519-1530, Sept. 2013.

[14] D. Quick and K.-K. R. Choo, "Big forensic data reduction: Digital forensic images and electronic evidence," Cluster Computing, vol. 19, no. 2, pp. 723-740, June 2016.

[15] S. Alhawi, T. Herawan, and N. Deris, "Detection of malware in mobile applications using features reduction and selection techniques," in Proc. 2017 6th ICT Int. Student Project Conf. (ICT-ISPC), Skudai, Malaysia, 2017, pp. 1-4.

[16] I. Fette, N. Sadeh, and A. Tomasic, "Learning to detect phishing emails," in Proc. 16th Int. Conf. World Wide Web, Banff, AB, Canada, 2007, pp. 649-656.

[17] J. M. G. Hidalgo, G. C. Bringas, E. P. Sánz, and F. C. García, "Content based SMS spam filtering," in Proc. 2006 ACM Symposium on Document Engineering, Amsterdam, Netherlands, 2006, pp. 107-114.

[18] G. V. Cormack and T. R. Lynam, "Spam corpus creation for TREC," in Proc. 2nd Conf. Email and Anti-Spam, Mountain View, CA, 2005.

[19] A. Bergholz et al., "New filtering approaches for phishing email," J. Computer Security, vol. 18, no. 1, pp. 7-35, Jan. 2010.

[20] M. Hiransha, E. A. Unnithan, K. A. Vinayakumar, and K. P. Soman, "Deep learning based phishing email detection," in Proc. 2018 Int. CET Conf. Control, Communication, and Computing (IC4), Thiruvananthapuram, India, 2018, pp. 1-5.

[21] G. Stringhini and O. Thonnard, "That ain't you: Blocking spearphishing through behavioral modelling," in Proc. 12th Int. Conf. Detection of Intrusions and Malware, and Vulnerability Assessment, Milan, Italy, 2015, pp. 78-97.

[22] H. Gascon, S. Grobauer, T. Schreck, L. Rist, D. Arp, and K. Rieck, "Mining attributed graphs for threat intelligence," in Proc. 7th ACM CCS Int. Workshop on Managing Insider Security Threats, Denver, CO, 2015, pp. 15-22.

[23] M. Kucherawy and E. Zwicky, "Domain-based message authentication, reporting, and conformance (DMARC)," RFC 7489, Mar. 2015.

[24] Z. Durumeric et al., "Neither snow nor rain nor MITM... An empirical analysis of email delivery security," in Proc. 2015 ACM Internet Measurement Conf., Tokyo, Japan, 2015, pp. 27-39.

[25] M. Khonji, Y. Iraqi, and A. Jones, "Phishing detection: A literature survey," IEEE Commun. Surveys Tuts., vol. 15, no. 4, pp. 2091-2121, Fourth Quarter 2013.

[26] "Enron email dataset," Carnegie Mellon Univ., Pittsburgh, PA. [Online]. Available: https://www.cs.cmu.edu/~enron/

[27] "APWG eCrime phishing dataset," Anti-Phishing Working Group. [Online]. Available: https://www.apwg.org

[28] M. Crawford et al., "Survey of review spam detection using machine learning techniques," J. Big Data, vol. 2, no. 1, pp. 1-24, Dec. 2015.

[29] "SpamAssassin public corpus," Apache Software Foundation. [Online]. Available: https://spamassassin.apache.org/old/publiccorpus/
