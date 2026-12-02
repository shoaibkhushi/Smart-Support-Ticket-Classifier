# 🎫 Smart Support Ticket Classifier

### IEEE LGU AI/ML Cohort One – Fall 2026
**Mid-Cohort Collaborative Project**
## Project Lead
# Abdullah & Alina 


A Machine Learning and Natural Language Processing (NLP) project that automatically classifies customer support messages into different categories using TF-IDF and Logistic Regression.

---

## 📌 Project Overview

Companies receive hundreds of customer support messages every day related to payments, account access, technical problems, and general inquiries.

Manually categorizing these messages requires time and effort.

The **Smart Support Ticket Classifier** aims to automate this process using Machine Learning. It analyzes customer messages and predicts the most appropriate support category.

### Example

**Input:**
```text
I was charged twice for my monthly subscription.
```

**Predicted Output:**
```text
Billing Issue
```

---

## 🎯 Project Objectives

- Understand and apply Machine Learning concepts.
- Perform data cleaning and preprocessing.
- Analyze customer support data using Pandas and NumPy.
- Perform Exploratory Data Analysis (EDA).
- Convert text into numerical features using TF-IDF.
- Train a Logistic Regression classification model.
- Evaluate model performance.
- Predict categories for unseen customer messages.
- Practice collaborative development using Git and GitHub.

---

## 📂 Support Ticket Categories

The model classifies messages into four categories:

| Category | Description |
|---|---|
| Account Access | Login, passwords, account recovery |
| Billing Issue | Payments, refunds, subscriptions |
| Technical Issue | Application errors, bugs, crashes |
| General Inquiry | General questions and information |

---

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Scikit-learn | Machine Learning |
| TF-IDF | Text feature extraction |
| Logistic Regression | Classification algorithm |
| Google Colab | Development environment |
| Git & GitHub | Version control and collaboration |

---

## ⚙️ Project Workflow

1. **Dataset Collection:** Obtain a labelled customer support dataset.
2. **Data Cleaning:** Handle missing values, duplicates, and inconsistent labels.
3. **Text Preprocessing:** Convert text to lowercase and remove unnecessary characters.
4. **Exploratory Data Analysis:** Analyze category distribution and visualize patterns.
5. **Feature Extraction:** Apply TF-IDF to convert text into numerical features.
6. **Model Training:** Train the Logistic Regression classifier.
7. **Model Evaluation:** Evaluate predictions using accuracy, precision, recall, F1-score, and confusion matrix.
8. **Prediction System:** Predict categories for new customer messages.

---

## 🤖 Machine Learning Model

**Algorithm:** Logistic Regression

**Feature Extraction:** TF-IDF (Term Frequency-Inverse Document Frequency)

The TF-IDF technique converts text messages into numerical representations so that a machine learning algorithm can process them.

Logistic Regression learns patterns from labelled messages and predicts the category of new support tickets.

---

## 📊 Model Evaluation

The model will be evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

### Model Performance

Update this section with your actual notebook results after training.

| Metric | Result |
|---|---|
| Accuracy | Pending |
| Precision | Pending |
| Recall | Pending |
| F1-score | Pending |

---

## 🔍 Prediction Example

**Input Message:**
```text
My application keeps crashing whenever I open it.
```

**Expected Prediction:**
```text
Technical Issue
```

The prediction system will also be tested using at least five new customer messages that were not included in the training dataset.

---

## 📁 Repository Structure

```text
smart-support-ticket-classifier/
│
├── data/
│   └── support_tickets.csv
│
├── notebooks/
│   └── support_ticket_classifier.ipynb
│
├── screenshots/
│   └── model_results.png
│
├── README.md
│
└── requirements.txt
```

---

## 🚀 Installation & Usage

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project

```bash
cd smart-support-ticket-classifier
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Notebook

Open the notebook:

```text
notebooks/support_ticket_classifier.ipynb
```

You can run it using Google Colab or Jupyter Notebook.

Execute all cells sequentially to perform data preprocessing, EDA, model training, evaluation, and predictions.

---

## 👥 Team Collaboration

**Project:** IEEE AI/ML Cohort One – Mid-Cohort Collaborative Project

**Project Leads:**
- Abdullah Faisal
- Alina Irshad

**Team Members:**
- Muhammad Shoaib
- [Add Second Team Member's Name]

### Individual Contributions

**Member 1 – Data Preparation & Analysis**
- Dataset collection
- Data cleaning and preprocessing
- Exploratory Data Analysis
- Data visualization

**Member 2 – Machine Learning & Evaluation**
- TF-IDF implementation
- Logistic Regression model
- Model evaluation
- Prediction system

Both members contribute to testing, integration, documentation, and final demonstration. Update these roles according to actual work completed.

---

## 📚 Learning Outcomes

Through this project, we aim to gain practical experience in:

- Natural Language Processing (NLP)
- Data preprocessing and analysis
- Text feature extraction
- Supervised Machine Learning
- Classification algorithms
- Model evaluation
- Git and GitHub collaboration

---

## 🔮 Future Improvements

- Develop a web-based support ticket classification interface.
- Add more customer support categories.
- Experiment with additional classification algorithms.
- Improve prediction performance using larger datasets.
- Integrate the classifier into an automated customer support workflow.

---

## 📜 Acknowledgement

Special thanks to **IEEE LGU Student Branch** and our AI/ML Cohort One project leads, **Abdullah Faisal and Alina Irshad**, for providing learning guidance and the opportunity to work on this collaborative Machine Learning project.

---

**IEEE AI/ML Cohort One | Fall 2026**

*Learning. Building. Collaborating.*