# <CST1510 Data app>

<CST1510 Data App is a web app that allows users to access, search, sort, and manage data. It is for users that want to create and edit data register and login and do what they want to do>

**Data:** <The application gets computing and IT related repository information from the offical Python organisation on Github using the Github API. The data is retrieved from: https://api.github.com/orgs/python/repos .>

## Run it

```
python -m pip install -r requirements.txt
python fetch_data.py        # get the data from the API
python load_data.py         # put it in the database
streamlit run main.py       # start the app
```

To use the Ask AI page, copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml` and put your key in it (never upload that file).

## What is in it

| File | Job |
|---|---|
| `fetch_data.py` | gets the data from the API |
| `load_data.py` | copies it into the database |
| `main.py`, `pages/` | the Streamlit app |
| `app_model/` | the code: database, users, data, login state, AI |