# Discount Recipes

Ranks recipes from the Epicurious dataset by how much current sales at one Kroger store save on them.

- Design: `docs/DESIGN.md`. Read the relevant section before changing behavior, and update the doc when a decision changes.
- Current task: `docs/NEXT_STEPS.md` (milestone M1).
- Only docs exist so far; the backend (Python/FastAPI) and frontend (React/TypeScript) haven't been scaffolded yet.

## Environment (Windows, PowerShell)

- Plain `python` isn't on PATH. Create the venv with `py -m venv .venv`, then activate it with `.venv\Scripts\Activate.ps1`. Inside the venv, use `python` and `pip`.
- Never install project packages into the global Python (`py -m pip install`).
- Run commands from the project root: `KAGGLEHUB_CACHE=data/kagglehub` is a relative path.

## Data and secrets: never commit

- **Dataset content** (license unknown): nothing from `data/`, no copied recipe text. Test fixtures are handwritten; evaluation labels store only references (`recipe_id, position`), not text.
- **Raw Kroger API responses**: fixtures are handwritten.
- **`.env`** and any credentials.

The dataset is `hugodarwood/epirecipes`, pinned to **version 2**, downloaded by kagglehub into `data/kagglehub/`. No Kaggle credentials are needed.

## Git

- Work on `develop`. Show the user the commit message and get approval before committing; don't push unless asked.
- Commit messages: imperative subject line, then a short plain-language body explaining what changed and why.
