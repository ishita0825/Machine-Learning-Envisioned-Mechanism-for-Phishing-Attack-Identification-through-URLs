# Phishing Attack Detection through URLs using Machine Learning

A GUI-based application that detects phishing URLs using multiple machine learning models, built as a team project.

## Overview

This project applies and compares several machine learning algorithms to classify URLs as legitimate or phishing, based on extracted URL features. An ensemble model combining all individual classifiers is also implemented to improve overall detection performance. A desktop GUI (built with Tkinter) allows users to check a URL directly.

## Models Used

- Logistic Regression
- Random Forest
- XGBoost
- Support Vector Machine (SVM)
- Naive Bayes
- Convolutional Neural Network (CNN)
- Bidirectional LSTM (BiLSTM)
- **Ensemble model** combining the outputs of all the above

## Dataset

The dataset used for training and evaluation is sourced from [Mendeley Data](https://data.mendeley.com/datasets/6tm2d6sz7p/1).

## Methodology

1. **Data Cleaning** — preprocessing and cleaning the raw dataset (`data_cleaning.py`)
2. **Feature Selection** — selecting the most relevant URL-based features (`feature_selection.py`)
3. **Model Training** — training all seven ML/DL models on the processed dataset (`models.py`)
4. **Evaluation** — comparing model performance using confusion matrices and bar charts (`confusion_matrix.py`)
5. **Ensemble Learning** — combining predictions from all models to improve accuracy
6. **GUI** — a Tkinter-based interface for real-time URL classification (`GUI/`)

## Repository Structure

```
├── GUI/                    # Tkinter-based GUI application
├── Dataset.csv.zip         # Dataset used for training/testing
├── data_cleaning.py        # Data preprocessing
├── feature_selection.py    # Feature engineering/selection
├── models.py                # ML/DL model training
├── confusion_matrix.py     # Model evaluation & visualization
├── libraries_required       # List of dependencies
└── cyber_proposal.pdf      # Initial project proposal
```

## Installation & Usage

```bash
git clone https://github.com/ishita0825/Machine-Learning-Envisioned-Mechanism-for-Phishing-Attack-Identification-through-URLs.git
cd Machine-Learning-Envisioned-Mechanism-for-Phishing-Attack-Identification-through-URLs
pip install -r libraries_required
python GUI/<gui_file>.py
```

*(Update the exact GUI entry-point filename above once confirmed.)*

## License

*(Add a license if you'd like this to be reusable by others, e.g. MIT.)*
