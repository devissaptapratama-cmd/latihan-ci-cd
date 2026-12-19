# Latihan CI/CD

Proyek latihan pipeline CI dengan Python dan GitHub Actions.

## Menjalankan Lint dan Test Secara Lokal

```bash
python -m venv venv
source venv/Scripts/activate   # Git Bash di Windows
python -m pip install -r requirements.txt

ruff check .
black --check .
pytest --cov=. --cov-fail-under=80
```

## Ringkasan Pipeline CI

Workflow `.github/workflows/ci.yml` berjalan pada setiap push dan pull request
ke branch `main`, dengan langkah berikut:

1. Checkout kode
2. Setup Python 3.11
3. Install dependencies
4. Lint dengan Ruff
5. Cek format dengan Black
6. Jalankan test dengan pytest dan cek coverage

Branch protection pada `main` mewajibkan pull request dan status check
`quality` harus lulus sebelum merge.

## Threshold Coverage

Minimal **80%** (`--cov-fail-under=80`). Jika coverage di bawah 80%,
pipeline gagal dan PR tidak bisa di-merge.
