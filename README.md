Diagnova AI – Multi-Disease Risk Assessment Using Machine Learning

 1. Problem Statement

Chronic diseases such as Chronic Kidney Disease (CKD), Diabetes, and Cardiovascular Disease are major healthcare concerns. Early identification of potential health risks is important because many chronic conditions develop gradually and may remain undetected until they reach advanced stages.

Traditional disease assessment often requires multiple clinical parameters to be evaluated by healthcare professionals. However, interpreting these parameters together can be challenging, particularly when dealing with large amounts of patient data.

Machine learning provides an opportunity to analyze clinical datasets, identify patterns associated with different diseases, and estimate potential health risks based on multiple input parameters.

**The problem addressed by Diagnova AI is the need for an accessible, data-driven system that can analyze multiple clinical parameters and provide preliminary risk estimates for different chronic diseases through trained machine learning models.**

The proposed system focuses on three conditions:

- Chronic Kidney Disease (CKD)
- Diabetes
- Cardiovascular Disease (CVD)

The objective is to develop an experimental AI-based assessment platform that provides disease-specific predictions, estimated probabilities, risk categories, and interpretable feature contributions.

2. Project Objectives

The primary objectives of Diagnova AI are:

1. Develop separate machine learning prediction models for CKD, Diabetes, and Cardiovascular Disease.
2. Use real-world, labelled medical datasets to train and evaluate the models.
3. Analyze multiple clinical parameters to estimate potential disease risk.
4. Generate both positive and negative prediction results.
5. Provide probability-based risk estimates alongside predicted outcomes.
6. Implement explainable AI techniques to identify which input parameters contribute to the model's predictions.
7. Evaluate model performance using standard classification metrics.
8. Develop a unified platform through which users can access all three disease assessment workflows.

## 3. Project Requirements

### A. Functional Requirements

The system should support the following functionalities:

- Separate assessment forms for CKD, Diabetes, and Cardiovascular Disease.
- Accept multiple clinical parameters as user inputs.
- Validate input values before processing predictions.
- Generate positive and negative prediction outcomes.
- Calculate model-estimated prediction probabilities.
- Categorize estimated risk into understandable levels.
- Display important input parameters influencing predictions.
- Provide feature-level explanations for individual predictions.
- Display model performance metrics.
- Allow users to test the system using real labelled dataset samples.
- Provide appropriate error messages for missing or invalid inputs.

 B. Machine Learning Requirements

- Obtain and preprocess labelled datasets for all three diseases.
- Handle missing values and inconsistent data.
- Encode categorical variables where required.
- Apply appropriate feature preprocessing and scaling.
- Train separate classification models for each disease.
- Evaluate models using appropriate validation techniques.
- Save trained models and preprocessing pipelines.
- Generate probability estimates where supported.
- Implement interpretable prediction explanations.

 C. Technical Requirements

| Component | Technology |
|---|---|
| Programming Language | Python 3.10+ |
| Backend | FastAPI |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas, NumPy |
| Model Storage | Joblib |
| API Validation | Pydantic |
| Frontend | HTML, CSS, JavaScript |
| Server | Uvicorn |
| Deployment | Vercel |

 D. Dataset Requirements

The project uses labelled datasets for each disease.

1. Chronic Kidney Disease**

Dataset: Chronic Kidney Disease Dataset.

Required parameters include:
- Age
- Blood Pressure
- Specific Gravity
- Albumin
- Sugar
- Blood Glucose
- Blood Urea
- Serum Creatinine
- Hemoglobin
- Packed Cell Volume
- Red Blood Cell Count

2. Diabetes**

Dataset: Pima Indians Diabetes Dataset.

Required parameters include:
- Pregnancies
- Glucose
- Blood Pressure
- Skin Thickness
- Insulin
- BMI
- Diabetes Pedigree Function
- Age

3. Cardiovascular Disease**

Dataset: Heart Disease Dataset.

Required parameters include:
- Age
- Gender
- Chest Pain Type
- Resting Blood Pressure
- Cholesterol
- Fasting Blood Sugar
- Resting ECG
- Maximum Heart Rate
- Exercise-Induced Angina
- ST Depression
- ST Slope

4. Proposed Solution

Diagnova AI proposes a unified machine learning-based assessment platform that integrates three independent disease prediction pipelines.

