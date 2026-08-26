# RETAIN

```text
 _____  _____ _____  _    ___ _   _
|  __ \| ____|_   _| / \  |_ _| \ | |
| |__) |  _|   | |  / _ \  | ||  \| |
|  _  /| |___  | | / ___ \ | || |\  |
|_| \_\|_____| |_|/_/   \_\___|_| \_|
```

> **Fully hand-coded — no AI was used to build this project.**

RETAIN is a lightweight **terminal-based AI agent** built with Python. It provides an interactive command-line interface for communicating with an AI model directly from the terminal.

## Installation

### 1. Create a virtual environment

```bash
python3 -m venv .venv
```

### 2. Activate the virtual environment

**Windows PowerShell:**

```powershell
.\.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install openai
pip install rich
pip install python-dotenv
```

## Run

```bash
python agent.py
```

## Tech Stack

* Python
* OpenAI SDK
* Rich
* python-dotenv

## Project Structure

```text
RETAIN/
├── agent.py
├── .env
├── .gitignore
└── README.md
```

> **Note:** `.env` contains your API key and must never be committed to GitHub.
