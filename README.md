# Quick Notes

A simple one-page note-taking web app built with Flask, SQLite, and vanilla JavaScript.

## Features

- Create and save notes without reloading the page (`fetch()`).
- Notes are stored in a local SQLite database (`notes.db`) and persist across server restarts.
- Saved notes appear immediately on the same page, newest first.
- Empty, whitespace-only, invalid, or overly long (> 1000 characters) notes are rejected by the Flask backend with HTTP `400`.

## Setup & Run

### 1. Clone the repository

```bash
git clone https://github.com/pruthviraj-builds/quick-notes.git
cd quick-notes
```

### 2. Create a virtual environment and install dependencies

**Windows (PowerShell / CMD):**

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
```

**macOS / Linux:**

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

### 3. Run the application

**Windows:**

```powershell
.venv\Scripts\python app.py
```

**macOS / Linux:**

```bash
.venv/bin/python app.py
```

Then open **http://127.0.0.1:5000** in your browser.

To run on a different port, set the `PORT` environment variable before starting (for example, `PORT=5001`).

## API Endpoints

- `GET /notes` — Returns all saved notes as a JSON array ordered newest first (`[{"id": 1, "text": "...", "created_at": "..."}]`).
- `POST /notes` — Accepts `{"text": "..."}`, validates it on the server, saves it to SQLite, and returns the created note with status `201` (or `400` with `{"error": "..."}` if empty/invalid).

## Screenshot

![Quick Notes Screenshot](screenshot.png)
