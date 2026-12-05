# Maathavam deployment notes

## PowerPoint previews without an external viewer

The Documents library keeps the original `.ppt` / `.pptx` file on the Maathavam server. On upload, the Flask application calls the server's local LibreOffice executable to convert the presentation to PDF, then uses PyMuPDF to render each PDF page to a PNG. The application serves those PNGs from its authenticated slide-preview route. The original presentation is never sent to Google, Microsoft, or another online preview provider.

## AWS Lightsail (Ubuntu)

Run these steps from an SSH session. Schedule a maintenance window because restarting the service briefly interrupts the application.

### 1. Back up the live database and uploads

The database and uploads contain existing company records and project artefacts. Stop the app before making a filesystem copy so SQLite WAL data is not missed.

```bash
sudo systemctl stop maathavam.service
STAMP=$(date +%Y%m%d_%H%M%S)
sudo mkdir -p /opt/maathavam-backups
sudo tar -czf "/opt/maathavam-backups/maathavam-before-documents-$STAMP.tar.gz" \
  -C /opt/maathavam project_dashboard.db project_dashboard.db-wal project_dashboard.db-shm uploads
sudo systemctl start maathavam.service
```

If a WAL/SHM file does not exist, tar may report it as missing. In that case, rerun the archive command with only the database files that exist. Keep the backup outside `/opt/maathavam`.

### 2. Install LibreOffice

```bash
sudo apt-get update
sudo apt-get install -y libreoffice
command -v libreoffice
```

The command should return a path such as `/usr/bin/libreoffice`.

### 3. Install the Python dependency in the service's own environment

First inspect how the service is launched:

```bash
sudo systemctl cat maathavam.service
```

Use the Python interpreter belonging to the same environment that runs Waitress / the Flask app. For example, if the service uses `/opt/maathavam/.venv/bin/waitress-serve`, run:

```bash
cd /opt/maathavam
sudo /opt/maathavam/.venv/bin/python -m pip install -r requirements.txt
```

If the service uses a different virtual environment, replace that interpreter path with its matching `.../bin/python`. Do not install PyMuPDF into an unrelated shell or user environment; the running service must be able to import `fitz`.

Verify using that same interpreter:

```bash
/opt/maathavam/.venv/bin/python -c "import fitz; print('PyMuPDF ready')"
```

Adjust the path in the command if the service uses another Python environment.

### 4. Check write permissions for generated previews

The service account configured in the unit file must be able to write to `/opt/maathavam/uploads/documents/`. The app creates `uploads/documents/previews/` automatically. Check the service's `User=` and `Group=` values in `systemctl cat` before changing ownership. Do not use world-writable permissions such as `chmod -R 777`.

### 5. Restart and verify

```bash
sudo systemctl restart maathavam.service
sudo systemctl status maathavam.service --no-pager
command -v libreoffice
```

Then sign in to Maathavam, upload a small test `.pptx`, and open it from Documents. Confirm that the slide count appears and that Previous, Next, arrow keys, and Full screen work.

## Local Windows test

1. Install LibreOffice for Windows from its official installer.
2. Ensure the LibreOffice program directory (containing `soffice.exe`) is on PATH, or restart PowerShell after installation.
3. Activate the project's virtual environment.
4. Run `python -m pip install -r requirements.txt`.
5. Verify `python -c "import fitz; print('PyMuPDF ready')"`.
6. Restart the Flask test app, upload a small `.pptx`, and test the in-app slide viewer.

## Storage and operational notes

- Original files stay in `uploads/documents/`; generated slide PNGs are kept in `uploads/documents/previews/`.
- Back up both directories and `project_dashboard.db`. Do not overwrite or remove existing project artefacts.
- Deleting a document also deletes its generated preview folder.
- If LibreOffice or PyMuPDF is unavailable, the upload is retained and the preview page reports the conversion failure; the original remains downloadable.
- Conversion is performed on the Maathavam server. It does not use a third-party online viewer or transmit the uploaded presentation to an external preview service.
- LibreOffice conversion can temporarily use significant memory and disk space. Test with a small presentation first, monitor memory on the current 512 MB Lightsail instance, and consider a larger instance if conversion causes memory pressure or the service is killed.
