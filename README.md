# Appointment System

A web app where students book counseling sessions and counselors manage their appointments. Built with Flask and SQLite.

## Features

**For students**
- Register and log in
- Browse counselors and pick a date from a calendar that shows which days have open time slots
- Book a time slot and state the purpose of the visit
- View your appointments on a dashboard and cancel one if your plans change
- Only one active appointment at a time

**For counselors**
- A dashboard of appointment requests
- Approve, reject or mark an appointment as completed
- Block off times when you're unavailable, for a few hours or a full day

**For everyone**
- Password reset by email
- Weekday appointments from 9:00 AM to 5:00 PM in 30-minute slots
- Separate student and counselor roles, and counselors can only change their own appointments

## Built with

- Python and Flask
- Flask-SQLAlchemy (SQLite database)
- Flask-Login for sign-in and sessions
- Werkzeug for password hashing
- HTML templates (Jinja2) and CSS

## Getting started

You need Python 3 installed.

```bash
# 1. Clone the project
git clone https://github.com/Mstar2-d/Appointment_System.git
cd Appointment_System

# 2. Install the requirements
pip install flask flask-sqlalchemy flask-login python-dotenv

# 3. Create your settings file
cp .env.example .env
# Open .env and set SECRET_KEY to a long random string

# 4. Run the app
python app.py
```

Then open http://localhost:5000 in your browser. The database is created on first run.

## Email setup (needed for password reset)

The app sends email through SMTP. In `.env`, fill in the mail settings. For Gmail:

```
MAIL_SERVER=smtp.gmail.com
MAIL_PORT=587
MAIL_USE_TLS=true
MAIL_USE_SSL=false
MAIL_USERNAME=you@gmail.com
MAIL_PASSWORD=your-google-app-password
MAIL_DEFAULT_SENDER=you@gmail.com
```

Use a Google App Password, not your normal Gmail password. Turn on 2-Step Verification on your Google account, then create one at https://myaccount.google.com/apppasswords. Counselors can send a test email from their dashboard to check that the settings work. See `.env.example` for Outlook and Yahoo settings too.

**Keep `.env` private.** It holds your secret key and email password, so don't upload it to GitHub.

## Project structure

```
Appointment_System/
├── app.py            # Models, routes and scheduling logic
├── templates/        # Pages: login, register, dashboards, booking, password reset
├── static/           # Logo and stylesheet
├── instance/         # SQLite database (created on first run)
└── .env.example      # Template for your settings
```

## Ideas for later

- Email students when an appointment is approved or rejected
- Let counselors set their own working hours and slot length
- Add a requirements.txt and deploy the app online

## Author

Maryan P. David — [GitHub](https://github.com/Mstar2-d) · [LinkedIn](https://www.linkedin.com/in/maryan-david-55406129a)
