# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A modular Warhammer Age of Sigmar (4th ed.) toolkit. The near-term goal is a `textual`-based TUI army roster builder (create/browse units, assemble and save rosters, filter by faction/unit type). Rules enforcement is explicitly out of scope for now — summing points and counting models is fine. The TUI does not exist yet; `src/main.py` is currently just a smoke test that queries the SQLite DB.

## Commands

Uses `uv` with Python 3.13+.

```bash
uv sync --dev                               # install deps
uv run pytest                               # run tests (coverage is on by default, fail_under = 70)
uv run pytest tests/test_model.py::test_weapon_ability_creation   # single test
uv run pytest --no-cov                      # skip coverage for quick iteration
uv run ruff check .                         # lint (CI runs this)
uv run ruff format .
uv run python src/main.py                   # run entry point (reads army_roster.db)
```

CI (`.github/workflows/python-package.yml`) runs `uv sync --locked --dev`, `ruff check .`, `pytest`, then a SonarCloud scan using `coverage.xml`. `pyrefly` and `ty` are available as type checkers but are not run in CI.

Caches (pytest, ruff, coverage DB/HTML) all live under `.cache/`.

## Architecture

Packages live in `src/` and are imported as top-level (`from army.models import ...`), since pytest sets `pythonpath = ["src"]`.

There are currently **two parallel domain representations** in `src/army/`, which is the main thing to understand:

- **`data_model.py` + `constants.py` — plain Python domain classes** (`Warscroll`, `WeaponProfile`, `Ability`, `BattleProfile`, `Regiment`, `ArmyRoster`, plus `Keyword`/`Timing` StrEnums and a `Keywords` collection). Each class pairs with a `*Dict` `TypedDict` and implements `to_json()` / `from_json()` plus a field-by-field `__eq__`. Round-trip equality is what `tests/test_data_model_json.py` checks. `serialization.save_config` wraps any `to_json()`-capable object in a `{type, version, payload}` envelope.
- **`models.py` + `db.py` — SQLAlchemy 2.0 ORM** (`Mapped`/`mapped_column`) mapped onto the pre-existing SQLite database `army_roster.db` at the repo root. `db.py` resolves the DB path relative to the project root and exposes `SessionLocal`. ORM tests use an in-memory SQLite engine with `Base.metadata.create_all`.

The ORM is the newer direction; overlapping names (e.g. `WeaponProfile`, `WeaponAbility`, `WeaponType`) exist in both modules with different shapes, so check which module is imported.

**Schema is owned by the SQLite file, not the ORM.** `army_roster.db` is committed and was built/edited via DB Browser for SQLite (`*.sqbpro` project files). `sql_scripts/*_migration.sql` are hand-written migrations using the SQLite table-rebuild pattern (create `X_new`, copy rows, drop, rename, with `PRAGMA foreign_keys` toggled). ORM `__tablename__`s and association tables must match existing table names exactly (PascalCase, e.g. `WeaponProfileAbility`). There is no Alembic.

Other pieces:
- `src/dice/dice.py` — dice primitives (`Dice`, `D3`, `D6`, `Amount`, `RollResult`) with the same `to_json`/`from_json` convention.
- `src/army/units.py` — commented-out sample unit data (Skaven Clanrats), kept as reference.
- `src/warscroll.html` + `src/styles/shared.css` — a static warscroll layout prototype; styles belong in the shared stylesheet, not inline.

## SonarQube

Project is tracked on SonarCloud (`edwa5158_aos-army-builder`). Per `.github/instructions/sonarqube_mcp.instructions.md`, when the SonarQube MCP tools are available: disable automatic analysis (`toggle_automatic_analysis`) at the start of a task, run `analyze_file_list` on changed files at the end, then re-enable automatic analysis. Don't guess project keys — look them up with `search_my_sonarqube_projects`.
