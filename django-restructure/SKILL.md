---
name: django-restructure
description: Restructure a Django project into the src/<projectname>/config/ layout
---

# Skill: Restructure a Django project to the `src/<projectname>/config/` layout

Restructures a Django project created by `django-admin startproject` into the layout described at https://shaneanderson.id.au/how-i-structure-django-projects-for-better-maintainability-2025.html

## When to use

Use this skill right after running `django-admin startproject <projectname>`. It assumes:
- `django-admin startproject <projectname>` has been run
- `pyproject.toml` and virtual environment are already set up
- You are in the project root directory (the parent of the `<projectname>/` directory)

## Prerequisites check

Verify the standard Django scaffolding exists. Look for this structure in the current directory:

```
<projectname>/
├── manage.py
├── <projectname>/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
```

If `manage.py` is not found inside a subdirectory of the current directory, abort with:

> **Error:** `django-admin startproject` has not been run. Run `django-admin startproject <name>` first.

If the scaffolding is missing files (e.g., `settings.py` is missing), abort with a message listing what's missing.

## Auto-detect the project name

The project name is the name of the subdirectory that directly contains `manage.py`. For example:

- `papp/manage.py` → project name is `papp`
- `myproject/manage.py` → project name is `myproject`

If `manage.py` is in the current directory instead of a subdirectory, use the name of the current directory.

Set a variable `PROJECT_NAME` to this value for use in later steps.

## Edge case: already restructured

If `src/<PROJECT_NAME>/config/settings/default.py` already exists, skip all restructuring and print:

> **Info:** Project already restructured to `src/<PROJECT_NAME>/config/`. Skipping.

If `src/` exists but `src/<PROJECT_NAME>/` does not, proceed normally.

## Restructure steps

Execute these steps in order. Stop on any failure.

### 1. Create the `src/<PROJECT_NAME>/` directory

```bash
mkdir -p src/<PROJECT_NAME>
```

### 2. Move files into `src/<PROJECT_NAME>/`

Move `manage.py` and the project package directory:

```bash
mv <PROJECT_NAME>/manage.py src/<PROJECT_NAME>/
mv <PROJECT_NAME>/<PROJECT_NAME> src/<PROJECT_NAME>/config
```

If `db.sqlite3` exists in `<PROJECT_NAME>/`, move it too:

```bash
mv <PROJECT_NAME>/db.sqlite3 src/<PROJECT_NAME>/ 2>/dev/null || true
```

Remove the now-empty old `<PROJECT_NAME>/` directory:

```bash
rmdir <PROJECT_NAME>/
```

### 3. Create the `apps/` directory

```bash
mkdir -p src/<PROJECT_NAME>/apps
touch src/<PROJECT_NAME>/apps/__init__.py
```

### 4. Create `__init__.py` files for the settings and urls packages

```bash
mkdir -p src/<PROJECT_NAME>/config/settings
mkdir -p src/<PROJECT_NAME>/config/urls
touch src/<PROJECT_NAME>/config/settings/__init__.py
touch src/<PROJECT_NAME>/config/urls/__init__.py
```

### 5. Split `settings.py` into a package

Move the generated settings file to `default.py`:

```bash
mv src/<PROJECT_NAME>/config/settings.py src/<PROJECT_NAME>/config/settings/default.py
```

Create `local.py` that imports from `default.py`:

```python
# src/<PROJECT_NAME>/config/settings/local.py
from .default import *
```

### 6. Split `urls.py` into a package

Move the generated urls file to `default.py`:

```bash
mv src/<PROJECT_NAME>/config/urls.py src/<PROJECT_NAME>/config/urls/default.py
```

Create `local.py` that imports from `default.py`:

```python
# src/<PROJECT_NAME>/config/urls/local.py
from .default import *
```

### 7. Update `manage.py`

Read `src/<PROJECT_NAME>/manage.py` and find the line that sets `DJANGO_SETTINGS_MODULE`. It will look like:

```python
os.environ.setdefault('DJANGO_SETTINGS_MODULE', '<PROJECT_NAME>.settings')
```

Replace it with:

```python
os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'config.settings.local')
```

### 8. Update `config/asgi.py`

Same change as `manage.py` — replace the `DJANGO_SETTINGS_MODULE` line with `'config.settings.local'`.

### 9. Update `config/wsgi.py`

Same change.

### 10. Update `config/settings/default.py`

Make these changes to the settings file:

a) **Update `BASE_DIR`** — add one more `.parent` since the file is now at `config/settings/default.py` (3 levels deep from the project root):

```python
BASE_DIR = Path(__file__).resolve().parent.parent.parent
```

b) **Update `ROOT_URLCONF`** — point it to the new urls path:

```python
ROOT_URLCONF = "config.urls.default"
```

c) **Update `WSGI_APPLICATION`** — point it to the new config path:

```python
WSGI_APPLICATION = "config.wsgi.application"
```

d) **Add `sys.path` insertion** — add the `apps` directory to the Python path so Django apps can be imported by their short name. Add these imports near the top if not already present:

```python
import os
import sys
```

Then add this line after `BASE_DIR`:

```python
sys.path.insert(0, os.path.join(BASE_DIR, "apps"))
```

### 11. Create `.envrc` (if it doesn't exist)

If `.envrc` does not exist in the project root, create it:

```bash
echo 'export DJANGO_SETTINGS_MODULE="config.settings.local"' > .envrc
```

### 12. Write the `Justfile`

Create a `Justfile` in the project root with the detected project name baked in:

```just
manage := "uv run python src/<PROJECT_NAME>/manage.py"

# Default recipe - show available commands
[private]
default:
  @just --list

run:
    {{manage}} runserver 0.0.0.0:8080

migrate:
    {{manage}} migrate

makemigrations:
    {{manage}} makemigrations
```

### 13. Verify

Run the Django system checks:

```bash
python src/<PROJECT_NAME>/manage.py check
```

If check fails, print the output and abort with a clear error message. If check passes, print:

> **Success:** Project restructured to `src/<PROJECT_NAME>/config/`. Run `python src/<PROJECT_NAME>/manage.py runserver` to start the dev server, or `just run` if you have `just` installed.
