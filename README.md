# AI-Powered SIF Precursor Detection System

**Smart India Hackathon 2026 | Problem Statement ID: SIH26165**

An AI and NLP-based platform designed to analyse safety reports and identify potential Serious Injury and Fatality (SIF) precursors.

## About the Project

Safety reports often contain important risk information written in unstructured text. Identifying serious risks manually can take time.

This project uses Natural Language Processing (NLP) and Machine Learning to analyse safety reports, identify potential SIF precursors, detect hazards, and provide useful safety insights.

The aim is to support HSE teams in identifying risks early and taking preventive action.

## Key Features

- **SIF Classification:** Identifies reports with potential SIF precursors.
- **Hazard Analysis:** Identifies important hazards and safety concerns.
- **IOGP Rule Mapping:** Connects reports with relevant IOGP Life-Saving Rules.
- **Barrier Analysis:** Highlights possible failures in safety controls.
- **Explainable Results:** Provides reasons behind the system's predictions.
- **Risk Intelligence:** Presents analysis through an easy-to-understand dashboard.
- **Batch Processing:** Supports analysis of multiple safety reports.

## AI Workflow

Safety Report → NLP Processing → SIF Classification → Hazard & Barrier Analysis → Risk Intelligence → Explainable Result

## Technologies Used

- **Programming Language:** Python
- **Machine Learning:** Scikit-learn
- **NLP:** TF-IDF, text preprocessing
- **Backend:** FastAPI
- **Frontend:** HTML, CSS, JavaScript
- **Data Processing:** Pandas, NumPy
- **Model Storage:** Joblib

## Model Evaluation

The current prototype was evaluated using a separate 50-report real-world evaluation set.

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 78% |
| SIF Recall | 100% |
| Precision | 77.08% |
| SIF F1 Score | 87.06% |

**Dataset information:**
- Combined training dataset: 1,450 reports.
- Independent challenge dataset: 20 reports.
- Separate real-world evaluation dataset: 50 reports.
- A larger incident dataset of approximately 105,996 narratives (2015–2025) was also identified and inspected.

The model uses an 80/20 train-test split for training evaluation. False-positive analysis was also performed. Some predictions require expert HSE validation because actual injury severity and SIF potential are not always the same.

*Note: These are prototype evaluation results, not a guarantee of performance on every new safety report.*

## Project Setup (Windows)

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Open the project folder:

```bash
cd sih-sif-precursor-detection
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate the Virtual Environment

For Windows Command Prompt:

```bash
venv\Scripts\activate
```

For Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

After activation, you should see `(venv)` at the beginning of your terminal line.

### 4. Install Required Libraries

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 5. Run the Project

```bash
python run.py
```

Wait for the server to start. Open the local URL printed in your terminal (usually):

**http://127.0.0.1:8080/**

Other available pages:

- Executive Overview: `http://127.0.0.1:8080/`
- Incident Triage: `http://127.0.0.1:8080/triage`
- Batch Processing: `http://127.0.0.1:8080/batch`
- API Documentation: `http://127.0.0.1:8080/docs`

If port 8080 is already occupied, the application may select another available port. Use the URL printed in the terminal.

## How to Check Model Performance

Make sure the required evaluation dataset is available and the model is trained using the intended training data.

### Real-World Evaluation

Run:

```bash
python evaluate_real_world.py
```

This evaluates the model against the separate 50-report real-world review dataset.

### Independent Challenge Evaluation

Run:

```bash
python evaluate_challenge.py
```

This checks predictions against the reference labels in the independent 20-report challenge dataset.

The terminal displays:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- Classification Report

These evaluation scripts measure performance on their respective datasets. Their results may differ from the current prototype metrics.

## Run Tests

To run the automated tests:

```bash
python -m unittest discover tests
```

## Important Note

This project is a prototype decision-support system. Its predictions should be reviewed by qualified HSE professionals before making real-world safety decisions. It does not replace safety procedures, risk assessments, or expert judgement.

## Future Scope

- Integration with authorised real-world safety data.
- Multilingual safety report analysis.
- Continuous model improvement using expert feedback.
- Advanced risk analysis and reporting.
- Integration with additional safety monitoring systems.

## Developed For

**Smart India Hackathon 2026**

**Problem Statement:** AI/NLP Engine to Detect Serious Injury & Fatality (SIF) Precursors in OIL's Unsafe-Act/Unsafe-Condition and Near-Miss Reports.

