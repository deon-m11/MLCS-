# MLCS-
# Experiment 02: Problem Definition on Supervised / Unsupervised Machine Learning in Security

## Course Details
- **Course:** Machine Learning in Cyber Security (MLCS)
- **Semester:** VI
- **Program:** TY B.Tech (AI & DS)
- **University:** Somaiya Vidyavihar University
- **Experiment No.:** 02

---

## Aim

To define a structured problem statement for applying supervised and unsupervised machine learning techniques in cybersecurity by understanding the domain, identifying input and output requirements, establishing assumptions, and evaluating feasibility and impact.

---

## Resources Required

- Internet Access  
- IEEE / Springer / Elsevier Digital Libraries  
- GitHub  
- Kaggle Datasets  

---

## Pre-Requisite Knowledge

- Supervised Machine Learning Algorithms  
- Unsupervised Machine Learning Algorithms  
- Basic Cybersecurity Concepts  

---

## Theory

With the increasing reliance on digital systems, cybersecurity threats such as phishing, malware, and intrusion attacks have become more frequent and complex. Machine Learning (ML) and Artificial Intelligence (AI) provide adaptive solutions to detect and mitigate these threats.

However, the effectiveness of ML-based solutions depends largely on a **well-defined problem statement**. A clearly articulated problem ensures that models address real-world challenges, align with security goals, and produce meaningful outcomes.

This experiment focuses on defining an ML problem using a structured methodology within the cybersecurity domain.

---

## Methodology: Steps in Defining a Machine Learning Problem

### 1. Understand the Problem Domain

Cybersecurity involves detecting, analyzing, and preventing digital threats. Common areas include:
- Intrusion Detection
- Malware Analysis
- Spam Filtering
- Phishing Detection

**Example Context:**  
Attackers use deceptive techniques such as fake websites or malicious URLs to steal sensitive user information. These attacks evolve continuously, making static detection systems ineffective.

---

### 2. Articulate the Problem Statement

**Problem Statement:**

> Develop a machine learning-based security system that classifies digital entities as malicious or legitimate with high accuracy, enabling early threat detection and reducing security risks.

This statement:
- Defines the task (classification)
- Addresses real-world security challenges
- Aligns with cybersecurity objectives

---

### 3. Identify Input Data Requirements

**Data Required:**
- URL features (length, special characters, IP usage)
- Network traffic features (packet size, duration, protocol)
- Domain metadata (domain age, registrar)
- Historical security logs

**Format:** CSV / JSON  

**Data Sources:**
- Kaggle
- Public cybersecurity datasets
- Organizational security logs

**Bias & Privacy Considerations:**
- Ensure dataset diversity
- Avoid sensitive personal data
- Prevent overfitting to specific attack types

---

### 4. Define Output Requirements

- **Output Type:** Binary Classification  
  - Malicious  
  - Legitimate  

- **Evaluation Metrics:**
  - Accuracy
  - Precision
  - Recall
  - F1-score

- **Interpretability:**
  - Feature importance analysis
  - Explainable ML techniques

- **Performance Needs:**
  - Fast inference for real-time security monitoring

---

### 5. Establish Constraints and Assumptions

**Constraints:**
- Limited labeled data availability
- Requirement for real-time detection
- Compliance with data privacy regulations

**Assumptions:**
- Training data represents real-world attack patterns
- Selected features are sufficient for classification

**Ethical Considerations:**
- Minimize false positives to avoid blocking legitimate users or services

---

### 6. Evaluate Feasibility and Impact

#### Feasibility
- Supervised models like Decision Trees and Logistic Regression are lightweight and efficient
- Unsupervised models like K-Means and Isolation Forest can detect unknown attacks
- Models can run on standard computing infrastructure

#### Impact
- Reduces manual security monitoring
- Enables early detection of cyber threats
- Improves overall organizational security posture

---

### 7. Document and Refine

All datasets, assumptions, preprocessing steps, and design decisions should be documented using version control tools such as GitHub. Continuous refinement should be based on model performance and feedback.

---

## Results

A complete and structured problem definition document was prepared, covering:
- Domain understanding
- Problem articulation
- Input and output requirements
- Constraints and assumptions
- Feasibility and impact analysis

---

## Outcomes

- Improved understanding of ML problem formulation in cybersecurity
- Clear distinction between supervised and unsupervised ML applications
- Structured approach for designing ML-based security systems

---

## Conclusion

This experiment emphasizes the importance of defining a machine learning problem clearly before implementation. A well-structured problem definition ensures that ML solutions are effective, ethical, and aligned with real-world cybersecurity objectives.

---

## References

- Deepak Goel, *Mastering the Art of Problem Definition in Machine Learning and AI*  
  https://medium.com/@goel_deepakin/mastering-the-art-of-problem-definition-in-machine-learning-and-ai-a838f8837ce2
