# SugarCare — Developer Handover

> Repository reviewed: `sulaimansoft5/SugerCare` (default branch: `main`). This handover describes the checked-in backend, not planned functionality. The repository README identifies this as a backend-only service; no React frontend is present.

## 1. Project Overview & Tech Stack

SugarCare is an Arabic-first, patient-scoped REST API for recording and reviewing blood-glucose measurements. The backend stores measurements and health-profile data, provides descriptive summaries, and generates protected CSV exports. It explicitly does not provide diagnosis, treatment advice, insulin dosing, or clinical classifications.

| Layer | Technology / version verified in repository |
|---|---|
| Runtime | Python 3.13 (Docker base image and CI setup) |
| API | Django 5.2.19; Django REST Framework 3.18.3 |
| Authentication | djangorestframework-simplejwt 5.5.1; token blacklist app enabled |
| Database | PostgreSQL 17; psycopg 3.3.9 and psycopg-binary 3.3.9 |
| Cache / throttling | Redis 8; redis Python client 8.2.0 |
| API schema | drf-spectacular 0.30.0 |
| Other runtime packages | asgiref 3.13.0, gunicorn 27.0.1, python-dotenv 1.2.4, sqlparse 0.6.1, tzdata 2026.6 |
| Dev dependency | coverage 7.18.0 (`requirements-dev.txt`) |
| Containers | Docker; Compose files are `compose.json` and `compose.prod.json` |

There is no `package.json`, React source tree, Celery dependency, or Celery configuration in this repository.

## 2. Repository Structure

Key paths only (not an exhaustive file listing):

```text
.
├── .github/workflows/ci.yml       # CI: PostgreSQL, Redis, checks, schema drift, tests, image build
├── accounts/                      # Custom patient user, OTP, JWT/account endpoints, throttling
│   └── management/commands/
│       └── cleanup_accounts.py
├── analytics/                     # Period analytics and context comparisons
├── config/
│   ├── settings.py                # Main settings, DRF, JWT, Redis, database, email
│   ├── production.py              # Production security settings
│   ├── urls.py                    # Root API routing and DEBUG-only schema/Swagger
│   └── wsgi.py
├── dashboard/                     # Dashboard summary payload
├── docs/
│   ├── endpoints.md               # Endpoint reference
│   ├── schema.yaml                # OpenAPI YAML
│   └── schema.json                # OpenAPI JSON
├── exports/                       # CSV export model, generation, download, cleanup
│   └── management/commands/
│       └── cleanup_exports.py
├── glucose/                       # Measurement CRUD, unit preferences, conversion, time parsing
├── profile/                       # Patient health profile
├── scripts/                       # PowerShell development/production/test/documentation helpers
├── tests/                         # Cross-app integration and configuration/schema tests
├── .env.example                   # Environment template (contains placeholders only)
├── Dockerfile                     # Python 3.13 non-root Gunicorn image
├── compose.json                   # Local PostgreSQL + Redis + Django stack
├── compose.prod.json              # Production-style stack + cleanup service + tunnel
├── common.py                      # Shared timezone and strict decimal helpers
├── manage.py
├── requirements.txt
└── requirements-dev.txt
```

## 3. Local Setup & Run Commands

### Option A — Docker Compose (recommended)

Run from the repository root:

1. Create the local environment file and replace the placeholders with local credentials:
   ```powershell
   Copy-Item .env.example .env
   ```
2. Build and start PostgreSQL, Redis, and Django:
   ```bash
   docker compose -f compose.json up -d --build
   ```
3. The `web` container waits for healthy database/cache services, runs `python manage.py migrate`, then starts Django's development server on `127.0.0.1:8000`.
4. With `DJANGO_DEBUG=true`, open:
   - Swagger UI: http://127.0.0.1:8000/swagger/
   - OpenAPI: http://127.0.0.1:8000/api/schema/

