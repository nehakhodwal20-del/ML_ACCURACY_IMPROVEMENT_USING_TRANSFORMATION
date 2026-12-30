# ML_ACCURACY_IMPROVEMENT_USING_TRANSFORMATION

## Project Overview

In this project, I explored how Function Transformation can improve machine learning model performance.

I compared the model performance before and after applying Function Transformation.

## Steps Performed

### 1. Before Function Transformation

- Applied train-test split.
- Visualized the data using Distribution Plot.
- Used Q-Q Plot to check whether the data followed a normal distribution.
- Trained the ML model without applying function transformation.
- Recorded the model accuracy.

### 2. After Function Transformation

- Applied Function Transformation using `FunctionTransformer`.
- Used Distribution Plot to observe changes in data distribution.
- Used Q-Q Plot to check the distribution after transformation.
- Trained the model again.
- Compared the accuracy with the previous model.

## Techniques Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- FunctionTransformer
- Distribution Plot
- Q-Q Plot

## Model Performance Comparison

| Experiment            | Accuracy |
| --------------------- | -------- |
| Before Transformation lr | 74%       |
| After Transformation lr | 81%      |

## Conclusion

Function Transformation helped improve model accuracy by changing the distribution of the feature data.

This experiment demonstrates how feature transformation can influence machine learning model performance.
