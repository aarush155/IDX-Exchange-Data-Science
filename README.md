# IDX-Exchange-Data-Science
House Price Prediction
A machine-learning project that estimates residential property listing
prices and provides a Streamlit interface for making predictions.
Project overview
The project compares a simple baseline model with Decision Tree and
Random Forest regressors. The best-performing model in the recorded
evaluation was the Random Forest.

The Streamlit interface is designed to accept these property details:
- LivingArea --- living area in square feet
- Beds --- number of bedrooms
- Baths --- number of bathrooms
- LotSize --- lot size
It then displays the model's estimated property price.
Dataset source
The modeling work used a property-listings dataset containing 749
listings, with listing price as the prediction target.

Dataset source / download URL: Add the original dataset name and
source URL here before publishing this project. The source URL was not
included in the project details available when this README was prepared,
so it is intentionally not guessed.

The recorded dataset included a HighSchoolDistrict field. Elementary-
and middle-school district fields were empty in the available data. No
geographic spatial join was performed.
Preprocessing and feature engineering
The recorded modeling workflow used the following preprocessing:
1. Split the data into training and test sets using an 80/20 split and
   random_state=42 (599 training rows and 150 test rows).
2. Imputed missing numerical values with the median.
3. Imputed missing categorical values with the most frequent value.
4. One-hot encoded categorical school-district features.
5. Added derived property features:
   - BedBathRatio
   - PropertyAge
   - LivingAreaPerBedroom
The candidate predictors included bedrooms, bathrooms, year built,
living area, garage spaces, lot size, the engineered features, and
available district fields.

Use the same fitted preprocessing steps at prediction time as were used
during training. In particular, do not fit imputers or encoders again on
individual user inputs.
Models tested and results
The models were evaluated on the same held-out test set. The recorded
results were:

  Model                         Test R²        Test MAE
  Baseline                       -0.008       $634,637
Decision Tree Regressor        -0.456       $392,283
Random Forest Regressor     0.692   $252,192

Best model: Random Forest Regressor. It achieved the highest test R²
and lowest test MAE among the tested models.

The recorded Random Forest configuration used n_estimators=100 and
max_depth=15. The Decision Tree configuration used max_depth=10.
- R² measures how much variation in the target is explained by the
  model. Higher is better.
- MAE (Mean Absolute Error) is the average absolute difference
  between predicted and actual prices. Lower is better.
These scores describe the recorded test evaluation and are not a
guarantee of accuracy for every property or market.
Repository files
A typical project layout is:
house-price-project/
├── app.py
├── model.pkl
├── requirements.txt
├── README.md
└── train_model.py        # or the notebook used to train and export the model
Keep the trained model artifact in the same directory as app.py, or
update the model path in the app.
Re-run the training code
1. Clone or download this repository.
2. Obtain the original dataset from the source listed above and place
   it where the training script or notebook expects it.
3. Install the dependencies:
   pip install -r requirements.txt
4. Run the training script (adjust the filename if the project uses a
   notebook instead):
   python train_model.py
5. Confirm that the training code saves the fitted model or full
   preprocessing-and-model pipeline to model.pkl (or update the app
   to use the actual artifact filename).
If training is performed in a notebook, open the notebook and run its
cells in order, including the final cell that exports the fitted
pipeline.
Launch the Streamlit app
From the project directory, install the dependencies if needed:
pip install -r requirements.txt
Then launch the app:
streamlit run app.py
Streamlit will print a local URL, typically http://localhost:8501.
Open that address in a browser, enter the property details, and select
Predict House Price.
Important model/app compatibility note
The recorded training experiment used a broader set of predictors than
the four fields shown in the Streamlit form. The app must therefore
either:
- use a model/pipeline trained specifically on LivingArea, Beds,
  Baths, and LotSize; or
- calculate all required engineered features and collect/provide any
  other required inputs before calling predict().
The column names, order, units, and preprocessing supplied to
model.predict() must match the model's training pipeline. A model
trained with district, year-built, or garage features cannot reliably be
called with only four columns unless the pipeline was explicitly
designed to handle that input.
Dependencies
At minimum, the app uses:
streamlit
pandas
scikit-learn
joblib
Add any additional packages required by the training notebook or script
to requirements.txt.

## Full analysis notebook (Weeks 5–8)
`Housing_Price_Models.ipynb` reruns the analysis on a much larger dataset: 19,471 closed residential
sales from the CRMLS monthly extracts (Jan and Jul–Dec 2024), predicting `ClosePrice`. It covers
data cleaning, exploratory graphs, the Week 6 engineered features, five models compared with and
without those features, and the Week 8 error analysis by price band (saved to `metrics_summary.csv`).

| Model | Test R² (original features) | Test R² (+ engineered features) | MAE (updated) |
|---|---|---|---|
| Baseline (mean) | 0.00 | 0.00 | $578k |
| Linear Regression | 0.60 | 0.67 | $308k |
| Decision Tree | 0.65 | 0.67 | $290k |
| Random Forest | 0.78 | 0.78 | $224k |
| Gradient Boosting | 0.80 | 0.81 | $209k |

To run it, put the `CRMLSListing*.csv` files in a `data/` folder (not committed, since the raw data
contains agent contact details), then:
```powershell
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\jupyter notebook Housing_Price_Models.ipynb
```
