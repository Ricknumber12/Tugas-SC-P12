# Tugas-SC-P12 — Automasi CI/CD

Repositori tugas praktikum Pertemuan 12 untuk pipeline CI/CD Python dengan lint, format check, unit test, dan coverage gate minimal 80%.

## Ringkasan Pipeline CI
Workflow `.github/workflows/ci.yml` berjalan pada `push` dan `pull_request` ke `main` dengan job `quality`:
- **Lint:** `ruff check .`
- **Format check:** `black --check .`
- **Test & Coverage:** `pytest --cov=. --cov-fail-under=80`

## Menjalankan Secara Lokal
```powershell
python -m ruff check .
python -m black --check .
python -m pytest --cov=. --cov-fail-under=80
