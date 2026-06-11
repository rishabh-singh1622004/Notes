# 23 - Virtual Environments and PIP

## What is a Virtual Environment?

A **virtual environment** is an isolated Python environment where you can install packages **without affecting** other projects or the system Python.

```mermaid
flowchart TD
    A["System Python"] --> B["Project A\n(venv)\nDjango 4.0\nPython 3.10"]
    A --> C["Project B\n(venv)\nFlask 2.0\nPython 3.12"]
    A --> D["Project C\n(venv)\nFastAPI 0.100\nPython 3.11"]
```

### Why Use Virtual Environments?

| Problem Without venv              | Solution With venv               |
|-----------------------------------|----------------------------------|
| Project A needs Django 4.0        | Each project has its own packages|
| Project B needs Django 5.0        | No version conflicts             |
| Installing packages changes system| Isolated, clean environments     |
| Hard to share exact dependencies  | `requirements.txt` lists them    |

---

## Creating a Virtual Environment

### Using `venv` (Built-in)

```bash
# Navigate to your project folder
cd my_project

# Create a virtual environment
python -m venv venv
```

This creates a `venv/` folder with its own Python and pip.

```
my_project/
├── venv/               ← virtual environment (don't edit!)
│   ├── Scripts/        ← (Windows) or bin/ (Mac/Linux)
│   ├── Lib/            ← installed packages
│   └── pyvenv.cfg
├── main.py
└── requirements.txt
```

---

## Activating and Deactivating

### Windows

```bash
# Activate
venv\Scripts\activate

# You'll see (venv) in your terminal prompt:
# (venv) C:\Users\user\my_project>

# Deactivate
deactivate
```

### macOS / Linux

```bash
# Activate
source venv/bin/activate

# Deactivate
deactivate
```

### How to Know It's Active?

```bash
# When active, (venv) appears before the prompt:
(venv) $ python --version    # Uses venv's Python
(venv) $ pip list            # Shows only venv's packages

# When deactivated:
$ python --version           # Uses system Python
```

```mermaid
flowchart LR
    A["Create venv\npython -m venv venv"] --> B["Activate\nvenv\\Scripts\\activate"]
    B --> C["Install packages\npip install flask"]
    C --> D["Work on project"]
    D --> E["Deactivate\ndeactivate"]
```

---

## PIP — Python Package Manager

