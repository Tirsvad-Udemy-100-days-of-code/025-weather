**English** · [Dansk](Getting-Started-da) · [Bahasa Melayu](Getting-Started-ms)

# Getting Started

## Requirements

Python 3.13 or newer and `pytest` for the tests. The `csv` part has no runtime dependencies; `pandas` is an optional extra. To run the tests and the code checks, install the development tools (`pytest`, `ruff`, `mypy` and `pandas`) with `python -m pip install -e ".[dev]"`.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate        # Windows PowerShell: .\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
```

## Run

```bash
python -m weather
```

## Tests

```bash
python -m pytest
```

## Licence

The code is licensed under the GNU Affero General Public License v3.0 only (AGPL-3.0-only). See the `LICENSE` file.
