# DeepSeek Desktop Code Agent

A Windows desktop application that reads architecture and UML documents, generates Python project files with DeepSeek, and displays progress, token usage, and validation results.

The CV describes recovery for truncated model responses and packaging as a standalone Windows executable with PyInstaller.

## Features

- Read architecture and UML documents as input.
- Generate Python project files with DeepSeek.
- Display generation progress, token usage, and validation results.
- Recover from truncated model responses.
- Package the application for Windows with PyInstaller.

## Stack

Python, Tkinter, DeepSeek API, and PyInstaller.

## Run the packaged app

On Windows x64, launch DeepSeekCodeAgent.exe from the repository root. The packaged app does not require a separate Python installation. Enter your own DeepSeek API key in the app; no API key is included in the repository.

## Run from source

The repository README specifies Python 3.12 or later on Windows:

~~~powershell
cd source
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
.\.venv\Scripts\python.exe main.py
~~~

To build the Windows executable from source:

~~~powershell
powershell -File .\build.ps1 -Python python
~~~

The root also contains START_HERE.md, source/, generated/, references/, licenses/, and THIRD_PARTY_NOTICES.md. The generated Space Fractions sample lives in generated/space-fractions/.

TODO: Confirm whether a comment-only .env.example is useful here; the documented app flow accepts the API key in its UI.

## Demo

The CV lists this video demo: https://youtu.be/BUVssftMS9o
