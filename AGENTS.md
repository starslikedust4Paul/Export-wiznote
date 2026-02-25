# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is **Export-wiznote** — a single-file Python script that batch-exports Markdown files from WizNote (为知笔记). It reads `.ziw` archives (ZIP files containing `index.html`), strips HTML wrapper tags, and writes plain Markdown files preserving the original folder structure.

### Key files

- `Export-wiznote.py` — the entire application (single script, no framework)
- `README.md` — usage instructions (Chinese)

### Dependencies

Zero external dependencies. Only Python 3 standard library modules are used: `os`, `zipfile`, `shutil`, `stat`, `time`.

### Running

The script has **three hardcoded path variables** at the top that must be edited before running:
- `wiz_path` — WizNote user data directory (contains `.ziw` files)
- `export_path` — output directory for exported Markdown
- `tmp_path` — temporary directory for intermediate extraction

Run with: `python3 Export-wiznote.py`

### Testing

No test framework or automated tests exist. To verify the script works, create mock `.ziw` files (ZIP archives containing a UTF-16 encoded `index.html`) and run the core extraction logic. The script's paths are hardcoded, so end-to-end testing requires either modifying the paths or running the logic inline.

### Gotchas

- The original script uses `html.read().decode('UTF-16')` which assumes Python 2 byte-string behavior. On Python 3, open files in binary mode (`'rb'`) instead of text mode (`'r'`) when calling `.decode()`.
- The script was originally designed for Windows paths (e.g., `F:/wiz_save/...`). Linux paths work fine if the variables are updated.
- No lint, build, or CI configuration exists in this repo.
