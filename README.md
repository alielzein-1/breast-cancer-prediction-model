# Breast Cancer Detection Model

A machine learning model that predicts whether a breast tumor is **malignant** or **benign** using clinical data.

This project uses the **Wisconsin Breast Cancer Dataset** from Kaggle and implements **Logistic Regression** to classify tumors based on 30 features derived from digitized images of fine needle aspirates (FNA) of breast masses.

---

## Features

- Automatic dataset download via **Kaggle API**  
- Data cleaning and preprocessing  
- Encoding of diagnosis labels  
- Train-test split with feature scaling  
- Logistic Regression model for classification  
- Model evaluation using accuracy and confusion matrix  

---

## Included Files
- breast_cancer_prediction.ipynb - Main Jupyter Notebook with complete code and analysis 
- README.md - This documentation file

---

## Getting Started

1. **Clone the repository**  
git clone https://github.com/alielzein-1/Breast_Cancer_Detection_Model.git
cd Breast_Cancer_Detection_Model

2. **Install Dependencies**

pip install pandas numpy scikit-learn jupyter matplotlib seaborn kaggle

3. **Set up Kaggle API Credentials**
import os
os.environ['KAGGLE_USERNAME'] = "your_username"
os.environ['KAGGLE_KEY'] = "your_api_key"

4. **Download the dataset**
!kaggle datasets download -d uciml/breast-cancer-wisconsin-data
!unzip breast-cancer-wisconsin-data.zip


## Dataset
- Name: Breast Cancer Wisconsin (Diagnostic) Dataset
- Source: Kaggle
- Description: 569 samples of breast cancer cell nuclei, with 32 features extracted from digitized images.
- Target Variable: diagnosis
- M = Malignant (212 cases)
- B = Benign (357 cases)

## Key Features:
Radius, Texture, Perimeter, Area, Smoothness
Compactness, Concavity, Concave Points
Symmetry, Fractal Dimension
(All measured as mean, standard error, and worst values)

## Data Preprocessing
Removed unnecessary columns (Unnamed: 32)
Encoded diagnosis: M → 1, B → 0
Standardized features with StandardScaler
Split data: 75% training, 25% testing

## Model and Performance
Model: Logistic Regression
Evaluation Metrics:
- Accuracy: 96.5%
Confusion Matrix:

|                      | Predicted Benign | Predicted Malignant |
|----------------------|------------------|---------------------|
| **Actual Benign**    | 86               | 1                   |
| **Actual Malignant** | 4                | 52                  |

## Results Summary:
Out of 147 test samples:
- 86 Benign correctly predicted
- 52 Malignant correctly predicted
- Only 1 Benign misclassified as Malignant
- Only 4 Malignant misclassified as Benign

This demonstrates the model’s strong ability to distinguish between benign and malignant tumors using clinical features.
