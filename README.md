# Serenity Private Hospital — Security Operations Centre (SOC)

**AI-Based Insider Threat Detection and Visualisation in Electronic Medical Record (EMR) Systems Using Machine Learning and a Streamlit Dashboard**

This repository contains the academic project, supporting documentation, and demonstration materials for a healthcare cybersecurity Security Operations Centre (SOC) prototype. The project explores how machine learning can help identify potentially suspicious user activity in an EMR environment and present security information to an analyst through a dashboard.

> **Project status and scope:** This is an academic prototype and controlled demonstration. It is not connected to a real hospital EMR system and has not been deployed in a production healthcare environment. The demonstration uses a controlled event-ingestion process to show how newly arriving security events can be received, analysed, stored, and displayed.

---

## 1. Project overview

Healthcare organisations use Electronic Medical Record systems to store sensitive patient information. Authorised staff need access to these systems to perform their duties, but legitimate access can also be misused. This creates an insider-threat risk.

The project develops and evaluates a machine-learning-based approach for identifying potentially anomalous activity. It combines a trained Random Forest classification model, Isolation Forest anomaly detection, SHAP explainability, a FastAPI event-receiver service, SQLite storage, and a Streamlit SOC dashboard.

The dashboard is branded as **Serenity Private Hospital — Security Operations Centre** and is designed as a prototype for a small healthcare organisation.

## 2. Aim and objectives

### Aim
To develop and evaluate an AI-based insider-threat detection and visualisation prototype for EMR-related security events using machine learning and a Streamlit dashboard.

### Objectives
- Review insider-threat risks and relevant machine-learning approaches in healthcare cybersecurity.
- Prepare and analyse security-event data for model development.
- Train and evaluate machine-learning models for identifying potentially anomalous activity.
- Use SHAP to help explain model predictions.
- Develop an API-based event-ingestion service and store processed events in SQLite.
- Build a SOC dashboard for monitoring, investigating, and reporting security events.
- Demonstrate the end-to-end workflow using controlled incoming security events.

## 3. Dataset and machine learning

The project uses the **SPEDIA annotated security-log dataset** for model development and evaluation. The dataset file used during development was:

`logs_SPEDIA_annotated_en.csv`

The dataset contains approximately **72,250 records and 24 columns**, including user, timestamp, activity, action, log description, and anomaly-label information. The dataset contains annotated normal and anomalous events.

### Models and explainability
- **Random Forest:** supervised classification of security events.
- **Isolation Forest:** unsupervised anomaly-detection experimentation.
- **SHAP:** explanation of model predictions by showing which input features contribute to a prediction.

A reported SPEDIA Random Forest evaluation run achieved:
- Accuracy: **0.8975**
- Precision: **0.9096**
- Recall: **0.9124**
- F1-score: **0.9110**
- False-positive rate: **0.1226**

These figures describe the reported evaluation run and should be interpreted in the context of the dataset, preprocessing, label distribution, and test split used. They do not establish real-world hospital detection performance.

## 4. Main system features

The Streamlit dashboard includes the following areas:

- **SPEDIA Dataset Analysis:** dataset overview and analysis.
- **Dataset Investigation and SHAP:** event investigation and model-explanation information.
- **Live Security Monitoring:** monitoring of events received by the prototype.
- **Employee Management:** demonstration employee-directory functions.
- **System Health and Audit:** API, model, and database status information, together with administrative audit records.
- **Reports and Downloads:** report views and downloadable event/threat data.
- **Incident workflow:** incident records, investigation status, and analyst notes.
- **Global search:** search across available event records.

The demonstration also includes a FastAPI service for receiving events, SQLite persistence, and automatic dashboard refresh.

## 5. High-level architecture

The intended prototype workflow is:

1. A controlled external activity or test source generates a new security event.
2. The event is submitted to the FastAPI log-receiver API.
3. The service validates and maps the event into the features expected by the trained model.
4. The machine-learning model produces a prediction.
5. SHAP is used to provide supporting explainability where configured.
6. The event and its analysis are stored in the SQLite database.
7. The Streamlit dashboard retrieves and displays the updated information for monitoring and investigation.

**Important:** The SPEDIA dataset is used for model training and evaluation. The controlled demonstration of incoming events is intended to show the event-ingestion and monitoring workflow; it should not be described as a live connection to a real hospital, real patient records, or a commercial EMR platform.

## 6. Technologies

| Area | Technology |
|---|---|
| Programming language | Python |
| Dashboard | Streamlit |
| API / event receiver | FastAPI |
| API server | Uvicorn |
| Machine learning | scikit-learn |
| Models | Random Forest, Isolation Forest |
| Explainable AI | SHAP |
| Data processing | pandas, NumPy |
| Database | SQLite |
| Visualisation | Plotly |
| Model persistence | Joblib |
| Development environment | Python virtual environment |

