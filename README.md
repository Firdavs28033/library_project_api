# Library API

A Django REST Framework project for browsing and managing a book catalog. It includes Swagger and ReDoc API documentation.

## Run locally

Use Python 3.11 in an isolated virtual environment.

```bash
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Open [Swagger](http://127.0.0.1:8000/swagger/) or [ReDoc](http://127.0.0.1:8000/redoc/) to explore the API. For a sample request, list books with:

```bash
curl http://127.0.0.1:8000/api/v1/
```
