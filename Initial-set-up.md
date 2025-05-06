Create directory mechmate-backend
`mkdir mechmate-backend`
`cd mechmate-backend`

Install python and venv-
`python3 -m venv venv`
`source venv/bin/activate`

Install fastapi and uvicorn-
`pip install fastapi uvicorn
pip freeze > requirements.txt
`
Write the path files in the entry point main.py folder

Write a sample test route health.py.

Run the app locally to start the development server
`uvicorn app.main:app --reload`
The output displays `INFO:     Uvicorn running on http://127.0.0.1:8000`
Also Try these URLs in browser:

`http://127.0.0.1:8000/ → shows welcome message`

`http://127.0.0.1:8000/health → shows ✅ status`

`http://127.0.0.1:8000/docs → auto Swagger UI`

