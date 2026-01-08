# Urban Heat Island (UHI) Analysis Using Random Forest Regression

## Project Overview  
This project models urban heat trends using Random Forest regression to predict the Urban Heat Island Intensity (UHII) based on various spatial and environmental features.

## Dataset  
- Preprocessed feature set and target values  
- Train/Validation/Test split: 60% / 20% / 20%

## Methods  
- Random Forest Regressor with hyperparameter tuning via GridSearchCV  
- Parameters tuned: max_depth, n_estimators, max_features  
- Evaluation metrics: Mean Squared Error (MSE), R² score

## Results  
- Best parameters found: max_depth=15, n_estimators=300, max_features='sqrt'  
- Validation MSE: ~6.89  
- Test MSE: ~6.67  
- Test R²: ~0.55

## Visualizations  
- Validation MSE vs Max Depth for different max_features  
- Scatter plot: True vs Predicted UHII on test set  
- Learning curves showing training and validation loss vs number of trees

## Conclusion  
Random Forest regression effectively models urban heat island intensity, offering valuable insights for urban environmental analysis and planning.