Useful commands:
```bash
docker compose -f compose.json logs -f web
docker compose -f compose.json exec web python manage.py check
docker compose -f compose.json exec web python manage.py migrate
docker compose -f compose.json down
```

### Option B — Local Python virtual environment

The checked-in requirements target Python 3.13. PostgreSQL and Redis must already be running and reachable. Configure `.env` in the same directory as `manage.py`.

PowerShell:
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

For development/coverage tooling, install `requirements-dev.txt` as well. On macOS/Linux, activate with `source .venv/bin/activate`.

### Redis, Celery, migrations and maintenance

- Redis is required: Django's configured cache backend is `django.core.cache.backends.redis.RedisCache`; throttling and short-lived reset state use the cache.
- Celery is not configured or installed. Do not start a Celery worker or beat process.
- Migrations: `python manage.py migrate`; inspect changes with `python manage.py makemigrations --check --dry-run`.
- Maintenance commands:
  ```bash
  python manage.py cleanup_accounts
  python manage.py cleanup_exports
  ```
- Production Compose starts a separate `cleanup` service that runs both cleanup commands every 900 seconds (15 minutes). It is a shell loop, not Celery.

### Production-style Compose

```bash
docker compose -f compose.prod.json up -d --build
docker compose -f compose.prod.json logs -f web
```

The production web command runs `check --deploy`, applies migrations, then launches Gunicorn using `config.production`. Review the deployment section below before exposing it publicly.

## 4. Environment Variables

The table reflects variables read by Django settings, the Dockerfile, or Compose configuration. Defaults are code/config defaults, not recommended production values.

| Variable | Required? | Default / fallback | Purpose |
|---|---:|---|---|
| `ACCOUNT_SIGNING_KEY` | Yes | None; direct environment lookup | Django secret key and HMAC key for OTP digests / hashed IP throttle identifiers. Production requires at least 32 characters. |
| `DB_NAME` | Yes | None | PostgreSQL database name. |
| `DB_USER` | Yes | None | PostgreSQL username. |
| `DB_PASSWORD` | Yes | None | PostgreSQL password. |
| `DB_HOST` | Yes | None | PostgreSQL host. Compose sets `db`. |
| `DB_PORT` | Yes | None | PostgreSQL port. Compose sets `5432`. |
| `DB_SSLMODE` | No | Empty | Optional PostgreSQL SSL mode; applied only when non-empty. |
| `REDIS_URL` | Yes | None | Redis URL for Django cache; empty value raises configuration error. Compose sets database 1. |
| `DJANGO_DEBUG` | No | `false` | Enables debug mode and DEBUG-only schema/Swagger routes. |
| `DJANGO_ALLOWED_HOSTS` | No (required for production) | `localhost,127.0.0.1,[::1]` | Comma-separated Django allowed hosts; production rejects missing values and wildcard host. |
| `CORS_ALLOWED_ORIGINS` | No | Empty | Comma-separated exact browser origins allowed by custom CORS middleware. |
| `TRUSTED_PROXY_COUNT` | No | `0` | Passed to DRF as `NUM_PROXIES` for client-IP resolution/throttling. |
| `DJANGO_SECURE_PROXY_SSL_HEADER` | No | Empty | Optional comma-separated header/value pair used to recognize HTTPS behind a trusted proxy. |
| `EMAIL_HOST` | No | `localhost` | SMTP host for OTP delivery. |
| `EMAIL_PORT` | No | `25` | SMTP port. |
| `EMAIL_USE_TLS` | No | `false` | Enable SMTP STARTTLS. |
| `EMAIL_USE_SSL` | No | `false` | Enable implicit SMTP SSL; mutually exclusive with TLS. |
| `EMAIL_HOST_USER` | No | Empty | SMTP username. |
| `EMAIL_HOST_PASSWORD` | No | Empty | SMTP password. |
| `DEFAULT_FROM_EMAIL` | No | `sugarcare@localhost` | OTP email sender. |
| `EXPORT_TEMP_DIR` | No | System temp directory + `sugarcare_exports` | Directory for temporary CSV files; production Compose sets `/app/exports_tmp`. |
| `GUNICORN_WORKERS` | No | `2` | Gunicorn worker count in Docker startup. |
| `GUNICORN_THREADS` | No | `4` | Gunicorn threads per worker. |
| `GUNICORN_TIMEOUT` | No | `60` | Gunicorn worker timeout in seconds. |

