# Heart Disease Classification

This project uses a Random Forest Classifier to predict the presence of heart disease based on clinical patient data.

## Features
* Loads and inspects dataset dimensions and class distributions.
* Checks for missing data automatically.
* Splits data into 80% training and 20% testing sets.
* Trains a tuned Random Forest ensemble model.
* Outputs performance metrics and a visual confusion matrix.

## Requirements

Install the required Python dependencies:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Dataset

The script requires a dataset named `heart (1).csv` in the same directory.
* **Features**: Patient clinical attributes.
* **Target Column**: `target` (0 = healthy, 1 = heart disease).

## Usage

Run the Python script directly to train and evaluate the model:
```bash
python main.py
```

## Model Configuration

* **Algorithm**: Random Forest Classifier
* **Estimators**: 200 trees
* **Max Depth**: 8 (optimized to prevent overfitting)
* **Random State**: 42 (for reproducible results)

## Evaluation Outputs

The script outputs the following metrics to evaluate performance:
* **Accuracy Score**: Overall percentage of correct predictions.
* **Classification Report**: Precision, recall, and F1-score for each class.
* **Confusion Matrix**: A Seaborn heatmap showing true vs. predicted classifications.
*
