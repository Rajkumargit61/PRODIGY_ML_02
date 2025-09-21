# PRODIGY\_ML\_02

## Customer Segmentation using K-Means Clustering

This project is part of the *PRODIGY Internship (Machine Learning Task 2). The goal is to perform customer segmentation for a retail store using **K-Means Clustering* based on purchase history.

---

## 📂 Project Structure


PRODIGY_ML_02/
│
├── ML_task_02.py        # Main Python script for clustering
├── Mall_Customers.csv    # Dataset
└── README.md             # Project documentation


---

## 📊 Dataset

* *Source*: Mall Customer Segmentation Data
* *Columns*:

  * CustomerID
  * Gender
  * Age
  * Annual Income (k$)
  * Spending Score (1-100)

---

## ⚙ Steps Performed

1. Load the dataset.
2. Select relevant features (Annual Income, Spending Score).
3. Standardize features.
4. Apply *Elbow Method* to determine the optimal number of clusters.
5. Perform *K-Means clustering*.
6. Visualize customer segments with scatter plots.
7. Assign cluster labels to each customer.

---

## 📈 Results

* Customers are grouped into distinct segments.
* Each cluster represents a unique customer type (e.g., high income–low spending, low income–high spending, etc.).

---

## ▶ How to Run

1. Clone this repository:

   bash
   git clone https://github.com/Rajkumargit61/PRODIGY_ML_02.git
   
2. Navigate to the project folder:

   bash
   cd PRODIGY_ML_02
   
3. Install dependencies:

   bash
   pip install pandas matplotlib scikit-learn
   
4. Run the script:

   bash
   python ML_task_02.py
   

---

## 📌 Requirements

* Python 3.8+
* pandas
* matplotlib
* scikit-learn

---

## ✨ Example Output

* Elbow curve to choose optimal clusters.
* Scatter plot of customer segments.
* Dataframe with cluster labels added.

---

## 🙌 Acknowledgements

* Dataset from Kaggle: Mall Customer Segmentation Data

* Developed as part of *PRODIGY Internship (Machine Learning Track)*.
