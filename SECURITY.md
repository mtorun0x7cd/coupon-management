# Security policy

## Scope

This repository is an archived academic project (TH Köln, Large and Cloud-based Software Systems, Summer 2023), retained for reference and portfolio purposes. It is **not under active development**, and no version receives functional or security updates. The application runs with Django's development configuration and was written as a student exercise for comparative database benchmarking, not as a hardened deployment; it must not be deployed on an untrusted network or operated against real data.

## What to report privately

- A secret, a credential or personal data committed to this repository by mistake, in a file or in the history.
- A weakness in the workflows under `.github/` or in the hook under `.githooks/` that could let someone change what this repository runs or publishes.

## How to report

Write to [info@mtorun0x7cd.com](mailto:info@mtorun0x7cd.com), naming the file, the problem and how to see it. The repository is archived and read-only, so a report goes by e-mail.

## Known limitations

The application is coursework and runs with Django's development settings. The weaknesses below are known and will not be fixed:

- **Development settings.** Both `settings.py` files ship with `DEBUG = True`, an empty `ALLOWED_HOSTS`, and a placeholder `SECRET_KEY` (`<your-secret-key>`). `DEBUG = True` exposes stack traces and configuration to any client on error, and `SECRET_KEY` falls back to the committed placeholder when `DJANGO_SECRET_KEY` is unset. None of these is suitable outside local development.
- **Unauthenticated views.** The site root (`home`) and the hashtag listing and search views (`coupon_by_hashtag`, `search_coupons`) are reachable without a session, as are `signup` and `loginUser`; every other view is gated with Django's `@login_required`. `home` is additionally a write path: it re-saves every `Coupon` row on each request, so an unauthenticated client amplifies a page view into a full-table write.
- **Unprotected deletion.** `delete` removes any coupon on a plain GET request from any signed-in user, without checking who created it.
- **Script in a coupon code.** `home.html` and `coupon_by_hashtag.html` write the code of a coupon into an `onclick` attribute without escaping it for JavaScript, so a crafted code can run script when somebody copies it.
- **Broken password-change view.** `changepassword` constructs `PasswordChangeForm(request.user.request.POST)`; `User` has no `request` attribute, so both the GET and the POST branch raise `AttributeError` before anything is rendered. The screen is linked from the profile page and cannot work in this code.
- **Unhandled search input.** `search_coupons` reads `search_query` outside the branch that binds it, so a query longer than the form's 100-character limit raises `UnboundLocalError` and returns HTTP 500 to an unauthenticated client.
- **Third-party front-end assets.** The templates load jQuery 2.1.3 from `ajax.googleapis.com`, Materialize CSS from `cdnjs.cloudflare.com`, and Material Icons from `fonts.googleapis.com` at render time, none of them with a subresource-integrity attribute. Every page load therefore executes third-party script and reaches third-party hosts, and the UI is not reproducible offline.
- **Outdated dependencies.** The versions pinned in `requirements.txt` and `requirements-mongodb.txt` have published vulnerabilities, critical ones among them; the [GitHub Advisory Database](https://github.com/advisories) lists them. Install these versions only in an isolated environment.
- **No transport security or rate limiting.** The project provides no TLS, throttling, or abuse protection; these are left to a deployment environment that is absent here.
- **Benchmark seed data.** The seed scripts under `scripts/` create test accounts for load testing only and must never be run against a real database. `postgres_create_users.py` creates the accounts `user1` to `user100`, all with the same password hash, which stands in the script; `mongo_create_users.py` draws the user names at random and stores 64 random characters in place of a hash. None of these is a live secret.

The application does inherit Django's built-in protections (the ORM parameterises queries, CSRF middleware is enabled, and passwords are stored with Django's PBKDF2 hasher), but these do not substitute for the hardening a production deployment requires.

The database credentials are placeholders (`<db-password>` and `mongodb+srv://<username>:<password>@<cluster-host>/`), not live secrets. A placeholder that has the form of a credential is documented as one in [`.gitleaks.toml`](.gitleaks.toml).

## What to expect

I will confirm receipt as soon as I have read your report. A fix is not guaranteed, because the project is archived.
