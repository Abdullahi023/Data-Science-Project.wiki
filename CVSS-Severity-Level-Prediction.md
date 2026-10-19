#** Project title: Cybersecurity Vulnerability Severity Prediction Using Graph Machine **Learning
Team Info: Chesda Saroth, Tabitha Ondieki, Abdullahi Oyeniyi
Project repo: https://github.com/Abdullahi023/Data-Science-Project.git
Project Description: The goal of this project is to develop marchine learning model that predict the severity of cybersecurity vulnearability using the Unified Cybersecurity Knowledge Graph (UCKG). The UCKG contains cybersecurity information, including Common Vulnerabilities and Exposures (CVE), Common Weakness Enumeration (CWE), Common Attack Pattern Enumeration and Classification (CAPEC), MITRE ATT&CK techniques, and mitigation strategies. By analyzing vulnerability characteristics and relationships within the knowledge graph, we aim to classify vulnerabilities into four severity levels: Low, Medium, High, and Critical, based on the Common Vulnerability Scoring System (CVSS).
We will compare traditional machine learning algorithms with graph-based approaches to determine whether knowledge graph relationships can improve vulnerability severity prediction. The project aims to support cybersecurity professionals in identifying and prioritizing potentially dangerous vulnerabilities.

> > > Dataset: Unified Cybersecurity Knowledge Graph (UCKG). The UCKG integrates cybersecurity information from multiple sources into a graph structure, representing cybersecurity entities as nodes and their relationships as edges.
> > > Data Size: To be determined after extracting the relevant CVE nodes and relationships.
> > > Data Structure: Graph-based dataset containing nodes, edges, and node properties.
> > > Data Sources: CVE, CWE, CAPEC, MITRE ATT&CK, and mitigation information.
> > > Data Types:- Numerical: CVSS scores (if available), node degree, and graph-based features.
> > > - Categorical: Vulnerability severity levels, vulnerability types, and attack categories.
> > > - Text: Vulnerability descriptions, attack patterns, and mitigation descriptions.
> > > - Graph Relationships: Connections between vulnerabilities, weaknesses, attack patterns, techniques, and mitigations.

> > > Target Variable: CVSS severity level (Low, Medium, High, Critical).


Potential Data Challenges:
- Missing CVSS scores or severity labels.
- Imbalanced severity categories.
- Incomplete relationships between cybersecurity entities.
- High-dimensional graph features.
- Different CVSS scoring versions.
4. Project Details — Proposed Learning Tasks
We plan to perform the following five machine learning tasks using the UCKG dataset.
Task 1: Node Classification — Vulnerability Severity Prediction
- Objective: Predict the CVSS severity category of CVE nodes.
- Methods: Random Forest, XGBoost, and Graph Convolutional Networks (GCN).
- Evaluation: Accuracy, Precision, Recall, F1-score, and Confusion Matrix.
- Expected Outcome: A classification model capable of predicting vulnerability severity using vulnerability characteristics and graph relationships.
Task 2: Regression — CVSS Score Prediction
- Objective: Predict numerical CVSS scores for vulnerabilities.
- Methods: Linear Regression, Random Forest Regressor, and XGBoost Regressor.
- Evaluation: Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R².
- Expected Outcome: A regression model that estimates vulnerability severity scores.
Task 3: Clustering — Vulnerability Pattern Discovery
- Objective: Group vulnerabilities based on similar characteristics and graph relationships.
- Methods: K-Means, DBSCAN, and Leiden Community Detection.
- Evaluation: Silhouette Score and cluster interpretation.
- Expected Outcome: Identify groups of vulnerabilities with similar weaknesses, attack patterns, or severity characteristics.
Task 4: Anomaly Detection — Unusual Vulnerability Identification
- Objective: Identify vulnerabilities with unusual characteristics or unexpected severity compared with similar vulnerabilities.
- Methods: Isolation Forest and Local Outlier Factor (LOF).
- Evaluation: Anomaly score analysis and manual inspection of identified outliers.
- Expected Outcome: Identify unusual vulnerability patterns that may require further investigation.
Task 5: Link Prediction — Missing Cybersecurity Relationships
- Objective: Predict potential missing relationships between CVE nodes and related cybersecurity entities.
- Methods: Node2Vec, GraphSAGE, and Logistic Regression.
- Evaluation: ROC-AUC, Precision, Recall, and Hits@K.
- Expected Outcome: Identify plausible missing relationships between vulnerabilities, weaknesses, and attack patterns.
5. Project Methodology
The project will follow these steps:
1. Data Extraction: Extract CVE nodes, relevant properties, and relationships from the UCKG.
2. Data Preprocessing: Handle missing values, remove duplicates, encode categorical variables, and prepare graph features.
3. Exploratory Data Analysis: Analyze severity distributions, vulnerability characteristics, and graph connectivity.
4. Feature Engineering: Generate numerical, categorical, text-based, and graph-based features.
5. Model Development: Train machine learning models for the five proposed learning tasks.
6. Model Evaluation: Compare model performance using appropriate evaluation metrics.
7. Visualization: Create graphs, charts, and visualizations showing vulnerability severity, clusters, and predicted relationships.
To avoid data leakage, CVSS scores and severity labels will not be included as input features when predicting vulnerability severity.
6. Expected Outcomes
By the end of this project, we expect to:
- Develop a machine learning model that predicts cybersecurity vulnerability severity.
- Compare traditional machine learning methods with graph-based approaches.
- Identify patterns and relationships among cybersecurity vulnerabilities.
- Evaluate whether graph features improve prediction accuracy.
- Visualize vulnerability distributions, clusters, and relationships.
- Document our methodology, experimental results, and findings in our GitHub repository.
7. References
1. FIRST. (2023). Common Vulnerability Scoring System Version 4.0: Specification Document. [FIRST CVSS Documentation](https://www.first.org/cvss/v4.0/specification-document?utm_source=chatgpt.com)
2. Kipf, T. N., & Welling, M. (2017). Semi-Supervised Classification with Graph Convolutional Networks. International Conference on Learning Representations (ICLR). [Research Paper](https://arxiv.org/abs/1609.02907?utm_source=chatgpt.com)
3. Hamilton, W. L., Ying, R., & Leskovec, J. (2017). Inductive Representation Learning on Large Graphs. Advances in Neural Information Processing Systems (NeurIPS). [Research Paper](https://arxiv.org/abs/1706.02216?utm_source=chatgpt.com)
4. Grover, A., & Leskovec, J. (2016). node2vec: Scalable Feature Learning for Networks. Proceedings of the 22nd ACM SIGKDD International Conference on Knowledge Discovery and Data Mining. [Research Paper](https://arxiv.org/abs/1607.00653?utm_source=chatgpt.com)
5. MITRE. Common Vulnerabilities and Exposures (CVE). [CVE Program](https://www.cve.org/?utm_source=chatgpt.com)
