# My Portfolio Website

Personal portfolio of Etiuwem Umoh, a software developer. Built with Flask and Bootstrap 5.

## Pages

| Page | Route |
| --- | --- |
| Home | `/` |
| More About Me | `/aboutme` |
| My Certificates & Projects | `/certificates&projects` |
| Contact Me | `/contact_me` |

The contact form validates the email and message with Flask-WTF, then sends the enquiry by email through [Mailjet](https://www.mailjet.com/).

## Tech stack

- Python, Flask, Flask-WTF / WTForms
- Mailjet (`mailjet-rest`) for sending email
- Bootstrap 5, custom CSS in `static/css/style.css`
- Gunicorn for production (see `Procfile`)

## Project structure

```
mywebapp.py        Flask app and routes
forms.py           Contact form (EmailForm)
templates/         Jinja templates (base, index, aboutme, certificates&projects, contact_me)
static/            Images, certificates and css/style.css
requirements.txt   Python dependencies
Procfile           Process definition for deployment
```

## Getting started

Requires Python 3.10 or newer (developed on 3.14).

```powershell
# 1. Create and activate a virtual environment
python -m venv venv
.\venv\Scripts\Activate.ps1

# 2. Install dependencies
pip install -r requirements.txt

# 3. Create a .env file (see below), then run the app
python mywebapp.py
```

On macOS / Linux, activate with `source venv/bin/activate` instead.

The site is then available at <http://127.0.0.1:5000>.

## Environment variables

Create a `.env` file in the project root. It is git-ignored, so keep secrets there and never commit them.

```
SECRET_KEY=change-me
MAILJET_API_KEY=your-mailjet-api-key
MAILJET_SECRET_KEY=your-mailjet-secret-key
SENDER_EMAIL=verified-sender@example.com
RECEIVER_EMAIL=where-enquiries-should-arrive@example.com
```

| Variable | Purpose |
| --- | --- |
| `SECRET_KEY` | Signs sessions and CSRF tokens for the contact form |
| `MAILJET_API_KEY` / `MAILJET_SECRET_KEY` | Mailjet API credentials |
| `SENDER_EMAIL` | Sender address (must be verified in Mailjet) |
| `RECEIVER_EMAIL` | Inbox that receives contact form messages |

## Deployment

The `Procfile` runs the app with Gunicorn:

```
web: gunicorn mywebapp:app
```

Set the environment variables above in your hosting provider's dashboard.

## Notes

- Gunicorn does not run on Windows. Use `python mywebapp.py` for local development there.
- Fonts load from Google Fonts and Bootstrap from the jsDelivr CDN, so the site needs an internet connection to look right.
