# xract 🗄🗂

**xract** is a lightweight Python toolkit for extracting and organising data from SQLite databases and file archives — no dependencies beyond the Python standard library.

It ships two standalone CLI tools:

| Tool | What it does |
|---|---|
| `extractsqlite.py` | Reads one or more `.sqlite`/`.db` files and outputs a styled HTML report, plain-text summary, and per-table CSVs (with JSON columns flattened and timestamps decoded) |
| `organizer.py` | Sorts files from a ZIP archive, iPhone backup, Android backup folder, or any folder into labelled subfolders by file type |

---

## Requirements

- Python 3.10 or later
- No third-party packages required

---

## Installation

Clone the repo and run directly — no install step needed:

```bash
git clone https://github.com/your-username/xract.git
cd xract
```

---

## Usage

### SQLite Extractor

```bash
# Extract one or more databases
python xract/extractsqlite.py file.sqlite
python xract/extractsqlite.py db1.sqlite db2.db

# Custom output directory
python xract/extractsqlite.py --output /path/to/out file.sqlite

# Skip HTML or text report
python xract/extractsqlite.py --no-html file.sqlite
python xract/extractsqlite.py --no-txt  file.sqlite
```

**Output** (written to `sqlite_output/` by default):

```
sqlite_output/
  report.html              ← styled dark-mode report, open in any browser
  summary.txt              ← plain-text version
  <db>__<table>.csv        ← raw CSV per table
  <db>__<table>_parsed.csv ← JSON columns expanded; timestamps annotated
```

### File Organizer

```bash
# Interactive wizard (recommended for first use)
python xract/organizer.py

# Auto-detect and run on a path
python xract/organizer.py /path/to/archive.zip
python xract/organizer.py /path/to/iphone-backup/
python xract/organizer.py /path/to/android-export/

# Custom output directory, skip confirmation
python xract/organizer.py /path/to/folder --output /path/to/out --yes
```

**Output categories:**

```
Photos / Videos / Audio / PDFs / Word_Documents / Spreadsheets /
Presentations / Contacts / Messages / Calendars / Archives / Apps / Others
```

iPhone backups without a `Manifest.db` fall back to magic-byte file detection.

---

## Project layout

```
xract/
  __init__.py
  extractsqlite.py   ← SQLite extractor
  organizer.py       ← file organizer

tests/
  test_extractsqlite.py
  test_organizer.py

docs/
  CONTRIBUTING.md

README.md
CHANGELOG.md
.gitignore
```

---

## Running the tests

```bash
pip install pytest
pytest tests/ -v
```

---

## Configuration

### SQLite Extractor

At the top of `extractsqlite.py`:

```python
# Default databases used when no CLI argument is supplied
DEFAULT_DBS = ["my_app.sqlite"]

# Column names to be treated as Unix-millisecond timestamps
TIMESTAMP_COLS = {"timestamp", "ctime", "mtime", ...}

# Optional human-readable labels for known event_id values
EVENT_LABELS = {"06002001": "Session Start", ...}
```

### Organizer

Edit the `CATEGORIES` dict in `organizer.py` to add or remove file extensions.

---

## Contributing

See [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md).

---

## License

MIT — see [LICENSE](LICENSE).
# Xract