**pip** installs packages from [PyPI](https://pypi.org/) (Python Package Index), which has over 400,000 packages.

### Installing Packages

```bash
# Install a package
pip install requests

# Install specific version
pip install requests==2.31.0

# Install minimum version
pip install requests>=2.25.0

# Install multiple packages
pip install flask sqlalchemy jinja2

# Upgrade a package
pip install --upgrade requests

# Install from requirements file
pip install -r requirements.txt
```

### Uninstalling Packages

```bash
# Uninstall a package
pip uninstall requests

# Uninstall without confirmation
pip uninstall requests -y
```

### Viewing Installed Packages

```bash
# List all installed packages
pip list

# Show details of a package
pip show requests

# List outdated packages
pip list --outdated

# Check for dependency issues
pip check
```

---

## Requirements File

A `requirements.txt` file lists all packages your project needs — essential for sharing and deploying.

### Create requirements.txt

```bash
# Automatically generate from installed packages
pip freeze > requirements.txt
```

Example `requirements.txt`:

```
flask==3.0.0
requests==2.31.0
sqlalchemy==2.0.23
python-dotenv==1.0.0
```

### Install from requirements.txt

```bash
pip install -r requirements.txt
```

### Manual requirements.txt

```
# Exact version
flask==3.0.0

# Minimum version
requests>=2.25.0

# Version range
sqlalchemy>=2.0,<3.0

# Any version
python-dotenv
```

---

## Project Workflow

```mermaid
flowchart TD
    A["1. Create Project Folder"] --> B["2. Create Virtual Env\npython -m venv venv"]
    B --> C["3. Activate venv\nvenv\\Scripts\\activate"]
    C --> D["4. Install Packages\npip install flask requests"]
    D --> E["5. Write Code\nmain.py, app.py, etc."]
    E --> F["6. Save Dependencies\npip freeze > requirements.txt"]
    F --> G["7. Add to .gitignore\nvenv/"]
    G --> H["8. Share Project\nOthers run:\npip install -r requirements.txt"]
```

---

## `.gitignore` for Python Projects

Always exclude the virtual environment from version control.

```gitignore
# Virtual Environment
venv/
env/
.venv/

# Python cache
__pycache__/
*.pyc
*.pyo

# Distribution
dist/
build/
*.egg-info/

# IDE
.vscode/
.idea/

# Environment variables
.env

# OS files
.DS_Store
Thumbs.db
```

---

## Common PIP Commands Cheat Sheet

| Command                              | Description                      |
|---------------------------------------|----------------------------------|
| `pip install package`                 | Install a package                |
| `pip install package==1.0`            | Install specific version         |
| `pip install --upgrade package`       | Upgrade to latest                |
| `pip uninstall package`               | Remove a package                 |
| `pip list`                            | List installed packages          |
| `pip list --outdated`                 | Show outdated packages           |
| `pip show package`                    | Package details                  |
| `pip freeze > requirements.txt`       | Save dependencies to file        |
| `pip install -r requirements.txt`     | Install from file                |
| `pip check`                           | Verify dependencies              |
| `pip search package`                  | Search PyPI (may be disabled)    |
| `pip cache purge`                     | Clear pip cache                  |

---

## Using `python-dotenv` for Environment Variables

Keep sensitive data (API keys, passwords) in a `.env` file.

```bash
pip install python-dotenv
```

Create a `.env` file:

```
DATABASE_URL=postgresql://localhost/mydb
API_KEY=your_secret_key_here
DEBUG=True
```

Use in Python:

```python
from dotenv import load_dotenv
import os

load_dotenv()  # loads .env file

db_url = os.getenv("DATABASE_URL")
api_key = os.getenv("API_KEY")
debug = os.getenv("DEBUG", "False") == "True"

print(f"Database: {db_url}")
print(f"Debug mode: {debug}")
```

> **Never commit `.env` to version control!** Add it to `.gitignore`.

---

## Complete Project Structure

A well-organized Python project looks like this:

```
my_project/
├── venv/                   ← virtual environment (gitignored)
├── src/                    ← source code
│   ├── __init__.py
│   ├── main.py
│   ├── models.py
│   └── utils.py
├── tests/                  ← test files
│   ├── __init__.py
│   ├── test_main.py
│   └── test_utils.py
├── .env                    ← environment variables (gitignored)
├── .gitignore
├── requirements.txt        ← dependencies
├── README.md               ← project documentation
└── setup.py                ← package configuration (optional)
```

---

## Quick Start Template

Here's how to start any new Python project:

```bash
# 1. Create project folder
mkdir my_project
cd my_project

# 2. Create virtual environment
python -m venv venv

# 3. Activate it
# Windows:
venv\Scripts\activate
# Mac/Linux:
# source venv/bin/activate

# 4. Install packages
pip install flask requests

# 5. Save dependencies
pip freeze > requirements.txt

# 6. Create main file
echo "print('Hello, World!')" > main.py

# 7. Run!
python main.py
```

---

## Summary

| Concept                 | Command / Info                          | Description                    |
|-------------------------|-----------------------------------------|--------------------------------|
| Create venv             | `python -m venv venv`                  | Isolated Python environment    |
| Activate (Windows)      | `venv\Scripts\activate`                | Start using the venv           |
| Activate (Mac/Linux)    | `source venv/bin/activate`             | Start using the venv           |
| Deactivate              | `deactivate`                            | Stop using the venv            |
| Install package         | `pip install package_name`             | Add a package                  |
| Save dependencies       | `pip freeze > requirements.txt`        | Export installed packages      |
| Install dependencies    | `pip install -r requirements.txt`      | Import packages from file      |
| `.gitignore`            | Add `venv/` and `.env`                 | Don't commit these files       |
| `.env` file             | Store secrets, use `python-dotenv`     | Keep credentials safe          |

---

**Previous:** [← 22 - Date, Time, and Math](22_Date_Time_Math.md)

---

## Congratulations! 🎉

You've completed the **full Python notes** — from basics to advanced topics!

### What You've Learned:

1. **Basics** — Variables, data types, operators, strings, I/O
2. **Control Flow** — if/elif/else, match-case
3. **Loops** — for, while, break, continue
4. **Data Structures** — Lists, tuples, sets, dictionaries
5. **Functions** — Parameters, return, lambda, map/filter
6. **Modules** — Import, create modules, pip
7. **File Handling** — Read, write, CSV, JSON
8. **Exception Handling** — try/except/finally, custom exceptions
9. **OOP** — Classes, inheritance, polymorphism, encapsulation, abstraction
10. **Advanced** — Iterators, generators, decorators, regex
11. **Collections** — Comprehensions, Counter, defaultdict, deque
12. **Date/Time/Math** — datetime, math, random
13. **Project Setup** — Virtual environments, pip, project structure

### Next Steps:

- **Practice** — Build small projects (calculator, todo app, web scraper)
- **Explore** — Learn a framework (Flask, Django, FastAPI)
- **Build** — Create a portfolio of projects
- **Contribute** — Join open-source projects on GitHub
