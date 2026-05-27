# Secure Login Web Application

Django is a web application which demonstrates secure authentication practices as well as common AppSec concepts including; password hashing, session handling, role-based access control, and failed login monitoring.

## Skills Demonstrated
- Django web framework
- Secure authentication (hashed passwords, never plain text)
- Session management
- Role-based access control (Admin vs User)
- CSRF protection on all forms
- Failed login attempt logging
- Protected routes (login required)
- Input validation

## Security Features
- Passwords hashed using Django's built-in PBKDF2 algorithm
- CSRF tokens on every form preventing cross-site request forgery
- Failed login attempts logged with timestamp and IP address
- Dashboard protected — unauthenticated users redirected to login
- Role-based colored badges distinguishing Admin and regular User accounts
- Session created on login and destroyed on logout

## Tech Stack
- Python 3.14
- Django 6.0
- SQLite (development database)
- HTML/CSS

## How To Run
```bash
# Clone the repository
git clone https://github.com/Cyn-Murillo/secure-login.git
cd secure-login

# Create and activate virtual environment
python -m venv venv
venv\Scripts\activate

# Install dependencies
pip install django

# Run migrations
python manage.py migrate

# Create admin user
python manage.py createsuperuser

# Start server
python manage.py runserver
```

## Pages
- `/login` — Sign in page with failed attempt logging
- `/register` — New account registration
- `/dashboard` — Protected page showing user role and last login
- `/admin` — Django admin panel

## Relevance
Directly applicable to AppSec and Security Engineering roles
where secure development, authentication, and access control
are core responsibilities.