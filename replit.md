# HAMMER PLT Converter & Visualizer

## Overview

This is a web application for managing HAMMER PLT (binary plot) files. HAMMER is hydraulic transient analysis software, and its PLT files contain binary simulation result data. The application provides functionality to:

- Upload HAMMER PLT binary files
- Parse and convert binary PLT data into readable formats (JSON, Excel)
- Visualize simulation results with interactive charts
- Verify file integrity and structure

The app uses a Flask backend with a single-page frontend served via Jinja2 templates.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Backend (Flask)

- **Framework**: Flask with Flask-CORS for cross-origin support
- **Entry point**: `plt_app.py` — contains the Flask app, API routes, and the `HAMMERPLTConverter` class
- **File processing**: The `HAMMERPLTConverter` class handles reading binary PLT files, extracting headers, parsing structured binary data using Python's `struct` and `numpy`
- **File uploads**: Uses Werkzeug's `secure_filename` for safe file handling, stored temporarily in `/tmp/plt_uploads`
- **Max upload size**: 50MB
- **Allowed file types**: `.plt` and `.PLT`

**Design decisions:**
- Everything lives in a single Python file (`plt_app.py`) for simplicity. If the app grows, consider splitting into modules (routes, converters, utils).
- Binary parsing uses `struct` and `numpy` — these are the standard tools for reading packed binary data in Python.
- Temporary file storage in `/tmp` means files don't persist across restarts, which is fine for a conversion tool.

### Frontend (Single Page App)

- **Location**: `templates/index.html` — a single HTML file with embedded CSS and JavaScript
- **Charting**: Chart.js 3.9.1 loaded from CDN for visualizing PLT data
- **Excel export**: SheetJS (xlsx) loaded from CDN for client-side Excel file generation
- **Styling**: Custom CSS with a dark theme (navy/cyan color scheme), CSS custom properties for theming, animated gradient background
- **No frontend build system** — everything is vanilla HTML/CSS/JS served by Flask's template engine

**Design decisions:**
- Keeping the frontend as a single file with no build tools reduces complexity. For a tool like this, it's the right call.
- CDN-loaded libraries (Chart.js, SheetJS) avoid needing npm/node. If offline support is needed, bundle these locally.
- The dark "engineering tool" aesthetic with monospace fonts fits the technical audience.

### API Structure

The app serves the frontend at the root route and exposes API endpoints for file operations. The API follows a simple REST-like pattern:
- File upload via multipart form data
- JSON responses for parsed data and metadata
- File download endpoints for converted outputs

### Data Flow

1. User uploads a `.plt` binary file through the browser
2. Flask receives and saves the file temporarily
3. `HAMMERPLTConverter` reads and parses the binary data
4. Parsed data is returned as JSON to the frontend
5. Frontend renders charts with Chart.js and offers Excel export via SheetJS

## External Dependencies

### Python Packages (requirements.txt)
- **Flask** — Web framework and template rendering
- **Flask-CORS** — Cross-origin request handling (needed if frontend/backend are on different ports during development)
- **NumPy** — Numerical operations for processing binary simulation data arrays
- **Werkzeug** — Bundled with Flask, used explicitly for `secure_filename`

### Frontend CDN Libraries
- **Chart.js 3.9.1** — Interactive charting (`https://cdnjs.cloudflare.com/ajax/libs/Chart.js/3.9.1/chart.min.js`)
- **SheetJS (xlsx) 0.18.5** — Client-side Excel file generation (`https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js`)

### No Database
- The application has no database. It processes files on-the-fly and stores uploads temporarily in `/tmp`. No persistence layer is needed for this use case.

### No Authentication
- No auth system is implemented. This is a utility tool, not a multi-user platform.