`.env.example` also contains a commented `CLOUDFLARE_TUNNEL_TOKEN` note, but the checked-in Compose tunnel command uses a Quick Tunnel and does not consume that variable. Do not treat it as an active setting without changing the deployment configuration.

## 5. Architecture & Key Apps/Modules

- **accounts** — Custom email-based `User` model; inactive pending registration; `VerificationCode` OTP records; password complexity validator; login lockout fields; account/email/password/deletion views; JWT issuance/revocation; Arabic API exception formatting; CORS/error middleware; hashed-IP/user/scoped throttles.
  - OTPs are six digits, stored as HMAC digests, expire after 10 minutes, allow at most five failed attempts, and have a 60-second issuance cooldown plus five issuances per user per rolling hour.
  - Registration, password recovery, email change and deletion use email OTPs. Password recovery creates a short-lived cache-backed reset token.
  - SimpleJWT access lifetime is 5 minutes; refresh lifetime is 7 days; refresh rotation and blacklist are enabled. Password changes/recovery and account changes revoke outstanding refresh tokens; `CHECK_REVOKE_TOKEN` is enabled.
  - Five failed login attempts trigger a 15-minute lockout (implemented in the authentication serializer/flow).
- **profile** — `PatientHealthProfile` is one-to-one with the account. Fields include diabetes type, diagnosis date, DOB, sex, height, weight and health notes. Profile views scope all reads/writes to the authenticated patient.
- **glucose** — `BloodGlucoseMeasurement` stores the entered decimal value/unit, context and UTC event timestamp. `GlucosePreference` stores the optional preferred display unit. Services implement conversion, final display rounding, patient-local date filtering, and DST-aware timestamp validation.
  - Conversion factor: `1 mmol/L = 18.0182 mg/dL`; conversion/means avoid intermediate rounding and round only final display/export values (Half Up).
- **dashboard** — Builds the latest-reading summary, five newest readings, arithmetic mean and chronological trend. It is descriptive and avoids clinical status labels.
- **analytics** — Builds a time-series response, period mean and per-context comparisons for a validated date range (up to six calendar months).
- **exports** — Generates patient-owned, temporary CSV exports; downloads re-check ownership and expiry. CSV cells are sanitized against spreadsheet formula injection. Download links expire after 15 minutes; temporary files have a 24-hour maximum age.
- **common.py** — Shared IANA timezone lookup/local-date helper and strict decimal serializer field.
- **config** — Django/DRF/JWT/database/cache/email/logging configuration, production HTTPS hardening, and URL composition.

### Timezones and unit conversion

Django stores aware datetimes in UTC (`USE_TZ=True`, `TIME_ZONE="UTC"`). Each account may store an IANA timezone. Date filters are interpreted in the patient's timezone and translated to UTC bounds. Measurement input validation handles nonexistent DST wall times and ambiguous fall-back times using explicit offset/fold information. Glucose values retain their original entered unit/value; preferred unit affects representation, not stored records.

### CSV export

Only glucose measurements are exported. The CSV includes local timestamp, UTC offset, canonical UTC timestamp, timezone, original value/unit, preferred value/unit and context. Export files are temporary and protected by authenticated ownership and expiry checks.

## 6. API Endpoints

All paths are relative to the API root. Protected endpoints require `Authorization: Bearer <access>`. Public auth flows are explicitly unauthenticated; refresh/reset flows require their corresponding token as noted. Patient data endpoints are owner-scoped.

