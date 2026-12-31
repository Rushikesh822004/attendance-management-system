# Attendance Management System

A Django-based web application for managing student information and daily attendance. Authenticated users can maintain student records, mark attendance, and review attendance summaries through a dashboard.

## Features

- Login and logout using Django authentication
- Add and view student records
- Record each student's status as Present or Absent for a selected date
- Prevent duplicate attendance entries for the same student and date
- Dashboard with total students and daily present/absent counts
- Student-wise attendance percentage summary
- Attendance records with date filtering
- Django administration support

## Technology Stack

| Layer | Technologies |
|---|---|
| Backend | Python 3.11, Django 4.2 |
| Frontend | Django Templates, HTML, CSS |
| Database | SQLite |

## Data Model

- **Student:** roll number, name, email, phone, department, academic year, and creation date.
- **Attendance:** student reference, date, Present/Absent status, optional remarks, and marked timestamp.

A unique constraint on the student and date fields ensures one attendance record per student per day.

## Project Structure

```text
attendance-management-system/
├── attendance_system/     # Django settings and root URL configuration
├── attendance/            # Student and attendance application
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── templates/
│   └── static/
├── manage.py
└── requirements.txt
```

## Run Locally

1. Install Python 3.11.
2. Create and activate a virtual environment.
3. Install the dependencies:

```bash
pip install -r requirements.txt
```

4. Apply migrations and create your own administrator account:

```bash
python manage.py migrate
python manage.py createsuperuser
```

5. Start the development server:

```bash
python manage.py runserver
```

Open `http://127.0.0.1:8000/` in your browser.

## Security Before Deployment

The settings now read `DJANGO_SECRET_KEY`, `DJANGO_DEBUG`, and `DJANGO_ALLOWED_HOSTS` from the environment. The fallback secret key is for local development only. Before deployment, generate a new secret key, set `DJANGO_DEBUG=False`, and provide only the required hostnames through `DJANGO_ALLOWED_HOSTS`. The original key was committed in an earlier revision, so do not reuse it.
