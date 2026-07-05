---
name: flask-web-template
version: "1.1"
homepage: https://github.com/LeonHsu0524/flask-web-template
description: >
  Knowledge skill for the Flask Web-Server Template — a reusable, config-driven
  Flask backend. Use this to understand the template and turn it into your own
  product: scaffold & rebrand, choose the database, toggle registration fields,
  wire the self-service account API (/api/v1) and ECPay payments, add features
  the template's way (model + migration + blueprint route), and deploy
  (waitress + nginx / Docker). Trigger phrases: "understand/explain the flask
  web template", "start/scaffold a new Flask app or backend from the template",
  "customize the flask template", "add a feature the template way",
  "configure ECPay / the account API", "deploy the flask template".
metadata:
  platforms: ["claude-code", "cursor", "github-copilot", "gemini-cli", "codex-cli"]
  template_repo: "https://github.com/LeonHsu0524/flask-web-template"
  tracks: "main"
---

# Flask Web-Server Template — AI knowledge skill

This file is **self-contained**: read it and you know everything needed to
understand the template and turn it into a new project. The actual code lives at
`https://github.com/LeonHsu0524/flask-web-template` (this skill tracks `main`) —
`git clone` it when you need to read or edit real files, but you do **not** need
the repo open to understand it.

> The template ships only generic building blocks. It is **domain-agnostic**:
> per-record payloads are generic JSON, and behaviour is driven by settings, not
> code edits. Defaults are safe (sandbox/test) so it runs out of the box.

---

## 1. What the template is

A production-capable Flask backend built as an **application factory** + a single
**Blueprint** (`main`), with all configuration in `config.py` (env-driven). It ships
seven sections: account register, login/session+token, payment + ECPay, VIP,
account management (roles), per-person data sorting, and a protected external data
API. Plus a self-service account API under `/api/v1`.

### File map
```
app.py        # create_app() factory, init_runtime(), all routes on Blueprint "main"
config.py     # ALL settings (env-driven; Dev/Prod/Test classes). Edit here.
models.py     # SQLAlchemy models (two binds: default data DB + user_db)
ecpay_payment_sdk.py   # ECPay SDK (third-party; leave as-is)
templates/    # Jinja2 pages (login, register, admin_accounts, users, etc.)
static/       # assets; static/vendor/ holds the address-picker data
tests/        # pytest, phased by marker: smoke / health / api / integration
migrations/   # Flask-Migrate (Alembic), multi-db
.env.example  # copy to .env; every setting documented
requirements.txt, Dockerfile, docker-compose.yml, nginx.conf, Jenkinsfile
TUTORIAL.md   # per-feature-type recipes for extending the template
PROJECT_GUIDE.docx  # long-form function-by-function guide (English + zh-TW)
```

### Architecture in three ideas
- **Application factory** — `create_app(config_name)` builds the app with **no side
  effects** (no DB tables, no scheduler, no bound port), so it is importable/testable.
  `init_runtime(app)` does the side effects (apply migrations, seed admin, start the
  daily backup scheduler) and is only called when actually serving.
- **Blueprint `main`** — every route is registered on it; in templates use
  `url_for('main.<function>')`.
- **Config classes** — `DevelopmentConfig` / `ProductionConfig` / `TestingConfig`
  selected by the `APP_ENV` env var (`development` default). `get_config()` resolves it.

### Run it
```bash
python -m venv .venv && .venv/Scripts/activate      # (Linux/mac: source .venv/bin/activate)
pip install -r requirements.txt
python app.py                                       # dev server, http://localhost:5000
# production (waitress): APP_ENV=production python app.py
```
With no `.env` it runs on safe defaults (SQLite, ECPay sandbox, seeded admin
`admin` / `admin12345`). Open **routes** in the browser (e.g. `/login`), never the
raw `.html` files.

---

## 2. Configuration reference (`config.py`, all via env / `.env`)

Pick the profile with `APP_ENV` = `development` | `production` | `testing`.