| Method | Path | Auth | Purpose |
|---|---|---|---|
| POST | `/api/auth/register` | Public | Create pending account and issue registration OTP. |
| POST | `/api/auth/resend-code` | Public | Re-issue registration OTP (generic response). |
| POST | `/api/auth/verify-email` | Public + OTP | Verify email and activate account. |
| POST | `/api/auth/login` | Public | Validate credentials and issue JWT pair. |
| POST | `/api/auth/refresh` | Refresh token | Rotate refresh token and blacklist previous token. |
| POST | `/api/auth/logout` | Refresh token | Blacklist submitted refresh token. |
| POST | `/api/auth/password/forgot` | Public | Request password-recovery OTP. |
| POST | `/api/auth/password/verify-otp` | Public + OTP | Verify OTP and issue reset token. |
| POST | `/api/auth/password/reset` | Reset token | Set new password and revoke prior tokens. |
| GET | `/api/account` | Bearer | Read account email and timezone. |
| PATCH | `/api/account/preferences` | Bearer | Update or clear account timezone. |
| POST | `/api/account/email/change` | Bearer | Request OTP for a new email address. |
| POST | `/api/account/email/verify` | Bearer + OTP | Confirm new email and revoke outstanding refresh tokens. |
| POST | `/api/account/password/change` | Bearer | Change password and revoke tokens. |
| POST | `/api/account/deletion/request` | Bearer | Confirm deletion intent and request OTP. |
| POST | `/api/account/deletion/verify` | Bearer + OTP | Immediately delete account and related data. |
| GET | `/api/profile` | Bearer | Retrieve patient health profile. |
| POST | `/api/profile` | Bearer | Create patient health profile. |
| PATCH | `/api/profile` | Bearer | Partially update patient health profile. |
| GET | `/api/glucose/preferences` | Bearer | Read preferred glucose display unit. |
| PATCH | `/api/glucose/preferences` | Bearer | Set/update preferred glucose display unit. |
| GET | `/api/glucose` | Bearer | Paginated glucose history with date/context filters. |
| POST | `/api/glucose` | Bearer | Create glucose measurement; duplicate confirmation supported. |
| GET | `/api/glucose/{id}` | Bearer | Retrieve one patient-owned measurement. |
| PATCH | `/api/glucose/{id}` | Bearer | Update one patient-owned measurement. |
| DELETE | `/api/glucose/{id}` | Bearer | Delete one patient-owned measurement. |
| GET | `/api/dashboard` | Bearer | Retrieve dashboard summary. |
| GET | `/api/analytics` | Bearer | Retrieve period series, mean and context comparisons. |
| POST | `/api/exports/glucose-csv` | Bearer | Generate a temporary CSV export. |
| GET | `/api/exports/{export_id}/download` | Bearer | Download an unexpired export owned by the patient. |

When `DJANGO_DEBUG=true`, the following documentation routes are also registered:
- `GET /api/schema/` — OpenAPI schema.
- `GET /swagger/` — Swagger UI.

## 7. Testing & Verification

### Run tests

Full suite against PostgreSQL/Redis through Docker:
```bash
docker compose -f compose.json run --rm web python manage.py test
```

Individual app suites:
```bash
docker compose -f compose.json run --rm web python manage.py test accounts
docker compose -f compose.json run --rm web python manage.py test profile
docker compose -f compose.json run --rm web python manage.py test glucose
docker compose -f compose.json run --rm web python manage.py test dashboard
docker compose -f compose.json run --rm web python manage.py test analytics
docker compose -f compose.json run --rm web python manage.py test exports
docker compose -f compose.json run --rm web python manage.py test tests
```

Django checks:
```bash
python manage.py check
DJANGO_SETTINGS_MODULE=config.production python manage.py check --deploy
```

