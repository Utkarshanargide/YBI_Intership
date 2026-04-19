# YBI_Intership

📧 Spam Email Detection using Machine Learning
📌 Project Overview

This project focuses on building a Machine Learning model to classify emails/SMS messages as Spam or Not Spam (Ham) using Natural Language Processing (NLP) techniques.

It demonstrates how raw text data can be processed, transformed into numerical features, and used to train a classification model.

🚀 Features
Text preprocessing using NLP
Feature extraction using TF-IDF Vectorization
Classification using Logistic Regression
Model evaluation with accuracy, precision, recall, and F1-score
Real-time prediction on custom input messages
🗂️ Dataset
The dataset consists of labeled SMS messages.
Labels:
ham → Not Spam (0)
spam → Spam (1)

Source:
https://raw.githubusercontent.com/justmarkham/pycon-2016-tutorial/master/data/sms.tsv

🛠️ Technologies Used
Python
Pandas
NumPy
Scikit-learn
⚙️ Installation & Setup
Clone the repository:
git clone https://github.com/your-username/spam-email-detection.git
cd spam-email-detection
Install required libraries:
pip install pandas numpy scikit-learn
Run the script:
python spam_detection.py
🧠 How It Works
1. Data Preprocessing
Load dataset using Pandas
Convert labels (ham, spam) into numeric values
2. Train-Test Split
Split data into training and testing sets (80/20)
3. Feature Extraction
Use TF-IDF Vectorizer to convert text into numerical format
4. Model Training
Train a Logistic Regression model on TF-IDF features
5. Prediction & Evaluation
Evaluate model using:
Accuracy
Precision
Recall
F1-score
📊 Model Performance
Accuracy: 96.95%

Class-wise Performance:
- Ham (0):
  Precision: 0.97
  Recall:    1.00

- Spam (1):
  Precision: 1.00
  Recall:    0.77
🧪 Example Prediction
sample_email = ["You have won a free lottery. Click now to claim prize"]

Output:

Spam
📷 Project Workflow
Text Data → Preprocessing → TF-IDF → Logistic Regression → Prediction
⚠️ Challenges Faced
Converting text data into numerical format
Selecting the right model for classification
Handling imbalance in spam vs ham data
📚 Learnings
Understanding NLP basics
Feature extraction using TF-IDF
Building and evaluating ML classification models
Real-world application of supervised learning
🔮 Future Improvements
Use advanced models like:
Naive Bayes
Random Forest
Deep Learning (LSTM)
Improve recall for spam detection
Add GUI or Web App (Flask/Streamlit)
🤝 Contributing

Contributions are welcome! Feel free to fork this repository and submit a pull request.

📜 License

This project is open-source and available under the MIT License.
