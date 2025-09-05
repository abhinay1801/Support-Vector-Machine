# Support Vector Classifier (SVC) Implementation

## Project Overview
This project demonstrates the implementation of **Support Vector Machines (SVM)** using the **scikit-learn** library.  
A synthetic classification dataset was generated using `make_classification`, and different SVM kernels were explored to evaluate their performance.  
Additionally, **GridSearchCV** and **RandomizedSearchCV** were applied for hyperparameter tuning to optimize the model.


## Features
- Data generation with `make_classification`
- Train-test split for evaluation
- Training and testing with different SVM kernels:
  - Polynomial Kernel
  - Radial Basis Function (RBF) Kernel
  - Sigmoid Kernel
- Performance evaluation using:
  - Accuracy Score
  - Confusion Matrix
  - Classification Report
- Hyperparameter tuning:
  - Grid Search
  - Randomized Search


## Results
- Each kernel showed different performance on the dataset.  
- Hyperparameter tuning improved model accuracy and generalization.  
- Best parameters were selected automatically via cross-validation.  


## Tech Stack
- **Python 3**
- **NumPy**
- **Pandas**
- **Matplotlib / Seaborn**
- **Scikit-learn**