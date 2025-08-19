# 🏠 Predicting House Prices using Neural Networks  

This project focuses on predicting **house prices** using the **Boston Housing dataset** (or similar Kaggle dataset).  
The main objective is to build and evaluate a **Feedforward Neural Network (FNN)** for regression and analyze the impact of **Dropout regularization** on model performance.  

---

## 📌 Project Overview  
- **Dataset**: Boston Housing (from `sklearn.datasets`) or Kaggle House Prices dataset  
- **Task**: Regression – predict house prices  
- **Approach**:  
  - Normalize input features  
  - Build FNN with ReLU hidden layers and a linear output layer  
  - Train with **MSE loss** and **Adam optimizer**  
  - Compare results **with and without Dropout**  
  - Evaluate using **MAE** and **R² Score**  

---

## 🛠️ Tech Stack  
- Python  
- TensorFlow / Keras  
- Scikit-learn  
- NumPy, Pandas  
- Matplotlib / Seaborn  

---

📊 Results
	•	Baseline Model (no Dropout): High training accuracy, but prone to overfitting.
	•	Model with Dropout: Reduced overfitting, better generalization on test set.
	•	Visualized training vs validation loss curves for both models.

⸻

📌 Future Work
	•	Hyperparameter tuning (learning rate, batch size, hidden layers)
	•	Experiment with deeper neural networks
	•	Deploy model using Flask/Streamlit for interactive predictions

⸻

✨ Acknowledgements
	•	Boston Housing Dataset – Scikit-learn
	•	Kaggle House Prices Dataset
	•	TensorFlow/Keras Documentation
