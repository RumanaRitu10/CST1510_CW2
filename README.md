# CST1510 Earthquake Data App

This app fetches recent earthquake data, stores it in SQLite, and provides a login-protected dashboard to search, chart, and manage the records. Logged-in users can optionally ask an AI assistant questions about a summary of the dataset.

**Data:** USGS Earthquake API, queried for events of magnitude 2.5 or greater: https://earthquake.usgs.gov/fdsnws/event/1/query

## Run it

From the project folder:

```powershell
python -m pip install -r requirements.txt
python fetch_data.py
python load_data.py
python -m streamlit run main.py
```

To use the Ask AI page, copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml` and set `AI_API_KEY` to a key from Groq or OpenAI. Alternatively, set the `AI_API_KEY` environment variable. Never upload the real secrets file or share your key.

Run the automated checks from this folder:

```powershell
python -m pytest
```

## What is in it

| File | Job |
|---|---|
| `fetch_data.py` | Fetches and tidies earthquake data from USGS |
| `load_data.py` | Loads the CSV and users into SQLite |
| `main.py`, `pages/` | Streamlit login, data, dashboard, management, and AI pages |
| `app_model/` | Database, user, record, session, and AI functions |
| `DATA/` | Local CSV and SQLite database; database files are not uploaded |
| `tests/` | Offline automated project checks |
