#  Air Quality Prediction using ANN

A deep learning-based **Air Quality Prediction** system that uses an Artificial Neural Network (ANN) to estimate air quality levels from environmental and atmospheric data.

##  Overview

Air quality is influenced by multiple environmental factors such as pollutants, temperature, humidity, and other atmospheric conditions. This project uses an **Artificial Neural Network (ANN)** to learn relationships between these environmental parameters and air quality measurements.

The model uses multiple dense layers with **PReLU activation functions** and the **Adam optimizer** to improve learning and prediction performance.

##  Features

* ANN-based air quality prediction
* Data preprocessing and feature scaling
* Multiple fully connected (Dense) layers
* PReLU activation functions
* Adam optimizer
* Model evaluation using MSE and MAE
* Deep learning-based regression approach

##  Model Architecture

The model consists of multiple dense layers designed to learn nonlinear relationships between environmental features and air quality.

```text
Environmental Data
        ↓
Data Preprocessing
        ↓
Feature Scaling
        ↓
Dense Layer
        ↓
PReLU Activation
        ↓
Dense Layer
        ↓
PReLU Activation
        ↓
Output Layer
        ↓
Predicted Air Quality
```

##  Technologies Used

* **Python**
* **TensorFlow / Keras**
* **NumPy**
* **Pandas**
* **Scikit-learn**
* **Matplotlib**



##  Usage

### 1. Load the Dataset

Place the air quality dataset inside the `dataset/` directory.

### 2. Preprocess the Data

The data is cleaned and prepared before training. Feature scaling is applied to ensure that the input features are on appropriate scales.

### 3. Train the ANN

Run the training notebook:


The training pipeline includes:

* Data loading
* Data preprocessing
* Feature selection
* Feature scaling
* ANN model creation
* Model training
* Model evaluation

### 4. Make Predictions

After training, the model can be used to predict air quality values for new environmental observations.


## Model Evaluation

The model is evaluated as a regression problem using:

### Mean Squared Error (MSE)

MSE measures the average squared difference between predicted and actual values.

### Mean Absolute Error (MAE)

MAE measures the average absolute difference between predicted and actual values.

Lower values of  **MSE** indicate better prediction performance.

##  Model Configuration

| Component     | Configuration             |
| ------------- | ------------------------- |
| Model         | Artificial Neural Network |
| Task          | Regression                |
| Hidden Layers | Multiple Dense Layers     |
| Activation    | PReLU                     |
| Optimizer     | Adam                      |
| Preprocessing | Feature Scaling           |
| Evaluation    | MSE                       |

## 📈 Results

The model achieved the following performance on the evaluation data:

| Metric |              Value |
| ------ | -----------------: |
| MSE    |        **5492.56** |


##  Key Techniques

### Feature Scaling

Feature scaling was applied to normalize the input variables before feeding them into the neural network. This helps improve training stability and convergence.

### PReLU Activation

**Parametric ReLU (PReLU)** was used instead of standard ReLU to allow the network to learn the negative slope of the activation function.

### Adam Optimization

The **Adam optimizer** was used to efficiently update the network weights during training.

##  Applications

This type of system can be useful for:

* Air quality monitoring
* Environmental analysis
* Pollution prediction
* Smart city applications
* Environmental data analytics
* Early warning systems

##  Future Improvements

* Add real-time air quality data
* Integrate weather APIs
* Experiment with deeper ANN architectures
* Compare ANN with Random Forest, XGBoost, and other ML models
* Develop a real-time prediction dashboard
* Deploy the model as a web application
* Predict AQI categories in addition to numerical values

##  Author

**Soumyadeep Pal**

B.Tech Computer Science & Engineering
University of Engineering and Management, Jaipur
