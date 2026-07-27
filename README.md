# Audio-Based Age Prediction

A regression project for predicting a speaker's age from audio recordings.

The notebook includes data exploration, preprocessing, audio feature extraction with Librosa, and the comparison of different regression models:

- Linear Regression
- Random Forest Regressor
- Neural Networks

Model performance is evaluated using the Root Mean Squared Error (RMSE).

## Repository Structure

- `audio_age_prediction.ipynb` – complete data analysis and modelling pipeline;
- `Winter_submission_GRECO.pdf` – project report.

## Requirements

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Librosa
- Scikit-learn
- TensorFlow / Keras

## Data

The dataset is not included in this repository. The notebook expects:

- `development.csv`
- `evaluation.csv`
- the corresponding audio files referenced in the `path` column.

## Author

Letizia Greco  
Politecnico di Torino
