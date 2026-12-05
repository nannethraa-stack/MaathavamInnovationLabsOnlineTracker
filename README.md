# Maathavam Innovation Labs — Enterprise Project Dashboard v3

Flask + SQLite executive portfolio dashboard for deep-tech concepts and their artifacts.

## Release status

This package is populated with the supplied **21 real concept folders and 51 artifact files**. The demo concept records have been removed. Artifact files are stored under `uploads/imported/<project_id>/...` and linked to their concept through the SQLite foreign key.

## Release changes

- Maathavam Innovation Labs SVG wordmark and favicon
- Executive **Project** field with A→Z / Z→A sorting
- Live artifact counts per concept and total artifact metric
- Concept ↔ artifact foreign-key relationship
- Unicode-preserving artifact paths (NFC normalization; no ASCII transliteration)
- Canonical SQLite schema + safe migration
- Database-level duplicate protection
- Idempotent recursive artifact importer
- Ignores Windows `desktop.ini` and Office temporary `~$...` files
- Role-protected write operations
- Physical artifact file cleanup on deletion
- Canonical project status values
- Environment-based Flask secret key and bootstrap password
- Search/filter and live executive metrics

## Supplied data validation

- Concept folders imported: **21**
- Artifact files imported: **51**
- Placeholder/demo concept records: **0**
- Placeholder/demo artifact records: **0**
- Artifact files are SHA-256 indexed and linked to their project

See `DATA_INTEGRATION.md` for the imported concept/artifact manifest and notes on source-folder naming.

## Run

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

For deployment, set `MAATHAVAM_SECRET_KEY` and change `MAATHAVAM_BOOTSTRAP_PASSWORD` before first startup.


## PowerPoint previews in the Documents library

PowerPoint `.ppt` and `.pptx` files are kept in their original form. When one is uploaded, the application uses the server's local LibreOffice installation to convert it to PDF, then PyMuPDF renders each page to a PNG slide preview. The slides are served by the Maathavam application itself; no third-party online viewer receives the presentation.

### AWS Lightsail / Ubuntu deployment

Install LibreOffice and the Python preview dependency on the application server:

```bash
sudo apt-get update
sudo apt-get install -y libreoffice
```

From the application directory, activate the same virtual environment used by the Waitress service and install the updated requirements:

```bash
cd /opt/maathavam
source .venv/bin/activate
python -m pip install -r requirements.txt
```

If the service uses a different virtual-environment path, use that exact environment instead. Restart the service after installation:

```bash
sudo systemctl restart maathavam.service
sudo systemctl status maathavam.service --no-pager
```

Check the conversion tools:

```bash
command -v libreoffice
.venv/bin/python -c "import fitz; print('PyMuPDF ready')"
```

The application writes generated slide PNGs under `uploads/documents/previews/`. Back up this directory together with `uploads/documents/` and `project_dashboard.db`; do not delete it during deployment. The original presentation is retained separately. A failed conversion does not delete the uploaded original; the preview page reports the conversion issue and the original remains downloadable.

For local Windows testing, install LibreOffice on the test computer and install the updated Python requirements in the project's virtual environment. The application detects either `libreoffice` or `soffice` on PATH.
