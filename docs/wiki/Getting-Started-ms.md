[English](Getting-Started) · [Dansk](Getting-Started-da) · **Bahasa Melayu**

# Bermula

## Keperluan

Python 3.13 atau lebih baharu dan `pytest` untuk ujian. Bahagian `csv` tiada kebergantungan semasa larian; `pandas` ialah tambahan pilihan. Untuk menjalankan ujian dan semakan kod, pasang alat pembangunan (`pytest`, `ruff`, `mypy` dan `pandas`) dengan `python -m pip install -e ".[dev]"`.

## Persediaan

```bash
python -m venv .venv
source .venv/bin/activate        # Windows PowerShell: .\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
```

## Jalankan

```bash
python -m weather
```

## Ujian

```bash
python -m pytest
```

## Lesen

Kod ini dilesenkan di bawah the GNU Affero General Public License v3.0 only (AGPL-3.0-only). Lihat fail `LICENSE`.
