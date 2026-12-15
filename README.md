# AlbumTrackerCA

AlbumTrackerCA is a full-stack album catalog application. A Ruby on Rails API manages users, JWT authentication, album records, and cover-image uploads, while a Flask web frontend provides login, registration, search, and album management screens.

## Features

- User registration and login with JWT-based sessions
- Admin and regular-user roles
- Album listing and title or artist search
- Album details, creation, editing, and deletion
- Cover-image uploads with Active Storage
- Separate Rails API and Flask frontend
- Docker and Render deployment configuration

## Technology stack

- Ruby 3.4.6
- Ruby on Rails 8
- PostgreSQL
- JWT and bcrypt
- Flask and Python `requests`
- Active Storage
- Docker, Kamal, and Render

## Project structure

```text
app/                 Rails models, controllers, serializers, and services
config/              Rails routes and environment/database configuration
db/                  Migrations and seed data
flask_frontend/      Flask web frontend and templates
test/                Rails test suite
.github/workflows/   CI checks
```

## Prerequisites

### Rails API

- Ruby 3.4.6
- Bundler
- PostgreSQL
- Node.js and npm

### Flask frontend

- Python 3
- Flask
- `requests`

Install the Python packages when running the frontend locally:

```bash
python3 -m pip install Flask requests
```

## Run locally

### 1. Configure PostgreSQL

The Rails database configuration expects PostgreSQL on `127.0.0.1:5432` by default:

```bash
export POSTGRES_HOST=127.0.0.1
export POSTGRES_PORT=5432
export POSTGRES_USER=postgres
export POSTGRES_PASSWORD=1234
```

Update these values to match your local PostgreSQL installation.

### 2. Set up the Rails API

```bash
bundle install
bin/rails db:create db:migrate db:seed
bin/rails server
```

The Rails API will normally be available at `http://localhost:3000`. The health endpoint is available at `/up`.

The seed task creates development/test accounts:

| Role | Email | Password |
| --- | --- | --- |
| Admin | `admin@example.com` | `password123` |
| User | `user@example.com` | `password123` |

These seeded credentials are for development and testing only; change or remove them before a real deployment.

### 3. Run the Flask frontend

The frontend currently uses `https://albumtrackerca.onrender.com/api` as its API base URL. To use a local Rails API, change `RAILS_API_BASE` in `flask_frontend/app.py` to `http://localhost:3000/api`, then run:

```bash
python3 flask_frontend/app.py
```

The frontend uses Flask's development server and is available at `http://127.0.0.1:5000` by default.

## API routes

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/api/auth/register` | Register a user |
| `POST` | `/api/auth/login` | Authenticate and receive a JWT |
| `GET` | `/api/albums` | List albums |
| `GET` | `/api/albums?q=term` | Search by title or artist |
| `GET` | `/api/albums/:id` | Retrieve an album |
| `POST` | `/api/albums` | Create an album |
| `PUT` | `/api/albums/:id` | Update an album |
| `DELETE` | `/api/albums/:id` | Delete an album |
| `GET` | `/up` | Rails health check |

Protected frontend operations send a JWT in the `Authorization: Bearer <token>` header.

## Tests

Prepare the PostgreSQL test database, then run the Rails suite:

```bash
export RAILS_ENV=test
export POSTGRES_HOST=127.0.0.1
export POSTGRES_USER=postgres
export POSTGRES_PASSWORD=password
export POSTGRES_DB=albumtrackca_test

bin/rails db:create db:schema:load
bin/rails test
```

Run the available lint and security checks with:

```bash
bin/rubocop
bin/brakeman --no-pager
bin/importmap audit
```

The Python frontend tests in `flask_frontend/tests/frontend_tests.py` currently call the deployed API directly:

```bash
python3 -m unittest flask_frontend/tests/frontend_tests.py
```

## Docker

Build and run the Rails API image:

```bash
docker build -t album-track-ca .
docker run --rm -p 80:80 \
  -e RAILS_MASTER_KEY=<rails-master-key> \
  -e DATABASE_URL=<postgresql-url> \
  album-track-ca
```

The container starts Thruster and Rails on port 80.

## Deployment

The repository includes Render configuration in `render.yaml` and Kamal configuration in `config/deploy.yml`.

For Render:

- Set `DATABASE_URL` to the PostgreSQL connection URL.
- Set `JWT_SECRET_KEY` for the runtime.
- Use the pre-deploy command to run migrations and seeds.

The production database configuration is supplied through `DATABASE_URL`. Rails asset compilation and the Docker entrypoint handle the remaining production setup.
