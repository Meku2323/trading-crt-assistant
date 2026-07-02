# 📈 Trading CRT Assistant

## Description

**Trading CRT Assistant** is a Django-based web application designed to help traders track, analyze, and manage trading-related data and decisions. Built on a Python/Django backend with an SQLite database, the project provides a structured platform for handling trading logic assistant-driven chart analysis — making it easier to organize and act on trading insights in a consistent, repeatable way.

The application follows a standard Django project layout, with a dedicated `assistant` app handling the core business logic, and a `config` module managing project-wide settings. It is configured for both local development and production cloud deployment.

---

## Installation / Usage

Follow these steps to get the project running locally.

### 1. Clone the repository

```bash
git clone https://github.com/your-username/trading-crt-assistant.git
cd trading-crt-assistant
```

### 2. Create and activate a virtual environment

**On Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**On macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Apply database migrations

```bash
python manage.py migrate
```

### 5. Create a superuser (Optional)

This allows access to the Django admin panel (`/admin`):

```bash
python manage.py createsuperuser
```

### 6. Run the development server

```bash
python manage.py runserver
```

* **Local URL**: http://127.0.0.1:8000/
* **Live Deployment URL**: https://trading-crt-assistant.onrender.com/predict/

---

## Technologies Used

- 🐍 **Python** — Core programming language
- 🎯 **Django** — Backend web framework
- 🗄️ **SQLite** — Default project database (`db.sqlite3`)
- 🚀 **Gunicorn** — WSGI HTTP server for production execution
- ☁️ **Render** — Cloud deployment and hosting platform

---

## Project Structure

```text
trading-crt-assistant/
├── assistant/          # Core Django app (business logic, views, models)
├── config/             # Project settings and routing configuration
├── db.sqlite3          # Local SQLite database
├── manage.py           # Django management command script
├── Procfile            # Deployment build configuration 
└── requirements.txt    # Python application dependencies
```

---

## License

This project is currently unlicensed. Consider adding a `LICENSE` file (e.g., MIT, Apache 2.0) if you plan to share or open-source this repository.

---

## Contact

For questions, feedback, or collaboration inquiries, feel free to reach out.
