# InsightForge AI — Intelligent Analytics Studio

An interactive Streamlit workspace for data exploration, cleaning, statistical inference, visualization, machine learning, AI-assisted interpretation and reporting.

## Deploy on Streamlit Community Cloud

1. Extract the ZIP and open the `InsightForge_AI` folder.
2. Create a new GitHub repository, for example `insightforge-ai`. A public repository is simplest for a public demonstration. Do not add private datasets or API keys.
3. In the new repository, choose **Add file → Upload files** (or the upload link in an empty repository). Upload the contents of this folder, not the ZIP itself. Keep `app.py` and `requirements.txt` at the repository root. Include `.streamlit/config.toml` and `.gitignore` if possible; on Windows, enable viewing hidden items if needed. If the web uploader omits the `.streamlit` folder, create `.streamlit/config.toml` using GitHub's **Create new file** option and paste its contents. The app also sets a light theme in code.
4. Commit the uploaded files to the `main` branch (or your repository's default branch).
5. Sign in at https://share.streamlit.io/ and create a new app from your GitHub repository.
6. Select your new repository, the `main` branch (or actual default branch), and main file path `app.py`. Choose an available app URL and deploy.
7. Open the app and use the left sidebar to upload `sample_data.csv` from your extracted folder, or your own non-confidential CSV/XLSX dataset. Click the sidebar modules to navigate.

## Modules

1. Upload dataset — CSV and Excel intake.
2. Explore & profile — preview, variable types, descriptive statistics, missing values and a custom quality score.
3. Clean data — duplicates, missing-value handling, IQR outlier screening, before/after comparison and CSV export.
4. Statistical tests — test selection, hypotheses, computed test results and interpretation.
5. Visualizations — charts and downloadable visual outputs.
6. Machine learning — classification, regression and clustering with model evaluation.
7. AI analyst — local aggregate explanations and optional Groq-powered interpretation.
8. Export report — downloadable HTML report (print to PDF from your browser if desired).

## Try the included dataset

`sample_data.csv` is a synthetic retail dataset, created solely for demonstration. It has numeric and categorical variables, missing values, duplicate records and an unusually high value. It contains no real customer records. Try `Purchased` for classification, `Revenue` for regression (avoid using features derived from the target), and numeric columns for clustering. Review the research design and statistical assumptions before drawing conclusions; synthetic data is not research evidence.

## Optional generative AI

The local analysis modules do not need a Groq API key. For generative AI, enter a valid Groq API key into the hidden password field in the AI analyst module, choose an available model and review the consent checkbox. Never commit API keys to GitHub. Provider limits and model availability may change. Do not send confidential data to a public app or external AI service.

## Run locally (optional)

```bash
python -m venv .venv
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

## Validation and limitations

This package retains the Version 12 Python application with the functional sidebar. The source has been syntax-checked; deployment and live interactions must be verified in Streamlit. The custom data quality score measures completeness and row uniqueness, not real-world accuracy or validity. Statistical results and AI summaries require interpretation and verification.
