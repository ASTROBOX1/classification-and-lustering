# Product Title Classification — README

| Section | Details |
|---------|---------|
| **Project Name** | Product Title Classification using TF-IDF & Logistic Regression |
| **Short Description** | A project to classify products based on messy and duplicate product titles using TF-IDF and Logistic Regression. |
| **Project Goal** | Build a model that predicts the correct product category from raw product titles. |
| **Dataset** | `pricerunner_aggregate.csv` containing raw product titles, cleaned product names, and category labels. |
| **Main Variables** | **X:** `Cluster Label` (raw product title) — **Y:** `Category Label` (product category) |
| **Steps** | 1. Load and explore the dataset<br>2. Convert text to numerical vectors using TF-IDF<br>3. Encode target labels using LabelEncoder<br>4. Split data into train/test sets<br>5. Train Logistic Regression model<br>6. Evaluate model using classification report |
| **TF-IDF Usage** | `TfidfVectorizer(stop_words='english', max_features=5000, use_idf=True)` to transform raw titles into numerical vectors |
| **Train/Test Split** | `train_test_split(test_size=0.3, random_state=7)` |
| **Model Used** | `LogisticRegression(max_iter=5000, solver='lbfgs')` |
| **Model Performance** | Overall accuracy ≈ **89%**, strong performance across most classes |
| **Key Metrics** | Precision, Recall, F1-Score, Accuracy |
| **Reason for max_iter=5000** | Prevents convergence warnings due to large TF-IDF feature set and multiple classes |
| **Libraries Used** | pandas, numpy, matplotlib, seaborn, scikit-learn |
| **Purpose** | Build a practical text classification pipeline, normalize messy product titles, learn preprocessing steps for NLP, and evaluate a multi-class classification model |
| **Future Improvements** | - Use LinearSVC or Random Forest for potentially higher accuracy<br>- Apply advanced text cleaning<br>- Use n-grams (1–3)<br>- Explore deep learning models (LSTM, BERT)<br>- Perform hyperparameter tuning |
| **Author** | Mohamed Sayed Mohamed Ata |
