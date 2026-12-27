# Benchmark protocol

How the two variants of the application, PostgreSQL and MongoDB, would be
compared. This repository holds no measured results; the table below shows how
a controlled run would be recorded.

## Objective

The benchmark compares relational storage (PostgreSQL) with document storage
(MongoDB): the same application receives the same requests on both. The two
variants differ in two files: `lcss/settings.py`, which configures the database,
and the template `home.html`, in the left margin of one element. The database
engine is the variable under study; the pinned version of Django and the
required version of Python differ as well.

## Scenarios

1. **End-to-end HTTP**, [`tests/locustfile.py`](../tests/locustfile.py): an
   `HttpUser` issuing
   `GET /search_coupons/?csrfmiddlewaretoken=<csrf-token>&search_query=test`
   (wait 1–3 s). It exercises the full request path (routing, ORM/Djongo,
   template render) and runs against either variant. The CSRF parameter has no
   effect on a GET.
2. **Direct query**, [`tests/locust_postgres_performance.py`](../tests/locust_postgres_performance.py):
   a `psycopg2` connection and one `SELECT * FROM coupon_coupon` per task (wait
   1–2 s), without Django. It covers PostgreSQL only. The query does not pass
   through Locust's HTTP client, so Locust records no figures for it; the
   scenario puts load on the database. Its class derives from `HttpUser`, so
   Locust requires a `--host` all the same.

The home page does not suit a read benchmark: the `home` view saves every coupon
on each request.

## Metrics

For each endpoint Locust reports the number of requests and of failures, the
throughput (requests/s) and the response times (minimum, mean, maximum and
percentiles). The comparison would rest on throughput and p95 latency at a fixed
number of users.

## Seed data

| Script | Creates |
| --- | --- |
| `postgres_create_users.py` | 100 users |
| `postgres_create_coupons_for_users.py` | 1000 coupons, each for a user drawn at random |
| `mongo_create_users.py` | 99 users, with the ids 2 to 100 |
| `mongo_create_coupons.py` | up to 1000 coupons, all for the user with the id 1 |
| `mongo_create_coupons_for_users.py` | up to 5 coupons for each user |

The two MongoDB coupon scripts draw the ids of the coupons at random and stop at
the first duplicate. No seed script creates hashtags, so the search for `test`
finds none of the seeded coupons.

## Procedure

In a controlled run, each backend is seeded and its users and coupons are
counted. The HTTP scenario then runs against each variant without Locust's web
interface and writes its figures to CSV files:

```sh
mkdir -p results/
locust -f tests/locustfile.py --host http://<server> \
       -u <users> -r <spawn-rate> -t <duration> \
       --headless --csv results/<backend>_http
```

Each measurement is repeated. The first run only warms up, and the table takes
the median of the others.

The record of a run names:

- **Host:** CPU, memory, disk and operating system.
- **Versions:** Python, Django, the database drivers and the database servers,
  with any setting that is not the default.
- **Network:** the round-trip time to each database. Comparing a local
  PostgreSQL with a remote Atlas cluster is not like for like.
- **Data:** the users and coupons counted in each backend.
- **Server:** the web server in front of Django and the value of `DEBUG`, which
  is `True` in both `settings.py` files.
- **Load:** the number of users, the spawn rate and the duration.

## Results template

> Environment: `<host, versions, network>` · Data: `<users, coupons>` · Load: `<users, spawn rate, duration>` · Date: `<date>`

End-to-end HTTP, `/search_coupons/`:

| Backend | RPS (median) | p50 (ms) | p95 (ms) | p99 (ms) | failures (%) |
| --- | --- | --- | --- | --- | --- |
| PostgreSQL | | | | | |
| MongoDB (Djongo) | | | | | |
