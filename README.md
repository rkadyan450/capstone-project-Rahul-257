# capstone-project-Rahul-257
# 🛡️ Mini AI Cybersecurity Assistant
### ENSP355 – AI in Cyber Security | Capstone Project

An AI-powered cybersecurity assistant that detects suspicious login activities and potential threats in messages using Machine Learning, Neural Networks, and rule-based detection.

The project combines multiple detection techniques to identify potential cyber threats, classify risk levels, explain suspicious indicators, and recommend human review when necessary.

---

## 📌 Project Overview

The **Mini AI Cybersecurity Assistant** is an educational cybersecurity project designed to demonstrate how Artificial Intelligence and Machine Learning can help identify potential cyber threats.

It analyzes login activity and message content using different detection techniques and generates combined results to support cybersecurity analysis.

### 🎯 Objectives

- Detect suspicious login activities.
- Identify phishing, malware, and ransomware indicators.
- Apply Machine Learning for threat classification.
- Compare Decision Tree and Neural Network predictions.
- Mask sensitive information to protect privacy.
- Assign risk levels: Low, Medium, and High.
- Recommend human review for high-risk or uncertain results.

---

## 🚀 Features

- **Rule-Based Detection:** Identifies phishing, malware, and ransomware keywords.
- **Decision Tree Classifier:** Classifies login activity as Normal or Suspicious.
- **Neural Network:** Predicts suspicious login activity using a trained neural network.
- **Privacy Protection:** Masks email addresses, IP addresses, and account identifiers.
- **Risk Assessment:** Assigns Low, Medium, or High risk levels.
- **Threat Explanation:** Displays matched indicators and prediction information.
- **Human Review:** Flags high-risk, conflicting, or low-confidence predictions.
- **Data Visualization:** Generates charts for model comparison and feature importance.
- **Scenario Testing:** Tests five different cybersecurity scenarios.

---

## 🧠 Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development environment |
| Pandas | Data processing |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Scikit-learn | Decision Tree and model evaluation |
| TensorFlow / Keras | Neural Network |
| Machine Learning | Suspicious activity classification |

---

## ⚙️ Project Methodology

The project follows these steps:

1. **Data Collection:** Loads synthetic login activity and message datasets.
2. **Data Preprocessing:** Cleans missing values and prepares numerical features.
3. **Privacy Masking:** Masks sensitive identifiers before displaying information.
4. **Rule-Based Detection:** Checks messages for suspicious keywords.
5. **Machine Learning:** Trains a Decision Tree classifier.
6. **Neural Network:** Trains a small neural network to predict suspicious activities.
7. **Threat Analysis:** Combines detection results and explains suspicious indicators.
8. **Risk Assessment:** Assigns risk levels based on the combined analysis.
9. **Human Verification:** Flags uncertain or high-risk cases for human review.
10. **Result Generation:** Displays charts, scenario results, and exports a CSV report.

---

## 📂 Project Structure

```text
Mini-AI-Cybersecurity-Assistant/
│
├── Mini_AI_Cybersecurity_Assistant.ipynb
│
├── data/
│   ├── login_activity.csv
│   └── message_samples.csv
│
├── sample_expected_scenarios.csv
│
├── Responsible_Use_Checklist.pdf
│
└── README.md
```

---

## 💻 How to Run the Project

### Option 1: Google Colab (Recommended)

1. Download or clone this repository.
2. Open [Google Colab](https://colab.research.google.com/).
3. Select **File → Upload Notebook**.
4. Upload `Mini_AI_Cybersecurity_Assistant.ipynb`.
5. Create a folder named `data` in the Colab Files panel.
6. Upload `login_activity.csv` and `message_samples.csv` into the `data` folder.
7. Open the notebook.
8. Select **Runtime → Run all**.
9. Wait for the models to train and the results to appear.
10. Review the predictions, charts, and combined results.

**Important:** The notebook requires both training CSV files inside the `data` folder. The `sample_expected_scenarios.csv` file contains expected demonstration scenarios; it is not a replacement for the two training datasets.

### Option 2: Run Locally

Install Python 3.10 or later.

Install the required libraries:

```bash
pip install numpy pandas matplotlib scikit-learn tensorflow jupyter
```

Run the notebook:

```bash
jupyter notebook Mini_AI_Cybersecurity_Assistant.ipynb
```

---

## 🧪 Demonstration Scenarios

The project evaluates five cybersecurity scenarios.

| Scenario | Expected Analysis |
|---|---|
| Normal message and normal login | Low Risk |
| Urgent account verification | Potential Phishing |
| Repeated failed logins on a new device | High Risk |
| Large download at unusual time | Medium/High Risk |
| Conflicting or low-confidence predictions | Human Review |

The final classification depends on the model predictions and confidence levels.

---

## 📊 Expected Project Outcomes

The project demonstrates:

- Identification of suspicious login patterns.
- Detection of common phishing, malware, and ransomware indicators.
- Comparison of Decision Tree and Neural Network predictions.
- Explanation of suspicious activity.
- Privacy masking of sensitive identifiers.
- Risk-based classification.
- Human review recommendations.
- Visual representation of model performance and feature importance.
- Export of combined results into `final_combined_results.csv`.

---

## 🔐 Responsible Use and Security

This project is developed strictly for educational and academic purposes.

- Only synthetic or sanitized sample data should be used.
- Do not upload confidential institutional information.
- Do not test real accounts or live networks.
- Do not open suspicious links or execute malware.
- Mask email addresses, IP addresses, and account identifiers.
- High-risk results must be verified by an authorized human reviewer.
- AI predictions are decision-support information, not proof of a cyberattack.

See `Responsible_Use_Checklist.pdf` for additional guidelines.

---

## ⚠️ Limitations

- The project uses synthetic classroom datasets.
- Model performance may vary depending on the dataset and training environment.
- Keyword-based detection may generate false positives.
- Machine Learning predictions are not guaranteed to identify every threat.
- This prototype is not a replacement for professional cybersecurity monitoring systems.

---

## 🔮 Future Improvements

- Real-time threat monitoring using authorized data sources.
- Improved phishing detection using Natural Language Processing.
- Advanced deep learning models.
- Interactive cybersecurity dashboard.
- Email threat analysis.
- Automated security alerts with human approval.
- Integration with authorized security monitoring tools.

---

## 👨‍💻 Academic Project Information

**Project Name:** Mini AI Cybersecurity Assistant

**Subject:** ENSP355 – AI in Cyber Security

**Project Type:** Capstone Project

**Domain:** Artificial Intelligence and Cyber Security

**Development Environment:** Google Colab

---

## ⭐ Conclusion

The Mini AI Cybersecurity Assistant demonstrates how Artificial Intelligence and Machine Learning can support cybersecurity threat detection.

By combining rule-based detection, Decision Tree classification, Neural Networks, privacy masking, risk assessment, and human verification, the project provides an integrated educational prototype for understanding AI-based cybersecurity solutions.

**Built with Python, Machine Learning, and Artificial Intelligence.** 🛡️