**Core:** `SECRET_KEY`, `PORT` (5000), `TIMEZONE` (Asia/Taipei).
**Database:** `DATABASE_URL` (default `sqlite:///data.db`), `USER_DATABASE_URL`
(`sqlite:///user.db`) — accounts live in a separate bind. `DATABASE_FILE`,
`USER_DATABASE_FILE`, `BACKUP_DIR`, `RETENTION_DAYS` — the daily backup copies
both SQLite files.
**Session/proxy:** `SESSION_COOKIE_HTTPONLY/SAMESITE/SECURE`,
`PERMANENT_SESSION_LIFETIME`, `TRUST_PROXY` (on in production → ProxyFix honors
nginx `X-Forwarded-*`).
**ECPay:** `ECPAY_MERCHANT_ID`, `ECPAY_HASH_KEY`, `ECPAY_HASH_IV`,
`ECPAY_ACTION_URL`, `ECPAY_CHOOSE_PAYMENT`, `ECPAY_ENCRYPT_TYPE`,
`ECPAY_DEFAULT_ITEM`, `ECPAY_TRADE_DESC`, `PUBLIC_BASE_URL`, `VIP_PRICE`, `VIP_DAYS`.
**Email (optional SMTP):** `SMTP_HOST/PORT/USER/PASSWORD/FROM/USE_TLS` (if unset,
password-reset links are logged instead of emailed).
**External API protection:** `API_KEYS` (comma-separated `X-API-Key` values).
**Self-service API (`/api/v1`):** `API_READABLE_KINDS` (empty = all),
`API_WRITABLE_KINDS` (empty = any), `API_DEFAULT_KIND` (`message`),
`API_MAX_PAGE_SIZE` (200), `API_TOKEN_MAX_AGE` (604800 = 7d), `MIN_PASSWORD_LENGTH` (8).
**Security add-ons:** `RATELIMIT_ENABLED`, `RATELIMIT_DEFAULT/LOGIN/SAVE/RESET`,
`RATELIMIT_STORAGE_URI` (`memory://`; use `redis://…` for multi-worker),
`WTF_CSRF_ENABLED`, `RESET_TOKEN_MAX_AGE`.
**Registration fields (config-gated):** `REGISTER_COLLECT_EMAIL/PHONE/ADDRESS/BIRTHDAY`
and `REGISTER_EMAIL_REQUIRED/PHONE_REQUIRED/ADDRESS_REQUIRED/BIRTHDAY_REQUIRED`.
**Default admin (seeded on first run):** `DEFAULT_ADMIN_ENABLED/USERNAME/PASSWORD/ROLE`.

> `.env` loads automatically (python-dotenv). **Gotcha:** do not create `.env` with
> PowerShell `Out-File`/`>` — it prepends a UTF-8 BOM that corrupts the first line.
> Use a normal editor or `cp .env.example .env`.

---

## 3. Data model (`models.py`)

Two binds: accounts in `user_db`, application data in the default DB.

- **`SystemUser`** (`user_db`): `username` (unique), `name`, `password_hash`,
  `role` (`user` < `admin` < `superadmin`), `is_vip`, `vip_expires_at`, `email`,
  `phone`, `linked_userid`, `address` (JSON: `{country,state,city,district,zipcode,
  street}`), `birthday` (Date). `set_password`/`check_password` use Werkzeug scrypt.
- **`PaymentLog`** (`user_db`): append-only payment audit (`username`, `timestamp`,
  `status`, `details`).
- **`UserInfo`**: a *person* — composite PK `(userID, name)`; `phone`, `device`,
  `time`, and `meta` (JSON catch-all for extra per-person attributes).
- **`UserData`**: one record — `data` (generic JSON payload), `kind` (free string
  category label), `timestamp`, FK → `UserInfo`.

Generic JSON + the `kind` label are what keep the template domain-agnostic.

---

## 4. Routes (all on Blueprint `main`)

