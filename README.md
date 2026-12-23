# Week 3: Training and Comparing Two Machine Learning Models

## Project Overview
This project demonstrates supervised machine learning using Python and Scikit-learn. Two regression models are trained and evaluated on the Diabetes Progression dataset.

## Dataset
- Source: Scikit-learn built-in Diabetes Dataset
- Total records: 442
- Input features: 10
- Target: Diabetes disease progression measure

## Models Implemented
1. Linear Regression
2. Random Forest Regressor

## Technologies Used
- Python
- Google Colab
- NumPy
- Pandas
- Scikit-learn

## Model Evaluation

| Model | RMSE | R² Score |
|---|---:|---:|
| Linear Regression | 53.853446 | 0.452603 |
| Random Forest | 54.332408 | 0.442823 |

## Conclusion
Linear Regression performed slightly better than Random Forest on the selected test dataset because it achieved a lower RMSE and a higher R² score.

## How to Run
1. Clone this repository.
2. Install dependencies using `pip install -r requirements.txt`.
3. Open `week3_model_training.ipynb` in Jupyter Notebook or Google Colab.
4. Run all cells.

## Note
This project is for educational purposes and is not intended for medical diagnosis.
