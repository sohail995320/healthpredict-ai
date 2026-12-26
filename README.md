# HealthPredict AI

Diabetes and heart disease prediction using Random Forest models, with a Streamlit web app.

**Group project** — built by a team of 3 BS Software Engineering students at COMSATS University Abbottabad, including Sohail Khan.

## Contents
- `app.py` — Streamlit app loading the saved Random Forest pipelines
- `notebooks/` — data analysis and model training notebooks (diabetes, heart disease)
- `datasets/` — training datasets
- `models/` — trained model files (kept locally; retrain from the notebooks)

## Run
The trained model files are not in this repo, so first run both notebooks in
`notebooks/` (they train the models and save them into `models/`), then:
```sh
pip install -r requirements.txt
streamlit run app.py
```
Requires Python 3.11+.
