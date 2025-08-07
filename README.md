# 🏠 Linear Regression on Housing Price Prediction

This project demonstrates how to build a **Linear Regression** model using a housing dataset. The goal is to predict house prices based on features like area, number of bedrooms, location, amenities, and furnishing status.

---

## 🧼 Data Preprocessing

1. **One-Hot Encoding** for categorical features (`furnishingstatus`)
2. **Boolean Conversion**: All `True/False` columns (e.g., `mainroad_yes`) are converted to `0/1`
3. **Feature/Target Separation**:
   - `X` = all features
   - `y` = `price`
4. **Train-Test Split**:
   - 80% Training, 20% Testing
   - `random_state=42` for reproducibility

---

## 📈 Model Training

- Used **Linear Regression** from `sklearn.linear_model`
- Trained on the training dataset using `fit(X_train, y_train)`

---

## 📉 Model Evaluation

- **MAE (Mean Absolute Error):** Measures average prediction error
- **MSE (Mean Squared Error):** Penalizes larger errors more than MAE
- **R² Score:** Tells how much variance in price is explained by the model

---

## 📊 Visualization: Actual vs Predicted Prices

A scatterplot was created to compare actual vs predicted housing prices.

- The **red dashed line** represents perfect predictions.
- **Blue dots** show how close (or far) each prediction is from reality.

```python
sns.scatterplot(x='Actual', y='Predicted', data=results, color='blue', s=50)
plt.plot([min, max], [min, max], color='red', linestyle='--')
```

---

## 💡 Inference

- The model **captures general trends**, but there is **some spread** around the ideal prediction line.
- **Most predictions fall close to the actual values**, suggesting the model is reasonably accurate.
- **Outliers** indicate that some houses have prices harder to predict — maybe due to unmeasured features (like location quality or interior design).

---

## 🛠️ Libraries Used

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`

---

## 📎 Dataset Download

You can download the dataset here:  
[📥 Housing.csv](./Housing.csv)