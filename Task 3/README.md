# 🏡 Task 3: Multimodal House Price Prediction

This project focuses on predicting house prices using both **structured tabular data** and **house images**. The approach demonstrates a **multimodal machine learning pipeline** combining CNN-based image features with tabular features for improved regression performance.

---

## 📁 Dataset

1. **Tabular Data**: House Prices - Advanced Regression Techniques (Kaggle)  
   - [Download Link](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data)  
   - Contains features like number of bedrooms, bathrooms, square footage, and sale price.

2. **House Images**: Socal House Images Dataset  
   - [Download Link](https://www.kaggle.com/datasets/ted8080/house-prices-and-images-socal)  
   - Images corresponding to the houses in the tabular dataset.

---

## 🛠 Implementation Steps

1. **Install Libraries**: Install necessary packages like `torch`, `torchvision`, `pandas`, `scikit-learn`, `kagglehub`, `gradio`, and others.

2. **Data Loading**: Load tabular data (CSV) and images, and merge them using a common `image_id`.

3. **Preprocessing**:  
   - Tabular features: scaled using `StandardScaler`.  
   - Image features: resized, normalized, and converted to tensors.

4. **Custom Dataset & Model**:  
   - Created a `HousePriceDataset` to serve both tabular and image inputs.  
   - Defined a multimodal PyTorch model combining CNN for images and MLP for tabular data.

5. **Train/Test Split**: Dataset split into training, validation, and test sets, with batch loading via `DataLoader`.

6. **Training Loop**:  
   - Optimizer: Adam with weight decay  
   - Loss function: MSELoss  
   - Scheduler: ReduceLROnPlateau  
   - Early stopping based on validation loss.

7. **Evaluation**: Metrics computed on the test set:  
   - Mean Absolute Error (MAE)  
   - Root Mean Squared Error (RMSE)

8. **Model Saving & Inference**: Save the trained model and reload it for predictions on new data.

9. **Gradio Web App**:  
   - Provides a user interface for predicting house prices.  
   - Users can input number of bedrooms, bathrooms, square footage, and upload a house image.  
   - Outputs predicted house price in USD.

---

## 📈 Sample Results

- Test MAE: *varies based on training*  
- Test RMSE: *varies based on training*  

---

## 💻 Skills Gained

- Multimodal machine learning (tabular + image)  
- Convolutional Neural Networks (CNN) for feature extraction  
- Feature fusion techniques  
- Regression modeling and evaluation  
- Model deployment with Gradio

---

## 🚀 Usage

1. Clone repository or open in Colab.
2. Install dependencies.
3. Download datasets (tabular + images) from Kaggle.
4. Run cells sequentially:
   - Preprocess data  
   - Train model  
   - Evaluate model  
   - Launch Gradio app for predictions
5. Use Gradio app to input features and upload house images to get predicted prices.

---

## ⚡ Notes

- Image and tabular data must correspond via `image_id`.
- Model performance improves with more training epochs and larger image batches.
- Gradio app allows real-time inference for any new house data.
