# EduMentor

EduMentor is a MERN-based early-warning system for estimating student
dropout risk. It combines a React frontend, a Node.js and Express API,
MongoDB student and prediction records, and a Python machine-learning
pipeline with SHAP explanations.

The system is intended to help college management identify at-risk students
early enough to guide supportive intervention. It estimates risk; it does not
guarantee whether a student will drop out.

## Features

- Student profile creation and management
- Readable dropdowns for categorical and yes/no model inputs
- First-semester academic performance capture
- Logistic Regression dropout-risk prediction
- Dropout, enrolled, and graduate class predictions
- Configurable low, medium, and high risk levels
- SHAP-based explanation factors
- Separate prediction history for each student
- Model and preprocessing artifacts stored with version metadata
- Prediction point fixed after the first semester to reduce future-data leakage

## Architecture

```text
React frontend
       |
       v
Node.js + Express API
       |
       +------------------+
       |                  |
       v                  v
    MongoDB        Python ML service
                          |
                          v
              Preprocessing + Logistic Regression
                          |
                          v
                    SHAP explanation
```

## Project structure

```text
.
├── client/                 # React + Vite frontend
│   └── src/                # React app and API client
├── backend/
│   ├── src/                # Express API
│   │   ├── config/         # MongoDB connection
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/       # Python model-service integration
│   │   ├── .env.example
│   │   └── package.json
│   └── ml/
│       ├── artifacts/      # Trained model, schemas, and SHAP artifacts
│       ├── predict.py
│       ├── train.py
│       ├── requirements.txt
│       └── README.md
├── Model.ipynb             # ML exploration notebook
└── LICENSE
```

## Technology stack

- **Frontend:** React, Vite, CSS
- **Backend:** Node.js, Express, Mongoose
- **Database:** MongoDB
- **Machine learning:** Python, pandas, scikit-learn, Logistic Regression
- **Explainability:** SHAP
- **Dataset:** UCI Predict Students' Dropout and Academic Success dataset

## Prediction design

The current prediction point is **after the first semester**. The model uses
student information available by that point, including:

- Demographic and family information
- Admission and application information
- Financial and scholarship information
- First-semester curricular-unit counts and grades
- Economic context indicators

The six second-semester academic fields are intentionally excluded because
they would not be available when an early-warning prediction is made after the
first semester:

- Credited units
- Enrolled units
- Evaluations
- Approved units
- Grade
- Units without evaluations

The frontend displays readable labels for categorical options, but submits the
original numeric category codes required by the trained preprocessing
pipeline. The preprocessing pipeline is saved with the model and reused
during inference.

## Prerequisites

- Node.js 18 or newer
- npm
- MongoDB running locally or an accessible MongoDB deployment
- Python 3.10 or newer

## Run locally (Windows PowerShell)

Run the commands below from the repository root unless a step says otherwise.

### 1. Start MongoDB

Start your local MongoDB service, or have a reachable MongoDB URI ready. The
default connection string in the backend example environment file is
`mongodb://127.0.0.1:27017/edumentor`.

### 2. Set up Python

Create a virtual environment and install the model dependencies:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r backend\ml\requirements.txt
```

Model and SHAP artifact files are ignored by Git and are not included in a
fresh checkout. Train the model before starting the backend:

```powershell
.\.venv\Scripts\python.exe backend\ml\train.py
```

Training downloads the UCI dataset, evaluates the model, and creates the model
and explanation artifacts under `backend\ml\artifacts\`. See
`backend\ml\README.md` for further ML details.

### 3. Set up the backend

Install the backend dependencies and create its local environment file:

```powershell
Push-Location backend\src
npm ci
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
Pop-Location
```

Review `backend\src\.env` and set `MONGODB_URI` to your MongoDB instance if
needed. The example configures the API port, frontend origin, risk thresholds,
and Python executable. With the setup above, its default Python path points
to the virtual environment created in step 2.

### 4. Set up the frontend

Install the frontend dependencies and create its local environment file:

```powershell
Push-Location client
npm ci
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
Pop-Location
```

The default `VITE_API_URL` is `http://localhost:5000/api`. Change it in
`client\.env` only if the backend is listening at a different address.

### 5. Run the application

In the first terminal, start the backend from its package directory:

```powershell
Set-Location backend\src
npm run dev
```

In a second terminal, start the frontend:

```powershell
Set-Location client
npm run dev
```

Open the Vite URL shown in the frontend terminal, normally
`http://localhost:5173`. The backend health endpoint is
`http://localhost:5000/api/health`.

## API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | Check backend availability |
| POST | `/api/students` | Create a student |
| GET | `/api/students` | List students |
| GET | `/api/students/:id` | Retrieve a student |
| PUT | `/api/students/:id` | Update a student |
| POST | `/api/predictions/:studentId` | Generate and store a prediction |
| GET | `/api/predictions/:studentId` | Retrieve prediction history |
| GET | `/api/predictions/:studentId/latest` | Retrieve the latest prediction |

Student prediction features must exactly match the schema in
`backend\ml\artifacts\feature_schema.json`. The backend validates this
contract before saving a student.

## Risk levels

Risk levels are derived from prediction probabilities using environment
configuration:

- Below the medium threshold: **Low**
- At or above the medium threshold and below the high threshold: **Medium**
- At or above the high threshold: **High**

The default thresholds are application configuration and must be validated
against deployment-specific validation metrics before production use. They
are not guarantees about student outcomes.

## Data and responsible use

This project uses the UCI dataset primarily for development and demonstration.
Its evaluation results should not be assumed to represent every college,
program, or student population.

Use predictions as signals for supportive conversations and intervention, not
as automatic decisions about a student's access to education. Review model
performance, class imbalance, false negatives, calibration, and subgroup
fairness before production deployment.

Do not commit secrets such as MongoDB connection strings, API keys, JWT
secrets, or private deployment credentials. Use environment variables for
deployment-specific configuration.

## Deployment

Deployment instructions are not currently maintained. For local development,
follow the setup above; do not use the example environment values as
production configuration.

## License

This project is distributed under the MIT License; see `LICENSE`.
