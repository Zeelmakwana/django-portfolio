# Django Portfolio Website

Personal portfolio website for **Zeel Makwana** (AI/ML & Python Backend Developer), built with Django and hosted on PythonAnywhere.

## Features
- Responsive portfolio UI for desktop, laptop, tablet, and mobile
- Featured AI/ML & Python projects with category filtering and optimized WebP cards
- Internship experience cards with viewable PDF certificates
- Top 10 technical skills showcase
- Certifications & contact form integration
- Static file handling with WhiteNoise

## Tech Stack
- **Backend:** Django, Python 3
- **Frontend:** HTML5, CSS3, JavaScript
- **Static & Deployment:** WhiteNoise, Gunicorn, PythonAnywhere

## Setup
```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python manage.py collectstatic --noinput
python manage.py runserver
```

## Live Demo
https://zeelmakwana.pythonanywhere.com/
