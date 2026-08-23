# UV Setup — Basic Documentation

## 1. What is `uv`?

`uv` is a fast Python package and project manager. It can handle:

- Python installation
- Virtual environments
- Package installation
- Dependency management
- Project creation
- Running Python applications

Official documentation: [uv Documentation](https://docs.astral.sh/uv/)

---

## 2. Install `uv`

### Linux / macOS

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Restart your terminal, then check:

```bash
uv --version
```

Example:

```text
uv 0.x.x
```

### Windows

PowerShell:

```powershell
irm https://astral.sh/uv/install.ps1 | iex
```

Then:

```powershell
uv --version
```

---

## 3. Create a Python project

Create a directory:

```bash
mkdir my-project
cd my-project
```

Initialize the project:

```bash
uv init
```

This creates:

```text
my-project/
├── .gitignore
├── .python-version
├── README.md
├── main.py
└── pyproject.toml
```

---

## 4. Understand `pyproject.toml`

After `uv init`, you will have:

```toml
[project]
name = "my-project"
version = "0.1.0"
description = "My Python project"
readme = "README.md"
requires-python = ">=3.12"
dependencies = []
```

This file contains your project configuration and dependencies.

---

## 5. Add a package

For example, install FastAPI:

```bash
uv add fastapi
```

Install Uvicorn:

```bash
uv add uvicorn
```

Your dependencies will be added to `pyproject.toml`.

`uv` also creates/updates:

```text
uv.lock
```

The lock file keeps dependency versions consistent.

---

## 6. Run Python using `uv`

Instead of:

```bash
python main.py
```

you can use:

```bash
uv run python main.py
```

For example:

```bash
uv run python --version
```

---

## 7. Run FastAPI

If you installed:

```bash
uv add fastapi uvicorn
```

and your `main.py` contains:

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/")
async def root():
    return {"message": "Hello World"}
```

Run:

```bash
uv run uvicorn main:app --reload
```

The format is:

```text
uv run uvicorn MODULE:VARIABLE --reload
```

For:

```text
main.py
```

with:

```python
app = FastAPI()
```

you use:

```text
main:app
```

---

## 8. Virtual environment

`uv` can create a virtual environment:

```bash
uv venv
```

This creates:

```text
.venv/
```

You normally don't need to manually activate it when using:

```bash
uv run
```

For example:

```bash
uv run python main.py
```

or:

```bash
uv run uvicorn main:app --reload
```

### Activate manually

Linux/macOS:

```bash
source .venv/bin/activate
```

Windows:

```powershell
.venv\Scripts\activate
```

Then you can use:

```bash
python main.py
```

---

## 9. Install development dependencies

For example, install pytest as a development dependency:

```bash
uv add --dev pytest
```

Then:

```bash
uv run pytest
```

Development dependencies are separate from your application's runtime dependencies.

---

## 10. Remove a package

For example:

```bash
uv remove fastapi
```

This updates both:

```text
pyproject.toml
uv.lock
```

---

## 11. Install existing project dependencies

If you clone an existing project:

```bash
git clone <repository>
cd my-project
```

and it contains:

```text
pyproject.toml
uv.lock
```

run:

```bash
uv sync
```

This installs the project's dependencies.

---

## 12. Update dependencies

To update packages:

```bash
uv lock --upgrade
```

Then synchronize:

```bash
uv sync
```

---

## 13. Useful commands

| Command | Purpose |
|---|---|
| `uv --version` | Check UV version |
| `uv init` | Create project |
| `uv venv` | Create virtual environment |
| `uv add package` | Add dependency |
| `uv add --dev package` | Add development dependency |
| `uv remove package` | Remove dependency |
| `uv sync` | Install/synchronize dependencies |
| `uv run python` | Run Python |
| `uv run pytest` | Run tests |
| `uv run uvicorn main:app --reload` | Run FastAPI |
| `uv lock` | Generate/update lock file |
| `uv lock --upgrade` | Upgrade dependencies |

---

## 14. Recommended FastAPI project setup

For a new FastAPI project, I recommend:

```bash
mkdir fastapi-project
cd fastapi-project

uv init

uv add fastapi uvicorn
```

Project:

```text
fastapi-project/
├── .gitignore
├── .python-version
├── README.md
├── main.py
├── pyproject.toml
└── uv.lock
```

Run:

```bash
uv run uvicorn main:app --reload
```

Open:

```text
http://127.0.0.1:8000
```

Swagger documentation:

```text
http://127.0.0.1:8000/docs
```

---

## 15. Typical daily workflow

Once the project is created, your normal workflow is very simple:

```bash
cd fastapi-project

uv sync

uv run uvicorn main:app --reload
```

When you need a new package:

```bash
uv add requests
```

When you need a development package:

```bash
uv add --dev pytest
```

When you pull changes from Git:

```bash
uv sync
```

### Simple mental model

```text
uv init
   ↓
pyproject.toml
   ↓
uv add fastapi
   ↓
uv.lock
   ↓
uv sync
   ↓
uv run ...
```

**For FastAPI, you can think of `uv` as replacing the combination of `pip + venv + requirements.txt` for most project workflows.**
