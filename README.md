# Review 3: Explainable and Domain-Adaptive Digital Twin for Predictive Maintenance

This is a runnable Review 3 implementation scaffold for a Python capstone. It demonstrates:
- A source-to-target bearing-domain experiment
- A Gradient Boosting baseline
- CORAL unsupervised domain adaptation
- MMD distribution-distance measurement
- SHAP global and local explanations
- Host-machine inference and memory benchmarking
- A Streamlit dashboard
- An optional MQTT telemetry publisher
- A FastAPI prediction endpoint

## Important research integrity note

The included dataset is synthetic and exists only to verify that the software pipeline runs. Do not present synthetic-data scores as real industrial performance. For the final research evaluation, prepare real NASA IMS and FEMTO-ST feature datasets using the same signal-windowing and feature-extraction pipeline, with clearly documented labels and train/test separation.

This scaffold retains the project's existing normal/degrading classification objective. It does not claim to predict remaining useful life (RUL).

## 1. Requirements

- Python 3.10 or 3.11 recommended
- Windows, Linux or macOS
- Internet access for installing packages and obtaining public datasets
- No physical IoT hardware required

## 2. Setup (Windows PowerShell)

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

On macOS/Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## 3. Generate reproducible demo data

```bash
python -m scripts.prepare_demo
```

This creates `data/processed/demo_features.csv` with source and target domains. It is synthetic test data.

## 4. Run the research experiments

```bash
python -m src.review3.train
```

Outputs:
- `models/baseline.joblib`
- `models/coral_model.joblib`
- `reports/experiment_results.json`

The experiment trains on source-domain data, fits CORAL using source training features and unlabeled target training features, then evaluates on held-out target labels.

## 5. Generate SHAP explanations

```bash
python -m src.review3.explain
```

Outputs:
- `reports/shap_summary.png`
- `reports/shap_local.png`

## 6. Benchmark inference

```bash
python -m src.review3.benchmark
```

Outputs:
- `reports/benchmark_results.json`

These are measurements on the computer running the project, not a physical edge device.

## 7. Launch the dashboard

```bash
streamlit run app.py
```

Use the dashboard to inspect machine telemetry, run the cross-domain experiment, view metrics and inspect generated explanations.

## 8. Launch the prediction API

First train the model, then:

```bash
uvicorn src.review3.api:app --reload
```

API documentation: http://127.0.0.1:8000/docs

## 9. Optional MQTT demonstration

Install and start Eclipse Mosquitto locally. Then run:

```bash
python -m src.review3.simulator --mqtt-host localhost --interval 1 --count 30
```

Without `--mqtt-host`, the simulator prints telemetry JSON to the terminal.

## 10. Preparing real bearing data

The modelling code expects one CSV with these columns:

`mean,std,rms,max,min,peak_to_peak,kurtosis,dominant_frequency,spectral_energy,label,domain,machine_id,timestamp`

- `domain` must be `source` or `target`.
- `label` must be a consistently defined binary normal/degrading label.
- The target-domain adaptation training partition must be unlabeled when fitting CORAL. Target labels are used only for held-out evaluation.
- Split by run or bearing where possible, not by randomly mixing adjacent windows from the same run across train and test. This reduces temporal leakage.
- Document how labels were obtained. RMS-derived proxy labels are not equivalent to verified physical fault labels.

Use `src/review3/features.py` to extract the nine common features from raw vibration windows. Dataset-specific loading and label generation must be validated against the original dataset documentation.

## 11. Research experiments to report

1. Same-domain source test.
2. Source-trained model tested on target domain without adaptation.
3. Source-trained model with CORAL adaptation, using unlabeled target training data.
4. Compare MMD before and after adaptation.
5. Compare precision, recall, F1, ROC-AUC and confusion matrices.
6. SHAP global and local explanations.
7. Inference latency, p95 latency, memory footprint and model size.

Do not claim CORAL is better unless the real held-out target-domain experiment supports that conclusion. Report negative results and limitations.

## 12. Suggested final folder structure

```text
Review3_Digital_Twin_Capstone/
├── app.py
├── requirements.txt
├── README.md
├── data/
│   ├── raw/
│   └── processed/
├── models/
├── reports/
├── scripts/
│   ├── prepare_demo.py
│   └── run_all.py
└── src/
    └── review3/
        ├── adaptation.py
        ├── api.py
        ├── benchmark.py
        ├── config.py
        ├── data.py
        ├── explain.py
        ├── features.py
        ├── simulator.py
        └── train.py
```
