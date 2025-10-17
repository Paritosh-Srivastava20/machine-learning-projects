Chronic Kidney Disease Prediction (Deep Belief Network)

Objective & Basic Info:
This project aims to predict the likelihood of Chronic Kidney Disease (CKD) using a Deep Belief Network (DBN). The dataset contains patient health metrics and lab test results, which are preprocessed, encoded, and standardized before being fed into a deep neural network with stacked RBM layers. The model is trained to classify patients as CKD or non-CKD with high accuracy.

Steps Performed:

Data Collection:

Loaded dataset from a public GitHub repository.

Data Understanding:

Checked dataset shape, data types, unique values, missing values, and summary statistics.

Visualized feature distributions and classification counts.

Data Cleaning & Feature Engineering:

Removed inconsistent entries (e.g., tab characters).

Converted appropriate features to numeric types.

Replaced missing values with median (numerical) or mode (categorical).

Data Visualization:

Plotted histograms, countplots, pairplots, and correlation heatmaps to understand relationships and distributions.

Label Encoding:

Converted categorical features to numeric values using LabelEncoder.

Data Standardization & Splitting:

Standardized features using StandardScaler.

Split data into training (70%) and testing (30%) sets.

Model Building:

Created a Deep Belief Network with stacked RBM layers.

Added batch normalization and dropout layers.

Used a Softmax layer for final classification.

Model Training:

Trained the DBN using categorical cross-entropy loss and Adam optimizer.

Applied early stopping based on accuracy to prevent overfitting.

Model Evaluation:

Evaluated performance on train and test sets using accuracy, precision, recall, F1-score, and confusion matrices.

Saving the Model:

Saved trained layer weights as .npy files.

Saved StandardScaler and LabelEncoder using joblib for deployment.