# Python Virtual Environment Setup

A Python virtual environment (`venv`) creates an isolated Python environment for a project. This prevents packages from one project interfering with packages from another project.

---

## 1. Check Python Installation

Open a terminal and run:

```bash
python --version
```

If your system uses `python3`:

```bash
python3 --version
```

Example:

```text
Python 3.12.1
```

---

## 2. Create a Project Directory

```bash
mkdir my_project
cd my_project
```

---

## 3. Create a Virtual Environment

### Linux / macOS

```bash
python3 -m venv venv
```

### Windows

```bash
python -m venv venv
```

This creates a `venv` directory inside your project:

```text
my_project/
└── venv/
```

---

## 4. Activate the Virtual Environment

### Linux / macOS

```bash
source venv/bin/activate
```

### Windows CMD

```cmd
venv\Scripts\activate
```

### Windows PowerShell

```powershell
venv\Scripts\Activate.ps1
```

After activation, you should see `(venv)` in your terminal:

```text
(venv) user@computer:~/my_project$
```

---

## 5. Upgrade pip

After activating the environment:

```bash
python -m pip install --upgrade pip
```

Check pip:

```bash
pip --version
```

---

## 6. Install Python Packages

For example:

```bash
pip install requests
```

For FastAPI:

```bash
pip install fastapi uvicorn
```

Check installed packages:

```bash
pip list
```

---

## 7. Create `requirements.txt`

Save the installed dependencies:

```bash
pip freeze > requirements.txt
```

Example:

```text
fastapi==0.x.x
uvicorn==0.x.x
requests==x.x.x
```

Install dependencies from an existing `requirements.txt`:

```bash
pip install -r requirements.txt
```

---

## 8. Deactivate the Virtual Environment

When you finish working:

```bash
deactivate
```

The `(venv)` prefix will disappear from the terminal.

---

## 9. Activate the Environment Again

The virtual environment does not need to be recreated every time.

Just activate the existing environment.

### Linux / macOS

```bash
source venv/bin/activate
```

### Windows

```cmd
venv\Scripts\activate
```

---

## 10. Recommended Project Structure

A typical Python project can look like this:

```text
my_project/
├── venv/
├── src/
│   └── main.py
├── tests/
│   └── test_main.py
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 11. Add `venv` to `.gitignore`

**Do not commit the virtual environment to Git.**

Create a `.gitignore` file:

```gitignore
# Python virtual environment
venv/
.venv/

# Python cache
__pycache__/
*.py[cod]

# Environment variables
.env

# IDE
.vscode/
.idea/
```

The recommended approach is to commit `requirements.txt`, not the `venv` directory.

---

## 12. Complete Workflow

### Linux / macOS

```bash
# Create project
mkdir my_project
cd my_project

# Create virtual environment
python3 -m venv venv

# Activate
source venv/bin/activate

# Upgrade pip
python -m pip install --upgrade pip

# Install packages
pip install fastapi uvicorn

# Save dependencies
pip freeze > requirements.txt

# Work on your project...

# Deactivate
deactivate
```

### Windows

```bash
# Create project
mkdir my_project
cd my_project

# Create virtual environment
python -m venv venv

# Activate
venv\Scripts\activate

# Upgrade pip
python -m pip install --upgrade pip

# Install packages
pip install fastapi uvicorn

# Save dependencies
pip freeze > requirements.txt

# Work on your project...

# Deactivate
deactivate
```

---

## 13. If `venv` Is Missing on Ubuntu/Debian

If you get an error such as:

```text
No module named venv
```

Install the required package:

```bash
sudo apt update
sudo apt install python3-venv
```

Then create the environment again:

```bash
python3 -m venv venv
```

---

## 14. `venv` vs `pip`

These tools have different jobs:

| Tool | Purpose |
|---|---|
| `venv` | Creates an isolated Python environment |
| `pip` | Installs Python packages |
| `requirements.txt` | Records project dependencies |

Typical workflow:

```text
Python
  ↓
venv
  ↓
pip install packages
  ↓
requirements.txt
  ↓
Git
```

---

## 15. Recommended Naming: `venv` or `.venv`

Both are valid:

```bash
python3 -m venv venv
```

or:

```bash
python3 -m venv .venv
```

For VS Code projects, `.venv` is commonly used:

```text
my_project/
├── .venv/
├── src/
├── tests/
├── requirements.txt
├── .gitignore
└── README.md
```

Then activate it:

```bash
source .venv/bin/activate
```

On Windows:

```cmd
.venv\Scripts\activate
```

---

## Quick Reference

```bash
# Create
python3 -m venv .venv

# Activate - Linux/macOS
source .venv/bin/activate

# Activate - Windows
.venv\Scripts\activate

# Upgrade pip
python -m pip install --upgrade pip

# Install package
pip install <package-name>

# Save dependencies
pip freeze > requirements.txt

# Install dependencies
pip install -r requirements.txt

# Deactivate
deactivate
```

> **Best practice:** Keep `.venv/` out of Git and commit `requirements.txt` instead.
