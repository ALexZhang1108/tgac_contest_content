# Repository Guidelines

## Project Structure & Module Organization
- `code/sql_exe.py` — MySQL/StarRocks executor using `pymysql`. Key methods: `execute_sql_with_pymysql`, `insert_data_with_pymysql`; outputs JSON with numeric normalization.
- `data/` — Input artifacts: `final_dataset.json`, `insert_sql.json`, `schema.json`, plus notes `common_knowledge.md`.
- `sql_file/` — DDL helpers: `create_table.sql`, `drop_table.sql`.
- `result/` — Create locally to store execution outputs (the script auto‑creates parent dirs for given paths).

## Build, Test, and Development Commands
- Python env: `python3 -m venv .venv && source .venv/bin/activate`
- Install deps: `pip install pymysql`
- Run locally (edit paths and DB config in the main block of `code/sql_exe.py`): `python code/sql_exe.py`
- Typical I/O: `data/final_dataset.json` → `result/dataset_exe_result.json`

## Coding Style & Naming Conventions
- Python 3.9+, PEP 8, 4‑space indents.
- Names: snake_case for functions/vars, CapWords for classes; keep docstrings; use type hints.
- Prefer `pathlib` for paths, and standard library modules already used in this repo.

## Testing Guidelines
- No tests yet. If adding tests, use `pytest`.
- Location: `tests/`; filenames `test_*.py`; fixtures can load from `data/`.
- Run tests: `pytest -q`. Cover DB execution branches and error handling (e.g., invalid JSON, connection errors).

## Commit & Pull Request Guidelines
- Commits: small and descriptive; prefer Conventional Commits when possible (e.g., `feat(sql): normalize Decimal and float`).
- PRs: include purpose, key changes, sample input and resulting JSON under `result/`, any schema/DDL touches, and steps to reproduce.
- Link related issues or tasks; note environment specifics (DB host/port, dataset used).

## Security & Configuration Tips
- Avoid committing credentials. Use environment variables (e.g., `DB_HOST`, `DB_USER`, `DB_PASSWORD`) and read via `os.getenv`, or keep a local, untracked config.
- Default port `9030` targets StarRocks; adjust `host`, `db`, and file paths for your environment before running.
