# Blog_Application

Django blog application with user registration, login, blog posting, comments, likes, dislikes, and search.

## Setup

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Create a local `.env` file from `.env.example` if you need custom settings or email credentials.

## Run

```powershell
.\.venv\Scripts\python.exe manage.py migrate
.\.venv\Scripts\python.exe manage.py runserver
```

Open `http://127.0.0.1:8000/`.

## Deploy on Render

This repository includes `render.yaml` and `build.sh` for Render deployment.

1. Push the repository to GitHub.
2. In Render, create a new Blueprint Instance from this repository.
3. Render will create the web service and PostgreSQL database.
4. After deployment, open the generated `.onrender.com` URL.
