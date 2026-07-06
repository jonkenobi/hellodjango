# hello django
Trying out Django following the official site's tutorial. <br />
https://docs.djangoproject.com/en/5.2/intro/

This is not for production.

## Setup

Requires Python 3.10+ (originally built on Django 3.1, now upgraded to Django 5.2 LTS).

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Then visit http://127.0.0.1:8000/polls/ or http://127.0.0.1:8000/admin/.

Run tests with:

```bash
python manage.py test
```

DB creds <br />
user: admin <br />
pw: Djangopassword0

Skipping 4, 6, 7 in Tutorial.
I plan to use Django as a REST API Backend, so don't plan to dive deep into using templates yet. <br />
Memos on next things I want to learn about Django: <br />
Learn how to setup and launch for production mode, security, authentication, reason for it's scalability
