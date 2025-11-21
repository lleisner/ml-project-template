# ml-project-template
Lightweight template for Python-based ML projects with a clean folder structure, testing, and basic tooling.

# ML Project Template

Lightweight template for Python-based ML projects with a clean folder structure, testing, and basic tooling.

## Setup

```bash
conda env create -f environment.yml
conda activate ml-project
pip install -e .
```

## Structure
- `src/project_name/` – your Python package
- `notebooks/` – Jupyter notebooks
- `configs/` – configuration files
- `scripts/` – script entry points
- `data/raw` and `data/processed` – data folders (ignored by Git)
- `tests/` – pytest tests

