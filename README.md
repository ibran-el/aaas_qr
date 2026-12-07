# aaas_qr: QR Code Attendance

A Flask web app for taking class attendance by scanning student QR codes with a phone or webcam, straight from the browser.

## Features

- Register students (first name, last name, admission number)
- Scan a student's QR code to mark attendance for a chosen course ("roll call for")
- View attendance by date and export the records as a PDF

## Stack

Flask, SQLite, [html5-qrcode](https://github.com/mebjas/html5-qrcode) (in-browser scanner), pdfkit with wkhtmltopdf (PDF export).

## Project layout

| Path | Purpose |
| --- | --- |
| `app.py` | Flask routes: register, mark attendance, records, PDF export |
| `schema_003.py` | SQLite schema (`Students`, `Attendance`) and database setup |
| `templates/` | `index.html` (scanner and registration), `records.html` |
| `static/` | `script.js` scanner logic and the bundled html5-qrcode library |
| `Shipfile` | Install and run commands used for deployment |

## Run locally

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

You also need [wkhtmltopdf](https://wkhtmltopdf.org/) installed for PDF export.

## Known limitations

- `app.py` sets `SERVER_NAME` to the Render deployment host (`aaas-qr.onrender.com`), so change or remove it to run on `localhost`.
- `app.py` runs `apt-get install wkhtmltopdf` at start-up, which only works on Debian-based hosts such as Render. Install wkhtmltopdf yourself elsewhere.
