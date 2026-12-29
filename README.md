<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/social_preview_dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="docs/social_preview_light.png" />
    <img src="docs/social_preview_light.png" alt="Coupon Management Platform" width="880" />
  </picture>
</p>

# Coupon Management Platform

> A Django web application implemented against two database backends (PostgreSQL and MongoDB) for community-driven coupon sharing, built to compare relational and document storage under the same load, generated with Locust.

[![Code: no licence](https://img.shields.io/badge/Code-no%20licence-1D4ED8?style=flat)](NOTICE) [![Files of 2026: MIT](https://img.shields.io/badge/Files%20of%202026-MIT-1D4ED8?style=flat)](LICENSES/MIT.txt) [![Status: Inactive](https://img.shields.io/badge/Status-Inactive-1D4ED8?style=flat)](https://www.repostatus.org/#inactive)

> **Archived.** A record of a completed student team project, kept for reference and not developed further. See [`SECURITY.md`](SECURITY.md) for scope and known limitations.

---

## Overview

This platform lets users create, share, and discover discount coupons within a community. Registered users post coupons with discount metadata, upvote or downvote submissions, comment on deals, and find coupons through a hashtag-based taxonomy and search.

The technical focus is a **comparison of two database engines**: the same Django application runs on two database backends, PostgreSQL (relational, via `psycopg2`) and MongoDB (document-oriented, via Djongo). The two variants share their models, views, forms and URLs; they differ in the database configuration in `settings.py` and in one margin in the template `home.html`. The database engine is the variable under study; the pinned version of Django and the required version of Python differ as well.

Load is generated with **Locust**, and seed scripts fill each backend with synthetic users and coupons. This is an archived academic team deliverable, retained for reference; it is not maintained and is not suitable for production use (see [Security](#security)).

### Known defects

Each defect below was found by reading the sources as kept in this repository; the application was not run for this archive. The views of the two variants are identical, so a defect in them holds for both.

- **The password-change screen cannot work.** Both branches of `changepassword` build the form as `PasswordChangeForm(request.user.request.POST)`. Django's `User` model has no attribute `request` (checked against the sources of Django 4.2, the version of the PostgreSQL variant), so the view raises `AttributeError` before the form exists.
- **A long search query breaks the search.** `search_coupons` binds `search_query` only when the search form is valid, and the form allows at most 100 characters. A longer query leaves the name unbound where the view builds its context, so the view raises `UnboundLocalError`; the search is open without a login.
- **Every request for the home page writes the whole coupon table.** `home` counts the comments of each coupon and saves every coupon on each request, and it is open without a login.
- **Two inputs of the coupon form end in an error page.** The code of a coupon is its name without spaces, followed by its discount as a whole number; PostgreSQL refuses a code of more than 32 characters. A tag with a slash fits no address of `coupon_by_hashtag`, so the page of that coupon cannot be shown.
- **`logoutUser` is defined twice** in `views.py`; the second definition replaces the first.
- **The PostgreSQL seed scripts report every failure as a connection error.** `scripts/postgres_create_users.py` and `scripts/postgres_create_coupons_for_users.py` open the connection and the cursor inside a `try` block whose `except (Exception, Error)` prints `Error while connecting to PostgreSQL` for any exception. When `psycopg2.connect` fails, the `finally` block then reads the unbound name `connection`, so the script ends with a `NameError` after the printed error; when a query fails, the script prints the same connection message, commits nothing and exits with status 0. The load test `tests/locust_postgres_performance.py` catches every exception of its query in the same way and only prints it.

## Context

| Dimension | Detail |
| :--- | :--- |
| **Institution** | TH Köln (Technische Hochschule Köln) |
| **Programme** | Computer Science & Engineering, M.Sc. |
| **Course** | Large and Cloud-based Software Systems (LCSS) |
| **Semester** | Summer 2023 |
| **Type** | Team of four |

The project was carried out by a student team of four; Mert Torun, who keeps this archive, was one of them. The other members are not named here, because that is for each of them to decide. A member who wants to be named, objects to the publication or wants a part removed can write to Mert Torun; the [Contact](https://mtorun0x7cd.com/contact) page of his website says how.

## Features

- **User management**: registration, authentication, a password-change screen (non-functional in the archived code; see [`SECURITY.md`](SECURITY.md)), and a per-user coupon history via Django's built-in auth system
- **Coupon creation**: coupons with name, discount amount, expiration date, and an auto-generated coupon code derived from the name and discount
- **Voting**: upvote/downvote with an aggregate score tracked per coupon
- **Comments**: user comments on individual coupons, with a recomputed comment count
- **Hashtag taxonomy**: tag coupons with hashtags (auto-prefixed with `#`), then browse and search by hashtag through a global search form
- **Admin console**: Django admin registration for the `Coupon`, `Comment`, and `Hashtag` models
- **Dual database backends**: identical application logic running on PostgreSQL and on MongoDB via Djongo
- **Performance benchmarking**: a Locust scenario that runs against either backend over HTTP, and a direct-query scenario for PostgreSQL only
- **Database seeding**: scripts that fill either backend with synthetic users and coupons

The actor-level scope of the application is summarised below (PlantUML source: [`assets/use_case.puml`](assets/use_case.puml)).

![Use Case Diagram](assets/use_case.png)

## Architecture

The repository holds two parallel Django projects under `src/`, one for each database engine:

```text
src/
├── postgresql/lcss/     # Django project backed by PostgreSQL (psycopg2)
│   ├── coupon/          # App: models, views, forms, templates
│   └── lcss/            # Project settings, URLs, WSGI/ASGI
└── mongodb/lcss/        # Django project backed by MongoDB (Djongo)
    ├── coupon/          # App: identical model/view layer
    └── lcss/            # Project settings (Djongo engine)
```

```text
┌─────────────┐     ┌──────────────┐     ┌─────────────────┐
│   Browser   │────▶│  Django App  │────▶│  PostgreSQL     │
│   (Client)  │     │  (Views,     │     │  OR             │
│             │◀────│   Forms,     │◀────│  MongoDB (Atlas)│
└─────────────┘     │   Templates) │     └─────────────────┘
                    └──────────────┘
                           ▲
                           │
                    ┌──────────────┐
                    │  Locust      │
                    │  (Load Test) │
                    └──────────────┘
```

The domain model consists of three entities:

- **Coupon**: linked to `auth.User` via `ForeignKey`; stores name, expiration, discount amount, score, code, comment count, and a many-to-many relation to Hashtag
- **Comment**: linked to both Coupon and User; stores text and an auto-timestamped creation date
- **Hashtag**: unique name field, auto-prefixed with `#` on save

### Data Model

Both backends use the same Django model layer, shown below. On PostgreSQL it maps to normalised tables with a `coupon_coupon_hashtags` junction table; on MongoDB, Djongo (`ENFORCE_SCHEMA = True`) maps the same models onto collections with reference fields and a junction collection. The two variants therefore use the same logical schema on different database engines, the variable under study.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#EFF6FF', 'edgeColor': '#2563EB', 'primaryBorderColor': '#2563EB', 'lineColor': '#2563EB', 'textColor': '#0F172A' }}}%%
erDiagram
    auth_user |o--o{ Coupon : owns
    auth_user |o--o{ Comment : writes
    Coupon ||--o{ Comment : receives
    Coupon }o--o{ Hashtag : "tagged with"
    Coupon {
        int id PK
        int user_id FK
        varchar name
        datetime expiring_date
        float discount_amt
        int score
        varchar code
        int comments_amt
    }
    Comment {
        int id PK
        int coupon_id FK
        int user_id FK
        text text
        datetime created_date
    }
    Hashtag {
        int id PK
        varchar name UK
    }
```

### Performance Benchmarking

Two Locust scenarios under `tests/` generate load:

- [`locustfile.py`](tests/locustfile.py): an `HttpUser` that repeatedly requests the hashtag search endpoint (`/search_coupons/`) on a running Django server; Locust records throughput and latency over HTTP.
- [`locust_postgres_performance.py`](tests/locust_postgres_performance.py): a scenario that opens a `psycopg2` connection per task and issues `SELECT * FROM coupon_coupon`, without Django. It covers PostgreSQL only, and Locust records no figures for it.

The seed scripts under `scripts/` create users and coupons, in numbers that differ between the two backends. This repository holds no measured results; [`docs/BENCHMARK.md`](docs/BENCHMARK.md) gives the protocol, what each seed script creates, and a results template.

## Tech Stack

| Category | Technologies |
| --- | --- |
| Language | Python 3 |
| Framework | Django 4.2.1 (PostgreSQL variant); Django 3.1.x via Djongo (MongoDB variant) |
| SQL database | PostgreSQL (via `psycopg2`) |
| NoSQL database | MongoDB Atlas (via Djongo) |
| Load testing | Locust |
| Diagrams | PlantUML |

## Project Structure

```text
coupon-management/
├── src/
│   ├── postgresql/lcss/               # Django project, PostgreSQL backend
│   │   ├── coupon/                    # App (models, views, forms, templates)
│   │   └── lcss/                      # Settings, URLs, WSGI/ASGI
│   └── mongodb/lcss/                  # Django project, MongoDB backend (Djongo)
│       ├── coupon/                    # App (identical logic)
│       └── lcss/                      # Settings (Djongo engine)
├── tests/
│   ├── locustfile.py                  # HTTP load test (hashtag search endpoint)
│   └── locust_postgres_performance.py # Direct PostgreSQL query load test
├── scripts/                           # Database seeding and cleanup utilities
├── assets/                            # PlantUML use-case diagram (source + PNG)
├── docs/
│   ├── social_preview.svg             # Repository header graphic (source)
│   ├── social_preview_light.png       # Header graphic, light theme
│   ├── social_preview_dark.png        # Header graphic, dark theme
│   ├── social_card.png                # Social sharing card
│   ├── render.sh                      # SVG-to-PNG rendering script
│   └── BENCHMARK.md                   # Benchmark protocol and results template
├── requirements.txt                   # Python dependencies, PostgreSQL variant and Locust
├── requirements-mongodb.txt           # Python dependencies, MongoDB/Djongo variant
├── .github/                           # CI workflows, funding
├── CONTRIBUTING.md
├── CITATION.cff
├── SECURITY.md
├── LICENSES/
│   └── MIT.txt                        # MIT License of the files written in 2026
├── NOTICE                             # Terms of each path, third-party code, edits
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.10 or 3.11 for the PostgreSQL variant and the load tests: Django 4.2.1 supports Python 3.8 to 3.11, and Locust 2.45.0 requires 3.10 or later
- Python 3.6 to 3.9 for the MongoDB variant, the versions that Django 3.1.12 supports
- PostgreSQL 12 or later for the PostgreSQL variant, as Django 4.2 requires
- MongoDB for the MongoDB variant. The settings and the scripts address an Atlas cluster with `mongodb+srv://`, for which PyMongo needs dnspython 1.16. Djongo 1.3.7 requires PyMongo 3.11.4 or older, whose documented server support ends at MongoDB 4.4

### Installation

```bash
git clone https://github.com/mtorun0x7cd/coupon-management.git
cd coupon-management
```

Each variant pins its own version of Django and needs a virtual environment of its own. For the PostgreSQL variant and Locust:

```bash
python3.11 -m venv venv/postgresql
source venv/postgresql/bin/activate
pip install -r requirements.txt
```

For the MongoDB variant:

```bash
python3.9 -m venv venv/mongodb
source venv/mongodb/bin/activate
pip install -r requirements-mongodb.txt
```

Both files pin versions with published vulnerabilities, critical ones among them; see [`SECURITY.md`](SECURITY.md). Install them only in an isolated environment.

### Configuration

Set database credentials in the appropriate `settings.py`:

- **PostgreSQL**: `src/postgresql/lcss/lcss/settings.py`
- **MongoDB**: `src/mongodb/lcss/lcss/settings.py`

Provide a `DJANGO_SECRET_KEY` environment variable, or replace the placeholder in `settings.py`. The committed credentials are placeholders, not live secrets. The seed scripts and the direct-query test hold their own connection values, which need the same change.

### Run (PostgreSQL variant)

The user and the database have to exist first, under the names that `settings.py` gives them; the first command asks for the password that goes into the same file:

```bash
sudo -u postgres createuser --pwprompt mtorun0x7cd
sudo -u postgres createdb --owner=mtorun0x7cd coupon
```

Then, in the environment of this variant:

```bash
cd src/postgresql/lcss
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

### Run (MongoDB variant)

The user in the address of the cluster has to exist first. Then, in the environment of this variant:

```bash
cd src/mongodb/lcss
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

### Database Seeding

Seed scripts under `scripts/` populate test data for benchmarking:

```bash
# PostgreSQL seeding
python scripts/postgres_create_users.py
python scripts/postgres_create_coupons_for_users.py

# MongoDB seeding
python scripts/mongo_create_users.py
python scripts/mongo_create_coupons.py
python scripts/mongo_create_coupons_for_users.py
```

### Load Testing

```bash
# HTTP-level load test against the running Django server
locust -f tests/locustfile.py --host=http://localhost:8000

# Direct PostgreSQL query load test (bypasses Django; Locust asks for a host all the same)
locust -f tests/locust_postgres_performance.py --host=http://localhost:8000
```

## Documentation

| Document | Description |
| :--- | :--- |
| [BENCHMARK.md](docs/BENCHMARK.md) | Protocol of the PostgreSQL-vs-MongoDB benchmark and results template |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Archive policy and the route for reporting a factual correction |

## References

[1] Django Software Foundation, "Django Documentation (v4.2)," 2023. [Online]. Available: <https://docs.djangoproject.com/en/4.2/>

[2] Locust Contributors, "Locust - A modern load testing framework." [Online]. Available: <https://locust.io/>

[3] The PostgreSQL Global Development Group, "PostgreSQL Documentation." [Online]. Available: <https://www.postgresql.org/docs/>

[4] MongoDB, Inc., "MongoDB Documentation." [Online]. Available: <https://www.mongodb.com/docs/>

[5] Doableware, "Djongo - MongoDB Django Connector." [Online]. Available: <https://www.djongomapper.com/>

## Citation

Citation metadata is provided in [`CITATION.cff`](CITATION.cff); GitHub renders a *Cite this repository* action from it.

## Security

This is an archived academic project and is not actively maintained. It runs with Django's development settings (`DEBUG = True`, an empty `ALLOWED_HOSTS`, and a placeholder `SECRET_KEY`), and the database credentials in both `settings.py` files are placeholders, not live secrets. It has not undergone a security review and must not be deployed on an untrusted network or against real data. See [`SECURITY.md`](SECURITY.md) for details.

## Licence

The sources under `src/`, the seed scripts under `scripts/`, the load tests under `tests/`, the diagram under `assets/` and the line `Django==4.2.1` in `requirements.txt` are the work of the student team. The copyright lies with those who wrote these files, and this repository gives no licence for any of them. The first public states of this repository and the release v1.0.0 carried the MIT License in the name of Mert Torun alone; it gave no right to the work of others, which only those who wrote it can license. The files written for this repository in 2026, this README among them, are under the [MIT License](LICENSES/MIT.txt). [`NOTICE`](NOTICE) lists them and maps each path to its terms.

## Contact

**Mert Torun, M.Sc.**: Verification of Safety-Critical Systems · Information Security

The [Contact](https://mtorun0x7cd.com/contact) page of my website says how to reach me.