Instead of using a single model for all conditions, the system maintains separate trained models because each disease has different clinical indicators, dataset characteristics, and prediction requirements.

The proposed workflow is:

1. **Data Collection:** Obtain labelled datasets for CKD, Diabetes, and Cardiovascular Disease.
2. **Data Preprocessing:** Clean the datasets, handle missing values, encode categorical variables, and prepare features.
3. **Model Training:** Train independent classification pipelines for each disease.
4. **Model Evaluation:** Evaluate models using accuracy, precision, recall, F1-score, ROC-AUC, and confusion matrices.
5. **Model Saving:** Store trained pipelines as Joblib artifacts.
6. **API Development:** Develop FastAPI endpoints to receive clinical parameters and generate predictions.
7. **Prediction Explanation:** Calculate signed feature contributions to explain how individual parameters influence model outputs.
8. **Frontend Integration:** Connect the assessment interface with the prediction APIs.
9. **Result Visualization:** Display predicted outcomes, model-estimated probabilities, risk categories, and feature-level explanations.

 5. How the System Will Be Built

### Phase 1: Dataset Collection and Preparation

- Collect labelled datasets for all three conditions.
- Examine dataset structure and feature distributions.
- Identify missing, inconsistent, and invalid values.
- Perform data cleaning and preprocessing.
- Separate input features and target labels.

### Phase 2: Machine Learning Model Development

Develop three independent classification pipelines:

- CKD Prediction Model
- Diabetes Prediction Model
- Cardiovascular Disease Prediction Model

Use Scikit-learn to build preprocessing and classification pipelines.

Train and compare suitable classification algorithms, such as:

- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine

Select models based on validation performance and suitability for the individual datasets.

### Phase 3: Model Evaluation

Evaluate each trained model using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix

Pay particular attention to recall and false-negative performance because missing a potentially high-risk case is an important limitation to assess in medical screening research.

### Phase 4: Explainable AI Integration

Implement feature-level explanations using the trained Logistic Regression pipelines.

The system will calculate signed feature contributions to show:

- Which parameters increase the model's positive-class score.
- Which parameters decrease the model's positive-class score.
- Which features have relatively stronger contributions to the prediction.

These explanations describe model behaviour and do not establish medical causation.

### Phase 5: Backend Development

Use FastAPI to develop independent prediction endpoints.

The backend will:

- Load trained Joblib model artifacts.
- Receive assessment data through API requests.
- Validate incoming parameters.
- Execute the appropriate prediction pipeline.
- Generate probability estimates.
- Calculate feature contributions.
- Return structured prediction results.
- Handle invalid requests and API errors.

### Phase 6: Frontend Development

Develop a user-friendly interface using HTML, CSS, and JavaScript.

The interface will include:

- Disease selection.
- Disease-specific assessment forms.
- Input validation.
- Sample dataset loading.
- Prediction results.
- Risk probability visualization.
- Feature contribution explanations.
- Model performance dashboard.
- Assessment history.

### Phase 7: Testing and Deployment

- Test all three prediction endpoints.
- Verify positive and negative dataset samples.
- Test missing and invalid inputs.
- Verify model loading and prediction responses.
- Integrate the frontend with the backend.
- Deploy the application using Vercel.

## 6. Expected Outcome

The expected outcome is a unified, experimental multi-disease risk assessment platform capable of:

- Predicting potential CKD, Diabetes, and Cardiovascular Disease outcomes using separate trained machine learning models.
- Providing model-estimated probabilities and risk categories.
- Explaining individual predictions through feature-level contributions.
- Displaying model evaluation metrics.
- Supporting testing with real labelled dataset samples.
- Demonstrating how machine learning and explainable AI can be applied to preliminary multi-disease risk assessment.

## 7. Research Scope and Limitations

Diagnova AI is an experimental machine learning research demonstration.

The models are trained using publicly available datasets and their predictions are limited by dataset quality, feature availability, sampling bias, and model generalization.

The probability estimates are model outputs and should not be interpreted as clinically calibrated probabilities unless independently validated.

The platform is not intended to replace medical professionals, clinical investigations, or established diagnostic procedures.

**Important:** Diagnova AI does not provide medical diagnoses and must not be used for emergency decisions or independent treatment decisions.
