# 🚢 TitanicIQ – Titanic Survival Prediction

A beginner-friendly Machine Learning project that predicts whether a Titanic passenger survived, using a **Decision Tree Classifier**.

## 📌 Overview
- **Input features:** `Pclass` (ticket class: 1, 2, 3) and `Fare` (ticket price)
- **Target:** `Survived` (0 = Did not survive, 1 = Survived)
- **Dataset:** Titanic `train.csv` from [Kaggle](https://www.kaggle.com/c/titanic/data) (891 passengers)
- **Accuracy:** ~76% on test data

## 🛠️ Tech Stack
- Python
- Pandas
- Scikit-learn
- Jupyter Notebook

## ⚙️ How It Works
1. Load the dataset using Pandas
2. Select `Pclass`, `Fare` and `Survived` columns
3. Handle missing values using `fillna()`
4. Split data into 80% training and 20% testing
5. Train a Decision Tree Classifier
6. Evaluate model accuracy
7. Enter passenger details to get a survival prediction

## ▶️ How to Run
1. Clone this repository
   ```
   git clone https://github.com/khuc-choudhary/titanic-survival-prediction-ml-model.git
   ```
2. Install the required libraries
   ```
   pip install pandas scikit-learn
   ```
3. Open `TitanicIQ.ipynb` in Jupyter Notebook and run all cells

## 📁 Project Files
| File | Description |
|------|-------------|
| `TitanicIQ.ipynb` | Main notebook: data loading, training, evaluation, prediction |
| `train.csv` | Titanic dataset |

## 📊 Sample Prediction
| Pclass | Fare | Prediction |
|--------|------|------------|
| 1 | 80.00 | Survived |
| 3 | 7.25 | Did Not Survive |

## 👩‍💻 Author
**Khushi Mangal Singh**
GitHub: [khuc-choudhary](https://github.com/khuc-choudhary)
