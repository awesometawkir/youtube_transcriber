# YouTube Transcriber

A web app that transcribes YouTube videos from a link (or any English audio/video file), summarizes the result, and includes everyday PDF utilities.

## Use cases

- Get a text transcript of a lecture or talk
- Summarize long videos
- Extract text from, split or unlock PDFs

## Features

- YouTube / file transcription (`core/`)
- Summarizer (`summarizer/`)
- PDF operations (`pdf_ops/`)
- Systemd unit and Windows/WSL start scripts

## Tech stack

Python, Django 6, Whisper / caption APIs, PyPDF

## Getting started

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

## Usage

Open http://127.0.0.1:8000, paste a YouTube URL or upload a file.

## Project structure

- `core/`: transcription
- `summarizer/`: summaries
- `pdf_ops/`: PDF tools

## Status

Personal project; see also the private youtube-transcriber CLI.
