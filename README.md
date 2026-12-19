# CST1510 Data App

A Streamlit web app for data about the Python organisation's GitHub repositories. Users register and log in, then search and sort the data, view a dashboard with filters and charts, add, edit and delete records, and ask an AI assistant questions about the data.

**Author:** Shawn Lugoloobi M011390665
**Module:** CST1510, Coursework 2

**Data:** the GitHub REST API, repositories of the `python` organisation: https://api.github.com/orgs/python/repos.

## Requirements

- Python 3.10 or newer (developed on Python 3.14)
- An internet connection for the first step (fetching data from GitHub)

## Install and run

Run these commands from the project folder, in this order:

```
python -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
python fetch_data.py
python load_data.py
streamlit run main.py
```

On macOS or Linux, use `source .venv/bin/activate` instead of the line above.

1. `fetch_data.py` gets the data from the GitHub API, cleans it and saves it to `DATA/raw.csv`.
2. `load_data.py` copies the CSV into the SQLite database `DATA/app.db`.
3. `streamlit run main.py` starts the app. Open the address it prints (http://localhost:8501).

The first time, click the **Register** tab to make an account (password: at least 8 characters), then log in.

If `streamlit` is not recognised, run it through Python instead: `python -m streamlit run main.py`.

## Using the app

| Page | What it does |
|---|---|
| Home (`main.py`) | Register and log in or out |
| Data | Browse the table, search a column, sort |
| Dashboard | Filters that change the metrics and charts |
| Manage | Add a row, edit a value, delete a row |
| Ask AI | Chat with an AI assistant about the data |

Every page except the home page requires a login. A logged-out user is stopped and asked to log in.

### Ask AI page (optional)

This page needs a free API key (for example from https://console.groq.com).

1. Copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml`.
2. Put your key between the quotes: `AI_API_KEY = "your-key"`.
3. Restart the app.

You can also set the key in an environment variable named `AI_API_KEY`. `secrets.toml` is listed in `.gitignore` and must never be uploaded. Without a key, the page shows these instructions and the rest of the app works normally.

## Project structure

| File or folder | Job |
|---|---|
| `fetch_data.py` | Gets the data from the GitHub API, cleans it and saves `DATA/raw.csv` |
| `load_data.py` | Copies the CSV into the database |
| `main.py` | Home page: register, log in, log out |
| `pages/1_Data.py` | Table with search and sort |
| `pages/2_Dashboard.py` | Metrics and charts with filters |
| `pages/3_Manage.py` | Add, edit and delete records |
| `pages/4_Ask_AI.py` | Chat page for the AI assistant |
| `app_model/db.py` | Opens the SQLite database |
| `app_model/schema.py` | Creates the users table |
| `app_model/users.py` | Register, log in, password hashing with bcrypt |
| `app_model/records.py` | Database functions for the data (create, read, update, delete, search) |
| `app_model/session.py` | Remembers who is logged in and protects pages |
| `app_model/ai.py` | Builds a summary of the data and asks the AI |
| `tests/` | Automatic tests |
| `requirements.txt` | The libraries the project needs |
| `.streamlit/secrets.toml.example` | Example of the secrets file, with a fake key |
| `DATA/` | The CSV and the database (the database is not uploaded to GitHub) |

## Security notes

- Passwords are stored as salted bcrypt hashes, never as plain text.
- All database queries use `?` placeholders to prevent SQL injection. Column names are checked against the real column list before use.
- Update and delete queries always use a `WHERE` condition.
- The API key is kept in `.streamlit/secrets.toml` or an environment variable, which are ignored by git.
- `DATA/app.db`, `DATA/users.txt` and `.streamlit/secrets.toml` are listed in `.gitignore`.

## Notes

- The database is not in the repository. After downloading the project, run `python fetch_data.py` and `python load_data.py` to create it.
-GenAI statement: Claude was used to help find the problems with some of the code and explain some concepts. I reviewed and tested it, and the report was written fully by me."
