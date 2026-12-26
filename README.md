# DreamLand

DreamLand is a real estate listings website. Visitors can browse and search homes for sale or rent, sign up to see the full details of a home, and send a message through a contact form. Staff add homes and realtors in the Django admin.

The site calls itself "Realest Estate" in its pages, and the Django project folder is named `realest_estate`.

## Features

- **Listings:** published homes, newest first, three to a page.
- **Search:** filter by sale or rent, minimum price, bedrooms, bathrooms, home type, square footage, days listed, number of photos and keywords.
- **Listing details:** the full description, up to 20 extra photos and the realtor's contact details, for signed-in users only.
- **Accounts:** sign up and sign in by email, with JSON Web Tokens.
- **About page:** the team of realtors and the top sellers.
- **Contact form:** emails the message and saves it to the database.
- **Admin:** manage listings, realtors and contact messages at `/admin/`.

## Built with

- **Backend:** Django 3.0, Django REST framework, Simple JWT, PostgreSQL
- **Frontend:** React 16, Redux, React Router, Axios, Sass

## Getting started

You need:

- Python 3.6 to 3.8, the versions that Django 3.0 supports
- PostgreSQL
- Node.js 13 or older, because the locked `node-sass` 4.13 has no builds for newer versions

### 1. Set up the backend

```bash
git clone https://github.com/benasus25/DreamLand.git
cd DreamLand
python -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

`requirements.txt` lists both `psycopg2` and `psycopg2-binary`. If `psycopg2` fails to build, install the PostgreSQL development files or remove that line and keep `psycopg2-binary`.

Create a PostgreSQL database named `realest_estate`, then copy the example settings:

```bash
cp .env.example .env
python -c "import secrets; print(secrets.token_urlsafe(50))"
```

Paste the printed value into `.env` as `DJANGO_SECRET_KEY`, and fill in your database password. Then run:

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

The API runs at <http://localhost:8000>, and the admin at <http://localhost:8000/admin/>. Add a realtor first and then a listing, because every listing belongs to a realtor.

### 2. Start the frontend

In a second terminal, in the same folder:

```bash
npm install
npm start
```

Then open <http://localhost:3000>.

## Configuration

Settings are read from the environment or from a `.env` file in the project root. Git ignores `.env`, so keep your real values there and never in the code.

| Variable | What it does | Default |
| --- | --- | --- |
| `DJANGO_SECRET_KEY` | Django's signing key. The server doesn't start without it. | None, required |
| `DJANGO_DEBUG` | `True` turns on debug mode, for local development only | `False` |
| `DJANGO_ALLOWED_HOSTS` | Comma-separated host names the site answers to | `localhost,127.0.0.1` |
| `CORS_ORIGIN_WHITELIST` | Comma-separated origins that may call the API | `http://localhost:3000` |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST` | PostgreSQL connection | `realest_estate`, `postgres`, empty, `localhost` |
| `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD` | Gmail account that sends the contact form mail | Empty |
| `REACT_APP_API_URL` | Address of the API, used by the React app. It is public, so never put a secret in it. | None, required |

For the contact form, also replace the placeholder sender and recipient addresses in `contacts/views.py`.

## Serving the frontend from Django

`npm run build` creates a `build` folder, and Django serves its `index.html` for every path that isn't part of the API or the admin. To use the custom admin header, copy `additional/admin/base_site.html` to `build/admin/` and `additional/admin.css` to `build/static/css/` after each build.

## API

| Method and path | What it does | Sign-in |
| --- | --- | --- |
| `POST /api/accounts/signup` | Create an account | No |
| `POST /api/token/` | Get an access and a refresh token | No |
| `POST /api/token/refresh/` | Get a new access token | No |
| `GET /api/listings/` | List published homes | No |
| `POST /api/listings/search` | Search homes | No |
| `GET /api/listings/<slug>` | Details of one home | Yes |
| `GET /api/realtors/` | List realtors | No |
| `GET /api/realtors/topseller` | List top sellers | No |
| `GET /api/realtors/<id>` | Details of one realtor | Yes |
| `POST /api/contacts/` | Send a contact message | No |

Send the access token as `Authorization: Bearer <token>`.

## Project structure

```text
realest_estate/   Django settings and routes
accounts/         User model and sign-up
listings/         Listings and search
realtors/         Realtors
contacts/         Contact form
src/              React app
public/           Static files for the React app
additional/       Custom header for the Django admin
```

## Known issues

- In the search form, choosing 2, 5, 10 or 20 under "Days Listed" fails when there are homes to filter. The form sends "2 of less" and the API expects "2 or less".
- The "Open Houses" checkbox has no effect, so search never returns homes with an open house.
- The `tests.py` files are Django's empty templates.
