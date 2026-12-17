# Quick Notes Application

A full-stack Quick Notes web application built with **Python (Flask)**, **SQLite**, and a **vanilla JavaScript, HTML, and CSS** frontend.

## Features
- Create and save notes via `POST /notes`
- Retrieve saved notes ordered newest-first via `GET /notes`
- Reject empty or whitespace-only notes with `400 Bad Request`
- Persist notes in an SQLite database (`notes.db`) across server restarts

## Setup & Run (Windows PowerShell)
1. Create and activate a virtual environment:
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1