## 7. Repository structure

The project folder may contain the following main directories and files. The exact contents can vary depending on the submitted version.

```text
Healthcare_Insider_Threat_Realtime/
│
├── archive/                 # Archived or previous project material
├── data/                    # Dataset and prepared data files
├── database/                # SQLite database and related database files
├── docs/                    # Project documentation and supporting material
├── logs/                    # Application or demonstration logs
├── models/                  # Saved machine-learning models and metrics
├── src/                     # Application, API, model, and service source code
├── tests/                   # Test scripts, if included
│
├── .env.example              # Example environment configuration
├── .gitignore                # Files and folders excluded from Git
├── app.py                    # Streamlit dashboard entry point
├── README.md                 # Project overview and instructions
├── requirements.txt          # Python dependencies
├── soc-processes.json        # Process/session information used by launcher scripts
├── START_LIVE_SOC.bat        # Windows launcher, if included
├── STOP_LIVE_SOC.bat         # Windows stop script, if included
└── ...
```

Some files may have different names in the final submitted folder. Keep the README consistent with the files actually committed to GitHub.

## 8. Running the prototype

The following is a general local-development guide. Run commands from the project root directory and adjust filenames if your submitted version uses different names.

### Requirements
- Windows, macOS, or Linux
- A compatible Python installation
- Git (for cloning the repository)
- The project dependencies listed in `requirements.txt`

### Setup

1. Clone the repository:

```bash
git clone <YOUR-GITHUB-REPOSITORY-URL>
cd Healthcare_Insider_Threat_Realtime
```

2. Create and activate a virtual environment.

**Windows PowerShell:**
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

3. Install dependencies:

```bash
python -m pip install -r requirements.txt
```

4. If the project requires environment variables, copy `.env.example` to `.env` and configure the values required by your local setup. Do not upload real passwords, API keys, tokens, or other secrets to GitHub.

5. Start the API service in one terminal, if it is part of the submitted configuration:

```bash
uvicorn src.log_receiver:app --host 127.0.0.1 --port 8000
```

6. Start the Streamlit dashboard in another terminal:

```bash
streamlit run app.py
```

Open the local address displayed by Streamlit in your browser. If the repository includes tested Windows start/stop scripts, those may be used instead of manually starting the services.

### API documentation
When the API is running, FastAPI's interactive documentation is normally available at:

`http://127.0.0.1:8000/docs`

The actual port and startup command must match the configuration in the submitted project.

## 9. Project documentation and assessment materials

Place the approved academic documents in a clearly named folder, for example:

```text
docs/
└── assessment-documents/
    ├── Interim_Progress_Report.pdf
    ├── Interim_Report.pdf
    ├── Progress_Review.pdf
    ├── Final_Report.pdf
    ├── Final_Progress_Review.pdf
    └── Final_Poster.pdf
```

Use the exact document titles and filenames required by your lecturer. If your lecturer has specified a different set or naming convention, follow that instruction. Include only the final versions intended for submission.

## 10. Security, privacy, and responsible use

- Do not upload real patient information, identifiable healthcare records, passwords, API keys, access tokens, or private credentials.
- Check the dataset and database before publishing the repository. Remove any sensitive or personal information.
- Keep local environment files such as `.env` out of GitHub; commit `.env.example` only if it contains placeholder values.
- Confirm that you have permission to redistribute the dataset and any third-party materials before committing them. If redistribution is not permitted, provide the dataset's official citation or source information instead of uploading the data.
- This prototype is intended for academic demonstration and research. It is not a substitute for a professionally validated healthcare security product.

## 11. Limitations and future improvements

The prototype is not integrated with a production EMR platform or a real hospital authentication/logging infrastructure. Its performance depends on the available annotated dataset and the feature mapping used for incoming events. Further work could include testing with authorised real-world security logs, improving event-source integration, strengthening access control and deployment security, and conducting broader validation with healthcare cybersecurity specialists.

## 12. Academic project

**Project title:** AI-Based Insider Threat Detection and Visualisation in Electronic Medical Record (EMR) Systems Using Machine Learning and a Streamlit Dashboard

**Application name:** Serenity Private Hospital — Security Operations Centre

**Degree programme:** BSc (Hons) Cybersecurity Top-Up

**Project type:** Individual undergraduate project

---

## 13. Author and references

Add your name, student details, supervisor details, and the full dataset/publication references here if your university requires them. Do not publish private student or account information unless your lecturer specifically requires it in the repository.

For the SPEDIA dataset and any third-party libraries or materials, include the original publication, dataset DOI/source, and software references in the final academic report and/or this section.
