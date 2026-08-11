# Microblog

A small Twitter-style social blogging app built with Flask, following Miguel Grinberg's
[Flask Mega-Tutorial](https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-i-hello-world).

This is a working copy that follows the tutorial up through **Part VII (Error Handling)**, with
**Part VIII (Followers)** in progress — the `followers` table exists in the schema, but the
follow/unfollow logic is not wired up yet. See [Current state](#current-state).

## Features

- **Accounts** — registration, login/logout, and "remember me" sessions via Flask-Login
- **Password security** — hashes only, never plaintext (`werkzeug.security`)
- **Profile pages** — Gravatar avatar, "about me" bio, and a *last seen* timestamp refreshed on every request
- **Profile editing** — with a validator that lets you keep your own username while rejecting anyone else's
- **Form validation** — CSRF protection and server-side checks on every form (Flask-WTF)
- **Error handling** — custom 404 and 500 pages; the 500 handler rolls back the DB session so a failed
  transaction can't poison later requests
- **Migrations** — schema changes are versioned with Alembic, so the database evolves without being rebuilt

## Stack

| Layer | Choice |
|---|---|
| Web framework | Flask 3.1 |
| ORM | SQLAlchemy 2.0 (`Mapped` / `mapped_column` style) via Flask-SQLAlchemy |
| Migrations | Flask-Migrate (Alembic) |
| Auth | Flask-Login |
| Forms | Flask-WTF + WTForms + email-validator |
| Database | SQLite (`app.db`) |
| Templates | Jinja2, unstyled HTML |
| Python | 3.13 |

## Quick start

```bash
python3 -m venv venv
source venv/bin/activate

pip install flask flask-sqlalchemy flask-migrate flask-login flask-wtf \
            email-validator python-dotenv

flask db upgrade    # create app.db and bring it to the latest schema
flask run           # http://127.0.0.1:5000
```

Then open http://127.0.0.1:5000, register an account, and log in.

> **Note:** this project has no `requirements.txt` yet — the `pip install` line above is the
> current dependency list. Run `pip freeze > requirements.txt` once you want it pinned.

`FLASK_APP=microblog.py` is already set in [.flaskenv](.flaskenv), which python-dotenv loads
automatically, so `flask` commands work with no extra setup.

To enable the interactive debugger and auto-reload while developing:

```bash
export FLASK_DEBUG=1
flask run
```

Leave debug mode **off** for anything reachable outside your machine — the debugger allows arbitrary
code execution from the browser.

## Configuration

Settings live in [config.py](config.py) and are read from the environment, with fallbacks for local development:

| Variable | Default | Purpose |
|---|---|---|
| `SECRET_KEY` | `'you-will-never-guess'` | Signs session cookies and CSRF tokens. **Set a real random value before deploying.** |
| `DATABASE_URL` | `sqlite:///app.db` | SQLAlchemy connection string |

## Routes

| Route | Methods | Auth | Purpose |
|---|---|---|---|
| `/`, `/index` | GET | required | Post feed |
| `/login` | GET, POST | — | Sign in |
| `/logout` | GET | — | Sign out |
| `/register` | GET, POST | — | Create an account |
| `/user/<username>` | GET | required | Profile page |
| `/edit_profile` | GET, POST | required | Edit username and bio |

Anonymous visitors hitting a protected route are redirected to `/login` with a `next` parameter, then
returned to their original destination after signing in. The `next` value is validated to be a relative
URL so it can't be used to bounce users to an external site.

## Project layout

```
microblog.py            # entry point — the FLASK_APP target
config.py               # Config class, environment-driven
.flaskenv               # FLASK_APP=microblog.py
app/
├── __init__.py         # creates app + db, migrate, login; imports routes last
├── models.py           # User, Post, and the followers association table
├── routes.py           # all view functions
├── forms.py            # LoginForm, RegistrationForm, EditProfileForm
├── errors.py           # 404 / 500 handlers
└── templates/
    ├── base.html       # nav bar + flashed messages; every page extends this
    ├── index.html      #   \
    ├── login.html      #    |
    ├── register.html   #    |- pages
    ├── user.html       #    |
    ├── edit_profile.html #  /
    ├── _post.html      # sub-template for a single post
    ├── 404.html
    └── 500.html
migrations/versions/    # Alembic migration scripts
```

Two structural details worth knowing, both of which will bite you if you rearrange things:

- **`from app import routes, models, errors` sits at the *bottom* of `app/__init__.py`**, not the top.
  Those modules import `app` back from this package, so importing them any earlier is a circular
  import that fails at startup.
- **The `followers` table is defined above `class User`** in `models.py`. `User` passes it to
  `secondary=` as a real object rather than a string, and class bodies execute at import time, so a
  definition placed after the class raises `NameError`.

## Database and migrations

The SQLite file `app.db` is gitignored — a fresh clone has no database until you run `flask db upgrade`.

```bash
flask db upgrade                 # apply pending migrations
flask db migrate -m "message"    # autogenerate a migration after editing models.py
flask db downgrade               # undo the most recent migration
flask db current                 # show the revision the database is on
```

Always read a generated migration before applying it — Alembic's autogenerate is good at spotting new
tables and columns, and unreliable at renames and constraint changes.

The schema is currently at revision `fc80f2b471c6` (followers):

| Table | Contents |
|---|---|
| `user` | id, username, email, password_hash, about_me, last_seen |
| `post` | id, body, timestamp, user_id → user.id |
| `followers` | follower_id, followed_id — both FKs to `user.id`, composite primary key |

`followers` is a many-to-many association table: each row is one follow relationship, and direction
comes from which column an ID sits in, so `(1, 2)` and `(2, 1)` are different follows. The composite
primary key is what stops the same person being followed twice.

## Current state

Things a reader would reasonably expect to work, but which don't yet:

- **Posts are hardcoded.** `index()` and `user()` in [app/routes.py](app/routes.py) render fixed
  Python dictionaries. The `Post` model and its table are real, but nothing writes to or reads from
  them — there's no compose form yet.
- **Following isn't implemented.** The `followers` table and the `User.following` / `User.followers`
  relationships exist, but the `follow()`, `unfollow()`, `is_following()`, and `following_posts()`
  methods from Part VIII are not written, and there are no follow buttons.
- **No styling.** Templates are plain HTML; Bootstrap arrives in a later part of the tutorial.
- **No tests.**

## Credits

Application and tutorial by [Miguel Grinberg](https://blog.miguelgrinberg.com/). Released under the
MIT License — see [LICENSE](LICENSE).
# Eventt
