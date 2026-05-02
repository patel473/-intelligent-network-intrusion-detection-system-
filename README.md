# 🛡️ Intelligent Network Intrusion Detection System (NIDS) using Machine Learning

## 📌 Overview

This project presents an Intelligent Network Intrusion Detection System (NIDS) built using Machine Learning and Deep Learning techniques. The system is designed to detect and classify network intrusions by analyzing traffic data and identifying malicious activities.

It uses the NSL-KDD dataset, a refined version of the KDD Cup 1999 dataset, to ensure better model performance and realistic evaluation.

## 🚀 Features

- Data preprocessing and cleaning
- Exploratory Data Analysis (EDA)
- Handling imbalanced datasets
- Feature selection and importance analysis
- Multiple ML model training (classification)
- Deep Learning model using Neural Networks
- Model comparison and evaluation
- Confusion matrix and ROC curve visualization

## 🗂️ Project Structure

```
NIDS-ML/
├── Project_Intelligent_Network_Intrusion_Detection_System.ipynb
├── README.md
└── dataset/          # NSL-KDD
```

## 📊 Dataset

- **Dataset Used:** NSL-KDD
- Contains labeled network traffic data
- Includes normal and attack categories such as:
  - DoS (Denial of Service)
  - Probe
  - R2L (Remote to Local)
  - U2R (User to Root)

## ⚙️ Technologies Used

- Python
- NumPy & Pandas
- Matplotlib & Seaborn
- Scikit-learn
- TensorFlow / Keras (for Deep Learning)

## 🧠 Models Implemented

- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)
- Neural Network (Deep Learning)

## 📈 Workflow

1. Environment setup and library installation
2. Load and explore dataset
3. Perform EDA (data visualization & insights)
4. Data preprocessing (encoding, scaling, etc.)
5. Handle class imbalance
6. Feature selection
7. Train multiple ML models
8. Build Deep Learning model
9. Evaluate and compare models
10. Visualize results (Confusion Matrix, ROC Curve)

## 📌 Results

- Compared multiple models based on accuracy, precision, recall, and F1-score
- Deep learning model provides improved detection performance
- Visualization helps in understanding model behavior and misclassifications

## ▶️ How to Run

1. Clone the repository:

```bash
git clone https://github.com/your-username/NIDS-ML.git
cd NIDS-ML
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Run the Jupyter Notebook:

```bash
jupyter notebook
```

## 💡 Future Improvements

- Real-time intrusion detection system
- Integration with cloud platforms (AWS, Azure)
- Use of advanced models (LSTM, Transformer)
- Deployment as a web application

## 👨‍💻 Author

Manav Patel

## 📜 License

This project is for academic and research purposes.
