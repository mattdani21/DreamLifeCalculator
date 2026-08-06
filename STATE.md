# State

## Current state

- Streamlit prototype (`main.py`, `utils.py`, `.streamlit/config.toml`) computing the income needed for a dream life across 4 countries (USA, Netherlands, South Africa, South Korea): housing, vehicle, daily expenses, financial goals, tax — with plotly charts.
- Poetry-managed (`pyproject.toml`, `poetry.lock`); `streamlit-option-menu` navigation; headless server on 0.0.0.0:5000 per `.streamlit/config.toml`.
- Concept proven; superseded by the DreamlifeCalc mobile app (mattdani21/DreamlifeCalc).

## Broken / incomplete

- No test suite; no CI workflows.
- `pyproject.toml` metadata is placeholder ("Your Name <you@example.com>", empty description).
- README does not yet point to the successor repo.

## Blockers

- None — repo is frozen as a proof-of-concept.

## Test command

none (no test suite defined)

## Run command

`streamlit run main.py`