**Register:** `POST /api/register` (JSON; csrf-exempt, rate-limited),
`GET/POST /web_register` (form).
**Login/session/token:** `POST /login` (JSON → Bearer token), `GET /login` +
`POST /web_login` (form session), `GET /logout`.
**Password:** `GET/POST /forgot_password`, `GET/POST /reset_password/<token>`,
`GET/POST /change_password` (login required).
**Profile:** `POST /api/update_profile` (Bearer token; updates only the token
holder's own name/email/phone — `linked_userid` stays admin-only).
**Payment/ECPay:** `GET /pay_vip`, `POST /payment/notify` (server callback,
activates VIP), `POST /payment/result`.
**VIP admin:** `POST /admin/set_vip`, `POST /admin/reset_vip`.
**Account management (admin):** `GET /admin/accounts`, `POST /admin/create_account`,
`POST /admin/edit_account`, `POST /admin/update_binding`, `POST /admin/delete_account`.
**Per-person data:** `GET /` (→ /users), `GET /users` (paginated, role-filtered),
`GET /user_data/<user_id>/<name>` and `POST /delete_user/<user_id>/<name>`
(owner or admin only, via `can_access_person()`), `GET /personal`.
**Trusted ingestion API:** `POST /save`, `GET /log` (API key or Bearer; can write
any identity — for back-ends you control).
**Self-service account API:** `POST /api/v1/auth/register`, `POST /api/v1/auth/login`,
`GET /api/v1/me`, `GET /api/v1/me/data`, `POST /api/v1/me/data` (see §6).

### The four auth guards (decorators in `app.py`)
- `login_required` — browser session cookie (redirects to login).
- `admin_required` — session + role is admin/superadmin (sets `g.current_user`).
- `api_key_required` — `X-API-Key` (in `API_KEYS`) **or** `Authorization: Bearer`;
  for trusted machine callers on `/save` & `/log`.
- `bearer_user_required` — a Bearer token tied to ONE account (verifies a
  password-stamp, so changing the password revokes old tokens); sets `g.api_user`.
  Used by `/api/v1/me*` and `/api/update_profile`. A shared API key is **not**
  accepted here.

---

## 5. The seven sections (what they do)

1. **Register** — creates a plain `user`; optional email/phone/address/birthday are
   config-gated (see §7). Public registration never accepts `role`/`linked_userid`.
2. **Login + token** — web form sets a session cookie; the JSON `/login` returns a
   signed Bearer token (itsdangerous, salted) for app/API use.
3. **Payment + ECPay** — `pay_vip` builds a signed order via `create_ecpay_order()`
   and auto-submits to ECPay; `payment/notify` verifies CheckMacValue and activates VIP.
4. **VIP** — `is_vip` + `vip_expires_at` on the account; auto-expires lazily on view;
   admin set/reset endpoints.
5. **Account management** — role-gated CRUD; only a superadmin may touch admin/super
   accounts; you cannot delete yourself.
6. **Per-person data sorting** — `/users` lists people (role-filtered, paginated);
   `/user_data/<id>/<name>` shows one person's records as generic JSON. The detail
   and delete pages enforce the same rule as the listing: admins reach anyone, a
   plain user only their own person.
7. **Protected external API** — `/save` (upsert person + append generic record) and
   `/log`, behind `api_key_required`.

---

## 6. Self-service account API (`/api/v1`) — for an outside app

An app can **register, log in, and read/write ONLY its own data**, token-scoped.

```bash
# register
curl -X POST $BASE/api/v1/auth/register -H "Content-Type: application/json" \
  -d '{"username":"alice","password":"a-strong-password"}'
# login -> {"token": "..."}
TOKEN=$(curl -s -X POST $BASE/api/v1/auth/login -H "Content-Type: application/json" \
  -d '{"username":"alice","password":"a-strong-password"}' | jq -r .token)
# write my data (generic JSON; optional "kind")
curl -X POST $BASE/api/v1/me/data -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" -d '{"kind":"message","data":{"x":1}}'
# read my data (paginated, with payloads)
curl $BASE/api/v1/me/data -H "Authorization: Bearer $TOKEN"
# my profile
curl $BASE/api/v1/me -H "Authorization: Bearer $TOKEN"
```

Key behaviours (all enforced server-side):
- **Isolation:** data is keyed on the account's unique `username` from the verified
  token — never request-body values. An account can never reach another's data.
- **Token revocation:** tokens embed a password-stamp; changing the password
  invalidates them. They also expire after `API_TOKEN_MAX_AGE` (7d default).
- **Readable/writable kinds:** records carry a generic `kind`. `API_READABLE_KINDS`
  (empty = all) whitelists what GET returns; `?kind=` narrows within it (cannot
  bypass). `API_DEFAULT_KIND` tags writes; `API_WRITABLE_KINDS` can cap writes.
- **Pagination:** `?page`, `?per_page` (capped at `API_MAX_PAGE_SIZE`).
- **Serve over HTTPS** so tokens/passwords never travel in clear text.

---

## 7. Turn it into your own project (scaffold & customize)

1. **Clone & rename** — `git clone https://github.com/LeonHsu0524/flask-web-template
   <your-app>`; start a fresh git history if desired (`rm -rf .git && git init`);
   update README and the `LICENSE` copyright.
2. **Pick the database** — set `DATABASE_URL` in `.env`. SQLite (default),
   `postgresql+psycopg2://user:pass@host:5432/db` (add `psycopg2-binary`), or
   `mysql+pymysql://user:pass@host:3306/db` (add `PyMySQL`). Uncomment the driver in
   `requirements.txt`.
3. **Choose registration fields** — toggle the eight `REGISTER_*` flags (COLLECT shows
   the field; REQUIRED makes it mandatory) for email/phone/address/birthday. The
   address picker uses vendored data in `static/vendor/` (country-state-city +
   Taiwan twzipcode); refresh it with `static/vendor/gen_vendor.js`.
4. **Set secrets in `.env`** — a strong `SECRET_KEY`, your own `API_KEYS`, and change
   `DEFAULT_ADMIN_PASSWORD` (or set `DEFAULT_ADMIN_ENABLED=false` after making your own
   admin via `python create_superadmin.py <user> <pass>`).
5. **Run & test** — `python app.py`; `pytest -m "smoke or api or integration"`.

### Customization map
| Want to… | Change |
|---|---|
| Switch database engine | `DATABASE_URL` (+ driver in requirements.txt) |
| Make email/phone/address/birthday required or hidden | the `REGISTER_*` flags |
| Control what the account API may read/write | `API_READABLE_KINDS` / `API_WRITABLE_KINDS` |
| Change VIP price / duration | `VIP_PRICE` / `VIP_DAYS` |
| Issue external client keys | `API_KEYS` (one per client) |
| Go live on ECPay | §8 |
| Change a setting | edit `config.py` / `.env`, **not** the route code |

---

## 8. Configure integrations

### ECPay (payment)
Defaults are ECPay's official **sandbox** merchant (`2000132` + matching HashKey/IV)
on the staging action URL — works out of the box. To go live, set in `.env`:
```
ECPAY_MERCHANT_ID=<official>  ECPAY_HASH_KEY=<official>  ECPAY_HASH_IV=<official>
ECPAY_ACTION_URL=https://payment.ecpay.com.tw/Cashier/AioCheckOut/V5
PUBLIC_BASE_URL=https://your-domain     # ECPay must reach /payment/notify & /payment/result
```
**Rule:** the MerchantID/HashKey/HashIV and the action URL must belong to the **same
environment**. Mixing them (e.g. a production merchant against the staging URL) fails
with `10200074 找不到加密金鑰` (encryption key not found). Fix = align them.

### Deploy
- **waitress + nginx (default):** `APP_ENV=production python app.py` (serves via
  waitress); put nginx in front for HTTPS (`nginx.conf` redirects 80→443, sets
  `X-Forwarded-Proto`, proxies to `127.0.0.1:5000`). `TRUST_PROXY` is on in production.
- **Docker (optional):** `docker compose up -d --build` (loads `.env`, persists
  `instance/` + `backups/`).
- After deploying, run `flask db upgrade` (needs `FLASK_APP=app.py`).

---

## 9. Add a feature the template's way

(The template repo's `TUTORIAL.md` has fuller per-feature-type recipes.)

- **New stored field, no schema change:** put it in the generic JSON (`UserData.data`
  or `UserInfo.meta`). The `/save` API already routes unknown `userInfo` keys to `meta`.
- **Promote to a real column:** add one `Mapped[...]` line to the model, then
  `flask db migrate -m "add X"` and `flask db upgrade` (multi-db Alembic; existing rows
  get NULL; no rebuild). `FLASK_APP=app.py` required.
- **New route:** add a function under the right section in `app.py`, decorate with
  `@bp.route(...)` + the right guard (`login_required` / `admin_required` /
  `api_key_required` / `bearer_user_required`), and reference it in templates with
  `url_for('main.<function>')`.
- **New external read/write scoped to the account:** follow the `/api/v1/me/*`
  pattern (use `bearer_user_required` + `me_identity(user)`; never trust identity from
  the request body).
- **Test it:** add to `tests/` with the right marker (`smoke`/`api`/`integration`).

---

## 10. Guardrails (do / don't)
- **Never commit** `.env` or `*.pem`/keys; they are git-ignored for a reason. Rotate
  any key that was ever committed.
- **Before production:** set a real `SECRET_KEY`, change the default admin password,
  set real `API_KEYS`, and serve over **HTTPS**.
- **Don't** put identity/authorization values from the request body into data scoping
  — use the token-derived identity (`me_identity`).
- **Don't** hardcode behaviour that belongs in `config.py` — keep it a setting so the
  template stays reusable.
- **Tenant rule:** public registration must never accept `role` or `linked_userid`.
