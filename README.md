# OptiScan – Diabetic Retinopathy Screening System

OptiScan aims to support early screening of diabetic retinopathy through automated retinal image analysis. It processes retinal fundus images and predicts the severity level using a trained deep learning model.

 ## Features

Retinal image upload and analysis.

CNN-based diabetic retinopathy classification.

Five-class severity prediction.

Prediction probabilities and result visualization.

Screening dashboard.

Prediction history and detailed result views.

REST API integration between frontend and backend.
##  System Architecture
<img width="3818" height="780" alt="image" src="https://github.com/user-attachments/assets/1067ecf7-59d7-4dd8-9887-e2c41d4d0c15" />

##  Tech Stack
Component                Technologies

Frontend                 React.js, Vite, Tailwind CSS, Recharts

Backend                  Python, FastAPI

Machine Learning         PyTorch, CNN

Image Processing         Pillow, NumPy

Database                 SQLite

## Project Structure

```text
Optiscan/
├── backend/
│   ├── app/
│   │   ├── config.py        # Class labels, paths, preprocessing constants
│   │   ├── database.py      # SQLite persistence for prediction history
│   │   ├── main.py          # FastAPI routes (/health, /predict, /history, /history/{id})
│   │   ├── model.py         # Exact RetinalDRCNN architecture & preprocessing
│   │   └── schemas.py       # Pydantic API schemas
│   ├── models/
│   │   └── dr_cnn_model.pth # Kaggle-trained PyTorch CNN weights
│   ├── tests/
│   │   └── test_api.py      # Pytest test suite
│   └── requirements.txt
└── frontend/
    ├── src/
    │   ├── api/client.js
    │   ├── components/
    │   ├── constants/drClasses.js
    │   └── pages/
    ├── index.html
    ├── package.json
    └── vite.config.js

```

## Dataset 
## How to Run the Project

### Prerequisites

Python
Node.js and npm
Git

### Backend Setup
```powershell
cd backend
python -m venv .venv
```
### Activate the environment on Windows:
```powershell
.venv\Scripts\activate
```
### Install dependencies:
```powershell
pip install -r requirements.txt
```
### Start the backend:
```powershell
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```
### Backend URL: http://127.0.0.1:8000

### API documentation: http://127.0.0.1:8000/docs

### Frontend Setup

Open another terminal:
```powershell
cd frontend
npm install
npm run dev
```
Open http://localhost:5173 in your browser.
## Running Locally

### 1. Backend (FastAPI + PyTorch)

```powershell
cd backend
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

### 2. Frontend (React + Vite)

```powershell
cd frontend
npm run dev
```
Then open `http://localhost:5173`.
## Deployment
Live Application: https://github.com/poojitha02-04/Optiscan