CI additionally installs `requirements-dev.txt`, runs `coverage run manage.py test --verbosity=2`, reports coverage, validates generated OpenAPI YAML/JSON with `--fail-on-warn --validate`, diffs generated schemas against `docs/schema.*`, validates both Compose files, and builds the production Docker image.

### What is covered

Checked-in app test modules cover account registration/OTP/preferences/auth flows, patient profile access and lifecycle, glucose preferences/CRUD/filtering/conversion/time handling, dashboard summaries, analytics, exports, plus top-level schema/configuration/proxy/production checks. CI is configured to run the full suite on PostgreSQL 17 and Redis 8.

**Execution status:** this repository inspection did not execute the test suite or CI. Therefore no pass count, failure count, or skipped-test count is asserted here. Run the commands above before merging or deploying.

## 8. Current Status, Known Issues & Next Steps

### Implemented in the checked-in backend

- Email-based patient registration and OTP activation; JWT login/refresh/logout; password recovery/change; email change; account deletion flow.
- Patient-owned profile and glucose measurement endpoints.
- Glucose display-unit preference, conversion, local-time filtering and dashboard/analytics summaries.
- Protected temporary CSV generation/download and cleanup.
- Redis-backed cache/throttling configuration, Arabic API errors, OpenAPI documentation, Docker dev/prod configurations and CI workflow.

### Known gaps / SRS differences

- **No frontend in this repository.** No React app, package manifest, frontend build/test commands, or SPA assets are present. A separately maintained client must be integrated/configured independently; CORS is currently an allowlist setting.
- **Account deletion differs from the approved SRS lifecycle:** the current OTP verification endpoint permanently deletes the account and related data immediately. The SRS decision describes immediate deactivation, a 30-day cancellation grace period, then permanent deletion. No grace-period state/recovery workflow is implemented here.
- **Health profile requiredness differs from the approved SRS:** current model/serializer behavior permits DOB, sex, height and weight to be omitted/blank; only diabetes type and diagnosis date are required at profile creation. The approved SRS calls for those profile fields to be required (health notes optional). Reconcile before claiming SRS compliance.
- **Daily reminders and in-app notifications are not represented by an app/model/endpoint in the repository.** No email reminder scheduler, notification read/unread state, Celery, or beat configuration was found. SMTP is used for OTP email delivery.
- **No scheduled task framework is installed.** Production cleanup is a long-running Compose shell loop; deployments outside Compose need an external scheduler for both management commands.
- **Email delivery requires real SMTP configuration.** The settings fallback is localhost:25; a production SMTP provider and credentials must be configured and verified.
- **Cloudflare tunnel configuration uses a floating `latest` image and Quick Tunnel command.** The commented tunnel-token variable in `.env.example` is not wired into the checked-in Compose command. Pin the image and configure a named tunnel explicitly for production domains.
- **Schema/docs drift is guarded in CI, but must be rechecked after API/model changes.** Regenerate schema files using the repository's documented script or the `manage.py spectacular` commands in CI, then commit the updated docs.
- **No test result is certified by this handover.** CI is configured, but the test suite was not executed during this documentation pass.

### Immediate next steps for the next developer

1. Run the complete PostgreSQL/Redis test suite and deployment checks; record actual pass/fail/skip counts.
2. Resolve the SRS mismatches for account deletion and required profile fields; add migrations/tests where needed.
3. Decide whether reminders/notifications are in scope for this backend release. If yes, design and implement a scheduler/worker explicitly rather than assuming Celery exists.
4. Confirm SMTP delivery, production host/CORS/proxy settings, persistent backups, and export-temp storage/permissions.
5. Review production tunnel/image pinning and ensure HTTPS termination and trusted proxy settings match the actual hosting topology.
6. If a React client is developed separately, document its repository, supported Node/package-manager versions, environment variables, API base URL, and build/test commands in that frontend's own handover.

---
Last reviewed against the checked-in `main` source and configuration. Re-review this file whenever routes, settings, dependencies, Compose services, or SRS decisions change.
