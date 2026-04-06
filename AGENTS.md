# AGENTS.md

## Cursor Cloud specific instructions

This repository is the **Complete Python 3 Bootcamp** — a collection of ~100 Jupyter notebooks (sections 00–19) and a few `.py` demo scripts. There is no application to build or deploy; the "product" is an interactive educational course run via Jupyter.

### Running the environment

- **Jupyter server**: `jupyter notebook --no-browser --ip=0.0.0.0 --port=8888 --ServerApp.token="" --ServerApp.password=""` from `/workspace`.
  - Requires `~/.local/bin` on `PATH` (pip user-installs land there).
- **Execute a notebook headlessly**: `jupyter nbconvert --to notebook --execute <notebook.ipynb>` — useful for automated validation.
- **Run `.py` demo scripts**: `cd` into the script's directory first so relative imports resolve (e.g., `cd "06-Modules and Packages/00-Modules_and_Packages" && python3 myprogram.py`).

### Gotchas

- Some notebooks contain **intentional errors** (e.g., `02-Strings.ipynb` has a deliberate `SyntaxError` cell). These will fail `nbconvert --execute`; this is expected and not a bug.
- There is no `requirements.txt` in the repo. Third-party packages used across notebooks: `requests`, `beautifulsoup4`, `Pillow`, `PyPDF2`, `send2trash`, `ipywidgets`, `numpy`, `scipy`, `matplotlib`.
- pip installs to `~/.local/bin`, which is not on `PATH` by default in this environment. The update script handles this, but if running Jupyter manually, prefix with `export PATH="$HOME/.local/bin:$PATH"`.

### Testing / linting

- No formal test suite or linter configuration exists in this repo.
- To validate notebooks execute correctly, use `jupyter nbconvert --to notebook --execute <notebook>`.
