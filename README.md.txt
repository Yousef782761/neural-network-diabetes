# Neural Network on Pima Indians Diabetes Dataset

## Project Overview
This project applies a deep learning pipeline to the Pima Indians Diabetes dataset to predict whether a patient has diabetes based on diagnostic measurements. The workflow follows the standard machine learning pipeline: Load -> Explore -> Preprocess -> Build -> Train -> Evaluate.

## Dataset
- **Source:** UCI Machine Learning Repository
- **Input Features:** 8 (Pregnancies, Glucose, BloodPressure, SkinThickness, Insulin, BMI, DiabetesPedigreeFunction, Age)
- **Target:** Outcome (0 = No Diabetes, 1 = Diabetes)

## Methodology
- **Preprocessing:** 
    - Checked for missing values.
    - Split data 80% Training / 20% Testing (Stratified).
    - Applied Standard Scaling to normalize feature distributions.
- **Model Architecture:**
    - Input Layer: 8 neurons
    - Hidden Layers: 2 layers (32 and 16 neurons) with ReLU activation.
    - Output Layer: 1 neuron with Sigmoid activation.
- **Training:**
    - Optimizer: Adam
    - Loss Function: Binary Crossentropy
    - Early Stopping implemented to prevent overfitting.


### Visualizations
The training curves and confusion matrix can be found in the `results/` directory.

## Analysis
The model achieved the expected accuracy range of 70-75%.
- **Generalization:** The training and validation accuracy curves converged, indicating the model generalizes well to new data.
- **Medical Interpretation:** The recall score indicates how well the model catches positive diabetes cases. Minimizing False Negatives is critical in this context.

## How to Run
1. Open `pima_diabetes_nn.ipynb` in Jupyter or VS Code.
2. Run all cells sequentially.