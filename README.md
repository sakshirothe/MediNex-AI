![Diagnova AI poster](poster.png)

# Diagnova AI

Diagnova AI is a web app that estimates the risk of **chronic kidney disease (CKD)**, **diabetes** and **heart disease** using machine learning. It also shows which values pushed the result up or down.

> **Important:** This is a research demo, not a medical diagnosis. Do not use it for emergencies or treatment decisions. Please see a qualified doctor.

## The problem

Kidney disease, diabetes and heart disease can grow quietly, so people may notice them late. Health reports are full of numbers that are hard to understand, and many prediction tools give an answer without saying why.

**Our goal:** one simple app that estimates the risk for all three and explains each result.

## Requirements

### What the app does
- Has a separate form for each disease
- Shows a positive or negative prediction, the probability and a risk category
- Explains how each value affected the result
- Offers real sample records for testing
- Rejects missing or wrong inputs with a clear message
- Reports accuracy, precision, recall, F1, ROC-AUC and confusion matrix
- Always shows a medical disclaimer

### What you need
- Python 3.10 or newer
- Git
- A web browser

## How it works

1. You fill in the form.
2. The website sends your values to the API (FastAPI).
3. The API checks the values.
4. The trained model (scikit-learn) calculates the risk.
5. The website shows the result and the reasons.

## How it is built

| Step | Work | Tools |
|---|---|---|
| 1 | Collect the datasets | CKD ARFF file, diabetes and heart CSV files |
| 2 | Clean and prepare the data | Pandas, NumPy |
| 3 | Train and test one model per disease | Scikit-learn (logistic regression) |
| 4 | Save the models | Joblib |
| 5 | Build the API and input checks | FastAPI, Pydantic, Uvicorn |
| 6 | Build the website | HTML, CSS, JavaScript |
| 7 | Test the API | `test_api.py` |
| 8 | Put it online | Vercel |

## Project structure

```
Diagnova-AI/
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   ├── test_api.py
│   └── models/          (ckd, cvd, diabetes .joblib + metadata)
└── Diagnova-AI/
    ├── disease_assessment_forms/
    ├── prediction_results/
    ├── model_performance/
    ├── assessment_history/
    ├── diagnova_dashboard/
    ├── about_project/
    ├── ckd_data/
    ├── pima_preview.csv
    └── heart_preview.csv
```

## Datasets

| Disease | File |
|---|---|
| CKD (11 features used) | `Diagnova-AI/ckd_data/Chronic_Kidney_Disease/chronic_kidney_disease_full.arff` |
| Diabetes | `Diagnova-AI/pima_preview.csv` |
| Heart disease | `Diagnova-AI/heart_preview.csv` |

## Run it on your computer (Windows)

**1. Download the project.** Replace the parts in `< >` with your own details.

```powershell
git clone <repository-url>
cd <repository-directory>
```

If you then see a `backend` folder, you are in the right place. If you only see a `Diagnova-AI` folder, run `cd Diagnova-AI` once.

**2. Create a virtual environment**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**3. Install the packages**

```powershell
pip install -r backend\requirements.txt
```

**4. Start the API** (terminal 1)

```powershell
cd backend
python -m uvicorn main:app --host 127.0.0.1 --port 8001
```

**5. Start the website** (open a second terminal in the project folder)

```powershell
cd Diagnova-AI
python -m http.server 5500
```

**6. Open it in your browser**

- App: http://127.0.0.1:5500/disease_assessment_forms/code.html
- API docs: http://127.0.0.1:8001/docs
- Health check: http://127.0.0.1:8001/health

## How to use it

1. Open the assessment page.
2. Choose CKD, Diabetes or Cardiovascular Disease.
3. Enter all values, or click **Load Sample Data**.
4. Click the prediction button.
5. Read the result, probability, risk category and reasons.

## API endpoints

| Method | Endpoint | What it gives |
|---|---|---|
| GET | `/health` | Status of the API and models |
| GET | `/models/metrics` | Scores for all models |
| GET | `/models/metrics/{condition}` | Scores for one model |
| GET | `/samples/{condition}` | Real positive and negative samples |
| POST | `/predict/ckd` | Kidney disease prediction |
| POST | `/predict/diabetes` | Diabetes prediction |
| POST | `/predict/cardiovascular` | Heart disease prediction |

The `/api/v1` routes also work.

## Example requests

<details>
<summary>CKD</summary>

```json
{"age": 48, "blood_pressure": 70, "specific_gravity": 1.005, "albumin": 4, "sugar": 0,
 "blood_glucose": 117, "blood_urea": 56, "serum_creatinine": 3.8, "hemoglobin": 11.2,
 "packed_cell_volume": 32, "red_blood_cell_count": 3.9}
```
</details>

<details>
<summary>Diabetes</summary>

```json
{"pregnancies": 6, "glucose": 148, "blood_pressure": 72, "skin_thickness": 35,
 "insulin": 0, "bmi": 33.6, "diabetes_pedigree_function": 0.627, "age": 50}
```
</details>

<details>
<summary>Cardiovascular disease</summary>

```json
{"age": 63, "gender": "M", "chest_pain_type": "TA", "resting_bp": 145, "cholesterol": 233,
 "fasting_blood_sugar": 1, "resting_ecg": "Normal", "max_heart_rate": 150,
 "exercise_angina": "N", "st_depression": 2.3, "st_slope": "Down"}
```
</details>

## Testing

From the project folder:

```powershell
cd backend
python test_api.py
```

Expected result: `Diagnova AI endpoint tests passed`

## Understanding the explanations

A **positive** contribution raises the model's score and a **negative** one lowers it. These show how the model calculated its answer. They do not prove that a value causes a disease.

## Medical reference ranges

These are general references and are separate from the model's prediction.

**Kidney (eGFR, mL/min/1.73 m²):** G1 ≥90, G2 60–89, G3a 45–59, G3b 30–44, G4 15–29, G5 <15

**Urine ACR (mg/g):** A1 <30, A2 30–300, A3 >300

CKD needs a problem lasting at least 3 months. eGFR alone does not confirm it.

| Test | Normal | Prediabetes | Diabetes |
|---|---|---|---|
| HbA1c | below 5.7% | 5.7–6.4% | 6.5% or more |
| Fasting glucose (mg/dL) | below 100 | 100–125 | 126 or more |

**Heart:** blood pressure or cholesterol alone does not show heart disease. The model looks at several values together.

## Deploy on Vercel

1. Import the GitHub repository into Vercel.
2. Deploy from the repository root.

The repository includes `vercel.json`, `requirements.txt` and `api/index.py`. Requests to `/api/v1/*` go to FastAPI, so no separate backend server is needed.

## License

No license has been added yet.
