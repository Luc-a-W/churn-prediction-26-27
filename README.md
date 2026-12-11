# churn-prediction-26-27
Predicting wether a user will cancel their subscribtion to a music streaming service in a given period using the plateform interactions logs.

This project was developped for a [Kaggle competition](https://www.kaggle.com/competitions/churn-prediction-26-27/overview), which was an academic requirement for the Python for Data Science class in the MScT **X-HEC Data Science & AI for Business 2026-2027**.

**Results**
| Model  | Kaggle public score | Kaggle private score |
| :------------- | :-------------: | :-------------: |
| LightGBM optimized via Optuna  | 0.68627  | 0.61944  |
| CatBoost with optimized OOF  | 0.66749  | 0.64607  |
# Structure
```
.
├── Notebooks/
│   ├── churn_prediction_advanced.ipynb     # Analysis and first approach
│   ├── churn_prediction_v2.ipynb           # Modeling using LightGBM
│   └── churn_prediction.ipynb              # Modeling using CatBoost
├── data/
│   ├── raw/                                # Original Kaggle datasets
│   └── processed/                          # Modified datasets
├── catboost_info/                          # Information learned by the CatBoost models
└── README.md
```
## Raw data
The datasets used for this project are not in the repository. Download them (`train.parquet`and `test.parquet`) on Kaggle and put them in the `data\raw\` folder to facilitate usage.

> [!IMPORTANT]
> *Note that documents put in the `data` folder will be ignored by Git as specified in `.gitignore`*

Alternatively, you can modfify the path in the code using:
```
DATA_PATH = "your_files"
```
## Processed data
Any processed data saved during the project are to be placed in the `data\processed` folder.

Alternatively, you can modify the path in the code using:
```
OUT_PATH = "chosen_out_path"
```
> [!TIP]
> We recommend using sibling directories for raw and processed data.
## Notebooks
Different notebooks corresponding to various versions of our code are placed in the `notebook\` folder. 
# Functions
These functions are used to transform the data and can be found in each notebook.
| Function  | Taken variables | Role |
| ------------- | ------------- | ------------- |
| `build_daily`  | dataset | converts activity logs into daily indicators  |
| `build_cutoff`  | daily_dataset, list of users, cutoff date, horizon of churn | generates observations and targets according to a given cutoff date |

# Issues encountered
Test and train users display very different activity levels. For example, the average number of days since the first observed date is `45.2` in the test set, compared with `23.1` in the training set. The test set also contains one extremely atypical user who substantially increases the average of certain activity features.

Consequently, higher depths with CatBoost models resulted in significantly lower scores on the testing set.
