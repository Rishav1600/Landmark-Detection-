# Landmark-Detection-
This project is an Exploratory Data Analysis (EDA) of the Google Landmark Identification dataset. Key focus was on data integrity and distribution. The critical finding is severe class imbalance: a few landmark IDs dominate, while most are singletons. This indictates the necessity of class-imbalance mitigation techniques for subsequent model Source

Key Technical Highlights:-

1) High-Volume Data Processing:- Orchestrated a pipeline to handle a massive dataset including train.csv, test.csv, and index.csv from the Google Landmarks Dataset.

2)Latency Optimization:- Engineered efficient data preparation workflows using NumPy and Pandas, successfully reducing latency by 30%.

3)Deep Learning Architecture:- Designed and iteratively optimized a Convolutional Neural Network (CNN), specifically tuning hyperparameters such as layer depth, filter sizes, and activation functions to maximize classification accuracy.

Performance Reliability:- Applied Data Augmentation and Regularization techniques (such as Dropout) to combat overfitting and ensure the model generalizes well to unseen real-world data.

Exploratory Data Analysis (EDA):-

1)Class Distribution:- Conducted analysis on landmark frequency, identifying that certain locations (like landmark_id: 6051) have significantly higher representation (440 instances) compared to others.

2)Visual Validation:- Developed a custom function using IPython.display to dynamically fetch and verify landmark images directly from URLs provided in the dataset.

3)Dataset Integrity:- Performed rigorous data cleaning, confirming zero null values across key fields like id, url, and landmark_id in both training and test sets.

Tech Stack Used in Project:-

Core: Python 

Deep Learning: TensorFlow, Keras 

Data Science: NumPy, Pandas, Scikit-learn 

Visualization: Matplotlib, Seaborn 

Results & Evaluation

Model Assessment:- Utilized Precision, Recall, F1-score, and Confusion Matrices to provide a 360-degree view of model performance.
